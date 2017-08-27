To see Hermes-core working, you need to perform the following actions.

> Note: Depending on your permissions, adding `sudo` might be necessary! 

# **Install or build Hermes-core**

Hermes-core is available for the following versions of operating systems:       
`*.deb:`
- Debian: Wheezy, Jessie, Stretch;
- Ubuntu: Precise Pangolin, Trusty Tahr, Xenial Xerus, Yakkety Yak, Zesty Zapus.

`*.rpm:`
- CentOS: 7.


## Installing for Debian

**1. Add CossackLabs’ official GPG key:**

```console     
curl -fsSL https://pkgs.cossacklabs.com/gpg | sudo apt-key add -
```

**2. Verify fingerprint:**    
                   
Make sure that the key ID is `29CF C579 AD90 8838 3E37  A8FA CE53 BCCA C8FF FACB`
```console
$ sudo apt-key fingerprint | grep -A3 C8FFFACB`

pub   4096R/C8FFFACB 2017-07-14`
      Key fingerprint = 29CF C579 AD90 8838 3E37  A8FA CE53 BCCA C8FF FACB`
uid                  Cossack Labs Limited <dev@cossacklabs.com>`
```

**3. Add repository**     

_Variant 1_    
```console
sudo add-apt-repository \
  "deb https://pkgs.cossacklabs.com/stable/debian \
  $(lsb_release -cs) \
  main"
```

_Variant 2_    
```console
echo "deb https://pkgs.cossacklabs.com/stable/debian \
  $(lsb_release -cs) \
  main" | \
  sudo tee /etc/apt/sources.list.d/cossacklabs.list
```

**4. Update the apt package index:**     
```console
$ sudo apt-get update
```

**5. Install Hermes-core**
```console
$ sudo apt-get install libhermes-core
```

## Installing for CentOS
 
**1. Add repository**        
_Variant 1_
```console
yum install -y yum-utils
sudo yum-config-manager \
    --add-repo \
    https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo
```

_Variant 2_
```console
curl -fsSL https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo | \
  sudo tee /etc/yum.repos.d/cossacklabs.repo
```

**2. Update the yum package index**
```console
sudo yum makecache fast
```

**3. Install packages**
```console
sudo yum install <libhermes-core>
```

## Building Hermes-core 
```console
git clone https://github.com/cossacklabs/hermes-core
cd hermes-core
make 
make install 
```

# Running examples    

> Note: A full set of Hermes-core examples is currently only available for [C](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples/c). For [Python](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/python/hermes_client.py) and [Go](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples/go) there are examples of Client.

Download the repository with Hermes-core source (you can try to build it, too) and examples: 
```console
git clone https://github.com/cossacklabs/hermes-core
```

Make examples: 
```console
make examples
```

## Running a local example

The local example can be found in [`docs/examples/c/mid_hermes_low_level`](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples/c/mid_hermes_low_level) folder of the repository.
Before using this local example you need to register some "users" in Hermes-core.

> In Hermes-core examples records are referred to as "blocks".       

To register a user with ID "USER", type the following into the command line:
```console
cd docs/examples/c/mid_hermes_low_level
mkdir -p ./db/credential_store
../key_pair_gen USER.priv ./db/credential_store/`echo USER | base64`
```  

Now add a block (record) `file1.block` with meta "first block in HERMES" to Hermes-core as a USER, using the following command:
```console
./hermes_client_ll add_block USER `cat USER.priv | base64` file1.block "first block in Hermes"
```
Now you can see some new files in the Hermes-core storages:
```console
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

> Note: Hermes-core doesn't have special requirements for the format of user and block identifiers. For Hermes-core, they are nothing more than an array of bytes (which are not necessarily printable). Because of this, we prefer and advise sticking to `base64` encoding for identifiers to use them in filenames (making those printable). 

You can find the list of all the other commands supported by the example using the following command:
```console
docs/examples/c/hermes_client_low_level --help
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

Congratulations! Hermes-core is working.

### Next steps 
  
As your next steps towards exploring Hermes-core, you can:    

- study the [source code](https://github.com/cossacklabs/hermes-core) and the [architectural overview](https://github.com/cossacklabs/hermes-core/wiki/Components),
- find out [how things work](https://github.com/cossacklabs/hermes-core/wiki/Understanding-Hermes),
- read a more in-depth overview of the [examples](https://github.com/cossacklabs/hermes-core/wiki/Usage-examples),
- simply [read all the docs](https://github.com/cossacklabs/hermes-core/wiki).

* If you need help, read documentation once again and use [email](mailto:info@cossacklabs.com).
* If you find a bug, and can provide steps to reliably reproduce it, open an issue on [GitHub issues](https://github.com/cossacklabs/hermes-core/issues).
* If you want to talk to the business wing of the company, drop us an [email](mailto:sales@cossacklabs.com).
