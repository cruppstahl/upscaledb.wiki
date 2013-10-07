This is not yet a design, rather a sketch book for ideas.

### Roadmap

1. LSS: file format stores logical "streams" for logging, journal,
    indices, records, page mapping
    * at startup, journal and page manager streams are re-applied; everything else is loaded on demand
    * buffers the data (i.e. 1 mb), flushes/fsyncs after a commit
        or a manual flush
    * Rewrite recovery process by re-creating/-applying the streams
1. PageManager: use virtual/elastic pages, map page IDs to offsets
    * unused pages are stored in mapping
    * grow b+tree pages instead of splitting them
1. BlobManager: increase size of blob pages
    * store freelist in page
    * use delta updates?
1. Freelist: no longer required
1. "vacuumize", reuse unused pages (or always append, depending on
    configuration)
1. transform btree to a "true" ARS without the WAL
    * SMOs must be atomic
    * split is performed offline, then atomically updated in the page mapping
    * same for merges (get rid of shifts)
    * Cursors must continue to work if their page is replaced or SMO'ed
1. TTree access must become atomic
    * improve separation of TTree and Btree
1. introduce delta updates
1. merge delta updates
1. merge delta updates in background
1. merge committed transactions in background

### Ideas

1. hot backups (COMM)
1. LSS could be zlib-compressed (COMM)
1. LSS could be AES-encrypted (COMM)

### Questions

1. can we still shrink the file when closing it? - no, unless we try to
    vacuumize before closing
1. SMOs must be atomic and must not conflict when multiple SMOs appear
    at the same time
1. how to have a commercial and non-commercial version with and without
    concurrency, by using the same code base?


I/O operations should be parallel; especially SSDs can support up to 64 parallel IOps (see http://highscalability.com/blog/2012/12/10/switch-your-databases-to-flash-storage-now-or-youre-doing-it.html). Queue dirty pages in the background and write them asynchronously. Also read pages asynchronously by trying to "look ahead". Records can be fetched asynchronously (maybe this requires new APIs).

More information: http://queue.acm.org/detail.cfm?id=2513575

