## Requirements
to build hermes-core some requirements need to be installed in system.
for Debian like systems type:
```
$ apt-get install build-essentials openssl-dev 
```
Also need to install [Themis](https://github.com/cossacklabs/themis)
>and OpenSSL!!!!!!

## Download and install
to build Hermes type in terminal:
```
$ git clone https://github.com/cossacklabs/hermes-core
$ cd hermes-core
$ make
$ (maybe sudo) make install
``` 
## Verifying Hermes
to verify hermes build run tests:
```
$ make test 
$ ./build/hermes-test
...
[SUCCESS]
```
