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

## Random notes

No need to read this; this is just a brain dump.

    o can we come up with olap functions that operate directly on the btree data?
    x working on keys only!! does that make sense? - yes, absolutely
    -> should be nested, i.e. TOP(20, SELECT(SELECT(t1, p1), t2))
    -> should work with C style callbacks but also with C++ templates!
    -> would be awesome if the C++ templates directly run in the Btree,
        but this would require a recompilation of the library. Still, this
        should be documented and there should be samples.
    -> records should never be fetched; this has to be handled by
        the caller! (are joins an exception? the record ID usually points to
        the key of a separate table. maybe have a predefined join function
        which can do that, or which selects only records (and based on the
        result of the selection the join can proceed asusual)).
    -> how can we allow database operations while scans and olap-operations
        are running? - we do not have to.
    -> how can we make sure that the transactional integrity is respected?
        i.e. an operation must run in a transactional setting, if required
        (when enumerating a page: check if a transaction modifies a key in
        this page. if not then just run over the btree. otherwise use a
        normal cursor. slower, but should not happen often.)
    -> results are copied into a buffer and then handled in the next stage.
        the caller will receive the whole buffer at once. At this stage, the
        Environment is not locked and requests can be performed.

    - there are three entities that the API works on:
        - hola_predicate_t: a filtering mechanism
        - hola_view_t: a view on a database or query result
        - hola_cell_t: a single cell from a view (a key/value or value)

        hola_stmt_t = hola_prepare_statement(ham_env_t *env, ham_txn_t *txn);
        hola_stmt_set_command(hola_stmt_t *,
                hola_command_min(hola_view_from_db(db)));

        hola_stmt_set_command(hola_stmt_t *,
                hola_command_count(
                    hola_predicate_uint32(LOWER, 13),
                    hola_command_join(
                            hola_predicate_equals(),
                            hola_command_select_limit(hola_predicate_true(),
                                        hola_view_from_db(db1), offset, limit),
                            hola_command_select(hola_predicate_true(),
                                        hola_view_from_csv("foo.csv", 1)))));
        --> internally, they store the objects in an AST-like tree;
            the functions simply return pointers
        --> errors are stored in a stack in the statement

        hola_result_t hola_stmt_explain(stmt); // !!!

        hola_result_t hola_stmt_run(stmt);
        hola_result_has_cell();
        hola_result_get_cell();
        hola_result_has_view();
        hola_result_get_view();
        hola_result_has_error();
        hola_result_get_error();

        ham_key_t *key = hola_cell_get_key();
        ham_record_t *record = hola_cell_get_record();
        for (int i = 0; i < hola_view_get_cell_count(); i++)
            cell = hola_view_get_cell(view, i);

        internally, there are two view implementations:
            1. in a database, with a cursor jumping from page to page,
                and page->enumerate if there are no transactions active
                in that page
            2. in RAM (based on allocated storage), for all other views

    o create a new sub-directory include/hola with the following functions
        o predicate.hpp
        o view.hpp
        o result.hpp
        o hola.hpp
        o hola.h (C layer - required?)
    o autoconf: add --disable-hola
    o create boilerplate code for statements, trees, empty predicate,
        handling results, explain
    o create boilerplate test suite which generates test data, prints
        the result to a string and is able to compare the result against
        another string
    o needs a Processor entity which executes a command either on
        a btree page, a database (w/ txn), or a view
    o as long as we do not have joins: all predicates can run sequentially
        over the same view, without reloading the view or creating
        intermediate views!

    o implement the following functions for the first release
        o support predicates for integers and reals
            o equal
            o lower, greater
            o lower or equal, greater or equal
        o run count() over a table
        o run count_distinct() over a table
        o run min(), max() over a table
            (make ham_db_get_count() deprecated)
            o for now assume that a view is always sorted ascending,
                and therefore min is always the first and max is always
                the last element.
        o run simple select over a table
            -> this should NOT cause temp. copies of the keys!! should run
                directly in the btree!
            o how to specify limit/offset? or "start", "stop" where clause?
                add a select_range()?
        o run select over another select
            -> all predicates should be processed in a single run!!
        o run select over another select over another select
            -> all predicates should be processed in a single run!!
        o run min(), max() over a select
        o run count() over a select
        o run count_distinct() over a select
        o implement select_ex w/ offset, limit, reverse direction
        o AGGREGATE(predicate, result)
        o AVERAGE(predicate, result)
        o FOLDL(predicate, callback, Acc) -> Acc
        o FOLDR(predicate, callback, Acc) -> Acc
        o need a "from_string" function which parses an SQL-like language.
            this would be very helpful for testing and benchmarking (i.e.
            via ham_bench)

    o JOIN(predicate, other view, callback) -> View
    o TOP(predicate, N)
    o SORT(predicate) -> View
    o MAP(predicate, callback) -> View
    -> the SELECTs should return VIEWs which then can used as input for other
        SELECTs; this way users can build a "tree" of statements:
        SELECT(callback1,
            JOIN(callback2, table1,
                SELECT(callback3, table2)))
    -> Views can be generated programmatically
    -> allow database operations while such a process is performed
    -> how to specify the predicates? callbacks? or c++ functors? this would
        require recompiling hamsterdb (at least document how this would work)
    -> use lua to specify operations on a higher level??
    -> also: can we come up with a way to add complex structures to the
        txn-tree, and then "marshal" them transparently to the databases?


