# Hermes model

Hermes acts as a database wrapper, which stores data securely, with certain specific workflow in mind. 

Hermes models data sets as 'documents':

> **A document** is a set of blocks, some of which are 'public', some are 'protected' or 'private' (naming might still fluctuate across Hermes source), and have shared public ID. 

According to this logic, JSON document, a row in RDBMS, a file folder, or any set of data blocks can be considered Hermes document. Right now, blocks are considered to be binary data, yet they can be virtually anything - binaries, strings, blobs.

If the block is private, it is: 
- encrypted with a unique random key
- the key itself is encrypted within Hermes access structure, which is used to implement access control cryptographically.

By default, owner (holder of a key, who wrote the data via Hermes) is the only one who has rights to read and update it. 

Public blocks are stored in plain form. By default, they inherit permissions from the document, but update permissions of public blocks can be changed individually.

> NOTE: in current Hermes implementation document has one specific block, which contains all metadata and has same permissions as the document itself.

# Architecture

Hermes is split between two core components: 
- backend (storage), outlined in this document
- frontend (client), outlined in [separate document](Hermes-client)

### Storage

Storage must have 3 separate parts (they can be allocated virtually in any way, but active compartmentation on database side adds extra layer of security):

1. credential store
2. record set
3. access tokens storage

**Credential store** is used to retrieve public keys by user identifier. It can be as simple as a function or a table that maps public keys to user ids to fully-blown local certificate authority. 

Hermes does not provide you with Credential Store, instead it suggests integration with any PKI you've got. In this example, PKI is read-only set of keys.

**Record set** is main data storage. Each record (document) in this record_set can be represented by the following fields:

1. document id
2. block id
3. private metadata
3. MAC
4. data

> NOTE: if document id is equal to block id, we assume that block is "specific public block"

**Access tokens store** is used to store cryptographic access tokens (per user and block):

1. block id
2. user id
3. owner id 
4. token type (read or update)
5. token

> NOTE: Mind that user and owner are stored separately. Owner has the right to re-define any rights he previously granted to other users. 


### Storage interfaces: 

**record set** interface is defined in <hermes/docs_db_interface.h>:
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

**credential storage** interface is defined in <hermes/users_db_interface.h>

```
users_db_t* users_db_create(const char* endpoint, const char* db_name);
db_status_t users_db_destroy(users_db_t* db);

db_status_t users_db_get_pub_key(users_db_t* db, const char* user_id, buffer_t* res);
```

**access tokens storage** interface is defined in <hermes/key_db_interface>

```
keys_db_t* keys_db_create(const char* endpoint, const char* db_name);
db_status_t keys_db_destroy(keys_db_t* db);

db_status_t keys_db_get_key(keys_db_t* db, const char* doc_id, const char* user_id, uint8_t** key, size_t* key_length, uint8_t** owner_pub_key, size_t* owner_pub_key_length, int is_update);
db_status_t keys_db_add_key(keys_db_t* db, const char* doc_id, const char* user_id, const uint8_t* key, const size_t key_length, const uint8_t* owner_pub_key, const size_t owner_pub_key_length, int is_update);
db_status_t keys_db_del_key(keys_db_t* db, const char* doc_id, const char* user_id, int is_update);
```