# Python tutorial for Hermes-core

In this tutorial, we are going to launch storage entities for data, public and encryption keys, and will save\delete\edit the data with the help of a Hermes-core console app, as well as grant/revoke access to the data for other users. All this will be carried out cryptographically. 

## Launching the storage entities

The infrastructure of Hermes-core is divided into 3 parts (you can read more about each entity here and in the paper):
- Data store (data storage entity),
- Keystore (storage entity for keys with the help of which the data is encrypted),
- Credential store (storage entity for the users' public keys with the help of which the authentification and authorisation take place).

## Installing the necessary libraries
Let's install the libraries and utilities that we're going to need.
For Debian "stretch" the command will be:
```
sudo apt update && sudo apt install build-essential libssl1.0-dev git clang python3-dev
```

For all other Debian versions, use:
```
sudo apt update && sudo apt install build-essential libssl-dev git clang python3-dev   
```

We need `build-essential` for building binary libraries, `libssl` as backend for [Themis](), `clang` as a compiler, and `python-dev` for our client written in Python.

Now let's install Themis:

```
git clone https://github.com/cossacklabs/themis
cd themis
sudo make install
cd ..
rm -rf themis
```

And build Hermes:
```console
git clone https://github.com/cossacklabs/hermes-core
cd hermes-core
sudo make install
```
The next step is building the keypair generator:
```console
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

So now let's install the Python client for Hermes:
```
sudo apt install python3 virtualenv
virtualenv --python=python3 hermes_env
source hermes_env/bin/activate
cd pyhermes
python setup.py install
cd -
```
Our client app is ready to be used. Now, this is where the fun begins.

 
Let's add some data - for example, let's create a file with simple content:    

```
echo "some content" > testfile
```

```
python docs/examples/python/hermes_client.py --id user1 --sk ../user1.priv --doc testfile --add --meta first-file

added <.testfile> with meta <first-file>
done
```

* `--id user1` - specifying the identifier of the user from which we are executing an operation. This ID will tell Hermes which public key to use in its operations. 
* `--sk ../user1.priv ` - here we're specifying our private key - the user1.priv key, convert it to base64 format and pass as an argument for `sk`.
* `--doc testfile` - indicating where to read our file from.
* `--add` - indicating that it is a command for adding data.
* `--meta first-file` - additional metadata that might be used by the current implementation of the Data store.

Now let's try to read this data:
```
python docs/examples/python/hermes_client.py --id user1 --sk ../user1.priv --doc somefile --read

('some content\n', 'first-file')
done
```
The command remains the same, only `--add` was changed to `--read` and this time we don't have to set the `--meta`. In all the following commandsб the changes will most often touch the change of command type and the `--meta` parameter will be added/deleted.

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
The output will be unprintable because the encrypted data is in binary state and you will not find the traces of the initial data in it. 
Currently, only the person who had added the data can make can make changes to it. 
But let's change the initial file and update it in Hermes-core:
```
echo "some new content" > somefile
```

Let's take another look at what is stored in Hermes-core:
```
python docs/examples/python/hermes_client.py --id user1 --sk ../user1.priv --doc somefile --read

('some content\n', 'first-file')
```

Let's now try updating the data while using the identifier (ID) and the key that belong to a different user:
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --update --meta first-file

Traceback (most recent call last):
  File "hermes_client.py", line 110, in <module>
    mid_hermes.updBlock(args.doc_file_name.encode(), block, args.meta.encode())
hermes.error: MidHermes.delBlock error
```
As a result, we get an error. But now let's perform the update on behalf of the previous user - `user1` (who was the entity that added the data in the first place):

```
python docs/examples/python/hermes_client.py --id user1 --sk ../user1.priv --doc somefile --update --meta first-file

updated <somefile> with meta <first-file>
done
```

Let's now output (display) the data to make sure it was indeed updated:
```
python docs/examples/python/hermes_client.py --id user1 --sk ../user1.priv --doc somefile --read

('some new content\n', 'first-file')
```
And let's make sure that `user2` has no access to the data:
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --read

Traceback (most recent call last):
  File "hermes_client.py", line 110, in <module>
    print(mid_hermes.getBlock(args.doc_file_name.encode()))
hermes.error: MidHermes.getBlock error
```

As we can see - `user2` indeed has no access to the data. But let's now grant READ permission to `user2`:
```
python docs/examples/python/hermes_client.py --id user1 --sk ../user1.priv --doc somefile --grant_read --for_user=user2

granted read access <somefile> for user <user2>
done
```

Here we added a new argument `--for_user=user` to indicate to which user we are granting the access (READ permission in this case). 
So let's try and read the file using the key belonging to `user2`:
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --read

('some new content\n', 'first-file')
```

Making sure that `user2` didn't also receive the UPDATE permissions alongside with READ permissions:
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --update --meta first-file

Traceback (most recent call last):
  File "hermes_client.py", line 110, in <module>
    mid_hermes.updBlock(args.doc_file_name.encode(), block, args.meta.encode())
hermes.error: MidHermes.delBlock error
```
Ok, we got an error so everything is functioning as intended. Now let's grant the permission to UPDATE to `user2`:
```
python docs/examples/python/hermes_client.py --id user1 --sk ../user1.priv --doc somefile --grant_update --for_user=user2

granted update access <somefile> for user <user2>
done
```
Let's now update and read the file:
```
echo "user 2 data" > somefile
```

```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --update --meta first-file

updated <somefile> with meta <first-file>
done
```

```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --read
('user 2 data\n', 'first-file')
done
```

Let's now add `user3` just as we did before with `user2` to be able to grant permissions from `user2` to `user3`:

```
cd ..
../docs/examples/c/key_gen/key_pair_gen  user3.priv db/credential_store/`echo -ne user3 | base64`
cd -
```

Granting access/permissions now from `user2` to `user3`:
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --grant_read --for_user=user3

granted read access <somefile> for user <user3>
done
```

Let's try to read the data now as the `user3`:
```
python docs/examples/python/hermes_client.py --id user3 --sk ../user3.priv --doc somefile --read

('user 2 data\n', 'first-file')
done
```

Making sure that `user3` has no permission to perform UPDATE on the data just yet:
```
python docs/examples/python/hermes_client.py --id user3 --sk ../user3.priv --doc somefile --update --meta first-file

Traceback (most recent call last):
  File "hermes_client.py", line 110, in <module>
    mid_hermes.updBlock(args.doc_file_name.encode(), block, args.meta.encode())
hermes.error: MidHermes.delBlock error
```

Let's also revoke the read access from `user3`:
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --revoke_read --for_user=user3
revoked read access <somefile> for user <user3>
done
```
Attempting to read the data now as `user3` will predictably lead to an error:
```
python docs/examples/python/hermes_client.py --id user3 --sk ../user3.priv --doc somefile --read

Traceback (most recent call last):
  File "hermes_client.py", line 110, in <module>
    print(mid_hermes.getBlock(args.doc_file_name.encode()))
hermes.error: MidHermes.getBlock error
```

Let's now have some fun and revoke access to the data from both `user3` *and* `user1`:
*revoking access from `user3`*     

```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --revoke_read --for_user=user3

revoked read access <somefile> for user <user3>
done
```

*revoking access from `user1`, the initial data owner*
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --revoke_read --for_user=user1

revoked read access <somefile> for user <user1>
done
```

Now only the `user2` has the right to READ/UPDATE/etc. the data:
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --read

('user 2 data\n', 'first-file')
done
```

Let's elegantly finish this transfer of rights to the data by deleting the record altogether:
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --delete

deleted <somefile>
done
```

And now let's make sure that the data now is indeed gone - if it is, we'll see an errorwhile trying to read it as `user2` (or any other user from this tutorial, for that matter):    
```
python docs/examples/python/hermes_client.py --id user2 --sk ../user2.priv --doc somefile --read

Traceback (most recent call last):
  File "hermes_client.py", line 110, in <module>
    print(mid_hermes.getBlock(args.doc_file_name.encode()))
hermes.error: MidHermes.getBlock error    
```


So the data is gone, deleted by `user2` who gained all the permissions.

### Summary
As you can see, launching the storage entities for data, public and encryption keys for Hermes-core is easy, and the process of granting/revoking permissions (access) to the data between authorised users in Hermes-core is very straightforward and convenient. 

We hope that this tutorial was fun and informative and that you now have gained enough understanding of how the things work with Hermes core - and that now you’ll try using it or [build a Hermes-based app of your own](https://github.com/cossacklabs/hermes-core/wiki/App-building-plan).

Similar tutorials are also available for the [C language](https://github.com/cossacklabs/hermes-core/wiki/C-tutorial/) and [Golang](https://github.com/cossacklabs/hermes-core/wiki/Go-tutorial).





