# Technical Overview

## Main Concepts

### User

At its core, a user is an identity, represented by a cryptographic keypair. The public key is used as the unique identifier for the user, while the private key is used to sign modifications to the user data. The user data contains all the information about the user, such as their files, messages, and contacts. The user data is stored in a `StorageUserRoot` block on the storage layer, which is encrypted and replicated across nodes.

### Device and Node

The system lives on devices, which are the physical hardware that runs the software. A device can be a laptop, a phone, or a home server. Each device runs a node, which is the software that manages the storage and replication of the user data. Similar to a user, a node is also identified by a key pair. Typically a node also allows the user to interact with the data, for example by providing a file system interface or a messaging interface.

A node can be configured to replicate data for one or more users, and each user can have multiple nodes replicating their data. The nodes communicate with each other to synchronize the data and ensure that it is available even if some nodes go offline.

During bootstrap, a node generates a node management key. This key can be used by users to encrypt and sign a `NodeUserConfiguration`, instructing the node to replicate the data of a user, optionally restricted by a quota. Updating the quotas is part of the normal user-data merge flow, ensuring that all participating nodes converge on the same allocation. When multiple users configure quotas for the same user, the most generous quotas take effect.

The nodes periodically publish storage claims, containing information about the data blocks they have stored. This information is used, together with the node trusts of the respective user, to control data replication.

A node does not need to store the full data of a user. Instead, multiple nodes can be used together to replicate the data.

## P2P Mechanism Overview

