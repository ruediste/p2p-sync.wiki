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
The system uses a custom storage system designed to provide crash protection and snapshot features. The whole system is designed around a single writer/multiple readers model. The system follows a copy-on-write approach, conceptually heavily inspired by btrfs. The main primitive used is a B+ tree with dynamic value size and shadowing.

The following main concepts are used:
- `FreeSpaceTree`s: There are separate free space trees for data, metadata, and system blocks. They keep track of the free space. If one of the spaces runs out of free blocks, the data file is extended and the new blocks are added to the respective free space tree.
- `RefCountTree`: Keeps track of the reference counts for each block, ensuring that blocks are not prematurely freed while still in use.
- `FileSystemTree`: Represents the hierarchical structure of the file system, keeping track of directories and files within the data file.
- `OperationTree`: Keeps track of the operations performed on the filesystem, allowing concurrent modifications by multiple nodes based on the Kleppmann tree move approach.

### Data File and Root Structures
All data is stored in a single data file. It starts with the superblock:

```C
// padded to 4KB, located at the beginning of the data file
struct Superblock {
    byte magic[16]; // 0xd61b52d56dc67e4ffd40c6d8f5ee03db
    uint64_t version; // Version of the file format
    uint64_t rootBlock;   // offset of the root block within the file
};
```

The root block contains pointers to the various trees and the info block. A new root block is created whenever a transaction is commited. The commit happens at the moment the superblock is updated with the offset of the new root block.

```C
// system space
struct RootBlock {
    uint64_t dataFreeSpaceTree; 
    uint64_t metaFreeSpaceTree;  
    uint64_t systemFreeSpaceTree;  
    uint64_t refCountTree;    
    uint64_t fileSystemTree;  
    uint64_t operationTree;  
    uint64_t infoBlock;
    uint64_t guidMappingTable;
    uint64_t nextIdCounter;
};
```

The info block is separated from the root block as it does not change frequently. It contains core metadata about the file system.
```C
// system space
struct InfoBlock {
    uint32_t dataBlockSize; // typically 4KB
    uint32_t metaBlockSize; // typically 16KB
    uint32_t systemBlockSize; // typically 4KB
    uint32_t inlineDataThreshold; // typically 16KB
    uint32_t maxExtentDataBlockSize; // typically 4KB
};
```

## Free Space Trees
The free space trees simply keep track of the free areas within the data file. Free space is allocated in chunks. The space managed by a single free space tree is split into equal sized blocks to avoid fragmentation issues. Separate free space trees are maintained different purposes, allowing appropriate block sizes to be used and to group related data.

```C
struct FreeSpaceKey {
    uint64_t offset; // offset of the free block within the data file
};
struct FreeSpaceEntry {
    uint64_t size;   // size of the free block, in bytes. Multiple of the block size managed by this free space tree.
};
```

When allocating space, the space is allocated from the beginning of the tree. 
When blocks are freed, neighboring free blocks are merged to form larger contiguous free areas, reducing the number of entries in the free space tree. 

## Reference Count Tree
The reference count tree simply keeps track of the reference counts of blocks within the data file. Each entry in the tree corresponds to a block and stores the number of references to that block.
```C
struct RefCountKey {
    uint64_t offset; // offset of the block within the data file
};
struct RefCountEntry {
    uint64_t refCount; // reference count of the block
};
```

## Globally Unique Identifiers (GUID)
When creating a new file, directory or operation, a globally unique identifier (GUID) has to be generated. We use the SHA-256 (32 bytes) hash of the public key of the node creating the entity, followed by a per node counter (64 bits, 8 bytes). This is the full GUID, consisting of 40 bytes in total.

 To avoid storing the full SHA-256 repeatedly, each node maintains a private table mapping the node's public key hash to a 32 bit identifier (4 bytes). This reduces the short GUID size to 12 bytes (4 bytes for the node identifier and 8 bytes for the counter). Note that the short GUID is only meaningful within the context of a single node.
    
When synchronizing operations between nodes, the full GUID is used for simplicity. When exchanging a full file system snapshot, the short GUIDs may be used, together with the mapping table.

## File System Tree
A file system tree contains a full representation of the file system's hierarchical structure, including files and directories. It contains different types of entries. The keys of all entries have the same size and structure:

```C
struct FsTreeKey {
    uint8_t guid[12]; // short GUID of the file or directory
    uint8_t type;     // type of the entry, see FsTreeEntryType
    uint32_t offset;  // depends on the type of the entry
};

enum FsTreeEntryType {
    FILE_HEADER,  // header of a file or directory
    DIR_HEADER,   // header of a directory
    DIR_ITEM,    // name lookup entry of a directory
    DIR_INDEX,   // sequential entry of a directory
    INLINE_DATA, // inlined data of a file
    EXTENT_DATA,    // reference to blocks containing the file data
};
```

Every file and directory is uniquely identified by its GUID, which serves as the `guid` component of the key. All entries belonging to the same file or directory are clustered together in the tree, sorted by `type` and `offset`.

### File Representation

Every file has exactly one header (`FILE_HEADER`, offset 0) storing the basic metadata.
```C
struct FileHeader {
    uint64_t size;       // size of the file in bytes
    uint64_t creationTime;      // creation time
    uint64_t modificationTime;      // last modification time
};
```

For short data, the file content can be stored directly within the B-tree leaf as inlined data, avoiding the need for external block references. The size of the inlined data is captured by the B-tree item itself.

```C
struct InlineData {
    byte data[];    // the file content
};
```

Multiple inline data items can exist for a single file, using the offset in the key to indicate the byte position within the file.

For longer data, the file content is stored in external blocks, referenced through extent items.

```C
struct ExtentData {
    uint64_t blockOffsets[]; // array of offsets to the data blocks containing the file content
};
```

The number of block offsets is derived from the size of the data stored in the B-tree item. The end of the file in the last block is determined by the file size stored in the `FILE_HEADER`.


### Directory Representation
Every directory has exactly one header (`DIR_HEADER`, offset 0) storing the basic metadata.
```C
struct DirHeader {
    uint64_t creationTime;      // creation time
    uint64_t modificationTime;      // last modification time
};
```

Every entry in a directory is represented by two entries, one for the name lookup (`DIR_ITEM`) and one for the sequential index (`DIR_INDEX`).

For the `DIR_ITEM` keys, the `offset` contains a CRC32c hash of the entry name, enabling fast name lookups. The actual entry contains the name and the GUID of the referenced file or directory.

```C
struct DirItem {
    uint8_t locationGuid[12]; // short GUID of the referenced file or directory
    uint8_t locationType;     // type of the referenced inode, `FILE_HEADER` or `DIR_HEADER`
    uint16_t nameLength;       // length of the entry name
    uint8_t name[];           // the entry name
};
```

For the `DIR_INDEX` keys, the `offset` contains a sequential counter based on the creation order of the entries, enabling efficient sequential reads. The offsets are monotonically increasing and derived from the last `DIR_INDEX` entry already present. They allow efficient iteration over the directory entries in the order they were created, improving data locality when accessing the referenced files or directories.
