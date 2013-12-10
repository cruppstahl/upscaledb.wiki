A projection is similar to a "View", and is THE most important entity for supporting complex schemas.

hamsterdb stores one database per column. A projection is used to provide a logical view of the complex schema, and is able to map reads/writes to the physical databases.

There are many such projections supported, i.e. a projection could contain computations that pretend to be physical columns. There could be projections that map compound indices, i.e. store multiple columns in the same database.

And there could be "materialized views" which are optimized for joins of two specific tables.