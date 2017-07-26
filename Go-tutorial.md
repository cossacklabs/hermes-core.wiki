# Go Tutorial for Hermes

In this tutorial, we are going to launch storage entities for data, public and encryption keys and will save\delete\edit the data with the help of a Hermes console app, as well as grant/revoke access to the data for other users. All this will be carried out cryptographically. 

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

Since we've installed Golang in the beginning of this tutorial (as it is one of Themis' dependencies), our client app is ready to be used. Now, this is where the fun begins. 
Let's add some data - for example, let's create a file with simple content:

```
echo "some content" > testfile
```
