hamsterdb comes with a handy tool "ham_bench" which is used for benchmarking and testing a myriad of configurations and data patterns. If you wonder which database configuration is the fastest for you then just fire up ham_bench, describe your data and your operations through a few command line parameters, and look at the results (or the generated image file).

hamsterdb's performance depends on its configuration, the different APIs that you use, whether your application mainly concentrates on reading or writing (or deleting) data, and what kind of data you store. This document describes the various options that you can use to run the tests.

### ham_bench usage

Unix and Windows users find ham_bench in the tools/ham_bench directory; the executable file is called ham_bench (or ham_bench.exe respectively). Simply execute it and it will insert 1 million random keys, each key with the size 16 bytes and each record 1024 bytes large. A progress bar is shown, and at the end a few statistical results are printed to screen:

    hamsterdb 2.1.3 - Copyright (C) 2005-2013 Christoph Rupp (chris@crupp.de).

    This program is free software; you can redistribute it and/or modify it
    under the terms of the GNU General Public License as published by the Free
    Software Foundation; either version 2 of the License,
    or (at your option) any later version.

    See file COPYING.GPL2 and COPYING.GPL3 for License information.

    	!!!!!!!! DEBUG BUILD
	Debug builds contain many integrity checks and are extremely
	slow. Please do not use for benchmarking!

    Configuration: --seed=1381063435 --keysize=16 --recsize=1024 --distribution=random 

    0%   10   20   30   40   50   60   70   80   90   100%
    |----|----|----|----|----|----|----|----|----|----|
    ***************************************************

    [OK] 
	total elapsed time (sec)                 251.953173
	hamsterdb elapsed time (sec)             239.313809
	hamsterdb total_#ops                     1000001
	hamsterdb insert_#ops                    999999 (4178.609683/sec)
	hamsterdb insert_throughput              3761807.625369/sec
	hamsterdb insert_latency (min, avg, max) 0.000004, 0.000239, 3.888027
	hamsterdb filesize                       1016446976


Depending on your input, the data is created with a Random Number Generator (RNG). To get reproducible results, you need to specify a "seed" value for the RNG. Whenever no seed is specified, ham_bench prints the seed to stdout. If you tune the options then just specify this seed and hamsterdb will use the identical data as in the previous run.

A word of warning - never use the Debug build of hamsterdb if you want to run benchmarks. The debug build is slower by magnitudes and will scale terribly.

Try running `./ham_bench --help` to get a full overview about the various options!

### Data layout

hamsterdb 2.2.x supports basic schema information, and ham_bench exposes these parameters. The following options describe the key data:

|option|value|description|
|--key|binary|binary data (this is the default)|
||uint8|unsigned integer, 8 bits (1 byte)|
||uint16|unsigned integer, 16 bits (2 byte)|
||uint32|unsigned integer, 32 bits (4 byte)|
||uint64|unsigned integer, 64 bits (8 byte)|

### Data distribution

The ham_bench tool supports several data patterns - random data, ascending or descending data.

### Data access patterns

### APIs

### Metrics