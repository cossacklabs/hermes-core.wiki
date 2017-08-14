## Requirements   

> Note: Depending on your permissions, adding `sudo` might be necessary!

To build Hermes-core, some dependencies need to be satisfied in the system first.         
For Debian-like systems, install the following:
```console
$ apt-get install build-essentials openssl-dev 
```

You also need to install [Themis](https://github.com/cossacklabs/themis/wiki/Building-and-installing).

## Download and install   

To build Hermes-core, open the terminal and type in the following command:
```console
$ git clone https://github.com/cossacklabs/hermes-core
$ cd hermes-core
$ make install
``` 
## Verify Hermes-core
To verify Hermes-core, build and run the tests:
```console
$ make test
$ make check
build/tests/rpc_test
```
You're going to see a similar output on success:
```console
== Entering suite #1, "rpc test" ==

--> 3 check(s), 3 ok, 0 failed (0.00%)

==> 3 check(s) in 1 suite(s) finished after 0.00 second(s),
    3 succeeded, 0 failed (0.00%)

[SUCCESS]

build/tests/credential_store_test
== Entering suite #1, "credential_store test" ==

--> 97 check(s), 97 ok, 0 failed (0.00%)

==> 97 check(s) in 1 suite(s) finished after 1.00 second(s),
    97 succeeded, 0 failed (0.00%)

[SUCCESS]

build/tests/data_store_test
== Entering suite #1, "data_store test" ==

--> 28 check(s), 28 ok, 0 failed (0.00%)

==> 28 check(s) in 1 suite(s) finished after 1.00 second(s),
    28 succeeded, 0 failed (0.00%)

[SUCCESS]

build/tests/key_store_test
== Entering suite #1, "key_store test" ==

--> 26 check(s), 26 ok, 0 failed (0.00%)

==> 26 check(s) in 1 suite(s) finished after 1.00 second(s),
    26 succeeded, 0 failed (0.00%)

[SUCCESS]

build/tests/client_test
== Entering suite #1, "client test" ==

--> 93 check(s), 93 ok, 0 failed (0.00%)

==> 93 check(s) in 1 suite(s) finished after 1.00 second(s),
    93 succeeded, 0 failed (0.00%)

[SUCCESS]
```
Congratulations, you've successfully built Hermes-core.