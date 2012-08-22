# Using Hints - Pimping your Hamster with Greased Lightning

One of the unique features of hamsterdb in the field of NoSQL databases is the use of statistics gathering and query hinting.
The boys over at 'Big Iron' (Oracle, IBM DB/2, MS SQL Server) know all about them and they are [loved and loathed](http://www.sagelogix.com/idc/groups/public/documents/sagelogix-whitepaper/sage015061.pdf) - as the linked whitepaper goes, we agree: only do this 'helping the database engine by hand' when you __know__ what you're doing. (The 'Brute force' section in there should be all too recognizable to many.)

So how does this translate to hamsterdb? In hamsterdb you're practically sitting _on_ the index of your table, as the table _is_ the index, so what's to tune? Why do we need hints here? We're living in bleeping NoSQL county where cool evil things like that don't happen!


## *Hint*: Use the Force, Luke!

Consider these scenarios:

1) Your application needs to bulk import data into a (hamsterdb) table _fast_. If you have to choose between the most compact storage or fastest possible [`UPSERT`](http://en.wikipedia.org/wiki/Merge_(SQL)) speed now, the `UPSERT` gets your vote. Or the `INSERT`, for that matter.

2) Your application's access pattern includes long stretches of semi-sequential FIND operations, e.g. when your algorithm traverses through a database table which stores time-based events by sampling the data at regular intervals.

3) You know performance is important, so you have ordered your (key,value) tuples before inserting them into the hamsterdb database table, and prepared another set of ordered keys to be deleted from that same table, in an attempt to speed up the INSERT/DELETE processes: here's hoping hamsterdb recognizes the sequential access patterns you feed it this way.

4) You know your application's access patterns very well, have streamlined them as much as possible, i.e. made sure that they show _sequential_ rather than _random access_ behaviour whenever possible, so now your variable length key comparisons turn out a bit costly, so can your hamster spare us a dime?

5- And incidentally, we at #4 have quite a few duplicates in there, so another nickle would be just lovely!


Indeed all of these can be handled very well by a database engine which includes access pattern analysis and key statistics gathering to drive the internal btree traversal behavior (as is done by the hamster!), but of the above #1 (bulk insert) is the one which will always benefit the most from explicit hinting. The other scenarios can benefit from explicit hinting too, but it's rather more nickles and dimes.

Again, this assumes you've done all the other things that can otherwise be done and it's now down to the hamster' ways to gain us some extra cycles. I cannot stress enough the adage that this is all for the truely savvy _only_. This sort of thing should really come with a Yellow Danger sticker exclaiming 'don't try this at home' or the US equivalent: 
[[NoUserServiceablePartsInside.png]]



## Our Marx Brothers, all 5 + 4 = 9 of 'em, and How Hinting Is Done the Hamster Way

While we consider the scenarios listed in the previous section, we take a very quick look at the hint flags of hamsterdb:

Query hinting in hamsterdb is done, as is usual, on a per-query basis. As hamsterdb does not use query strings but a binary data based, direct call API (`ham_find`, `ham_insert` and `ham_erase`), we can specify our custom hints via the `flags` argument available in those APIs.

Take, for instance, our scenario #1 (BULK UPSERT) and `ham_insert' (API definition: `ham_status_t ham_insert(ham_db_t *db, ham_txn_t *txn, ham_key_t *key, ham_record_t *record, ham_u32_t flags);`):
to perform a bulk _insert_ you'ld call this function in a loop like this:
```
for (i = 0; i < count; i++)
{
  ham_insert(db, txn, keys[i], records[i], 0 /* flags */ );
}
```
and for a bulk _UPSERT_ it'ld look like this:
```
for (i = 0; i < count; i++)
{
  ham_insert(db, txn, keys[i], records[i], HAM_OVERWRITE);
}
```
and the hamster would do its best to store the (key,record) pairs as optimally as possible.

IFF you had already prepared that array of keys by sorting it, then the hamster has a good chance to see that your access pattern here is sequential in nature, rather than _random access_ and the internal hinting engine (a.k.a. access pattern recognizer) will probably oblige you by injecting a few suitable hints of its own.

