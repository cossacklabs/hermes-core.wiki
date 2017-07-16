# How to build Hermes-based client-server app

## Intro

for now hermes-core include examples on C, Python and Go. Main Hermes application architecture require four main system components:
1. Credential Store
2. Data Store
3. Credential Store
4. Client 

Moreover, for security reasons all system components need to be physically distributed (placed on different computers).

## Architecture and design
As an abstract framework, Hermes not include any communication and storage components, only interfaces. communication and storage must be realized before using Hermes.

### communication
There is only one requirement to hermes components communications - security. For this reason Hermes have, a built in wrapper, that create Themis secure session communication channel under abstract transport, that need to be realized by user. Transport can be realized by any available mechanism and must implement next interface (`include/hermes/rpc/transport.h`):
```

typedef uint32_t(*hm_rpc_transport_send_t)(void *transport, const uint8_t *buffer, const size_t buffer_length);

typedef uint32_t(*hm_rpc_transport_recv_t)(void *transport, uint8_t *buffer, size_t buffer_length);

typedef uint32_t(*hm_rpc_transport_get_remote_id_t)(void *transport, uint8_t **id, size_t *id_length);

typedef struct hm_rpc_transport_type {
    hm_rpc_transport_send_t send;
    hm_rpc_transport_recv_t recv;
    hm_rpc_transport_get_remote_id_t get_remote_id;
    void *user_data;
} hm_rpc_transport_t;
```
simple TCP/IP socket transport realization can be found in examples `docs/examples/c/mid_hermes/common/transport.h` `docs/examples/c/mid_hermes/common/transport.c`

To check transport interfaces for Python and Go see appropriate examples (`docs/examples/python/hermes_client.py` and `docs/examples/go/hermes_client.py`)

### data store
hermes have not any requirements for data store data base. Data base need to implement next interface(`include/hermes/data_store/db.h`):
```
typedef uint32_t(*hm_ds_db_insert_block)(
        void* db, const uint8_t* block, const size_t block_length,
        const uint8_t* meta, const size_t meta_length,
        const uint8_t* mac, const size_t mac_length,
        uint8_t** id, size_t* id_length);
typedef uint32_t(*hm_ds_db_insert_block_with_id)(
        void* db, const uint8_t* id, const size_t id_length,
        const uint8_t* block, const size_t block_length,
        const uint8_t* meta, const size_t meta_length,
        const uint8_t* mac, const size_t mac_length);
typedef uint32_t(*hm_ds_db_get_block)(
        void* db, const uint8_t* id, const size_t id_length,
        uint8_t** block, size_t*  block_length,
        uint8_t** meta, size_t*  meta_length);
typedef uint32_t(*hm_ds_db_update_block)(
        void* db, const uint8_t* id, const size_t id_length,
        const uint8_t* block, const size_t block_length,
        const uint8_t* meta, const size_t meta_length,
        const uint8_t* mac, const size_t mac_length,
        const uint8_t* old_mac, const size_t old_mac_length);
typedef uint32_t(*hm_ds_db_rem_block)(
        void* db, const uint8_t* id, const size_t id_length,
        const uint8_t* old_mac, const size_t old_mac_length);

typedef struct hm_ds_db_type{
    void* user_data;
    //insert block to data store. Will return id of added block
    hm_ds_db_insert_block insert_block; 
    //insert block to data store with predefined id. if block with provided id is already present in data store error will return
    hm_ds_db_insert_block_with_id insert_block_with_id;
    //read block from data store
    hm_ds_db_get_block get_block;
    //update block in data store 
    hm_ds_db_update_block update_block;
    //delete block from data store
    hm_ds_db_rem_block rem_block;
}hm_ds_db_t;
```

simple file system based data storage realization can be found in examples `docs/examples/c/mid_hermes/data_storage_service/db.h` `docs/examples/c/mid_hermes/data_storage_service/db.c`

To check data store storage interfaces for Python and Go see appropriate examples (`docs/examples/python/data_store.py` and `docs/examples/go/data_store.py`)

