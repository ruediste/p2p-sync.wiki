# Technical Overview

## Main Concepts

### User

At its core, a user is an identity, represented by a cryptographic key pair. The public key is used as the unique identifier for the user, while the private key is used to sign modifications to the user data. The user data contains all the information about the user, such as their files, messages, and contacts. The user data is stored in a `StorageUserRoot` block on the storage layer, which is encrypted and replicated across nodes.

### Device and Node

The system lives on devices, which are the physical hardware that runs the software. A device can be a laptop, a phone, or a home server. Each device runs a node, which is the software that manages the storage and replication of the user data. Similar to a user, a node is also identified by a key pair. Typically a node also allows the user to interact with the data, for example by providing a file system interface or a messaging interface.

A node can be configured to replicate data for one or more users, and each user can have multiple nodes replicating their data. The nodes communicate with each other to synchronize the data and ensure that it is available even if some nodes go offline.

During bootstrap, a node generates a node management key. This key can be used by users to encrypt and sign a `NodeUserConfiguration`, instructing the node to replicate the data of a user, optionally restricted by a quota. Updating the quotas is part of the normal user-data merge flow, ensuring that all participating nodes converge on the same allocation. When multiple users configure quotas for the same user, the most generous quotas take effect.

The nodes periodically publish storage claims, containing information about the data blocks they have stored. This information is used, together with the node trusts of the respective user, to control data replication.


## Data Storage
The system uses a custom storage system designed to provide crash protection and snapshot features. The whole system is designed around a single writer/multiple readers model.

## Atomic Space
The goal of the atomic space is to provide a large data file that supports atomic updates, ensuring that changes are either fully applied or not applied at all in the presence of crashes. We use a traditional write-ahead log (WAL) approach, where changes are first recorded in a log before being applied to the main data file. This allows the system to recover to a consistent state after a crash by replaying the log. The data file starts with a header, followed by the write-ahead log, and then the main data area. The main data area can be grown (and shrinked) as needed. 

A separate write path bypassing the WAL is provided to avoid write amplification for large sequential writes. The clients have to make sure that a consistent state is maintained in case of a crash when using this feature.

The atomic space does not provide any kind of transaction isolation or coordination. It is designed for a single-writer scenario. Concurrent reads are allowed, but the higher levels have to handle any necessary synchronization and consistency guarantees. As we work a lot with snapshots on a higher level, this is not a significant limitation.

TODO: Detailed explanation of the atomic space structure and its operations.

## Fixed Space
On top of the atomic space, fixed amount of space is allocated for storing the root pointers of various data structures, ensuring that they can be quickly accessed and updated atomically.

## Block Space
On top of the atomic space, the block space provides a mechanism for storing and managing fixed-size blocks of data, and managing their allocation and deallocation efficiently. Blocks are 4 KB in size, and identified by the block number. The free blocks are tracked in a free list.

TODO: Detailed explanation of the block space structure and its operations.

### Write Through
To avoid the write amplification caused by the WAL, the write-through path allows large sequential writes to newly allocated blocks to bypass the WAL and be written directly to the disk. Since writing to the blocks destroys the data structure of the free list, the blocks are first removed from the free list and added to a recovery list, which uses a separate data structure to track the blocks currently being written via the write through path. These changes are first committed, followed by the actual write-through writes. Finally, the blocks are properly referenced by the higher level data structures and removed from the recovery list in a separate transaction.

TODO: Detailed explanation of the write-through mechanism and its interactions with the block space and recovery list.

### Data Space
The data space is built on top of both the fixed and block space. It provides a higher-level abstraction for managing and accessing the actual data stored in the system, leveraging the underlying fixed and block space for efficient storage and retrieval. It relies heavily on reference counting, B-trees with shadowing, 