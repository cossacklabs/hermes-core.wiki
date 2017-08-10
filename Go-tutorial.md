# Go tutorial for Hermes-core

In this tutorial, we are going to launch storage entities for data, public and encryption keys, and will save\delete\edit the data with the help of a Hermes-co console app, as well as grant/revoke access to the data for other users. All this will be carried out cryptographically.  

## Launching the storage entities

The infrastructure of Hermes-core is divided into 3 parts (you can read more about each entity here and in the paper):
- Data store (data storage entity),
- Keystore (storage entity for keys with the help of which the data is encrypted),
- Credential store (storage entity for the users' public keys with the help of which the authentification and authorisation take place).

## Installing the necessary libraries
Let's install the libraries and utilities that we're going to need.
For Debian "stretch" the command will be:
```
sudo apt update && sudo apt install build-essential libssl1.0-dev git clang
```

For all other Debian versions, use:
```
sudo apt update && sudo apt install build-essential libssl-dev git clang   
```

We need `build-essential` for building binary libraries, `libssl` as backend for [Themis](), and `clang` as a compiler.

Now let's install Themis:

```
git clone https://github.com/cossacklabs/themis
cd themis
sudo make install
cd ..
rm -rf themis
```

And build Hermes:
```
git clone https://github.com/cossacklabs/hermes-core
cd hermes-core
sudo make install
```
The next step is building the keypair generator:
```
cd docs/examples/c/key_gen
make
cd -
```

## Building all the services necessary for the Hermes infrastructure

### Credential store

```
cd docs/examples/c/mid_hermes/credential_store_service
make
cd -
```

### Data store

```
cd docs/examples/c/mid_hermes/data_store_service
make
cd -
```

### Keystore

```
# build key store service
cd docs/examples/c/mid_hermes/key_store_service
make
cd -
```

## Creating folder structure for the services

With the following command, we are creating a folder structure in which the services we are creating will store the data:

```
# create folder structure
mkdir -p db/credential_store
mkdir -p db/key_store
mkdir -p db/data_store
```

## Generating keys for users

User 1

```
./docs/examples/c/key_gen/key_pair_gen  user1.priv db/credential_store/`echo -ne user1 | base64`
```

Here we are using our key generator and command it to save a private key in a folder with the name `user1.priv`, and put the public key into the folder that will be assigned to/available to Credential store - `db/credential_store`. The filename will be a user identifier in base64. In our case, it is going to be `user1`.

> Note: It is important that the filename is in the correct base64 format as consequently it will be used as user identifier.    

Now let's create another user with `user2` identifier:


```
./docs/examples/c/key_gen/key_pair_gen  user2.priv db/credential_store/`echo -ne user2 | base64`
```

Now we need to launch all the necessary services that we have built. They can all be launched in separate console tabs:

Credential store
```
./docs/examples/c/mid_hermes/credential_store_service/cs
```

Keystore 
```
./docs/examples/c/mid_hermes/key_store_service/ks
```

Data store
```
./docs/examples/c/mid_hermes/data_store_service/ds
```

Now all the parts of Hermes-core are working and we can start using the infrastructure - add data, grant/revoke access, edit, etc.

Since we've installed Golang in the beginning of this tutorial (as it is one of Themis' dependencies), our client app is ready to be used. Now, this is where the fun begins.    

Let's add some data - for example, let's create a file with simple content:

```
echo "some content" > testfile
```

```
go run docs/examples/go/hermes_client.go -command=add_block -doc somefile -id=user1 -private_key=`cat user1.priv | base64` -meta="some meta data"
success
```

- `-command=add_block` - is the command that is executed. This parameter also accepts the following command types:
`add_block`, `read_block`, `update_block`, `delete_block`, `grant_read_access`, `grant_update_access`, `revoke_read_access`, `revoke_update_access`).
    
- `doc somefile` - path to the file that will be read and adde to Hermes.
- `id=user1` - identifier of the user on behalf of which the command will be executed.
- `-private_key=cat user1.priv | base64` - passing the private key of the user on behalf of which the command is executed. The key is in `base64` format.   
- `-meta="some meta data"` - metadata for this block. This parameter is only used when something is added or changed in the data block.

Now let's try to read this data:
```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user1 -private_key=`cat user1.priv | base64` -meta="some meta data"
some content

some meta data
success
```
The command remains the same, only `add_block` was changed to `read_block` and this time we don't have to set the `meta` parameter. In all the following commands the changes will most often touch the change of command type and the `--meta` parameter will be added/deleted.

So now the content and the meta data we transferred before is displayed for us.
All this data is stored as files in the previously created folder `ls ../db/data_store` which will contain a folder with the name that matches the filename of the added file in base64 format - `c29tZWZpbGU=`.
This `ls ../db/data_store/c29tZWZpbGU=` folder will contain 3 files:

```
data
mac
meta
```
To make sure that your data is truly encrypted, you can display it using:
```
cat ../db/data_store/c29tZWZpbGU=/data
```
The output will be unprintable because the encrypted data is in binary state and you will not find the traces of initial data in it. 
Currently, only the person who added the data can make can make changes to it. 
But let's change the initial file and update it in Hermes:

```
echo "some new content" > somefile
```

Let's take another look at what is stored in Hermes:
```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user1 -private_key=`cat user1.priv | base64` -meta="some meta data"
some content

some meta data
success
```
Let's now try updating the data while using the identifier (ID) and the key that belong to a different user:    
```
go run docs/examples/go/hermes_client.go -command=update_block -doc somefile -id=user2 -private_key=`cat user2.priv | base64` -meta "some user2 meta"
panic: MidHermes update block error
```

