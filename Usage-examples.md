# Usage examples
   
The main Hermes-core application architecture requires the four main system components:
1. **Credential Store**,
2. **Data Store**,
3. **Keystore**,
4. **Client**.    

Hermes-core currently includes usage examples in C, Python, and Go for Client and an example in C for Credential/Data/Keystore.
  
The examples in Hermes-core use the file system as a storage entity (backend) for Credential store, Keystore, and Data store. The examples use simple TCP/IP socket communication as transport. 
  
## Build examples    
       
The examples can be found in [docs/examples/](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples) folder of repository (when available), and they consist of:
1. [`credential_store_service`](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples/c/mid_hermes/credential_store_service) - Credential store (for C).
2. [`data_store_service`](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples/c/mid_hermes/data_store_service) - Data store (for C).
3. [`key_store_service`](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples/c/mid_hermes/key_store_service) - Keystore (for C).
4. `client` - Hermes client (for [C](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples/c/mid_hermes/client), [Python](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/python/hermes_client.py), and [Go](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/go/hermes_client.go)).

To build the examples (in C), type:
```console
make examples
```
In addition to building the examples, this command creates a test database folder structure and registers four test users (`user1`, `user2`, `user3`, `user4`) with private keys in files `user1.priv`, `user2.priv`, `user3.priv`, `user4.priv` respectively:
```console
$ find db/
db/
db/key_store
db/data_store
db/credential_store
db/credential_store/dXNlcjI=
db/credential_store/dXNlcjE=
db/credential_store/dXNlcjM=
db/credential_store/dXNlcjQ=
``` 
To generate a keypair and register another user with USER_ID in test Hermes-core Credential store, type:
```console
./docs/examples/c/key_gen/key_pair_gen <file for private key store> ./db/credential_store/`echo -ne USER_ID | base64`
```

## Starting the services

You'll need to start all the necessary services. Type the following in separate terminals:
```console
$ ./docs/examples/c/credential_store_service/cs
```
```console
$ ./docs/examples/c/data_store_service/ds
```
```console
$ ./docs/examples/c/key_store_service/ks
```

## Using the examples

To add some `file` (document) with `meta` by user `user1` to Hermes-core system, type:
```console
$ ./docs/examples/c/mid_hermes/client/client user1 `cat user1.priv | base64` ba file meta
file "file" added successfully
```
To read `file` from Hermes-core system:
```console
$ ./docs/examples/c/mid_hermes/client/client user1 `cat user1.priv | base64` br file
<file context>
meta
```
To grant read access to `file` to `user2`:
```console
$ ./docs/examples/c/mid_hermes/client/client user1 `cat user1.priv | base64` rgr file user2     
access granted successfully
```
To see all the commands available in client, type:
```console
$ docs/examples/c/mid_hermes/client/client --help
usage: client <command> <user id> <base64 encoded user private key>  <name of file for proceed> <meta> <for user>.
           <command>                         - executes the command to be performed by the client, see below;
           <user id>                         - user identifier (user needs to be registered in Credential store);
           <base64 encoded user private key> - base64 encoded private key of the user;
           <name of file to be processed>    - filename of the file to be processed (file name is used as block ID in Hermes);
           <meta>                            - some data associated with a file that is stored in the database in plaintext;
           <for user>                        - identifier of the user for which permissions are provided/revoked from (this information is needed by some commands).

commands:
           add_block -  add <name of file to be processed> block with <meta> to Hermes system
           read_block -  read <name of file to be processed> block with <meta> from Hermes system
           update_block -  update <name of file to be processed> block with <meta> in Hermes system
           delete_block -  delete <name of file to be processed> block from Hermes system
           rotate -   rotate <name of file to be processed> block from Hermes system
           grant_read - grant read access for <for user> to <name of file to be processed> block in Hermes system
           grant_update - grant update access for <for user> to <name of file to be processed> block in Hermes system
           revoke_read - deny read access for <for user> to <name of file to be processed> block in Hermes system
           revoke_update - deny update access for <for user> to <name of file to be processed> block in Hermes system
```


