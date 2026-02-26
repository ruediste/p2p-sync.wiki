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

The Storage layer manages the storage and replication of the data. It is designed to keep data confidential as much as possible, while allowing the devices to manage data replication.

![alt text](storage.lofi.png)

If a device is configured to replicate data for a `User` (`StorageQuota`), it periodically performs the following check:

- Load the `StorageClaim`s of all the devices the user configured a `DeviceTrust` for
- For each shard:
  - Collect the `StorageClaim`s with the latest Version. Include `loading` claims which are newer than a given threshold
  - combine their `pFailure`s by multiplications (1 if there is no `StorageClaim`)
- If the shard with the maximum `pFailure` is above the `maxPFailure` of the user, create a `StorageClaim` and start replicating the data

TODO: Conflict Resolution, include claims with an older version in calculation, to avoid switching shards between devices

## Data Layer

## Directory Subdir Read Access

## Sharing writeable Subdirectories
