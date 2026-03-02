# Goal

P2P Cloud implementation providing all typical cloud needs of a private individual

- File/Folder synchronization
- File Sharing
- Messaging
- Calls (Audio/Video)

The network consists of only a single type of node, which can run on a laptop, mobile phone or a server. The goal is to allow a user to download an application to a device, create a user (public/private keypair, user name) and start using the system. The user can then setup a second device and get data replication.

By exchanging the user id with other users messages can be sent and received and files shared. He can also ask another user to provide storage on one of their devices, resulting in even better data replication.

## Device

A device is configured to replicate data of users. Each user can receive a quota. A device can be configured to replicate all data of a user. All data stored is encrypted and not accessible by the device itself.

The devices periodically publish storage reports, containing information about the data blocks they have stored. This information is used, together with the device trusts of the respective user, to control data replication.

A device does not need to store the full data of a user. Instead, multiple devices can be used together to replicate the data.

## Storage Layer

The Storage layer manages the storage and replication of the data. To minimize the trust a user has to have into a device, all data not required for data replication is encrylpted.

![alt text](storage.lofi.png)

The Blocks forming the user data form a [merkle tree](https://en.wikipedia.org/wiki/Merkle_tree). The root (`StorageUserData`) is replaced for each modification.

The `StorageUserData` block has a `dataVersion` field (could also be part of the mutable pointer, depending on implementation), which is incremented whenever the block is replaced. This is used for various purposes throughout the system.

If a device is configured to replicate data for a `User` (`StorageQuota`), it periodically performs the following check:

- Load the `StorageClaim`s of all the devices the user configured a `DeviceTrust` for
- For each shard:
  - Collect the `StorageClaim`s with the latest Version. Include `loading` claims which are newer than a given threshold
  - combine their `pFailure`s by multiplications (1 if there is no `StorageClaim`)
- If the shard with the maximum `pFailure` is above the `maxPFailure` of the user, create a `StorageClaim` and start replicating the data

Each `DataShard` is simply a list (stored in an immutable data structure) of all the `StorageBlock`s in the shard.

TODO: Conflict Resolution for claims, include claims with an older version in calculation, to avoid switching shards between devices, stop replication if too many shards are available

### Required P2P Mechanisms

- [multiformats](https://multiformats.io/)
  - multihash: A format to combine a hash with the hash function used. This greatly simplifies later changes to the hash functions
  - multiaddr: A format to precisely represent an address, such as IP and Port
- [identify](https://github.com/libp2p/specs/blob/master/identify/README.md): connect to other nodes and determine the own public IP
- [autoNat](https://github.com/libp2p/specs/blob/master/autonat/autonat-v2.md): determine if the node is reachable under the public IP
- [ipns](https://specs.ipfs.tech/ipns/ipns-record/): allows mutable pointers, used together with kad and pub/sub

## Link Layer

The link layer manages the relationships between blocks. It's main purpose is to allow garbage collection without revealing the actual data content. Having access to the link layer still reveals more information as the storage layer, as for example file and directory sizes could be guessed.

Each user has a link layer key which are provided to the devices which should have access. All `LinkBlock`s are encrypted with this key and stored as `StorageBlock`.
A `LinkBlock` has the following fields:

- referencedLinkBlocks: `StorageBlockId[]`
- referencedLeafBlocks: `StorageBlockId[]`
- data: `byte[]`; typically encrypted (logic layer)

The `StorageBlockId` of the link layer always contains the version the block was created with. This is important for garbage collection.

### Garbage Collection

When a node has the link layer key of a user, it can traverse the `LinkLayer` blocks and collect the set of all `StorageBlocks` which are reachable. It can then recreate the `DataShard`s of the storage layer, thus performing garbage collection. To faciliate this process, `LinkBlock`s should contain minimal data. As much data as possible should be stored in leaf blocks, as they do not need to be available for link traversal. It might still be beneficial to store some data within the `LinkBlock`s, as references to other blocks can simply be represented as indes into the `referenceLinkBlocks` or `referenceLeafBlocks` list, avoiding the cost of repeating the block IDs.

To avoid concurrent garbage collection, a device starting a garbage collection publishes a `GarbageCollectionClaim` (encrypted with the link layer key) containing the version and the timestamp. After a short delay, the garbage collection starts.

During garbage collection, the device periodically checks for conflicting claims. Claims are sorted by version, timestamp and device id. If a newer claim is found, the current garbage collection is aborted. When aborting GCs repeatedly, the initial delay is extended to reduce the chance of conflicts.

When the garbage collection is complete, the latest data of the user is fetched. Blocks with newer versions are fetched and merged with the `DataShard`s. This process can be repeated.

The resulting `StorageUserData` is passed back to the logical layer for merging with potentially updated user data.

## Logical Layer

The `StorageUserData` contains a link to the `UserData` block on the logical layer. This block references the data for the various subsytem.

### Conflict Resolution

User data can be updated concurrently, possibly offline, resulting in competing data versions. When a new `UserData` is created, the a link to the previous `UserData` is included (not traversable on the link layer). If a device detects another `UserData` block, it performs the following checks (in order) to determine if the other block is older than it's own block:

- if the previous block of the own block is the other block, the other block is older
- if the timestamp of the own block is newer than the timestamp of the other block, the other block is older
- if the own device id is older than the device id of the other block, the other block is older
- otherwise the other block is newer

If the other block is considered newer, the own block is merged on top of the other block, resulting in a block which is considered newer thant the other block. The various subsystems have to define rules of how to merge data versions.

This system depends on roughly synchronized clocks. However, clock skew is mitigated through the previous block link, as it allows a device with a clock lagging behind to still create blocks, as long as the other systems do not constantly create new ones.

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