### credential store
hermes have not any requirements for credential storage data base. Data base need to implement next interface(`include/hermes/credential_store/db.h`):
```

typedef uint32_t(*hm_cs_db_get_pub_by_id_t)(void *db, const uint8_t *id, const size_t id_length, uint8_t **key, size_t *key_length);

typedef struct hm_cs_db_type {
    void *user_data;
    // get public key by provided user id
    hm_cs_db_get_pub_by_id_t get_pub;
} hm_cs_db_t;

```

simple file system based credential storage realization can be found in examples `docs/examples/c/mid_hermes/credential_storage_service/db.h` `docs/examples/c/mid_hermes/credential_storage_service/db.c`

To check credential store storage interfaces for Python and Go see appropriate examples (`docs/examples/python/credential_store.py` and `docs/examples/go/credential_store.py`)

### key store
hermes have not any requirements for key storage data base. Data base need to implement next interface(`include/hermes/key_store/db.h`):
```
typedef uint32_t(*hm_ks_db_set_token)(
        void* db, const uint8_t* block_id, const size_t block_id_length,
        const uint8_t* user_id, const size_t user_id_length,
        const uint8_t* owner_id, const size_t owner_id_length,
        const uint8_t* read_token, const size_t read_token_length);
typedef uint32_t(*hm_ks_db_get_token)(
        void* db, const uint8_t* block_id, const size_t block_id_length,
        const uint8_t* user_id, const size_t user_id_length,
        uint8_t** write_token, size_t* write_token_id_length,
        uint8_t** owner_id, size_t* owner_id_length);
typedef uint32_t(*hm_ks_db_del_token)(
        void* db, const uint8_t* block_id, const size_t block_id_length,
        const uint8_t* user_id, const size_t user_id_length,
        const uint8_t* owner_id, const size_t owner_id_length);
typedef uint32_t(*hm_ks_db_get_indexed_rights)(
        void* db, const uint8_t* block_id, const size_t block_id_length,
        const size_t index, uint8_t** user_id,
        size_t* user_id_length, uint32_t* rights_mask);

typedef struct hm_ks_db_type{
    void* user_data;
    // set read token
    hm_ks_db_set_token set_rtoken;
    // set update token
    hm_ks_db_set_token set_wtoken;
    // get read token
    hm_ks_db_get_token get_rtoken;
    // get update token
    hm_ks_db_get_token get_wtoken;
    // return user id and user rights mask ("r" or "w") with shift by index 
    hm_ks_db_get_indexed_rights get_indexed_rights;
    // delete read token
    hm_ks_db_del_token del_rtoken;
    // delete update token
    hm_ks_db_del_token del_wtoken;
}hm_ks_db_t;
```

simple file system based key storage realization can be found in examples `docs/examples/c/mid_hermes/key_storage_service/db.h` `docs/examples/c/mid_hermes/key_storage_service/db.c`

To check key store storage interfaces for Python and Go see appropriate examples (`docs/examples/python/key_store.py` and `docs/examples/go/key_store.py`)

## Step by step
after implementation all necessary interfaces all Hermes components may be created by:

### credential store, data store, key store
use appropriate service helper (`include/hermes/credential_store/service.h` or `include/hermes/data_store/service.h` or `include/hermes/key_store/service.h`), like:
```
hm_credential_store_service_t* service = hm_credential_store_service_create(transport, db);
```
`service` helper is realized an infinite loop of command execution. To more efficient implementation each service, need to be created in separate thread. 
Default data/credential/key store thread implementation may look like:
```
void* data_store(void* arg){
  //create previously implemented transport instance (implement include/hermes/rpc/transport.h)
  hm_rpc_transport_t* client_transport=transport_create((int64_t)arg);
  if(!client_transport){
    //transport creation error
    return NULL;
  }
  //create previously implemented store instance (implement include/hermes/data_store/db.h)
  hm_ds_db_t* db=db_create();
  if(!db){
    //data base creation error
    return NULL;
  }
  //create service instance
  hm_data_store_service_t* service=hm_data_store_service_create(client_transport, db);
  if(!service){
    // service instance creation error
    transport_destroy(&client_transport);
    return NULL;
  }
  //start service loop
  hm_data_store_service_start(service);
  //service loop exited (by default by pressing Ctrl+C)
  //destroy service instance
  hm_data_store_service_destroy(&service);
  //destroy transport instance
  transport_destroy(&client_transport);
  return NULL;
}
```  