Which leads us to the available hints:

### The 5 regular access pattern hint bits

Here's Groucho and friends:

- `HAM_HINT_APPEND` &emdash; Flag for `ham_insert`. Mutually exclusive with flag `HAM_HINT_PREPEND`. Hints the hamsterdb engine that the current key will compare as _larger_ than any key already existing in the Database. The hamsterdb engine will verify this postulation and when found not to be true, will revert to a regular insert operation as if this flag was not specified. The incurred cost then is only one additional key comparison.

- `HAM_HINT_PREPEND` &emdash; Flag for `ham_insert`. Mutually exclusive with flag `HAM_HINT_APPEND`. Hints the hamsterdb engine that the current key will compare as _smaller_ than any key already existing in the Database. The hamsterdb engine will verify this postulation and when found not to be true, will revert to a regular insert operation as if this flag was not specified. The incurred cost then is only one additional key comparison.

- `HAM_HINT_RANDOM_ACCESS` &emdash; Flag for `ham_insert`, `ham_erase` and `ham_find`. Mutually exclusive with flags `HAM_HINT_SEQUENTIAL` and `HAM_HINT_UBER_FAST_ACCESS`. Hints the hamsterdb engine that this request is part of a random access pattern. Use this only when you know better than the internal hinting engine, which would be a rare occasion. Is used internally as the default behaviour.

- `HAM_HINT_SEQUENTIAL` &emdash; Flag for `ham_insert`, `ham_erase` and `ham_find`. Mutually exclusive with flags `HAM_HINT_RANDOM_ACCESS` and `HAM_HINT_UBER_FAST_ACCESS`. Hints the hamsterdb engine that this request is part of a sequential access pattern. Is used internally when the hinting engine detects that your actions keep accessing the same btree nodes (pages) repeatedly.

- `HAM_HINT_UBER_FAST_ACCESS` &emdash; Flag for `ham_insert`. Obviously useless when used with `ham_find` and `ham_erase`. Mutually exclusive with flags `HAM_HINT_RANDOM_ACCESS` and `HAM_HINT_SEQUENTIAL`. Hints the hamsterdb engine that this request does not bother about _playing nice_ with the database storage: the absolute minimum amount of time should be spent in finding a suitable empty slot to store the (extended) key and/or record data. In fact, hamsterdb will always _append_ the new key/value data, so using this for every `ham_insert` will produce an ever-growing database file, without regard for the free space which became available thanks to any previous `ham_erase` calls.


### Greased Lightning: Bulk UPSERT and the Hint Flags

When you want your bulk insert/upserts to happen as fast as possible and blow the resulting database file size to Heck, then *`HAM_HINT_UBER_FAST_ACCESS`* is your _man_.

When you did yourself and the hamster the favor of sorting your keys in order to provide a truely sequential access pattern, than you can produce a maximum performance bulk insert/upsert operation by adding in a gratitious `HAM_HINT_SEQUENTIAL`. What this does is _force_ the hamster to treat your action as _most probably sequential_ for the very start of your bulk operation: you don't need to wait a few (key,record) inserts for the hinting engine automaton to kick in and provide that `HAM_HINT_SEQUENTIAL` automagically, as you'll have the caching system and everything else in there lined up by the second `ham_insert` call, as the caches will be primed by the first `ham_insert` &emdash; assuming, that is, that any previous activity was completely unrelated, i.e. _random access_ and the caches don't yet have your pages loaded.

Hence the bulk UPSERT code would look like this:
```
for (i = 0; i < count; i++)
{
  ham_insert(db, txn, keys[i], records[i], HAM_OVERWRITE | HAM_HINT_SEQUENTIAL | HAM_HINT_UBER_FAST_ACCESS);
}
```


### ཨོཾ་མ་ཎི་པ་དྨེ་ཧཱུྃ: Master Sequential Access and the True Meaning of `HAM_HINT_SEQUENTIAL` and The Hinting Way of Life

