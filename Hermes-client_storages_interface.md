With certain assumptions ```hermes``` may be called as wrapper to some database.
But what kind of database will be used with ```hermes``` is no matter.
To use any of database as frontend of ```hermes``` it must support necessary interfaces.

Because ```hermes``` logical architecture as a backent will be used 3(three) different storages:

1. ```credential store``` - key-value store to associate registered user identifiers (names) with it public keys.
2. ```record set``` - store main data: documents and blocks, meta data for them etc.
3. ```key store``` - store data about access  rights for users to documents.

Each of storages have its own interface: see  ```<hermes/hermes_storages.h>``` for main ```storages object``` and: ```<hermes/hermes_credential_store.h>```, ```<hermes/hermes_record_set_store.h>``` and ```<hermes/hermes_access_key_store.h>``` respectively.

For simplicity all storage objects was combined to one ```hermes_storages``` class: ```<hermes/hermes_storages.h>``` witch must store reference for all necessary storages and implement next simpe interface:
```
hermes_credential_store_t* hermes_storages_get_credential_store(hermes_storages_t* storages);
hermes_record_set_store_t* hermes_storages_get_record_set_store(hermes_storages_t* storages);
hermes_access_key_store_t* hermes_storages_get_access_key_store(hermes_storages_t* storages);

```

each of functions return reference for necessary storage object.
