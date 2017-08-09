# Usage examples
   
The main Hermes application architecture requires the four main system components:
1. **Credential Store**,
2. **Data Store**,
3. **Keystore**,
4. **Client**.    

Hermes-core currently includes usage examples in C, Python, and Go for Client and an example in C for Credential/Data/Keystore.
  
The examples in Hermes use the file system as a storage entity (backend) for Credential store, Keystore, and Data store. The examples use simple TCP/IP socket communication as transport. 
  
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

## C

You'll need to start all the necessary services. Type the following in separate terminals:
```
$ ./docs/examples/c/credential_store_service/cs
```
```
$ ./docs/examples/c/data_store_service/ds
```
```
$ ./docs/examples/c/key_store_service/ks
```

Now the examples are ready to be used:
to add some `file` (block) with `meta` by user `user1` to Hermes system type:
```
$ ./docs/examples/c/mid_hermes/client/client user1 `cat user1.priv | base64` ba file meta
file "file" added successfully
```
to read `file` from Hermes system:
```
$ ./docs/examples/c/mid_hermes/client/client user1 `cat user1.priv | base64` br file
<file context>
meta
```
To grant read access to `file` to `user2`:
```
$ ./docs/examples/c/mid_hermes/client/client user1 `cat user1.priv | base64` rgr file user2     
access granted successfully
```
all commands available in client, type:
```
$ docs/examples/c/mid_hermes/client/client --help
using: hermes_client_low_level <user id> <base64 encoded user private key> <command> <name of file for proceed> <meta> <for user>.
           <user id>                         - user identifier (user needs to be registered in Credential store);
           <base64 encoded user private key> - base64 encoded private key of the user;
           <command>                         - executes the command to be performed by the client, see below;
           <name of file to be processed>    - filename of the file to be processed (file name is used as block ID in Hermes);
           <meta>                            - some data associated with a file that is stored in the database in plaintext;
           <for user>                        - identifier of the user for which permissions are provided/revoked from (this information is needed by some commands).

commands:
           ba -  add <name of file to be processed> block with <meta> to Hermes system
           br -  read <name of file to be processed> block with <meta> from Hermes system
           bu -  update <name of file to be processed> block with <meta> in Hermes system
           bd -  delete <name of file to be processed> block from Hermes system
           u -   rotate <name of file to be processed> block from Hermes system
           rgr - grant read access for <for user> to <name of file to be processed> block in Hermes system
           rgu - grant update access for <for user> to <name of file to be processed> block in Hermes system
           rdr - deny read access for <for user> to <name of file to be processed> block in Hermes system
           rdu - deny update access for <for user> to <name of file to be processed> block in Hermes system
```

## Python

To start all necessary services, type the following in separate terminals:
```
$ ./docs/examples/python/credential_store
```
```
$ ./docs/examples/python/data_store
```
```
$ ./docs/examples/python/key_store
```

To add some `file` (block) with `meta` by user `user1` to Hermes system, type:
```
$ ./docs/examples/python/hermes_client --id user1 --sk `cat user1.priv | base64` --commnad ba --doc file --meta meta
block "file" added successfully
```
To read `file` from Hermes system:
```
$ ./docs/examples/python/hermes_client --id user1 --sk `cat user1.priv | base64` --commnad br --doc file
(<file context>, meta)
```
To grant read access rights to `file` for `user2`:
```
$ ./docs/examples/python/hermes_client --id user1 --sk `cat user1.priv | base64` --command rgr --doc file --for_user user2
access granted successfully
```
To see all commands available in client, type:
```
$ docs/examples/python/hermes_client --help
usage: hermes_client.py [-h] --id ID --sk SK --command COMMAND --doc
                        DOC_FILE_NAME [--meta META] [--for_user FOR_USER]

Hermes client example.

optional arguments:
  -h, --help           show this help message and exit
  --id ID              user identifier
  --sk SK              base64 encoded user private key
  --command COMMAND    command [ba|br|bu|bd|rgr|rgu|rdr|rdu]
  --doc DOC_FILE_NAME  document filename
  --meta META          document metadata
  --for_user FOR_USER  peer user identifier
```

## Go
To start all necessary services. Type in separate terminals:
```
$ ./docs/examples/go/credential_store
```
```
$ ./docs/examples/go/data_store
```
```
$ ./docs/examples/go/key_store
```

To add some `file` (block) with `meta` by user `user1` to Hermes system type:
```
$ ./docs/examples/go/hermes_client --id user1 --sk `cat user1.priv | base64` --commnad ba --doc file --meta meta
block "file" added successfully
```
To read `file` from Hermes system:
```
$ ./docs/examples/go/hermes_client --id user1 --sk `cat user1.priv | base64` --commnad br --doc file
(<file context>, meta)
```
To grant read access to `file` for `user2`:
```
$ ./docs/examples/go/hermes_client --id user1 --sk `cat user1.priv | base64` --command rgr --doc file --for_user user2
access granted successfully
```
To see all the commands available in client, type:
```
$ docs/examples/go/hermes_client --help
usage: hermes_client.py [-h] --id ID --sk SK --command COMMAND --doc
                        DOC_FILE_NAME [--meta META] [--for_user FOR_USER]

Hermes client example.

optional arguments:
  -h, --help           show this help message and exit
  --id ID              user identificator
  --sk SK              base64 encoded user private key)
  --command COMMAND    command [ba|br|bu|bd|rgr|rgu|rdr|rdu])
  --doc DOC_FILE_NAME  document file name
  --meta META          document meta data
  --for_user FOR_USER  peer user identificator
```