What I _completely_ glossed over in the previous section are the _append_ hints! And they are _so_ useful when you _really_ want some serious INSERT speed. (Or DELETE performance...) Particularly when you mix them with Mister `HAM_HINT_UBER_FAST_ACCESS` up there.

First, there's `HAM_HINT_SEQUENTIAL`: under the hood, this one is closely related to your btree node/page (a btree node being a page in hamsterdb) access behaviour: whenever the hinting engine detects you accessing the same leaf node repeatedly, it sensibly concludes that you are doing things rather 'sequentially'. The nice bit of this analysis and conclusion is that it is __completely key comparison agnostic__, so it doesn't cost you a darn bit in extra key comparison cycles, yet is conclusive evidence in the majority of cases anyway.

Yes, there's the situation where you insert keys and a page split occurs or when you search for keys and hop onto another [btree leaf] node: the internal hinting engine attempts to keep a clear head so it discards its assumption of 'sequential' as it doesn't help matters at all if we'd stick with it (we need to load that new leaf node page anyhow) and sticking with it can only make matters _much worse_ when in fact it turns out the attention of the user (caller) has wondered off to some other place by the time she calls in again.
__This is where using manually crafted hints add benefit__: since you, as the invoker of the hamster, always will have a larger context and hence a more complete overview and understanding of your processes, you can tell the hamster how it's gonna go down from now, unequivocally.

Technically, it means that manual hinting vs. automated hinting will gain you a few points in cycles won for every page boundary crossing &emdash; and you expect to cross quite a few of them when you do a __bulk__ INSERT, don't you?!


#### The Free List; Boyer-Moore For Bits

Furthermore, there's `HAM_HINT_UBER_FAST_ACCESS` which is a hint targeting the highly optimized 'free list' logic, which is used throughout the hamster to manage the allocation (and release) of little chunks of storage in the raw database file.

Normally, when an extended key or record is stored, it needs a bit of space (1 or more so-called 'chunks') in the raw database file and the hamster pays a visit to the freelist logic to obtain a pointer to some adequately sized free space, which will hence become _allocated_ space very shortly. (In fact, the freelist management code will already have marked it as such for the hamster.)

Again, _normally_, the hamster is intent on _re-using_ free space in the storage file to ensure that the database is stored in a compact space on your storage media. You can think of the default behaviour as being tailored to __optimize storage utilization__.

To make this 'looking for available chunks to use' process as fast as possible, the freelist (which is a very large _bit set_ deep down underneath) employs a set of highly optimized search/scan routines, which are inspired by the Boyer-Moore algorithms (plural, as Boyer-Moore is only the beginning). Of course the hamster wouldn't be a _smart_ hamster if it hadn't applied its own magick to that one already: as we work on _bit series_, rather than character strings, there are several _alphabet_ specific optimizations to be had, making the freelist scanner a really fast bugger.

Now the hint `HAM_HINT_UBER_FAST_ACCESS` affects the freelist logic in such a way that the inherent O(m/L) of this Boyer-Moore derivative (where 'm' is page-related and consequently much smaller than 'n' ~ total number of keys stored in the table/index, and 'L' is the chunk count occupied by the requested space slot) becomes a mere O(1): thanks to the statistics gatherer (another part of the hamster) tracking the 'head position' of the free space, i.e. the position beyond which no chunk is (yet) stored in the database file, `HAM_HINT_UBER_FAST_ACCESS` can instruct the freelist logic to forego the scan and simply 'drop us at the head', i.e. immediately return a suitably large slot at the 'head' of the storage file.

As the 'head' is continuously updated in the statistics gatherer, this implies that we immediately have knowledge and access to a free slot, irrespective of requested size, in _zero_ ticks: O(1) performance in the freelist, resulting in one more layer of cost being _removed_ entirely from the cost incurred by any `ham_insert` operation.

The consequence of all this speed goodness is, of course:

1) The raw database storage file will only grow, indefinitely as you keep adding (key,value) pairs with this hint, even when you otherwise _freed_ space somewhere in there by calling `ham_erase` for some other key.