### client
main hermes componennt for client creation is `mid_hermes_t` with next interface (`include/hermes/mid_hermes/mid_hermes.h`):
```
typedef struct mid_hermes_type mid_hermes_t;

mid_hermes_t *mid_hermes_create(
        const uint8_t *user_id, const size_t user_id_length,
        const uint8_t *private_key, const size_t private_key_length,
        hm_rpc_transport_t *key_store_transport,
        hm_rpc_transport_t *data_store_transport,
        hm_rpc_transport_t *credential_store_transport);

hermes_status_t mid_hermes_destroy(mid_hermes_t **mh);

hermes_status_t mid_hermes_create_block(
        mid_hermes_t *mid_hermes,
        uint8_t **id, size_t *id_length,
        const uint8_t *block, const size_t block_length,
        const uint8_t *meta, const size_t meta_length);

hermes_status_t mid_hermes_read_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        uint8_t **block, size_t *block_length,
        uint8_t **meta, size_t *meta_length);

hermes_status_t mid_hermes_update_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        const uint8_t *block, const size_t block_length,
        const uint8_t *meta, const size_t meta_length);

hermes_status_t mid_hermes_delete_block(
        mid_hermes_t *mid_hermes, const uint8_t *block_id, const size_t block_id_length);

hermes_status_t mid_hermes_rotate_block(
        mid_hermes_t *mid_hermes, const uint8_t *block_id, const size_t block_id_length);

hermes_status_t mid_hermes_grant_read_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);

hermes_status_t mid_hermes_grant_update_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);

hermes_status_t mid_hermes_deny_read_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);

hermes_status_t mid_hermes_deny_update_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```
To construct `mid_hermes_t` instance function `mid_hermes_create` except user id and user private key (sk) need three transport instances to credential, data and key store respectively.

Typical `mid_hermes_t` instance creation looks like:
```
  hm_rpc_transport_t* cs_transport=server_connect(CREDENTIAL_STORE_CONNECTION_PARAMS);
  hm_rpc_transport_t* ks_transport=server_connect(KEY_STORE_CONNECTION_PARAMS);
  hm_rpc_transport_t* ds_transport=server_connect(DATA_STORE_CONNECTION_PARAMS);
  mid_hermes_t* mh=NULL;
  if(!cs_transport
     || !ds_transport
     || !ks_transport
     || !(mh=mid_hermes_create(id, id_length, sk, sk_length, ks_transport, ds_transport, cs_transport))){
    transport_destroy(&cs_transport);
    transport_destroy(&ds_transport);
    transport_destroy(&ks_transport);
    return FAIL;
  }
  // mid_hermes_t created successfully
```
> CREDENTIAL_STORE_CONNECTION_PARAM, KEY_STORE_CONNECTION_PARAM, DARA_STORE_CONNECTION_PARAMS - backend specific parameters necessary for such connections initialization (in TCP/IP case these are IP and PORT).

After successfully creating `mid_hermes_t` instance each of interface method can be called. Each `mid_hermes_t` interface method represent one of hermes operation:

1. create block
```
hermes_status_t mid_hermes_read_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        uint8_t **block, size_t *block_length,
        uint8_t **meta, size_t *meta_length);
```

2. read block
```
hermes_status_t mid_hermes_read_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        uint8_t **block, size_t *block_length,
        uint8_t **meta, size_t *meta_length);
```

3. update block
```
hermes_status_t mid_hermes_update_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        const uint8_t *block, const size_t block_length,
        const uint8_t *meta, const size_t meta_length);
```

4. delete block
```
hermes_status_t mid_hermes_delete_block(
        mid_hermes_t *mid_hermes, 
        const uint8_t *block_id, const size_t block_id_length);
```
5. rotate block
```
hermes_status_t mid_hermes_rotate_block(
        mid_hermes_t *mid_hermes, 
        const uint8_t *block_id, const size_t block_id_length);
```
6. grant read access
```
hermes_status_t mid_hermes_grant_read_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```
7. grant update access
```
hermes_status_t mid_hermes_grant_update_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```
8. deny read access
```
hermes_status_t mid_hermes_deny_read_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```
9. deny update access
```
hermes_status_t mid_hermes_deny_update_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```

