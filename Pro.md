##### File Format Compatibility

The file formats used by hamsterdb and hamsterdb pro are similar, but not identical, because hamsterdb pro supports additional features like compression and encryption. As a consequence, hamsterdb pro is able to open and process files created with hamsterdb, but not vice versa. On opening, hamsterdb pro will always "upgrade" the file format as long as the Environment was not opened read-only.
##### Compression

hamsterdb pro is able to transparently compress the the transactional journal, the records or the keys of a database, using one of several compression algorithms. These algorithms are described below, with code examples how to enable compression. In all cases, enabling compression is a persistent setting which has to be specified when creating a Database (or Environment), but not when opening it.

hamsterdb will only store the compressed data if the actual compression result is smaller than the uncompressed data. I.e. if key compression is enabled, but some keys are too small or have a high entropy and the compressed key is larger than the uncompressed, original key, then the original key is stored and not the compressed one.

###### Supported Algorithms and Libraries

<a href="http://www.zlib.net/" target="_blank">zlib</a>

Zlib is the de-facto internet compression algorithm, used in many places. Compared to the other compression libraries that are supported by hamsterdb, its compression is slow but the compressed data is very small. Use this if performance can be neglected but (small) size matters. Free for use in commercial applications.

ham_bench identifier: `zlib`; C API macro: `HAM_COMPRESSOR_ZLIB`

<a href="http://code.google.com/p/snappy/" target="_blank">snappy</a>

Snappy is Google's compression library. It is a bit faster than zlib, and it's compression is nearly as good. Free for use in commercial applications.

ham_bench identifier: `snappy`; C API macro: `HAM_COMPRESSOR_SNAPPY`

<a href="http://oldhome.schmorp.de/marc/liblzf.html" target="_blank">lzf</a>

Marc Lehmann's liblzf is very small and fast. Its compression is good, but not as good as snappy and zlib. It is however usually faster. liblzf is free for commercial use, and distributed together with hamsterdb.

ham_bench identifier: `lzf`; C API macro: `HAM_COMPRESSOR_LZF`

<a href="http://www.oberhumer.com/opensource/lzo/" target="_blank">lzo</a>

Markus Oberhumer's lzo is faster than snappy and zlib, and offers good compression. It's an excellent choice for many applications. liblzo is licensed under the terms of the GNU Public License, and users require a commercial license. It is therefore not included in the prebuilt Win32 libraries. Send a mail or use the contact form if you require assistance with compiling hamsterdb on Microsoft Windows.

ham_bench identifier: `lzo`; C API macro: `HAM_COMPRESSOR_LZO`

##### Notes on Benchmarking

All compression libraries can be tested with ham_bench (see below for details). However, the quality of a compression library very strongly depends on the type of data, and ham_bench is most likely not able to generate your specific data. It is therefore really important that you write your own benchmark, especially when using key compression.
##### Journal Compression

When using transactions (`HAM_ENABLE_TRANSACTIONS`) or recovery (`HAM_ENABLE_RECOVERY`), a journal 
file is created. This file is buffered, and hamsterdb pro can also compress it using one of the algorithms above.

ham_bench usage example:

~~~
    ham_bench --use-transactions=10 --journal-compression=snappy
    ham_bench --use-recovery --journal-compression=lzf
~~~

C API usage:

~~~
    ham_parameter_t params[] = {
       {HAM_PARAM_JOURNAL_COMPRESSION, HAM_COMPRESSOR_LZF},
       {0, 0}
    };
    ham_env_t *env;
    ham_env_create(&env, "test.db", HAM_ENABLE_TRANSACTIONS, 0, &params[0]);
~~~
##### Record Compression

Records can be transparently compressed. If a record is not compressible (i.e. because the size of the compressed data is greater than the size of the uncompressed data), then hamsterdb pro will not compress this specific record.

When using ham_bench then keep in mind that the generated records contain bogus data filled with an incremented counter (i.e. [0, 1, 2, 3, 4] etc.) Your own data will have different characteristics, and thus the different libraries may perform better or worse.

ham_bench usage example:

~~~
    ham_bench --recsize=512 --record-compression=lzo
~~~

C API usage:

~~~
    ham_parameter_t params[] = {
       {HAM_PARAM_RECORD_COMPRESSION, HAM_COMPRESSOR_LZO},
       {0, 0}
    };
    ham_env_t *env;
    ham_env_create(&env, "test.db", 0, 0, 0);
    ham_db_t *db;
    ham_env_create_db(env, &db, 1, 0, &params[0]));
~~~
##### Key Compression

Keys can be transparently compressed, but only if they have variable length. If a key is not compressible (i.e. because the size of the compressed data is greater than the size of the uncompressed data), then hamsterdb pro will not compress this specific key.

ham_bench has two generators for variable length data: `binary` and `string`. `binary` contains randomized ascii characters, `string` returns generated strings from a dictionary (/usr/share/dict). Again this data will differ from your own, and therefore your compression ratio will vary. As always, you can use the --verbose switch to get a sample of the data.

Of course key compression can be used in combination with record compression.

ham_bench usage example:

~~~
    ham_bench --keysize=512 --key=string --key-compression=lzf --verbose
    ham_bench --keysize=512 --key=binary --key-compression=snappy
~~~

C API usage:

~~~
    ham_parameter_t params[] = {
      {HAM_PARAM_KEY_COMPRESSION, HAM_COMPRESSOR_LZF},
      {0, 0}
    };
    ham_env_t *env;
    ham_env_create(&env, "test.db", 0, 0, 0);
    ham_db_t *db;
    ham_env_create_db(env, &db, 1, 0, &params[0]));
~~~
#### Encryption

hamsterdb pro can transparently encrypt the generated file using 128bit AES in CBC mode. The transactional journal is not encrypted. Encryption can be enabled by specifying `HAM_PARAM_ENCRYPTION_KEY` (see below). The identical key has to be provided in `ham_env_open` as well. Ignored for remote Environments.

OpenSSL's libcrypto is used for the AES encryption. It offers hardware acceleration on modern Intel compatible CPUs.

ham_bench usage example:

~~~
    ham_bench --use-encryption
~~~

C API usage:

~~~
    ham_parameter_t params[] = {
      {HAM_PARAM_ENCRYPTION_KEY, (ham_u8_t *)"secretkey"},
      {0, 0}
    };
    ham_env_t *env;
    ham_env_create(&env, "test.db", 0, 0, &params[0]);
~~~
#### SIMD Instructions

On Intel compatible CPUs, SIMD instructions are used to perform lookups on Btree leaf nodes for the key types `uint16`, `uint32`, `uint64` or `real32` and `real64`.

The SIMD instructions allow comparing more than one database key in parallel, and avoid expensive `if-then-else` branches in the code. In read-intensive work loads this can improve performance by a few percent. 

SIMD Instructions are enabled by default, and there is no way to disable them. However, they are silently ignored if your (Intel compatible) CPU is too old for these instructions, or if you build with a compiler which does not support SIMD intrinsics.

#### CRC32 Verification

CRC32 checksums are stored when a page is flushed, and verified
when it is fetched from disk if the flag @ref HAM_ENABLE_CRC32 is set.
API functions will return @ref HAM_INTEGRITY_VIOLATED in case of failed
verifications. Not allowed in In-Memory Environments. This flag is not
persisted.

ham_bench usage example:

~~~
    ham_bench --enable-crc32
~~~

C API usage:

~~~
    ham_env_t *env;
    ham_env_create(&env, "test.db", HAM_ENABLE_CRC32, 0, 0);
~~~