2) When you insert (append) (key,record) tuples this way, where you feed the hamster your keys in random order, then you'll __guarantee__ that the related records are stored in random order as well: this will negatively impact `ham_find` FIND performance as you've turned obtaining the corresponding record for any located key into a single random storage media access for that record: whether it's in-memory or on-disk storage, your CPU caches won't love you any more and you'll experience a SEARCH/ERASE speed performance _drop_. Unless you _wise up_ and provide your keys in ordered sequence, which brings us back to the original issue: the _lack of mention of the append hints_ up to now. We are going to remedy that _now_!


### ཨོཾ་མ་ཎི་པ་དྨེ་ཧཱུྃ: Focus On the _Append_ Hints, Finally

As you may recall from above, we also have these hints:

- `HAM_HINT_APPEND` &emdash; Flag for `ham_insert`. Mutually exclusive with flag `HAM_HINT_PREPEND`. Yada yada yada...

- `HAM_HINT_PREPEND` &emdash; Flag for `ham_insert`. Mutually exclusive with flag `HAM_HINT_APPEND`. Yada yada yada...


By now, we are fully aware of the worth of sorting our keys before actually performing the _bulk insert_ itself:
```
// prep key set:
sort(keys, records, &key_comparator);
// do the bulk insert in key-sequential order:
for (i = 0; i < count; i++)
{
  ham_insert(db, txn, keys[i], records[i], HAM_OVERWRITE | HAM_HINT_SEQUENTIAL | HAM_HINT_UBER_FAST_ACCESS);
}
```

But we have __not__ spent one single word on the actual _optimal sort order_! Maybe it is trivial?

Suppose we use the hamster to store a time series of (key, record) value pairs in a table for us. It would make a lot of sense if the timestamp was the key, particularly when we can guarantee that our timestamps will be _unique per (key,record) tuple_.

> ##### Pro Tip: No Duplicates Allowed Here
>
> If you want maximum performance in terms of speed for any operation (insert/find/erase), then your best bet is to ensure that your keys are as small as possible, yet _unique_ for any (key,record) tuple.
> It also helps when you don't have any 'extended keys', i.e. keys which are longer than the preconfigured maximum key size for this hamsterdb table, but that's another story.

Given such a 'time log'-like database table, it makes sense to expect that we will only be adding records with timestamps which _increase_ in time, i.e. overall insert behaviour will be sequential and _ascending_.
Hence here we would have an obviously _ascending sort order_, both in the database table itself (key comparison callback) and in our own caller's preparation code section before the bulk insert &emdash; for the sake of argument we assume here that this 'time logger' collects records, timestamps them with unique timestamps and then inserts them _in bulk_ into the hamster.

> If you need truely unique timestamps for all circumstances, you can simply use a _combined key_ where you store both the (non-unique) timestamp and an integer sequence number in the key: 
> the combination of both would make this a guaranteed table-wide _unique_ key.
>
> Of course the sequence number makes things a wee bit _interesting_ by the time you need to FIND or ERASE this (key,record) tuple again, but then you have these `ham_find` flags to help you out in this tight spot:
> `HAM_FIND_NEAR_MATCH`, `HAM_FIND_LEQ_MATCH` and `HAM_FIND_GEQ_MATCH`, which don't cost anything extra compared to default `HAM_FIND_EXACT_MATCH`, so you're good to go.

So far, we've ascertained our _key sort order_ or _ascending_, our [bulk insert] access behaviour is _sequential_, so what more can we add to the mix to make this hamster _voom_?

Adding `HAM_HINT_APPEND` would certainly help under the circumstances, because when we consider this example scenario some more, we may conclude that _each insert will insert a key which is 'higher' than any previously inserted key_! This would certainly be the case for our 'time logger' here as new keys would have timestamps at or very near to 'now' while the database _cannot_ contain any (key, value) tuple with a timestamp somewhere in the near or far _future_: that wouldn't make any sense!

