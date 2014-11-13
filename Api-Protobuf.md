
### Status

The Protobuf API is mostly up to date. The following functions are missing:

    - `hola_*`

### Installation

The protobuf idl file is here: 
    https://github.com/cruppstahl/hamsterdb/blob/master/src/2protobuf/messages.proto

Each function from the C API has two structures: a request structure and
a reply structure. The structure of a message is as follows:

    magic: 4 bytes (('h'<<24)|('a'<<16)|('m'<<8)|'1')
    size:  4 bytes (the size of the packed protobuf structure)
    data:  arbitrary length; the packed protobuf structure

