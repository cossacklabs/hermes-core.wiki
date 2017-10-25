The Client for Hermes-core needs to have access to all the 3 Stores (Data store, Credential store, Keystore). The key (token) used by the Client must be present in the Credential store on the Server-side to allow for further operations on documents.

It's also recommended that you take a look at example Clients written in [C](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/c/mid_hermes/client/hermes_client.c), [Python](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/python/hermes_client.py), and [Go](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/go/hermes_client.go) before proceeding with building your own.

## Hermes-core client API interface:

The Client-side component of Hermes-core is called `mid_hermes_t` and is declared in [`<hermes/mid_hermes/mid_hermes.h>`](https://github.com/cossacklabs/hermes-core/blob/master/include/hermes/mid_hermes/mid_hermes.h).

`mid_hermes_t` represents all the Hermes-core's functions as a simple CRUD interface to an abstract remote storage.

## Interface

[`include/hermes/mid_hermes/mid_hermes.h`](https://github.com/cossacklabs/hermes-core/blob/master/include/hermes/mid_hermes/mid_hermes.h):
```c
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
To construct the `mid_hermes_t` instance function `mid_hermes_create`, besides the user ID and the user's private key (sk), three transport instances to Credential store, Data store, and Keystore are also necessary.

A typical process of creation for `mid_hermes_t` instance looks like this:
```c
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
> Note: `CREDENTIAL_STORE_CONNECTION_PARAM`, `KEY_STORE_CONNECTION_PARAM`, `DATA_STORE_CONNECTION_PARAMS` are backend-specific parameters necessary for initialising such connections (in TCP/IP these are IP and PORT plus if you use secure transport with Secure Session, you need to transfer Client's private key, public key to service, etc.).

After a successful creation of `mid_hermes_t` instance, each of the interface methods can be called. Each `mid_hermes_t` interface method represents one of the operations that can be performed by Hermes-core:

### 1. Create block
```c
hermes_status_t mid_hermes_read_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        uint8_t **block, size_t *block_length,
        uint8_t **meta, size_t *meta_length);
```

### 2. Read block
```c
hermes_status_t mid_hermes_read_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        uint8_t **block, size_t *block_length,
        uint8_t **meta, size_t *meta_length);
```

### 3. Update block
```c
hermes_status_t mid_hermes_update_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        const uint8_t *block, const size_t block_length,
        const uint8_t *meta, const size_t meta_length);
```

### 4. Delete block
```c
hermes_status_t mid_hermes_delete_block(
        mid_hermes_t *mid_hermes, 
        const uint8_t *block_id, const size_t block_id_length);
```
### 5. Rotate block
```c
hermes_status_t mid_hermes_rotate_block(
        mid_hermes_t *mid_hermes, 
        const uint8_t *block_id, const size_t block_id_length);
```
### 6. Grant read access
```c
hermes_status_t mid_hermes_grant_read_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```
### 7. Grant update access
```c
hermes_status_t mid_hermes_grant_update_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```
### 8. Deny read access
```c
hermes_status_t mid_hermes_deny_read_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```
### 9. Deny update access
```c
hermes_status_t mid_hermes_deny_update_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```