Hence, when we know that the keys we are inserting are in ascending sorted order, hence _sequential_, and _each of them will be 'higher' than any key inserted into this table before_, then it's time too include the  `HAM_HINT_APPEND` hint!
`HAM_HINT_APPEND` tells the hamster to forget about traversing the btree (at O(log(N)) cost) to locate the _btree slot_ where this new key needs to be inserted, but instead go and use a bit of the data tracked by our statistics gatherer: a reference to the 'edge leaf node', i.e. the btree leaf node which stores the very highest keys of 'em all: a btree search traversal would have us end up in that node anyhow (as we will add a key to that node, our key being the very 'highest' of 'em all), yet we transform another O(log(N)) cost into a O(1) cost action by using a tiny bit of intel which is continually updated by the hamsterdb statistics gatherer: this is another very significant cost reduction as we now have reduced a O(log(N) + m) cost INSERT operation to a O(1) operation, meaning that bulk inserts done this way don't see any performance degradation when the database table grows!

In actual practice, compared to that bit of simplified theory which does not consider the context of the algorithms used, we will see some minor degradation, but still you'll have cut out the very _major_ cost factor of O(log(N) + m) for each inserted record and that's certainly not to be sneezed at! On the contrary! This _is_ **Greased Lighting**, baby!

```
// prep key set:
sort(keys, records, &key_comparator);
// do the bulk insert in key-sequential order:
for (i = 0; i < count; i++)
{
  ham_insert(db, txn, keys[i], records[i], 
             HAM_OVERWRITE | 
             HAM_HINT_SEQUENTIAL | HAM_HINT_UBER_FAST_ACCESS |
             HAM_HINT_APPEND);
}
```
would therefore certainly be a media I/O performance bound activity inside the bulk insert `ham_insert` loop. (Though nitpicks are correct in pointing out that due to the surrounding _transaction_ logic, there's still this issue with the commit RB-tree your CPU has to contend with, which is a performance loss compared to using hamsterdb v1.x _without_ transactions. But wouldn't you be rather safe then sorry, even when you hunger for speed?


#### `HAM_HINT_UBER_FAST_ACCESS`: a Boon For the Sequentially Savvy

Oh, and do realize that having the keys in proper sorted order here, your `HAM_HINT_UBER_FAST_ACCESS` hint will actually work out very well if future FIND and/or ERASE access patterns are also (semi-)sequential in nature: as mentioned before, the `HAM_HINT_UBER_FAST_ACCESS` hint will enforce that each record (and extended key) is stored at the leading edge of database storage file. In other words: as the keys are sorted in ascending order, so will their corresponding records be _appended_ to the database file in the same ascending order: this does benefit future sequential FIND and ERASE traversals through this database as the btree and record cache will discover that these keys and record are stored in a nice fitting sequential order, thus minimizing disk activity and optimizing cache utilization.


### Any Worries About the Sort Order, Guv'?

So is an _ascending key sort order_ always a good thing when we want _optimal_ hamsterdb behaviour for our (semi)sequential access patterns? 

Looks may deceive... Imagine this: if in the example 'time logger' above, you are not just appending 'near future' timestamps, i.e. (key,value) pairs, to the database, but there's also this other part of your application which is 'collecting historic records' in bulk and adding those to the database as well.
Imagine that you take your time collecting those oldest historical records and make sure you collect them going from young to old, i.e. in _descending_ order. And, of course, you add them in bulk.

Of course, you could go and take that 'historical' bunch, sort them in ascending order, and bulk insert them into the database.
Here `HAM_HINT_UBER_FAST_ACCESS` will still do its job as advertised; `HAM_HINT_SEQUENTIAL` will be considered a 'good' hint as well, because it is true that you are inserting keys sequentially here, but `HAM_HINT_APPEND` will be discarded by the hamster hinting engine as it is pretty obvious that you are __not__ inserting any keys which are 'higher', i.e. beyond the upper edge of the current 'key space' in this database table. And that means you loose a major gain factor.

`HAM_HINT_PREPEND` to the rescue? Yes, but only when you provide your keys in _descending_ order: that way, once again you'll be adding _each_ key just beyond the current 'edge' as each key will now be 'lower' than any key currently present in the database, so `HAM_HINT_PREPEND` will hold. 
After all, there are _two_ edges to the key space domain in this database table: you _append_ to the top/highest one, and _prepend_ to the bottom/lowest one. By matching your key sort order accordingly, you can have the same benefits for your 'historic additions' at the tail end of your 'time log' database table:
```
// storing oldest historical records now: sort DESCENDING
//
// prep key set:
sort(keys, records, &key_comparator_desc);
// do the bulk insert in key-sequential order:
for (i = 0; i < count; i++)
{
  ham_insert(db, txn, keys[i], records[i], 
             HAM_OVERWRITE | 
             HAM_HINT_SEQUENTIAL | HAM_HINT_UBER_FAST_ACCESS |
             HAM_HINT_PREPEND);  // PREPEND ~ descending sort order
}
```

And can we have that extra boon too, bacause I _am_ savvy? ... Please?

Sorry, but once again, the hamster's behaviour is in line with the hints: this time around the records will, again, be _appended_ to the storage in the order your keys appear, so _this_ time around you'll have those records stored in there in _key descending order_ so any future FIND or ERASE will exhibit a bit a a seesaw move through that storage when you traverse the key set in _ascending_ sequential order then. Fortunately, this is still much better than semi-random storage location, which would have happened if you did not order your keys and had them added semi-randomly &emdash; after all, multiple records will still be stored in a single storage page, so any record access-induced cache activity would still fetch the same pages, but the order in which to fetch them would be a bit different and the places hamsterdb will look at _within_ each record page will be different now, but still those pages will be places closely together, so maybe it's not going to be that big a boon, but there's a _little boon_ in there, perhaps, after all.





###






















/** Flag for @ref ham_cursor_insert */
#define HAM_DUPLICATE_INSERT_BEFORE     0x0004

/** Flag for @ref ham_cursor_insert */
#define HAM_DUPLICATE_INSERT_AFTER      0x0008

/** Flag for @ref ham_cursor_insert */
#define HAM_DUPLICATE_INSERT_FIRST      0x0010

/** Flag for @ref ham_cursor_insert */
#define HAM_DUPLICATE_INSERT_LAST       0x0020











 *    <li>@ref HAM_FIND_EXACT_MATCH </li> (default). If the @a key exists,
 *        the cursor is adjusted to reference the record. Otherwise, an
 *        error is returned. Note that for backwards compatibility
 *        the value zero (0) can specified as an alternative when this
 *        option is not mixed with any of the others in this list.
 *    <li>@ref HAM_FIND_LT_MATCH </li> Cursor 'find' flag 'Less Than': the
 *        cursor is moved to point at the last record which' key
 *        is less than the specified key. When such a record cannot
 *        be located, an error is returned.
 *    <li>@ref HAM_FIND_GT_MATCH </li> Cursor 'find' flag 'Greater Than':
 *        the cursor is moved to point at the first record which' key is
 *        larger than the specified key. When such a record cannot be
 *        located, an error is returned.
 *    <li>@ref HAM_FIND_LEQ_MATCH </li> Cursor 'find' flag 'Less or EQual':
 *        the cursor is moved to point at the record which' key matches
 *        the specified key and when such a record is not available
 *        the cursor is moved to point at the last record which' key
 *        is less than the specified key. When such a record cannot be
 *        located, an error is returned.
 *    <li>@ref HAM_FIND_GEQ_MATCH </li> Cursor 'find' flag 'Greater or
 *        Equal': the cursor is moved to point at the record which' key
 *        matches the specified key and when such a record
 *        is not available the cursor is moved to point at the first
 *        record which' key is larger than the specified key.
 *        When such a record cannot be located, an error is returned.
 *    <li>@ref HAM_FIND_NEAR_MATCH </li> Cursor 'find' flag 'Any Near Or
 *        Equal': the cursor is moved to point at the record which'
 *        key matches the specified key and when such a record is
 *        not available the cursor is moved to point at either the
 *        last record which' key is less than the specified key or
 *        the first record which' key is larger than the specified
 *        key, whichever of these records is located first.
 *        When such records cannot be located, an error is returned.
