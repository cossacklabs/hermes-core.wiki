# Parts

Hermes is split between the two core parts: 
- Backend or Server-side (storage entity), which is outlined in this document,
- Frontend or Client-side (Client), which is outlined in a [separate document](https://github.com/cossacklabs/hermes-core/wiki/Building-app-Client).

### Storage

Storage entity must have 3 separate parts (the parts can be allocated in virtually any way, but active compartmentalisation on the database's side adds an extra layer of security):

1. Credential store,
2. Data store,
3. Keystore.

**Credential store**     
Credential store is a trusted source of user/service public credentials (and possible key/data store public credentials). Users use the Credential store to wrap ACKs for specific users while distributing access control policy for their data. It’s expected that other entities communicate with the Credential store via authenticated channels.

Credential store is used for retrieving public keys by the user identifier (user ID). It can be as simple as a function or a table that maps public keys to user IDs to a fully-blown local certificate authority. 

Hermes does not provide you with Credential store, instead, it suggests integrating with any PKI you've got. In the example that follows on the page below, PKI is a read-only set of keys.

**Data store**          
Data store is the main global storage entity for storing sensitive information. Each recordset (a document that consists of blocks) is stored in an appropriate recordset, which can be represented by the following fields:

1. document ID
2. block ID
3. private metadata
3. MAC
4. data

> NOTE: If the document ID matches the block ID, we assume that such block is a "specific public block".

**Keystore**      
Keystore is used for storing access control keys/tokens (per user and block):

1. block ID - ID of the data block for which the token is designated,
2. user ID - ID of the user for which the token is designated,
3. owner ID - ID of the user who issued the token,
4. key/token type (read or update) - type of the permissions granted with the token,
5. key/token - the actual key/token.

> IMPORTANT: Remember that the role of an "owner" is a conditional and transient one. As long as a user possesses the access rights to some data, he/she is considered to be the "owner" of that data and has the right to re-define any rights to that data he/she previously granted to other users.      
Once this "owner" grants somebody else the UPDATE rights to the data, such "owner" turns into a regular "user" because the new "owner" of the data can revoke the rights from him/her.

Each access control key(token) is stored as a combination of separate tokens: block ID + user ID + token + owner ID. To be able to use the token, a user with the user ID needs his/her private key and a public user key with the owner ID.

### Storage interfaces: 

**Data store** interface is defined in <hermes/data_store/db.h>:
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
    hm_ds_db_insert_block insert_block;
    hm_ds_db_insert_block_with_id insert_block_with_id;
    hm_ds_db_get_block get_block;
    hm_ds_db_update_block update_block;
    hm_ds_db_rem_block rem_block;
}hm_ds_db_t;
```

**Credential store** interface is defined in <hermes/credential_store/bd.h>

```
typedef uint32_t(*hm_cs_db_get_pub_by_id_t)(void *db, const uint8_t *id, const size_t id_length, uint8_t **key, size_t *key_length);

typedef struct hm_cs_db_type {
    void *user_data;
    hm_cs_db_get_pub_by_id_t get_pub;
} hm_cs_db_t;
```

**Keystore (Access token store)** interface is defined in <hermes/key_store/db.h>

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
    hm_ks_db_set_token set_rtoken;
    hm_ks_db_set_token set_wtoken;
    hm_ks_db_get_token get_rtoken;
    hm_ks_db_get_token get_wtoken;
    hm_ks_db_get_indexed_rights get_indexed_rights;
    hm_ks_db_del_token del_rtoken;
    hm_ks_db_del_token del_wtoken;
}hm_ks_db_t;
```