As a result, we get an error. But now let's perform the update on behalf of the previous user - user1 (who was the entity that added the data in the first place):
```
go run docs/examples/go/hermes_client.go -command=update_block -doc somefile -id=user1 -private_key=`cat user1.priv | base64` -meta="some new meta data"
success
```

Let's now output (display) the data to make sure it was indeed updated:
```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user1 -private_key=`cat user1.priv | base64`  
some new content

some new meta data
success
```

And let's make sure that user2 has no access to the data:
```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user2 -private_key=`cat user2.priv | base64`
panic: MidHermes read block error
```

As we can see - user2 indeed has no access to the data. But let's now grant READ permission to user2:
```
go run docs/examples/go/hermes_client.go -command=grant_read_access -doc somefile -id=user1 -private_key=`cat user1.priv | base64` -for_user=user2
success
```
Here we added a new argument `-for_user=user` to indicate to which user we are granting the access (READ permission in this instance).
So let's try and read the file using the key belonging to user2:
```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user2 -private_key=`cat user2.priv | base64`
some new content

some new meta data
success
```

Making sure that user2 didn't also receive UPDATE permissions alongside with READ permissions:
```
go run docs/examples/go/hermes_client.go -command=update_block -doc somefile -id=user2 -private_key=`cat user2.priv | base64` -meta "some user2 meta"
panic: MidHermes update block error
```
Ok, we got an error so everything is functioning as intended. Now let's grant the permission to update to user2:
```
go run docs/examples/go/hermes_client.go -command=grant_update_access -doc somefile -id=user1 -private_key=`cat user1.priv | base64` -for_user=user2
success
```

Let's now update and read the file:
```
echo "user 2 data" > somefile
```

```
go run docs/examples/go/hermes_client.go -command=update_block -doc somefile -id=user2 -private_key=`cat user2.priv | base64` -meta "some user2 meta"
success
```

```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user2 -private_key=`cat user2.priv | base64`
user 2 data

some user2 meta
success
```

Let's now add user3 just as we did before with user2 to be able to grant permissions from user2 to user3:
```
./docs/examples/c/key_gen/key_pair_gen  user3.priv db/credential_store/`echo -ne user3 | base64`
```

Granting access/permissions now from user2 to user3:
```
go run docs/examples/go/hermes_client.go -command=grant_read_access -doc somefile -id=user2 -private_key=`cat user2.priv | base64` -for_user=user3
success
```

Let's try to read the data now as the user3:
```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user3 -private_key=`cat user3.priv | base64`
user 2 data

some user2 meta
success
```

Making sure that user3 has no permission to perform UPDATE on the data just yet:
```
go run docs/examples/go/hermes_client.go -command=update_block -doc somefile -id=user3 -private_key=`cat user3.priv | base64` -meta "some user2 meta"
panic: MidHermes update block error
```

Let's also revoke the READ access from user3:
```
go run docs/examples/go/hermes_client.go -command=revoke_read_access -doc somefile -id=user2 -private_key=`cat user2.priv | base64` -for_user=user3
success
```
Attempting to read the data now as user3 will predictably lead to an error:
```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user3 -private_key=`cat user3.priv | base64`
panic: MidHermes read block error
```
Let's now (acting as user2) revoke UPDATE access from the initial data "owner" - user1:     
```
go run docs/examples/go/hermes_client.go -command=revoke_update_access -doc somefile -id=user2 -private_key=`cat user2.priv | base64` -for_user=user1
success
```

Checking in:
```
go run docs/examples/go/hermes_client.go -command=update_block -doc somefile -id=user1 -private_key=`cat user1.priv | base64` -meta "some user2 meta"
panic: MidHermes update block error
```

Let's now revoke all access rights from user1:
```
go run docs/examples/go/hermes_client.go -command=revoke_read_access -doc somefile -id=user2 -private_key=`cat user2.priv | base64` -for_user=user1
success
```

Now user2 is the only entity that has READ permissions:
```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user2 -private_key=`cat user2.priv | base64`user 2 data

some user2 meta
success
```

Let's elegantly finish this transfer of rights to the data by deleting the record altogether:
```
go run docs/examples/go/hermes_client.go -command=delete_block -doc somefile -id=user2 -private_key=`cat user2.priv | base64`
success
```

And let's make sure that the data now is indeed gone - if it is, we'll see an error:  
```
go run docs/examples/go/hermes_client.go -command=read_block -doc somefile -id=user2 -private_key=`cat user2.priv | base64`
panic: MidHermes read block error
```

So the data is gone, deleted by user2 who gained all the permissions.

### Summary

As you can see, launching the storage entities for data, public and encryption keys for Hermes-core is easy, and the process of granting/revoking permissions (access) to the data between authorised users in Hermes-core is very straightforward and convenient. 

We hope that this tutorial was fun and informative and that you now have gained enough understanding of how the things work with Hermes core - and that now you’ll try using it or [build a Hermes-based app of your own](https://github.com/cossacklabs/hermes-core/wiki/App-building-plan).


The similar tutorial is also available for the C language [here](https://github.com/cossacklabs/hermes-core/wiki/C-tutorial/) and [Python](https://github.com/cossacklabs/hermes-core/wiki/Python-tutorial).














