To see Hermes-core working, you need to perform the following actions.

# **Install or build Hermes-core**

Hermes-core is available for the following versions of operating systems:       
`*.deb:`
- Debian: Wheezy, Jessie, Stretch;
- Ubuntu: Precise Pangolin, Trusty Tahr, Xenial Xerus, Yakkety Yak, Zesty Zapus.

`*.rpm:`
- CentOS: 7.


## Installing for Debian / Ubuntu

> Note: Depending on your permissions, adding `sudo` might be necessary!

**1. Import the public key used by Cossack Labs to sign packages:**
```console
wget -qO - https://pkgs.cossacklabs.com/gpg | sudo apt-key add -
```
> Note: If you wish to validate key fingerprint, it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`.

**2. You may need to install the apt-transport-https package before proceeding:**
```console
sudo apt-get install apt-transport-https
```
**3. Add Cossack Labs repository to your `sources.list`.**
You should add a line that specifies your OS name and the release name:
```console
deb https://pkgs.cossacklabs.com/stable/$OS $RELEASE main
```
* `$OS` should be `debian` or `ubuntu`.
* `$RELEASE` should be one of Debian or Ubuntu release names. You can determine this by running `lsb_release -cs`, if you have `lsb_release` installed.
* We currently build packages for the following OS and RELEASE combinations:
*Debian "Wheezy" (Debian 7)*
*Debian "Jessie" (Debian 8)*
*Debian "Stretch" (Debian 9)*
*Ubuntu Precise Pangolin (Ubuntu 12.04)*
*Ubuntu Trusty Tahr (Ubuntu 14.04)*
*Ubuntu Xenial Xerus (Ubuntu 16.04)*
*Ubuntu Yakkety Yak (Ubuntu 16.10)*
*Ubuntu Zesty Zapus (Ubuntu 17.04)*

* For example, if you are running *Debian 9 "Stretch"*, run:
```console
echo "deb https://pkgs.cossacklabs.com/stable/debian stretch main" | \
  sudo tee /etc/apt/sources.list.d/cossacklabs.list
```
**4. Reload local package database:**
```console
sudo apt-get update
```
**5. Install the package**
```console
sudo apt-get install libhermes-core
```

## Installing for CentOS / RHEL / OEL
> Note, we only build RPM packages for x86_64.

**1. Import the public key used by Cossack Labs to sign packages:**
```
rpm --import https://pkgs.cossacklabs.com/gpg
```
>Note: If you wish to validate key fingerprint, it is: `29CF C579 AD90 8838 3E37 A8FA CE53 BCCA C8FF FACB`.

**2. Create a Yum repository file for Cossack Labs package repository:**
```console
wget -qO - https://pkgs.cossacklabs.com/stable/centos/cossacklabs.repo | \
  sudo tee /etc/yum.repos.d/cossacklabs.repo
```
**3. Install the package:**
```console
sudo yum install libhermes-core
```

## Building Hermes-core 
If you are using other OS or want to have the latest version of Hermes-core, you can build it from sources:

```console
git clone https://github.com/cossacklabs/hermes-core
cd hermes-core
make && sudo make install
```

# Running examples    

> Note: A full set of Hermes-core examples is currently only available for [C](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples/c). For [Python](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/python/hermes_client.py) and [Go](https://github.com/cossacklabs/hermes-core/tree/master/docs/examples/go) there are examples of Client.

First, download and install Hermes-core from the repository: 
```console
git clone https://github.com/cossacklabs/hermes-core
cd hermes-core
make && sudo make install
```

Then make examples: 
```console
make examples
```

You will get set of compiled examples for C, Python and Go. Check tutorials below!

## Running a local example

You can try Hermes-core using a local example that contains all the storage entities Hermes-core needs for correct work.
This local example can be found in `docs/examples/c/mid_hermes_low_level` folder of the repository.

* Before using this local example you need to register some "users" in Hermes.   
To register a user with ID "USER", type this into the command line:
```console
cd docs/examples/c/mid_hermes_low_level
make
mkdir -p ./db/credential_store
../key_gen/key_pair_gen USER.priv ./db/credential_store/$(echo -n USER | base64)
```
* Create first file file.1block:
```console
echo "smth" > file1.block
```
* Add the block `file1.block` with meta "first block in HERMES" to Hermes-core as a USER, using the following command:

```console
./hermes_client_ll add_block USER $(cat USER.priv | base64) file1.block "first block in Hermes"
```
* Now you can see some new files in the Hermes-core storages:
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

* Find the list of all the other commands supported by the example using the following command:
```console
docs/examples/c/mid_hermes_low_level/hermes_client_ll --help
usage: hermes_client_ll <command> <user id> <base64 encoded user private key>  <name of file for proceed> <meta> <for user>.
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

## Checking high-level tutorials
Consider checking full tutorials to understand how to add and update blocks, grant READ and UPDATE access right for users, revoke access rights.

- [C tutorial](https://github.com/cossacklabs/hermes-core/wiki/C-tutorial), where both Hermes and client app are written in C. 
- [Python tutorial](https://github.com/cossacklabs/hermes-core/wiki/Python-tutorial), where Hermes app is C-based, but client code runs on Python. 
- [Go tutorial](https://github.com/cossacklabs/hermes-core/wiki/Go-tutorial), where Hermes app is C-based, but client code runs on Go. 

# Next steps

As your next steps towards exploring Hermes-core, you can:    

- study the [source code](https://github.com/cossacklabs/hermes-core) and the [architectural overview](https://github.com/cossacklabs/hermes-core/wiki/Components),
- find out [how things work](https://github.com/cossacklabs/hermes-core/wiki/Understanding-Hermes),
- read a more in-depth overview of the [examples](https://github.com/cossacklabs/hermes-core/wiki/Usage-examples),
- simply [read all the docs](https://github.com/cossacklabs/hermes-core/wiki).