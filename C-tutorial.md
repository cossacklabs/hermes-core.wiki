# C tutorial for Hermes

In this tutorial we are going to launch storage entities for data, public and encryption keys and will save\delete\edit the data with the help of a Hermes-core console app, as well as grant/revoke access to the data for other users. All this will be carried out cryptographically. 

## Launching the storage entities
The infrastructure of Hermes is divided into 3 parts (you can read more about each entity here and in the paper):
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

With the following command we are creating a folder structure in which the services we are creating will store the data:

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

Here we are using our key generator and tell it to save the private key (to one of the folders we'd created earlier - it will be used as database).

Here we are using our key generator and command it to save a private key in a folder with the name `user1.priv`, and put the public key into the folder that will be assigned to/available to Credential store - `db/credential_store`. The filename will be a user identifier in base64. In our case, it is going to be `user1`.

> Note: It is important that the filename is in the correct base64 format as consequently it will be used  as as user identifier.    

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

Now all the parts of Hermes are working and we can start using the infrastructure - add data, grant/revoke access, edit, etc.    

So now let's install the C client for Hermes:

```
cd docs/examples/c/mid_hermes/client
make
cd -
```

Our client app is ready to be used. Now, this is where the fun begins. 
Let's add some data - for example, let's create a file with simple content:

```
echo "some content" > testfile
```

```
./docs/examples/c/mid_hermes/client/client add_block user1 `cat  user1.priv|base64` "somefile" "first-file"
```

The first 4 parameters for this console client always follow this order:

1. The command `add_block|update_block|delete_block|read_block|grant_read|grant_update|revoke_read|revoke_update|rotate (block add, block update, block_delete, grant read, grant update, deny read,
deny update, rotate) (`ba` is used in the example above).

2. User's identifier (`user1` in the example above).

3. User's private key in the base64 format (`cat  user1.priv|base64` in the example above).

4. The path the file that acts as a block on which all the (Hermes') operations are performed (`somefile` in the example above).

Some commands also have a 5th parameter which accepts the metadata information (`first-file` in the example above).

Now let's try to read this data:
```
./docs/examples/c/mid_hermes/client/client read_block user1 `cat  user1.priv|base64` "somefile"
new content
first-file
```
The command looks the same, it's only that `add_block` was switched for `read_block` and we don't have to set the 5th metadata parameter. In all the following commands we'll most often see the change in the command type and addition/deletion of the 5-th parameter that contains metadata.

So now we're seeing the content and metadata that we'd previously passed. All this data is stored in the folder that was created earlier - `ls ../db/data_store` which will contain a folder 

So now the content and the meta data we transferred before is displayed for us.
All this data is stored as files in the previously created folder `ls ../db/data_store` which will contain a folder with the name that matches the filename of the added file in base64 format - `c29tZWZpbGU=`.
This `ls ../db/data_store/c29tZWZpbGU=` folder will contain 3 files:

```
data
mac
meta
```

To check if your data is truly encrypted, you can display it using:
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
./docs/examples/c/mid_hermes/client/client read_block user1 `cat  user1.priv|base64` "somefile"
new content
first-file
```

Let's now update the data while using the identifier (ID) and the key that belong to another user:
```
./docs/examples/c/mid_hermes/client/client update user2 `cat  user2.priv|base64` "somefile" "first-file"
error: block adding error
```

As a result, we get an error. But now let's perform the update on behalf of the previous user - user1(who was the entity that added the data in the first place):
```
./docs/examples/c/mid_hermes/client/client update_block user1 `cat  user1.priv|base64` "somefile" "first-file"
```

Let's now output (display) the data to make sure it was indeed updated:
```
./docs/examples/c/mid_hermes/client/client read_block user1 `cat  user1.priv|base64` "somefile"
some new content
first-file
```

And let's make sure that user2 has no access to the data:
```
./docs/examples/c/mid_hermes/client/client read_block user2 `cat  user2.priv|base64` "somefile"
error: block getting error
```
As we can see - user2 indeed has no access to the data. But let's now grant READ permission to user2:
```
./docs/examples/c/mid_hermes/client/client grant_read user1 `cat  user1.priv|base64` "somefile" "user2"
```

Here the identifier of `user2` was set as the 5th argument. 

So let's try and read the file using the key belonging to user2:
```
./docs/examples/c/mid_hermes/client/client read_block user2 `cat  user2.priv|base64` "somefile"
some new content
first-file
```

And let's make sure that the user2 still has no permission to edit/update data:
```
./docs/examples/c/mid_hermes/client/client update_block user2 `cat  user2.priv|base64` "somefile" "first-file"
error: block adding error
```

But let's grant that permission now:
```
./docs/examples/c/mid_hermes/client/client grant_update user1 `cat  user1.priv|base64` "somefile" "user2"
```

Let's edit the file, update it and read it:
```
echo "user 2 data" > somefile
```

```
./docs/examples/c/mid_hermes/client/client update_block user2 `cat  user2.priv|base64` "somefile" "first-file"
```

```
./docs/examples/c/mid_hermes/client/client read_block user2 `cat  user2.priv|base64` "somefile"
user 2 data
first-file
```

And now let's add a 3rd user - `user3` just as we did earlier, to be able to grant permissions to this 3rd user using the credentials of `user2`:
```
./docs/examples/c/key_gen/key_pair_gen  user3.priv db/credential_store/`echo -ne user3 | base64`
```

So let's grant the permissions to `user3` using the permissions granted to `user2`:
```
./docs/examples/c/mid_hermes/client/client grant_read user2 `cat  user2.priv|base64` "somefile" "user3"
```

And let's read the data now:
>it is unclear here who reads the data
```
./docs/examples/c/mid_hermes/client/client read_block user3 `cat  user3.priv|base64` "somefile"
user 2 data
first-file
```

Making sure `user3` still has no permission to perform the write command:
```
./docs/examples/c/mid_hermes/client/client update_block user3 `cat  user3.priv|base64` "somefile" "first-file"
error: block adding error
```

Now let's revoke the right to read from `user3` (acting as `user2`):
```
./docs/examples/c/mid_hermes/client/client revoke_read user2 `cat  user2.priv|base64` "somefile" "user3"
```

Trying to perform `read` now as `user3` and getting an error as the result because the permission has been revoked:
```
./docs/examples/c/mid_hermes/client/client read_block user3 `cat  user3.priv|base64` "somefile"
error: block getting error
```

Now let's revoke the permissions from the initial data owner - the `user1`:

```
./docs/examples/c/mid_hermes/client/client revoke_update user2 `cat  user2.priv|base64` "somefile" "user1"
```

Let's check if the revocation of rights was successful:
```
./docs/examples/c/mid_hermes/client/client update_block user1 `cat  user1.priv|base64` "somefile" "first-file"
error: block adding error
```
The attempt to edit (update) the data by `user1` ended with an error, which means that the revocation of rights was successful.

Let's now revoke all rights to the data from the `user1`:
```
./docs/examples/c/mid_hermes/client/client revoke_read user2 `cat  user2.priv|base64` "somefile" "user1"
```

Now it is only the `user2` who has any rights to the data:
```
./docs/examples/c/mid_hermes/client/client read_block user2 `cat  user2.priv|base64` "somefile"
user 2 data
first-file
```

Let's end with deleting the record:
```
./docs/examples/c/mid_hermes/client/client delete_block user2 `cat  user2.priv|base64` "somefile"
```

Checking if the data was deleted:
```
./docs/examples/c/mid_hermes/client/client read_block user2 `cat  user2.priv|base64` "somefile"
error: block getting error
```
The `block getting error` confirms that it's now impossible to get the block as it had been deleted.

## Summary
As you can see, launching the storage entities for data, public and encryption keys for Hermes-core is easy, and the process of granting/revoking permissions (access) to the data between authorised users in Hermes-core is very straightforward and convenient. 

We hope that this tutorial was fun and informative and that you now have gained enough understanding of how the things work with Hermes core - and that now you’ll try using it or [build a Hermes-based app of your own](https://github.com/cossacklabs/hermes-core/wiki/App-building-plan).


The similar tutorial is also available for Python [here](https://github.com/cossacklabs/hermes-core/wiki/Python-tutorial) and [Golang](https://github.com/cossacklabs/hermes-core/wiki/Go-tutorial)
