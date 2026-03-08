# Technical Overview

## Main Concepts

### User

At its core, a user is an identity, represented by a cryptographic keypair. The public key is used as the unique identifier for the user, while the private key is used to sign modifications to the user data. The user data contains all the information about the user, such as their files, messages, and contacts. The user data is stored in a `StorageUserData` block on the storage layer, which is encrypted and replicated across nodes.

### Device and Node

The system lives on devices, which are the physical hardware that runs the software. A device can be a laptop, a phone, or a home server. Each device runs a node, which is the software that manages the storage and replication of the user data. Similar a node is also identified by a key pair. Typically the node also allows the user to interact with the data, for example by providing a file system interface or a messaging interface. For this purpose, the node will store the user private key (locally).

A node can be configured to replicate data for one or more users, and each user can have multiple nodes replicating their data. The nodes communicate with each other to synchronize the data and ensure that it is available even if some nodes go offline.

The nodes periodically publish storage reports, containing information about the data blocks they have stored. This information is used, together with the node trusts of the respective user, to control data replication.

A node does not need to store the full data of a user. Instead, multiple nodes can be used together to replicate the data.

## P2P Mechanism Overview

The system is bsed on the [IPFS stack](https://docs.ipfs.tech/concepts/), which provides many of the required mechanisms for the system. The following components are used:

- [multiformats](https://multiformats.io/)
  - multihash: A format to combine a hash with the hash function used. This greatly simplifies later changes to the hash functions
  - multiaddr: A format to precisely represent an address, such as IP and Port
- [Content Identifiers (CIDs)](https://docs.ipfs.tech/concepts/content-addressing/#what-is-a-cid): A hash with additional information, used everywher in IPFS to identify blocks.
- [identify](https://github.com/libp2p/specs/blob/master/identify/README.md): Connect to other nodes and determine the own public IP. Get a list of supported protocols of the other node.
- [autoNat](https://github.com/libp2p/specs/blob/master/autonat/autonat-v2.md): determine if the own node is reachable under a public IP (determined by identify)
- [ipns](https://specs.ipfs.tech/ipns/ipns-record/): Allows mutable data to be stored and distributed, either via kad-dht or via pubsub. The data is limited to about 10KB. It is used to connect to nodes.
- [bitswap](https://specs.ipfs.tech/bitswap-protocol/): protocol to load blocks from other nodes
- [kad-dht](https://specs.ipfs.tech/routing/kad-dht/): a distributed hash table to find blocks and nodes
- [pubsub](https://libp2p.io/docs/pubsub/): a publish-subscribe system to send messages to other nodes
- [circuit relay](https://libp2p.io/docs/circuit-relay/): a protocol to relay messages through other nodes, used when a node is not directly reachable

In addition, some new mechanisms are required:

- logical clocks such as (vector clocks)[https://en.wikipedia.org/wiki/Vector_clock] with (dynamic extensions)[https://vs.inf.ethz.ch/edu/HS2015/VS/exercises/A3/DVC_Landes.pdf] or (Interval Tree Clocks)[https://gsd.di.uminho.pt/members/cbm/ps/itc2008.pdf]: to determine the order of modifications to the user data, and to resolve conflicts when multiple modifications are made concurrently.
  - itc implementation: https://github.com/bm-w/itc-js

## Storage Layer

The Storage layer manages the storage and replication of the data. To minimize the trust a user has to have into a node, all data not required for data replication is encrylpted.

![Diagram of the Data Structures of the Storage Layer](storage.lofi.png)

The Blocks forming the user data form a [merkle tree](https://en.wikipedia.org/wiki/Merkle_tree). The root (`StorageUserData`) is replaced for each modification.

The `StorageUserData` block has a `dataVersion` field (could also be part of the mutable pointer, depending on implementation), which is incremented whenever the block is replaced. This is used for various purposes throughout the system.

If a node is configured to replicate data for a `User` (`StorageQuota`), it periodically performs the following check:

- Load the `StorageClaim`s of all the nodes the user configured a `NodeTrust` for
- For each shard:
  - Collect the `StorageClaim`s with the latest Version. Include `loading` claims which are newer than a given threshold
  - combine their `pFailure`s by multiplications (1 if there is no `StorageClaim`)
- If the shard with the maximum `pFailure` is above the `maxPFailure` of the user, create a `StorageClaim` and start replicating the data

Each `DataShard` is simply a list (stored in an immutable data structure) of all the `StorageBlock`s in the shard.

TODO: Conflict Resolution for claims, include claims with an older version in calculation, to avoid switching shards between nodes, stop replication if too many shards are available
node

## Link Layer

The link layer manages the relationships between blocks. It's main purpose is to allow garbage collection without revealing the actual data content. Having access to the link layer still reveals more information as the storage layer, as for example file and directory sizes could be guessed.

Each user has a link layer key which are provided to the nodes which should have access. All `LinkBlock`s are encrypted with this key and stored as `StorageBlock`.
A `LinkBlock` has the following fields:

- referencedLinkBlocks: `StorageBlockId[]`
- referencedLeafBlocks: `StorageBlockId[]`
- data: `byte[]`; typically encrypted (logic layer)

The `StorageBlockId` of the link layer always contains the version the block was created with. This is important for garbage collection.

### Garbage Collection

When a node has the link layer key of a user, it can traverse the `LinkLayer` blocks and collect the set of all `StorageBlocks` which are reachable. It can then recreate the `DataShard`s of the storage layer, thus performing garbage collection. To faciliate this process, `LinkBlock`s should contain minimal data. As much data as possible should be stored in leaf blocks, as they do not need to be available for link traversal. It might still be beneficial to store some data within the `LinkBlock`s, as references to other blocks can simply be represented as indes into the `referenceLinkBlocks` or `referenceLeafBlocks` list, avoiding the cost of repeating the block IDs.

To avoid concurrent garbage collection, a node starting a garbage collection publishes a `GarbageCollectionClaim` (encrypted with the link layer key) containing the version and the timestamp. After a short delay, the garbage collection starts.

During garbage collection, the node periodically checks for conflicting claims. Claims are sorted by version, timestamp and node id. If a newer claim is found, the current garbage collection is aborted. When aborting GCs repeatedly, the initial delay is extended to reduce the chance of conflicts.

When the garbage collection is complete, the latest data of the user is fetched. Blocks with newer versions are fetched and merged with the `DataShard`s. This process can be repeated.

The resulting `StorageUserData` is passed back to the logical layer for merging with potentially updated user data.

## Logical Layer

The `StorageUserData` contains a link to the `UserData` block on the logical layer. This block references the data for the various subsytems.

### Link Layer Blocks versus Logical Objects

The logical layer operates on objects. The objects form a DAG with a single root node (`UserData`).

Multiple objects can be grouped into a link layer block for storage. This provides the flexibility to group related objects (think of a directory with many small files) in a single block.

The logical layer also defines advanced data structures such as links and maps, which are represented using immutable data structures and can be split into multiple blocks afterwards. This enables efficient modifications of large lists or maps.

TODO: specify details, check out IPLD

### Conflict Resolution

User data can be updated concurrently on multiple nodes, possibly offline, resulting in competing data versions. To resolve these conflicts, vector clocks are used.

Each node maintains it's own vector clock (per user). Specific objects contain a vector clock as well. These objects form the points where merging occurs. The root object (`UserData`) also contains a vector clock.

The vector clock of a node starts out empty.

When a node receives a new `UserData`, it compares the local vector clock `Cl` with the clock of the `UserData` `Cd`.

- If `Cl`>=`Cd`, the received data is older than the local data and ignored
- If `Cl`<`Cd`, the received data already contains all local data. The local `UserData` is replaced, and `Cl` is set to `clear(Cd)`
- If `Cl`||`Cd`, a conflict occurred. The data and the clocks are merged. How merging is performed depends on the sub system.

To increment `Cl` at the appropriate moment, a flag is added to the clock. The method `clear(x)` returns the clock `x` with with the flag cleared. `prepareModify(x)` increments and sets the flag if the flag is cleared and returns `x` unmodified otherwise.

Before performing an update, `Cl` is set to `prepareModify(Cl)`. When data is modified, all referencing nodes up to (and including) the root have to be updated as well. When an object is updated, it's clock is set to `Cl`. This ensures that all referenced data has the same or a lower clock.

After sending the local data to another node, `Cl` is set to `clear(Cl)`, such that the next modification causes a version increment.

To merge two data versions, first merge the two root clocks by taking the node wise maximum. Then `Cl` is set to `prepareModify(clear(merged))` to make sure the resulting clock has an version increase. Then the object graph can be traversed. All discovered conflicts need to be resolved in a way specific to the sub system. As soon as the two corresponding objects are not in conflict (based on their respective vector clocks), the traversal can be stopped.

TODO: specify (vector clock)[https://queue.acm.org/detail.cfm?id=2917756]

### Dynamic Vector Clocks

The standard discussion of vector clocks presumes a static number of nodes. However, in our system nodes can join and leave at any time. Our system should therefore support the following

- nodes can join: The user copies his private key to a new node and uses that node to perform data modifications
- nodes can leave: The user decides not to use a node anymore, or a node can fail (physically, data loss etc)
- left nodes should eventually not occupy any storage in the data structure (removed from vector clocks, no more references in the management data structures)
- the process of leaving must complete without interaction of the node which left

To support this, first the `UserData` contains a bidirectional map between a `nodeNr` and the node id (public key). The `nodeNr` is a small integer. This allows the vector clocks to be represented in a compact form. In addition, each entry in the map as well as the whole map has a vector clock. Then there is also a `nextNodeNr` variable, initialize to 0.

If a node joins, he initializes his `nodeNr` to `nextNodeNr` and initializes `Cl=prepareUpdate(userData.clock)`. Then he adds the entry for the `nodeNr` to the `nodeNr` map and increases `nextNodeNr`. The clock of the new entry, as well as the map are set to `Cl`.

When it is decided that a node should leave, the `leaving` flag of the respective `nodeNr` map entry is set (and the clock updated). The leaving process is completed as soon as the vector clock of a `leaving` entry is less than the clock of the `UserData` for all active (non-leaving) nodes. This implies that all nodes in the system have seen the node leave and all potential changes from the leaving node floating around are combined. At this point, the entry is removed from the map. From this point on, when updating a vector clock, the entries for the unknown `nodeNr`s are discarded.

Alternatively, the system could work without a `nextNodeNr` and a joining node could pick any free `NodeNr`. However, upon leaving, the `nodeNr` would have to be removed from all vector clocks, resulting in a possible huge data modification. We believe the minor disadvantage of the ever increasing `nodeNr`s are the better choice.

When merging two `UserData`s `a` and `b` with a conflicting clock in the `nodeNr` map, the following logic is used:

Let `a.clock` and `b.clock` denote the vector clocks of `a` and `b`. `e.clock` is the vector clock of an entry.

1. **Detect deleted entries:** if for a given `nodeNr` there is only an entry `e` in `a` or `b` and `e.clock<=a.clock && e.clock<=b.clock`, the entry has been seen by both `a` and `b` but has been removed from `a` or `b`. Thus the entry has been deleted. Remove it form the other map as well.
1. **Merge:** the goal is to keep the `nodeNr`s of `a` and map any conflicting `nodeNr`s of `b` to new `nodeNrs`.

   Start by checking for all entries in `b` if `e.clock<=a.clock`. This detects any entries that have not been seen by `a` yet. It is important to perform this check on the vector clock instead of detecting actual conflicting entries between `a` and `b` (same `nodeNr` but different node id). Otherwise, a node could join in `a` and leave again, leaving some vector clock entries behind. Keeping the entry from `b` with the same `nodeNr` could lead to unintended consequences.

   Next, assign all conflicting entries to new `nodeNr`s from a.

   Finally, the data from `b` has to be traversed. All the entries from all vector clocks in `b` have to be mapped to the new `nodeNr`s. The traversal can be stopped as soon as there is no conflicting entry in a vector clock, usually keeping the amount of data that has to be processed relatively small.

1. **Remove Leaved Nodes**: finally, it can be checked for all `leaving` entries if the condition for a completed leave process has been satisfied (see above). Such entries can be removed.

The final observation is to what happens if a node joins based on `UserData` `a`, adds a new `nodeNr` to the data, performs some modifications and sends them back to other nodes. Those nodes can then decide that the node should leave and complete the leaving process.

Afterwards, our node could receive a new `UserData` `b`, containing no remaining trace in the vector clocks that the node has already joined, modified some data and sent it back to the other nodes. However, the changes in the data remain.

Thus to our node, it would appear that a different, unknown node has performed exactly the same changes. All subsystems have to be aware of the possibility of this condition. Depending on requirements, they can react differently to this condition. If the content has not been modified on either side, no conflict arises. Otherwise it is equivalent to a concurrent change.

### File Storage

The first version of the file storage uses a simple mapping of directories and files to blocks. Large files are split into blocks linked together using a list. Usage of existing unixFS (from IPFS) infrastructure is impractiacal due to the representation in logical blocks. In addition, options to share subdirectories (readable or writeable) place additional constraints.

The `UserData` block contains a link to the root `Directory` block.

When conflicting

### Directory Subdir Access

Inspiration https://book.peergos.org/security/cryptree.html

## TODO

- Conflict resolution

## Technnology Choices

Requirements:

- Run on
  - Windows
  - Linux
  - Android
- Language should be popular
- libp2p implementation available

## Javascript/Typescript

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

### On js-libp2p

I (Ruedi) spent a week-end or two playing around with `js-libp2p` and reading through the source code. The library tries to be very modular. This inheritely makes the code more complex and harder to understand. In addition, it requires a lot more work, especially in keeping the interfaces clear and documented.

I have the impression that not enough effort was put into `js-libp2p` in this area.

We'll therefore use our own implementation of the IPFS protocols, heavily borrowing from `js-libp2p`.

## Java

## Go
