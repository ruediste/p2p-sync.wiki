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

The `StorageUserData` contains a link to the `UserData` block on the logical layer. This block references the data for the various subsytem.

### Conflict Resolution

User data can be updated concurrently, possibly offline, resulting in competing data versions. When a new `UserData` is created, the a link to the previous `UserData` is included (not traversable on the link layer). If a node detects another `UserData` block, it performs the following checks (in order) to determine if the other block is older than it's own block:

- if the previous block of the own block is the other block, the other block is older
- if the timestamp of the own block is newer than the timestamp of the other block, the other block is older
- if the own node id is older than the node id of the other block, the other block is older
- otherwise the other block is newer

If the other block is considered newer, the own block is merged on top of the other block, resulting in a block which is considered newer thant the other block. The various subsystems have to define rules of how to merge data versions.

This system depends on roughly synchronized clocks. However, clock skew is mitigated through the previous block link, as it allows a node with a clock lagging behind to still create blocks, as long as the other systems do not constantly create new ones.

Alternative (definitely better): a logical clock such as a (vector clock)[https://queue.acm.org/detail.cfm?id=2917756] or (Interval Tree Clocks)[https://ferd.ca/interval-tree-clocks.html]

TODO: work out the details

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

## Java

## Go
