# Goal

P2P Cloud implementation providing all typical cloud needs of a private individual

- File/Folder synchronization
- File Sharing
- Messaging
- Calls (Audio/Video)

The network is consists of only a single type of node, which can run on a laptop, mobile phone or a server. The goal is to allow a user to download an application to a device, create a user (public/private keypair, user name) and start using the system. The user can then setup a second device and get data replication.

By exchanging the user id with other users messages can be sent and received and files shared. He can also ask another user to provide storage on one of their devices, resulting in even better data replication.

## Device

A device is configured to replicate data of users. Each user can receive a quota. A device can be configured to replicate all data of a user. All data stored is encrypted and not accessible by the device itself.

The devices periodically publish storage reports, containing information about the data blocks they have stored. This information is used, together with the device trusts of the respective user, to control data replication.

A device does not need to store the full data of a user. Instead, multiple devices can be used together to replicate the data.

## Storage Layer

The Storage layer manages the storage and replication of the data. To minimize the trust a user has to have into a device, all data not required for data replication is encrlypted.

![alt text](storage.lofi.png)

If a device is configured to replicate data for a `User` (`StorageQuota`), it periodically performs the following check:

- Load the `StorageClaim`s of all the devices the user configured a `DeviceTrust` for
- For each shard:
  - Collect the `StorageClaim`s with the latest Version. Include `loading` claims which are newer than a given threshold
  - combine their `pFailure`s by multiplications (1 if there is no `StorageClaim`)
- If the shard with the maximum `pFailure` is above the `maxPFailure` of the user, create a `StorageClaim` and start replicating the data

Each `DataShard` is simply a list (stored in an immutable data structure) of all the `StorageBlock`s in the shard.

TODO: Conflict Resolution, include claims with an older version in calculation, to avoid switching shards between devices

## Link Layer

The link layer manages the relationships between blocks. It's main purpose is to allow garbage collection without revealing the actual data content. Having access to the link layer still reveals more information as the storage layer, as for example file and directory sizes could be guessed.

Each user has a link layer key which are provided to the devices which should have access. All `LinkBlock`s are encrypted with this key and stored as `StorageBlock`.
A `LinkBlock` has the following fields:

- referencedLinkBlocks: `StorageBlockId[]`
- referencedLeafBlocks: `StorageBlockId[]`
- data: `byte[]`; typically encrypted

When a node has the link layer key of a user, it can traverse the `LinkLayer` blocks and collect the set of all `StorageBlocks` which are reachable. It can then recreate the `DataShard`s of the storage layer, thus performing garbage collection. To faciliate this process, `LinkBlock`s should not contain minimal data. As much data as possible should be stored in leaf blocks, as they do not need to be available for link traversal. It might still be beneficial to store some data within the `LinkBlock`s, as references to other blocks can simply be represented as indes into the `referenceLinkBlocks` or `referenceLeafBlocks` list, avoiding the cost of repeating the block IDs.

## Logical Layer

The `StorageUserData` contains a link to the `UserData` block on the logical layer. This block references the data for the various subsytem.

## File Storage

The first version of the file storage uses a simple mapping of directories and files to blocks. Large files are split into blocks linked together using a list. Usage of existing unixFS (from IPFS) infrastructure is impractiacal due to the representation in logical blocks. In addition, options to share subdirectories (readable or writeable) place additional constraints.

The `UserData` block contains a link to the root `Directory` block.

## Directory Subdir Access

Inspiration https://book.peergos.org/security/cryptree.html

## TODO

- Conflict resolution
