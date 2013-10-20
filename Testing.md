hamsterdb comes with an extensive test suite. Apart from about 1800 unittests there is an unlimited number of acceptance tests, of which close to 45000 tests are run before each release. These tests use `ham_bench` in a special "testing-mode". `ham_bench` basics are described in [[Evaluating and Benchmarking]].

### The ham_bench testing mode

`ham_bench` is able to generate and execute tests on the fly, but it can also execute test scripts. In addition, it can execute those scripts against another database (Oracle's BerkeleyDB), and periodically check and compare both database states.

In order to compile `ham_bench` with support for BerkeleyDb, make sure that version 5.x or later is installed. Unix users have to run `configure` like this:

    ./configure --with-berkeleydb [other options follow here]

Windows users have to modify the build Environment and add the BerkeleyDb libraries, include paths and set `HAM_ENABLE_BERKELEYDB` as a preprocessor macro for the `ham_bench` project.

In order to run ham_bench against BerkeleyDB, use the switch `--use-berkeleydb`:

    ./ham_bench --use-berkeleydb [other options follow here]

Now periodically (by default after every 100 instructions) a "fullcheck" is performed; in this check both databases are compared, and `ham_bench` will fail if they're not absolutely identical.

The fullcheck behavior can be controlled with command line arguments:

    --fullcheck=<arg>                Sets 'fullcheck' algorithm ('find' uses ham_db_find,
                                     'reverse' searches backwards, leave empty for default)
    --fullcheck-frequency=<n>        Sets how often/after how many operations the 'fullcheck' is performed
                                     (default: 100)

### The "monster" test suite

The hamsterdb release cycle requires successful runs of 

1. unittests
1. acceptance tests ("monster tests")
1. valgrind tests
1. performance tests

The unittests are part of the regular hamsterdb repository. Everything else is in hamsterdb-tests:

    git clone https://github.com/cruppstahl/hamsterdb-tests.git
    cd hamsterdb-tests
    git checkout v2

Now copy the `ham_dump` binary to the `sandbox` directory, and you're ready to go. Be warned - the monster tests and the valgrind tests can take more than a day to complete!

The scripts documented here are written in perl and use the [App::Rad](http://search.cpan.org/~garu/App-Rad-1.05/lib/App/Rad.pm) framework. They have not been tested on Windows.

#### Start the acceptance tests

    cd sandbox
    ./monster.pl run

The log and results are written to `monster.txt`.

#### Start the valgrind tests

    cd sandbox
    ./monster.pl valgrind

The log and results are written to `valgrind.txt`.

#### Start the performance tests

    cd sandbox
    ./perftest.pl run

The log and results are written to `perftest.txt`. Then compare the results against previous runs, and you will see a visual output of performance regressions/improvements:

    ./perftest.pl compare --old=oldperftest.txt --new=perftest.txt
    