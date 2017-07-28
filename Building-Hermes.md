## Requirements   

To build Hermes, some dependencies need to be satisfied in the system first.     

> Note: Depending on your permissions, adding `sudo` might be necessary!       

For Debian-like systems, install the following:
```
$ apt-get install build-essentials openssl-dev 
```

You also need to install [Themis](https://github.com/cossacklabs/themis/wiki/Building-and-installing).

## Download and install   

To build Hermes, open the terminal and type in the following command:
```
$ git clone https://github.com/cossacklabs/hermes-core
$ cd hermes-core
$ make
``` 
## Verifying Hermes
To verify Hermes, build and run the tests:
```
$ make test 
$ ./build/hermes-test
...
[SUCCESS]
```
