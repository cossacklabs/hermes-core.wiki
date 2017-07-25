# Components

Hermes is split between two core components: 
- backend or server-side (storage entity), which is outlined in this document
- frontend or client-side (client), which is outlined in [separate document](Hermes-client)

### Storage

Storage entity must have 3 separate parts (the parts can be allocated in virtually any way, but active compartmentalisation on the database's side adds an extra layer of security):

1. Credential store,
2. Data store,
3. Keystore.

**Credential store**
Credential store is a trusted source of user/service public credentials (and possible key/data store public credentials). Users use the Credential store to wrap ACKs for specific users while distributing access control policy for their data. It’s expected that other entities communicate with the credential store via authenticated channels.

Credential store is used for retrieving public keys by the user identifier. It can be as simple as a function or a table that maps public keys to user IDs to a fully-blown local certificate authority. 

Hermes does not provide you with Credential store, instead, it suggests integration with any PKI you've got. In the following example, PKI is a read-only set of keys.

**Data store**
Data store is the main storage entity for sensitive information. Each record (e.g. document/block) is stored in an appropriate recordset, which can be represented by the following fields:

1. document ID
2. block ID
3. private metadata
3. MAC
4. data

> NOTE: If the document ID matches the block ID, we assume that such block is a "specific public block"

**Keystore**      
Keystore is used for storing access control keys/tokens (per user and block):

1. block ID - ID of the data block for which the token is designated,
2. user ID - ID of the user for which the token is designated,
3. owner ID - ID of the user who issued the token,
4. key/token type (read or update) - type of the permissions granted with the token,
5. key/token - the actual key/token.

каждый токен хранится как {block-id - id блока для которого токен, user_id - id юзера для которого токен, token - сам токен, owner_id - id пользователя который выдал токен}. Чтобы токеном воспользоваться, пользователю с user_id нужен его приватный ключ и публичный ключ пользователя с owner_id

> IMPORTANT: Remember that the role of an "owner" is a conditional and transient one. As long as a user possesses the access rights to some data, he/she is considered to be the "owner" of that data and has the right to re-define any rights to that data he/she previously granted to other users. 
Once this "owner" grants somebody else the UPDATE rights to the data, such "owner" turns into a regular "user" because the new "owner" of the data can revoke the rights from him/her.

Each access control key(token) is stored as a combination of separate tokens: block ID + user ID + token + owner ID. To be able to use the token, a user with the user ID needs his/her private key and a public user key with the owner ID.

### Storage interfaces: 

**Record set** interface is defined in <hermes/docs_db_interface.h>:
```
docs_db_t* docs_db_create(const char* endpoint, const char* db_name);
db_status_t docs_db_destroy(docs_db_t* db);

db_status_t docs_db_get_docs(docs_db_t* db, buffer_t* buffer);

db_status_t docs_db_get(docs_db_t* db, const char* id, char** doc);
db_status_t docs_db_get_data(docs_db_t* db, const char* id, char** doc);
db_status_t docs_db_update(docs_db_t* db, const char* user_id, const char* new_doc_json, const uint8_t* mac, const char* doc_id, const uint8_t* old_mac);
db_status_t docs_db_add(docs_db_t* db, const char* user_id, const char* new_doc_json, const uint8_t* mac, const uint8_t* read_token, const size_t read_token_length, const uint8_t* update_token, const size_t update_token_length, const uint8_t* public_key, const size_t public_key_length, char** new_id);
db_status_t docs_db_add_access(docs_db_t* db, const char* user_id, const char* doc_id, const uint8_t* mac, const char* new_user_name, const uint8_t* read_token, const size_t read_token_length, const uint8_t* update_token, const size_t update_token_length, const uint8_t* public_key, const size_t public_key_length);
db_status_t docs_db_rm_access(docs_db_t* db, const char* user_id, const char* doc_id, const uint8_t* mac, const char* new_user_name);
db_status_t docs_db_delete(docs_db_t* db, const char* id, const uint8_t* update_token);

db_status_t docs_db_add_block(docs_db_t* db, const char* doc_id, const char* name, const uint8_t* new_block, const size_t new_block_length, const uint8_t* mac, int is_private);
db_status_t docs_db_delete_block(docs_db_t* db, const char* doc_id, const char* block_id, const uint8_t* update_token, int is_private);
db_status_t docs_db_update_block(docs_db_t* db, const char* doc_id, const char* block_id, const uint8_t* new_block, const size_t new_block_length, const uint8_t* old_update_token, const uint8_t* new_update_token, int is_private);
db_status_t docs_db_get_block(docs_db_t* db,  const char* block_id, const char* doc_id, uint8_t** block, size_t* block_length, int is_private);
```

**Credential store** interface is defined in <hermes/users_db_interface.h>

```
users_db_t* users_db_create(const char* endpoint, const char* db_name);
db_status_t users_db_destroy(users_db_t* db);

db_status_t users_db_get_pub_key(users_db_t* db, const char* user_id, buffer_t* res);
```

**Access token store** interface is defined in <hermes/key_db_interface>

```
keys_db_t* keys_db_create(const char* endpoint, const char* db_name);
db_status_t keys_db_destroy(keys_db_t* db);

db_status_t keys_db_get_key(keys_db_t* db, const char* doc_id, const char* user_id, uint8_t** key, size_t* key_length, uint8_t** owner_pub_key, size_t* owner_pub_key_length, int is_update);
db_status_t keys_db_add_key(keys_db_t* db, const char* doc_id, const char* user_id, const uint8_t* key, const size_t key_length, const uint8_t* owner_pub_key, const size_t owner_pub_key_length, int is_update);
db_status_t keys_db_del_key(keys_db_t* db, const char* doc_id, const char* user_id, int is_update);
```