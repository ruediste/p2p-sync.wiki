# Goal
P2P Cloud implementation providing all typical cloud needs of a private individual

- File/Folder synchronization
- File Sharing
- Messaging
- Calls (Audio/Video)

The network is consists of only a single type of node, which can run on a laptop, mobile phone or a server. The goal is to allow a user to download an application to a device, create a user (public/private keypair, user name) and start using the tool. The user can then setup a second device and get data replication. He can then exchange the user id with other users and start sending/receiving messages, and share files. He can also ask another user to provide storage on one of their devices, resulting in better data replication.

# Main Concepts
## User
A user is defined by a private key. It stores the following:
* Metadata: User name, Picture
* File Tree Root: The root of the 
* Device Trusts: Indicates that the user trusts a device to hold it's data. This is used by other devices to judge the state of data replication.

## UserAuthenticityAttestations
Users can attest that another user is who he claims to be. Attestations can be revoked

## Device
A device is configured to replicate data of users. Each user can receive a quota. A device can be configured to replicate all data of a user. All data stored is encrypted and not accessible by the device itself.

The devices periodically publish storage reports, containing information about the data blocks they have stored. This information is used, together with the device trusts of the respective user, to control data replication.

A device does not need to store the full data of a user. Instead, multiple devices can be used together to replicate the data. 


