This document describes "hola" - a set of analytical functions for hamsterdb.

hamsterdb's storage design is optimized for OLAP - long running table scans for analytics. It's optimized because the storage is very compact and therefore requires little I/O. The actual key data is packed densly and is therefore perfect for iterating and processing.

The "hola" project provides a set of analytical functions for querying and processing hamsterdb databases. These functions include subsets of SQL like COUNT, MIN, MAX, AVERAGE, SELECT and JOIN but also methods known from functional programming, i.e. FOLDL and FOLDR, MAP/REDUCE etc. The interface is programmatic (see below), but at a later stage there could be support for parsing query strings.

## How it looks like

The programming interface is very abstract. It provides Views, Predicates and Operations; these can be combined to a statement, similar to an Abstract Syntax Tree. After execution, the statement returns a Result (which can consist of a single datum or another View, which in turn could be used in another Operation etc).

It would even be possible to create Views on external data, i.e. XML or CSV data.

    SELECT FROM db1 WHERE db1.key > 5:
      hola_statement_create(
             hola_operation_select(
                     hola_predicate_uint32(GREATER, 5),
                     hola_view_from_table(db1)
             ));

    SELECT DISTINCT COUNT FROM db1, db2 WHERE db1.key == 1234 AND db1.record == db2.key:
      hola_statement_create(
             hola_operation_count_distinct(
                     hola_operation_join(
                             hola_operation_select(
                                     hola_predicate_uint32(EQUAL, 1234),
                                     hola_view_from_table(db1)),
                             hola_view_from_table(db2))
             ));