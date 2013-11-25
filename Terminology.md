## define and document the terminology and check the code for inconsistencies

### Blob

A record which is stored in the file-area, not in a Btree leaf.

### Cursor

An object to iterate over a Database.

### Database

A named collection of key/value pairs.

### Environment

A collection of Databases.

### Freelist

Stores information about unused file areas.

### Iterator

An object for traversing Btree nodes.

### Key

The "Key" of the "Key/Value" pair.

### Key, extended

A key which does not fit into the btree and therefore is moved to a blob.

### Key, duplicate

A key which occurs multiple times. Used to model 1:n or n:m relationships.

### Key, constant-length

Keys in Databases with keys of equal sizes; set with HAM_PARAM_KEY_SIZE.

### Key, variable-length

Keys of unlimited or variable-length sizes; default behavior.

### Layout

Btree node memory layout, depending on various parameters.

### Node

A node in the Btree. Can have different memory layouts depending on key type, key size, record size and configuration.

### Page

A fixed size buffer in the file.

### Record

The "value" of the "key/value" pair.

### Record, inline

A record which is small enough to be stored in a Btree leaf.

### Record, constant-length

Records in Databases with records of equal sizes. Set with HAM_PARAM_RECORD_SIZE.

### Record, variable-length

Records of unlimited or variable-length sizes; default behavior.

### Slot

A slot defines the position of a key in a Btree node.

### Transaction

An ACID compliant transaction, wrapped in begin/abort or begin/commit calls.