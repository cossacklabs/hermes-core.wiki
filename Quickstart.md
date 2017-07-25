# Hermes-core, Quickstart

## What is Hermes-core?

Hermes is an end-to-end encryption methodology for manipulating structured records with crypto-controlled CRUD rights.

Hermes maps privileges — read, write, update, delete — to cryptographic keys, in arbitrary granularity towards protected object’s structure. Hermes does that via cryptographic process, so no attack on Hermes’s execution flow can affect the protected data - in the worst case, it will lead to nothing worse than a denial of service.

Hermes is a standalone library, which can be easily embedded into a networked or local application.
The protection provided by Hermes enables developers to implement control mechanisms that limit the classic CRUD set of permissions on any arbitrary chunk of protected data, including implementing arbitrary status flags (i.e. execution). It is done cryptographically, so no tampering with protected records changes their access rights. 

When used correctly, Hermes allows slicing a single data structure (say, patient’s medical history collected from multiple hospital departments and doctors) and allowing different parties to access various parts of that data structure with different permissions. This significantly limits the attack surface and threat model on the data. 

What’s more important, no significant alteration of the infrastructure is necessary. The range of tools used by Hermes was built for complementing the existing relationship models, not for coming up with new ones. Built by expert cryptographers and regular software engineers, it combines strong security guarantees with an API that is easy to use.

Hermes relies on stacking several cryptographic processes (symmetric and asymmetric encryption without interactive key exchange, MACs) and managing keys/data structures/encryption scopes. It uses battle-proven cryptographic algorithms and their implementations and is built using special encryption abstraction library Themis, which allows swapping problematic crypto-primitives or even whole algorithm families without changing a line of high-level code. 

Access is regulated via private keys, sharing, and permission set assignments. These procedures rely on a use of Public Key Infrastructure. A bare-bones version of such infrastructure can be implemented using a simple flat file storage because Hermes is aimed at integration with any data and trust sources.
  
## Getting started

To see Hermes working, you need to perform the following actions.

> Note: Depending on your permissions, adding sudo might be necessary! 

### **Install or build Hermes**

**_Installing for Debian:_** 

1. Add CossackLabs’ official GPG key:
```     
curl -fsSL https://pkgs.cossacklabs.com/gpg | sudo apt-key add -
```
2. Verify fingerprint:    
                   
check that the key ID is `29CF C579 AD90 8838 3E37  A8FA CE53 BCCA C8FF FACB`
```
$ sudo apt-key fingerprint | grep -A3 C8FFFACB`

pub   4096R/C8FFFACB 2017-07-14`
      Key fingerprint = 29CF C579 AD90 8838 3E37  A8FA CE53 BCCA C8FF FACB`
uid                  Cossack Labs Limited <dev@cossacklabs.com>`
```

3. Add repository     

_Variant 1_    
```
sudo add-apt-repository \
  "deb https://pkgs.cossacklabs.com/stable/debian \
  $(lsb_release -cs) \
  main"
```

_Variant 2_    
```
echo "deb https://pkgs.cossacklabs.com/stable/debian \
  $(lsb_release -cs) \
  main" | \
  sudo tee /etc/apt/sources.list.d/cossacklabs.list
```

4. Update the apt package index.     
```
$ sudo apt-get update
```

5. Install <package_name>
```$ sudo apt-get install hermes-core```

**_Installing for CentOS:_**
 
1. Add repository
_Variant 1_
```
yum install -y yum-utils
sudo yum-config-manager \
    --add-repo \
    https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo
```

_Variant 2_
```
curl -fsSL https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo | \
  sudo tee /etc/yum.repos.d/cossacklabs.repo
```

2. Update the yum package index
```
sudo yum makecache fast
```

3. Install packages
```
sudo yum install <hermes-core>
```


*Building:* 
```
git clone https://github.com/cossacklabs/hermes-core
cd hermes-core
make 
make install 
```

### **Running examples**

Download the repository with Hermes source (you can try to build it as well!) and examples: 
```
git clone https://github.com/cossacklabs/hermes-core
```

Make examples: 
```
make examples
```

Running a local example: 
The local example can be found in `docs/examples/c/mid_hermes_low_level` folder of the repository.
Before using this local example you need to register some "users" in Hermes. 
To register a user with ID "USER", type this into the command line:
```
cd docs/examples/c/mid_hermes_low_level
mkdir -p ./db/credential_store
../key_pair_gen USER.priv ./db/credential_store/`echo USER | base64`
```  
Now add the block `file1.block` with meta "first block in HERMES" to Hermes as a USER, using the following command:
```
./hermes_client_ll USER `cat USER.priv | base64` ba file1.block "first block in Hermes"
```
Now you can see some new files in the Hermes storages:
```
./db/data_store/ZmlsZTEuYmxvY2sK/data                - encrypted block
./db/data_store/ZmlsZTEuYmxvY2sK/mac                 - Update TAG
./db/data_store/ZmlsZTEuYmxvY2sK/meta                - block meta
./db/key_store/ZmlsZTEuYmxvY2sK/VVNFUgo=/r/token     - read token
./db/key_store/ZmlsZTEuYmxvY2sK/VVNFUgo=/r/owner     - read token owner
./db/key_store/ZmlsZTEuYmxvY2sK/VVNFUgo=/w/token     - update token
./db/key_store/ZmlsZTEuYmxvY2sK/VVNFUgo=/w/owner     - update token owner
```
> ZmlsZTEuYmxvY2sK - base64 encoded string "file1.block"

> VVNFUgo=         - base64 encoded string "USER"

> Note: Hermes doesn't have any requirements for the format of user and block identifiers. For Hermes, they are nothing more than an array of bytes (which are not necessarily printable). Because of this, we use base4 encoding for identifiers to use them in filenames (making those printable). 

You can find the list of all the other commands supported by the example using the following command:
```
docs/examples/c/hermes_client_low_level --help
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

Congratulations! Now that you see that Hermes is working, you can:
- study the source code and the architectural overview,
- understand how things work,
- read a more in-depth overview of the examples,
- simply [read all the docs one by one](https://github.com/cossacklabs/hermes-core/wiki).