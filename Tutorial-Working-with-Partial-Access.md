Working with Partial Access
===========================

(Implemented in version 1.1.3)

Partial Access is not supported if Transactions are enabled!

In some scenarios, inserting or looking up a record in one single
operation may be difficult - i.e. if the record is too big. For such
cases hamsterdb offers “Partial Access” to a record. This can be used to
read and write several chunks of a huge record, or to “stream” data from
or to the Database.

With Partial Access, records can be read or written in several smaller
steps. If the flag `HAM_PARTIAL` is specified in `ham_db_insert` or
`ham_db_find` (or one of the corresponding cursor functions), then
hamsterdb will evaluate the fields `record->partial_offset` and
`record->partial_size`.

When writing a partial record, hamsterdb will write
`record->partial_size` bytes of the record data at offset
`record->partial_offset`. The full record size will always be given in
`record->size`. When a record is overwritten (see `HAM_OVERWRITE`) with
a different `record->size`, the record will grow or shrink.

When writing with an invalid combination (the sum of partial_offset +
partial_size exceeds the total record size), hamsterdb will return
`HAM_INV_PARAMETER`.

When reading a partial record, hamsterdb will read
`record->partial_size` bytes of the record data starting at offset
`record->partial_offset`. The data will be stored in `record->data`. The
size of the retrieved data is stored in `record->size`.

When reading a part of a record, and the partial_offset exceeds the
total record size, hamsterdb will return `HAM_INV_PARAMETER`. If the sum
of partial_offset + partial_size exceeds the total record size,
hamsterdb will limit the partial_size and return the read size in
`record->size`.

Partial access works with all records that are larger than 8 bytes.
hamsterdb has a very efficient and compact storage for small records
with a size <= 8 bytes. This storage does not support partial access.
hamsterdb therefore returns `HAM_INV_PARAMETER` if the `record->size` <=
8 and the flag `HAM_PARTIAL` is set.