The system is based on the [IPFS stack](https://docs.ipfs.tech/concepts/), which provides many of the required mechanisms for the system. The following components are used:

- [multiformats](https://multiformats.io/)
  - multihash: A format to combine a hash with the hash function used. This greatly simplifies later changes to the hash functions
  - multiaddr: A format to precisely represent an address, such as IP and Port
- [Content Identifiers (CIDs)](https://docs.ipfs.tech/concepts/content-addressing/#what-is-a-cid): A hash with additional information, used everywhere in IPFS to identify blocks.
- [identify](https://github.com/libp2p/specs/blob/master/identify/README.md): Connect to other nodes and determine the own public IP. Get a list of supported protocols of the other node.
- [autoNat](https://github.com/libp2p/specs/blob/master/autonat/autonat-v2.md): determine if the own node is reachable under a public IP (determined by identify)
- [bitswap](https://specs.ipfs.tech/bitswap-protocol/): protocol to load blocks from other nodes
- [kad-dht](https://specs.ipfs.tech/routing/kad-dht/): a distributed hash table to find blocks and nodes
- [circuit relay](https://libp2p.io/docs/circuit-relay/): a protocol to relay messages through other nodes, used when a node is not directly reachable

Questionable:

- [ipns](https://specs.ipfs.tech/ipns/ipns-record/): Allows mutable data to be stored and distributed, either via kad-dht or via pubsub. The data is limited to about 10KB. It is used to connect to nodes.
- [pubsub](https://libp2p.io/docs/pubsub/): a publish-subscribe system to send messages to other nodes

In addition, some new mechanisms are required:

- logical clocks such as [vector clocks](https://en.wikipedia.org/wiki/Vector_clock) with [dynamic extensions](https://vs.inf.ethz.ch/edu/HS2015/VS/exercises/A3/DVC_Landes.pdf) or [Interval Tree Clocks](https://gsd.di.uminho.pt/members/cbm/ps/itc2008.pdf): to determine the order of modifications to the user data, and to resolve conflicts when multiple modifications are made concurrently.
  - itc implementation: https://github.com/bm-w/itc-js

## Layers and Keys

One design goal of the system is to avoid unnecessary trust in systems and providers and to avoid exposing user data. This is achieved using multiple layers, each protected with separate cryptographical keys.

- Storage Layer: Responsible for storing and replicating the user data. Protected with the symmetric storage layer key of the user. There is little access to the actual user data on this layer
- Link Layer: The main purpose of the link layer is to enable garbage collecting on powerful servers, without exposing all data to the hoster of the server. Protected with the symmetric link layer key. Gives some insights into the data structure, but does not allow access to the actual data.
- Data Layer: The data layer gives full access to the user data. Access to this layer is required to read and modify the data. Protected with the symmetric data layer key.

In addition to the symmetric keys used to encrypt data, there are also the following key pairs used to sign modifications:

- Link Signing Key: Used to sign shards and storage user roots. Required to perform garbage collection without knowing the data signing key.
- Data Signing Key: Used to sign the actual user data. Gives full write access to all user data and configuration.

## Data Model

The following diagram shows the main data structures used throughout the system. The remaining sections will describe the various mechanisms in detail.
![Data Model](data-model.lofi.png)

## Storage Layer

The Storage layer manages the storage and replication of the data. To minimize the trust a user has to have into a node only used for data storage and replication, all data not required for data replication is encrypted using the link layer key or data layer key.

The blocks forming the user data form a [merkle tree](https://en.wikipedia.org/wiki/Merkle_tree). The root (`StorageUserRoot`) is replaced for each modification.

The `StorageUserRoot` block has a vector clock, which is incremented whenever the block is replaced. This is the main version field used by the storage layer used to detect concurrent modifications.

Each `StorageShard` is simply a list (stored in an immutable data structure) of all the `StorageBlock`s in the shard. The blocks are sharded according to the first 32 bits of their hash, modulo a user configurable number of shards. This allows determining the shard holding a certain block without loading all `StorageShard`s.

Each node stores the set of `StorageUserRoot`s it knows about. Only the newest, conflicting user datas are kept. If a user data comes before another known user data, it is removed from the set. See below for the protocol to distribute the user datas among the nodes.

If a node is configured to replicate data for a `User`, it periodically performs the following check:

- Load the `StorageClaim`s of all the nodes the user configured a `NodeReliabilityTrust` for
- For each shard:
  - Collect the `StorageClaim`s with the latest Version which are newer than `maxClaimAge`. Exclude `loading` claims.
  - combine the `pFailure`s of the corresponding `NodeReliabilityTrust`s by multiplication
- If the shard with the maximum `pFailure` is above the `maxPFailure` of the user, create a `StorageClaim` and start replicating the data. (Subject to enough quota for the user)

As Storage claims for a node are only created by the node itself, a simple version field is enough to detect stale claims.

TODO: Stop replication if too many shards are available; Detect and handle if two nodes start replicating a shard at the same time.

When a node is replicating a shard, it loads the corresponding `StorageShard`s of all current `StorageUserRoot`s and builds the union of all referenced blocks. It then ensures to store all `StorageBlock`s within the shard (along with the `StorageShard` itself and the `StorageUserRoot`s themselves). The actual data blocks are replicated using the bitswap protocol.

### Replication Protocol

The nodes configured to replicate the data of a user (user nodes) form a dense network (meaning each node tries to connect to all other nodes) in order to replicate the user data. In addition, the nodes publish themselves in the kademlia graph as providers for the CID of the user (public key of the user key pair). This allows a new node to connect to the other nodes of the user and to resolve potential split brain scenarios.

The nodes communicate using a custom protocol with the following messages:

```ts
interface wantNodeList{}
interface haveNodeList{ nodes: {nodeId, multiAddr[]}[] }
interface wantUserRoots{}
interface haveUserRoots{ roots: {version: VersionClock, hash: MultiHash}, fullSync: boolean }
```

Periodically, the nodes send a `wantUserRoots` to a random other node, which replies with a `haveUserRoots` containing all user datas known to this node.

If a new `StorageUserRoot` is created, the node creating the user root sends a `haveUserRoots` with the single new user root to all connected nodes.

If desired, a node can be instructed to send a `wantUserRoots` to all connected nodes, followed by a `haveUserRoots` with `fullSync: true` to all nodes, in order to synchronize all nodes. This could also be setup to happen periodically, if no `fullSync` has been received for some time.

### User Node Connection Management

The `UserNodeController` keeps track of all information related to user nodes and manages connections and retries.

User Nodes discovered for a user via Kademlia, as well as nodes discovered via mDNS are considered `candidates` and it is attempted to establish a connection with them. If the connection is successful and the node has the storage key of the desired user, the node is considered `verified`. If the connection fails, or if the node does not have the key of a desired user, this is marked as well. All information stored is checked periodically. Also, if no connection can be established or a node does not have the key of a desired user, the node is removed from the `UserNodeController` after a timeout.

## Link Layer

The link layer manages the relationships between blocks. It's main purpose is to allow garbage collection without revealing the actual data content. Having access to the link layer still reveals more information than the storage layer, as for example file and directory sizes could be guessed.

Each user has a link layer key which are provided to the nodes which should have access. All `LinkBlock`s are encrypted with this key and stored as `StorageBlock`.
A `LinkBlock` has the following fields:

- referencedLinkBlocks: `StorageBlockId[]`
- referencedLeafBlocks: `StorageBlockId[]`
- data: `byte[]`; typically encrypted (data layer)

The `StorageBlockId` of the link layer always contains the version the block was created with. This is important for garbage collection. Placing the version in the block id avoids the need to access the block itself to determine its version.

### Garbage Collection

When a node has the link layer key of a user, it can traverse the `LinkLayer` blocks and collect the set of all `StorageBlocks` which are reachable. It can then recreate the `StorageShard`s of the storage layer, thus performing garbage collection. To faciliate this process, `LinkBlock`s should contain minimal data. As much data as possible should be stored in leaf blocks, as they do not need to be available for link traversal. It might still be beneficial to store some data within the `LinkBlock`s, as references to other blocks can simply be represented as index into the `referenceLinkBlocks` or `referenceLeafBlocks` list, avoiding the cost of repeating the block IDs.

To avoid concurrent garbage collection, a node starting a garbage collection publishes a `GarbageCollectionClaim` containing a timestamp. After a short delay, the garbage collection starts. During garbage collection, the node periodically checks for conflicting claims. Claims are sorted timestamp and node id. If a newer claim is found, the current garbage collection is aborted. When aborting GCs repeatedly, the initial delay is extended to reduce the chance of conflicts.

During garbage collection, the `gcVersion` is incremented. This allows to use the more recently garbage collected root to be used as base when merging concurrent roots. See the data layer merge description for details.

## Data Layer

The `StorageUserRoot` contains a link to the `DataUserRoot` block on the data layer. This block references the data for the various subsystems.

### Link Layer Blocks versus Data Objects

The data layer operates on objects. The objects form a tree with a single root node (`DataUserRoot`).

Multiple objects can be grouped into a link layer block for storage. This provides the flexibility to group related objects (think of a directory with many small files) in a single block.

The data layer also defines advanced data structures such as links and maps, which are represented using immutable data structures and can be split into multiple blocks afterwards. This enables efficient modifications of large lists or maps.

### Conflict Resolution

User data can be updated concurrently on multiple nodes, possibly offline, resulting in competing data versions. To resolve these conflicts, vector clocks are used.

Each node maintains its own vector clock (per user). Specific objects contain a vector clock as well. These objects form the points where merging occurs. The root object (`DataUserRoot`) also contains a vector clock.

The vector clock of a node starts out empty.

When a node receives a new `DataUserRoot`, it compares the local vector clock `Cl` with the clock of the `DataUserRoot` `Cd`.

- If `Cl`=`Cd`, the received data is equal to the local data. If the `gcVersion` of the local data is older than the `gcVersion` of the received data, the received data is used as if `Cl`<`Cd`
- If `Cl`>`Cd`, the received data is older than the local data and ignored
- If `Cl`<`Cd`, the received data newer and already contains all local data. The local `StorageUserRoot` is replaced, and `Cl` is set to `clear(Cd)`
- If `Cl`||`Cd`, a conflict occurred. The data and the clocks are merged. How merging is performed depends on the sub system.

To increment `Cl` at the appropriate moment, a flag is added to the clock. The method `clear(x)` returns the clock `x` with with the flag cleared. `prepareModify(x)` increments and sets the flag if the flag is cleared and returns `x` unmodified otherwise. Note that this flag is not part of the clocks stored in the data. It is only kept for the local vector clock.

Before performing an update, `Cl` is set to `prepareModify(Cl)`. When data is modified, all referencing nodes up to (and including) the root have to be updated as well. When an object is updated, its clock is set to `Cl`. This ensures that all referenced data has the same or a lower clock.

After sending the local data to another node, `Cl` is set to `clear(Cl)`, such that the next modification causes a version increment.

To merge two data versions, first merge the two root clocks by taking the node wise maximum. Then `Cl` is set to `prepareModify(clear(merged))` to make sure the resulting clock has an version increase. Then the object graph can be traversed. All discovered conflicts need to be resolved in a way specific to the sub system. As soon as the two corresponding objects are not in conflict (based on their respective vector clocks), the traversal can be stopped.

When merging, updated `StorageShards` need to be created. To do so, the `gcVersion`s are compared. If they are equal or concurrent, the resulting shards are built by taking the union of the shards of the two roots. This avoid performing a costly tree traversal.

If one `gcVersion` is newer, the newer version is used as base. When merging, when using data from the older root (such as a sub directory), the blocks have to be traversed on the link layer until encountering a block which is already part of the base root. All traversed blocks are added to the new shards.

These rules ensure that a garbage collection is not undone by merging a garbage collected root with a non-garbage collected one, effectively undoing the garbage collection.

### Dynamic Vector Clocks

The standard discussion of vector clocks presumes a static number of nodes. However, in our system nodes can join and leave at any time. Our system should therefore support the following

- nodes can join: The user copies his private key to a new node and uses that node to perform data modifications
- nodes can leave: The user decides not to use a node anymore, or a node can fail (physically, data loss etc)
- left nodes should eventually not occupy any storage in the data structure (removed from vector clocks, no more references in the management data structures)
- the process of leaving must complete without interaction of the node which left

To support this, first the `DataUserRoot` contains a bidirectional map between a `nodeNr` and the node id (public key). The `nodeNr` is a small integer. This allows the vector clocks to be represented in a compact form. In addition, each entry in the map as well as the whole map has a vector clock. Then there is also a `nextNodeNr` variable, initialize to 0.

If a node joins, he initializes his `nodeNr` to `nextNodeNr` and initializes `Cl=prepareModify(userData.clock)`. Then he adds the entry for the `nodeNr` to the `nodeNr` map and increases `nextNodeNr`. The clock of the new entry, as well as the map are set to `Cl`.

When it is decided that a node should leave, the `leaving` flag of the respective `nodeNr` map entry is set (and the clock updated). The leaving process is completed as soon as the vector clock of a `leaving` entry is less than the clock of the `DataUserRoot` for all active (non-leaving) nodes. This implies that all nodes in the system have seen the node leave and all potential changes from the leaving node floating around are combined. At this point, the entry is removed from the map. From this point on, when updating a vector clock, the entries for the unknown `nodeNr`s are discarded.

Alternatively, the system could work without a `nextNodeNr` and a joining node could pick any free `NodeNr`. However, upon leaving, the `nodeNr` would have to be removed from all vector clocks, resulting in a possible huge data modification. We believe the minor disadvantage of the ever increasing `nodeNr`s are the better choice.

When merging two `DataUserRoot`s `a` and `b` with a conflicting clock in the `nodeNr` map, the following logic is used:

Let `a.clock` and `b.clock` denote the vector clocks of `a` and `b`. `e.clock` is the vector clock of an entry.

1. **Detect deleted entries:** if for a given `nodeNr` there is only an entry `e` in `a` or `b` and `e.clock<=a.clock && e.clock<=b.clock`, the entry has been seen by both `a` and `b` but has been removed from `a` or `b`. Thus the entry has been deleted. Remove it form the other map as well.
1. **Merge:** the goal is to keep the `nodeNr`s of `a` and map any conflicting `nodeNr`s of `b` to new `nodeNrs`.

   Start by checking for all entries in `b` if `e.clock<=a.clock`. This detects any entries that have not been seen by `a` yet. It is important to perform this check on the vector clock instead of detecting actual conflicting entries between `a` and `b` (same `nodeNr` but different node id). Otherwise, a node could join in `a` and leave again, leaving some vector clock entries behind. Keeping the entry from `b` with the same `nodeNr` could lead to unintended consequences.

   Next, assign all conflicting entries to new `nodeNr`s from a.

   Finally, the data from `b` has to be traversed. All the entries from all vector clocks in `b` have to be mapped to the new `nodeNr`s. The traversal can be stopped as soon as there is no conflicting entry in a vector clock, usually keeping the amount of data that has to be processed relatively small.

1. **Remove Leaved Nodes**: finally, it can be checked for all `leaving` entries if the condition for a completed leave process has been satisfied (see above). Such entries can be removed.

The final observation is to what happens if a node joins based on `DataUserRoot` `a`, adds a new `nodeNr` to the data, performs some modifications and sends them back to other nodes. Those nodes can then decide that the node should leave and complete the leaving process.

Afterwards, our node could receive a new `DataUserRoot` `b`, containing no remaining trace in the vector clocks that the node has already joined, modified some data and sent it back to the other nodes. However, the changes in the data remain.

Thus to our node, it would appear that a different, unknown node has performed exactly the same changes. All subsystems have to be aware of the possibility of this condition. Depending on requirements, they can react differently to this condition. If the content has not been modified on either side, no conflict arises. Otherwise it is equivalent to a concurrent change.

### File Storage

The first version of the file storage uses a simple mapping of directories and files to blocks. Large files are split into blocks linked together using a list. Usage of existing unixFS (from IPFS) infrastructure is impractical due to the representation in data blocks. In addition, options to share subdirectories (readable or writeable) place additional constraints.

The `DataUserRoot` block contains a link to the root `Directory` block.

#### Conflict Handling

All file-system level objects (directories, files) carry their own vector clock. When two replicas produce competing versions of the tree, conflicts are resolved as follows: Directory objects merge by comparing the vector clocks on each entry (file or sub-directory). If one clock dominates the other entry is discarded. Concurrent entries are merged by deterministically picking the lexicographically smaller CID and attaching a `conflict` flag to the other entry so that a resolution workflow can be triggered.

Tombstones are kept for deleted entries until their clock is observed by all peers to prevent deleted files from reappearing. Delete/Modify conflicts are also flagged with `conflict`

### Directory Subdir Access

Inspiration https://book.peergos.org/security/cryptree.html

## Node Management

Each node has a management key pair. A user knowing the management private key (stored in `NodeKeyContainer`) can create, encrypt and sign new `NodeUserConfiguration`s, containing storage quotas and the keys for a user (subset of storage/data/link/user). The quotas define how much storage space the node should use maximally to replicate data for this user. The keys allow the node to read/sign data on behalf of the user.

Multiple users can create `NodeUserConfiguration` for the same user and node. The node merges all available configurations, using the union of the available keys and the maximum storage quota per user.

The `NodeKeyContainer` are encrypted with the data key to ensure only the intended user can configure the node. The `NodeConfiguration` is encrypted with the symmetric `nodeKey`, allowing all users managing the node and the node itself to read it. By grouping all `NodeUserConfiguration`s authored by a single user together using the `NodeConfiguration`, `NodeUserConfigurations` can easily be removed when a node fetches a new `NodeConfiguration`. The node can use the `clock` to detect concurrent configurations and merge the `NodeUserConfiguration`s of all known version. Eventually, the user will create a merged `StorageUserRoot`, allowing the node to use the latest version only.

## Technology Choices

Requirements:

- Run on
  - Windows
  - Linux
  - Android
- Language should be popular
- libp2p implementation available

### Javascript/Typescript

- Widely popular
- Available on all platforms
- helia as IPFS implementation, js-libp2p as libp2p implementation
- Android
  - Build app with web technologies: https://capacitorjs.com/
  - Run node in background runner https://capacitorjs.com/docs/apis/background-runner
  - (not used) Embedded Java Script engine: https://github.com/eclipsesource/j2v8
- Linux/Windows
  - Run node directly
  - Use a web frontend. Could be wrapped in a native app (electron, neutralino.js, etc.) for better user experience, but not required
  - could run as docker container
