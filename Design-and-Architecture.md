An overview about hamsterdb's architecture and design.

hamsterdb is a transactional key-value store. While many other databases still use algorithms from the 1970s, hamsterdb uses new methods which are fit for modern hardware. This document describes the design of and the ideas behind these methods.

## Transactions

hamsterdb is an embedded database engine supporting multiple databases in a single container; this container is called an "Environment" in hamsterdb's terminology. Each database consists of a B+Tree. If Transactions are enabled, an additional "Transaction tree" ("TTree") is generated. This TTree is stored in RAM and contains the transactional modifications and updates. Whenever a Transaction is committed, its updates are merged with the persistent B+Tree. The B+Tree acts like an "Atomic Record Store" ("ARS"). While its implementation is not (yet) purely atomic, with the help of a Write Ahead Log ("WAL") it exposes the same behavior as a regular ARS.

But let's go step by step.

As soon as a database is created, hamsterdb creates a B+Tree and a TTree. When a new Transaction is started, a Transaction structure is allocated in RAM. For each insert/update/erase operation in this Transaction, additional structures for the TTree are allocated and hooked into the TTree. The TTree is a red-black tree structure which uses the database key as the index. If multiple Transactions try to modify the same key, such conflicts are immediately discovered and can be handled by the application.

If the Transaction is aborted, its RAM structures are simply discarded.

If the Transaction is committed, the Transaction is merged with the B+Tree if this Transaction is the oldest Transaction (otherwise the merge is delayed till all older Transactions are either aborted or committed).

Since the RAM structures are volatile, the Transactions are logged in a Journal file. In case of recovery, i.e. after a system crash, the RAM structures are simply recreated from the journal. Non-committed Transactions are discarded, committed Transactions are re-applied and merged with the B+Tree.

This design really simplifies the implementation of the B+Tree, which only stores committed items. It does not require complex logic to serialize Transactions, for MVCC etc.

## B+Tree implementation

The hamsterdb B+Tree's layout depends on the configuration specified by the user. The user can specify a simple schema for each Database key, i.e. for "Strings" or "64bit integers". Internally, the B+Tree memory layout is implemented by C++ templates and will look very different for fixed-length keys vs. variable-length keys, for databases with duplicates vs. databases without duplicates etc. 

The B+Tree nodes use a "PAX"-like storage where keys and records (or record IDs) are stored separately from each other. This improves the CPU cache locality and allows the maximum performance when searching or modifying data. In addition, the schema information enables use of compression algorithms which are otherwise only available in modern commercial "column store" database systems. These compression algorithms further reduce I/O and memory access, both improving performance and scalability.

Records can be stored directly in the leaf node, or (if they're too big) in a separate blob. Internal B+Tree nodes have a different layout than the leaf nodes, since they never store records but only page IDs.

## An outlook - The near future

Right now most of the work is going into the B+Tree PAX layout implementation and the column store compression. For strings, prefix compression will be supported. All data types (including strings) can be compressed as dictionaries, where each dictionary is stored in the B+Tree node. Other compression algorithms (like heavy-weight compression, i.e. zlib, snappy etc) might also be implemented.

Since modifying compressed data in-place can be an expensive operation, updates are first stored as "delta updates", and then compressed "lazily" whenever required. This might sound useless since each delta update sooner or later has to be compressed and merged anyway - and what's the difference between doing it right now and doing it later? But there are several advantages to those delta updates: first, large delta batches benefit from hot CPU instruction and data caches, and exploiting these caches can give a significant performance boost. Second, the delta updates (not the merge process) are very fast, and this performance is required in a concurrent setup where many threads insert key/record pairs simultaneously. Which brings us to...

## An outlook - Shortly after the near future

Looking into the crystal ball, we see a transformation from the pseudo-ARS into a full ARS where every B+Tree operation is atomic. One way to achieve this could be to store the whole database and all additional metadata (i.e. the journal) in a log structured storage (LSS) which is a regular file that is always appended - perfect for hard disks because it avoids expensive seek operations. Database indices, the record store, the transaction journal and everything else could be organized in logical data streams. A garbage collection process could make sure that there's no wasted space.

A full ARS is one of several prerequisites for a highly concurrent latch-free B+Tree implementation. Another prerequisite is to turn away from using physical file addresses as Page IDs and use virtual Page IDs instead; this also allows pages with variable sizes (something which is currently not possible), and allows getting rid of the freelist implementation (which is a bitmap and cannot be implemented atomically and latch-free).

The [[Roadmap]] draft is permanently updated and not written in stone. Comments and feature requests are always welcome!