With certain assumptions ```hermes``` may be called as wrapper around a database, where exact database used does not matter that much. We've designed ```hermes``` to be used in a fashion where different stores (credential store, record set store and key store) can be local, remote, unified or intentionally different architectures. They are passed to ```hermes``` as parameters, and if the implementation fits interface, anything can be used to store ```hermes``` data, including ideas as esoteric as using blockchain as memory for key storage, revocation and validation.

Each of storages have its own interface: see  ```<hermes/hermes_storages.h>``` for main ```storages object``` and: ```<hermes/hermes_credential_store.h>```, ```<hermes/hermes_record_set_store.h>``` and ```<hermes/hermes_access_key_store.h>``` respectively.

For simplicity all storage objects was combined to one ```hermes_storages``` class: ```<hermes/hermes_storages.h>``` witch must store reference for all necessary storages and implement next simpe interface:
```
hermes_credential_store_t* hermes_storages_get_credential_store(hermes_storages_t* storages);
hermes_record_set_store_t* hermes_storages_get_record_set_store(hermes_storages_t* storages);
hermes_access_key_store_t* hermes_storages_get_access_key_store(hermes_storages_t* storages);

```

each of functions return reference for necessary storage object.


