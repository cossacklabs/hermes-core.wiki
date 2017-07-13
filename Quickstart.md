# Hermes-core, Quickstart

## What is Hermes-core?

Hermes is end-to-end encryption methodology for manipulating structured records with crypto-controlled CRUD rights.

Hermes maps privileges,— read, write, update, delete — to cryptographic keys, in arbitrary granularity towards protected object’s structure. Hermes does that via cryptographic process, so no attack on Hermes’s execution flow can affect protected data, only lead to denial of service.

Hermes comes is a stand-alone library, which can be easily embedded into networked or local application.

Hermes is a software framework that aims at simplification of building end-to-end protected data circulation systems, or at securing an existing one. Hermes has a very flexible structured data model, which makes protection of documents, database records, files, and any other data assets possible. 

The protection provided by Hermes extends beyond read permission - it enables developers to implement control mechanisms that limit read, write, and update (classic CRUD set) permissions on any arbitrary chunk of protected data, including implementing arbitrary status flags (i.e. execution). It is done cryptographically, so no tampering with protected records changes their access rights. 

When used correctly, Hermes allows slicing a single data structure (say, patient’s medical history collected from multiple hospital departments and doctors) and allowing different parties to access various parts of that data structure with different permissions. This significantly limits the attack surface and threat model on the data. 

What’s more important, no significant alteration of the infrastructure is necessary. The range of tools used by Hermes was built for complementing the existing relationship models, not for coming up with new ones. Built by expert cryptographers and regular software engineers, it combines strong security guarantees with an API that is easy to use.

Hermes relies on stacking several cryptographic processes (symmetric and asymmetric encryption without interactive key exchange, MACs) and managing keys/data structures/encryption scopes. It uses battle-proven cryptographic algorithms and their implementations and is built using special encryption abstraction library Themis, which allows swapping problematic crypto-primitives or even whole algorithm families without changing a line of high-level code. 

Access is regulated via private keys, sharing, and permission set assignments. These procedures rely on a use of Public Key infrastructure. A bare bones version of such infrastructure can be implemented using a simple flat file storage because Hermes is aimed at integration with any data and trust sources.
  
## Getting started

To see Hermes working, you need to: 

**Install or build Hermes**

Installing: 
```
apt-get install hermes-core
```
(add about `sudo`)

Building: 
```
git clone https://github.com/cossacklabs/hermes-core
cd hermes-core
make 
(maybe sudo)make install 
```

**Running examples**

Download repository with Hermes source (you can try to build it as well!) and examples: 
```
git clone https://github.com/cossacklabs/hermes-core
```

Make examples: 
```
make examples
```

Run local example: 
local example is located in `docs/examples/c/mid_hermes_ll` folder of repository
before using this local example you need to register some "users" in Hermes. 
To register user with id "USER" this type in command line:
```
cd docs/examples/c/mid_hermes_ll
mkdir -p ./db/credential_store
../key_pair_gen USER.priv ./db/credential_store/`echo USER | base64`
```  
Now to add block `file1.block` with meta "first block in HERMES" to Hermes by USER type next command:
```
./hermes_client_ll USER `cat USER.priv | base64` ba file1.block "first block in Hermes"
```
now you can see some new files in Hermes storages:
```
./db/data_store/ZmlsZTEuYmxvY2sK/data                - encrypted block
./db/data_store/ZmlsZTEuYmxvY2sK/mac                 - Update TAG
./db/data_store/ZmlsZTEuYmxvY2sK/meta                - block meta
./db/key_store/ZmlsZTEuYmxvY2sK/VVNFUgo=/r/token     - read token
./db/key_store/ZmlsZTEuYmxvY2sK/VVNFUgo=/r/owner     - read token owner
./db/key_store/ZmlsZTEuYmxvY2sK/VVNFUgo=/w/token     - update token
./db/key_store/ZmlsZTEuYmxvY2sK/VVNFUgo=/w/owner     - update token owner
```
notes: ZmlsZTEuYmxvY2sK - base64 encoded string "file1.block"
       VVNFUgo=         - base64 encoded string "USER"

notes: hermes don`t have any requirements to format of user and blocks identificators. For Hermes this subjects is only array of bytes. Because of this to use them in filenames we use base4 encoding of identificators. 

other commans supported by example can be determined by next command:
```
docs/examples/c/hermes_client_ll --help
using: hermes_client_ll <user id> <base64 encoded user private key> <command> <name of file for proceed> <meta> <for user>
           <user id>                         - user identificator (need to be alwais registered in credential store)
           <base64 encoded user private key> - base64 encoded private key of user
           <command>                         - command to proceed, see below
           <name of file to proceed>         - file to proceed (file name is used as block ID in hermes system)
           <meta>                            - some file associated data that be unsecurely stored in db
           <for user>                        - peer user identifier (need by some command)

commands:
           ba -  add <name of file for proceed> block with <meta> to Hermes system
           br -  read <name of file for proceed> block with <meta> from Hermes system
           bu -  update <name of file for proceed> block with <meta> in Hermes system
           bd -  delete <name of file for proceed> block from Hermes system
           u -   rotate <name of file for proceed> block from Hermes system
           rgr - grant read access for <for user> to <name of file for proceed> block in Hermes system
           rgu - grant update access for <for user> to <name of file for proceed> block in Hermes system
           rdr - deny read access for <for user> to <name of file for proceed> block in Hermes system
           rdu - deny update access for <for user> to <name of file for proceed> block in Hermes system
```

Voila! 
Now, as you know that it works, you can:
- study the source code and architectural overview
- understand how things work
- read more in-depth overview of examples
- simply read the docs one by one.