Functionally, Hermes is a database wrapper, which stores data securely, with certain specific workflow in mind. 

Hermes models data sets as 'documents':

> **A document** is a set of blocks, some of which are 'public', some are 'protected' or 'private' (naming might still fluctuate across Hermes source), and have shared public ID. 

According to this logic, JSON document, a row in RDBMS, a file folder, or any set of data blocks can be considered Hermes document. Right now, blocks are considered to be binary data, yet they can be virtually anything - binaries, strings, blobs.

If the block is private , it is: 
- encrypted with unique random key
- they key itself is incrypted into Hermes access structure, which limites further access to the block. 

By default, owner (holder of a key, who wrote the data via Hermes) is the only one who has rights to read and update it. 

Public blocks are stored in plain form. By default, they inherit permissions from the document, but update permissions of public blocks can be changed individually.

> NOTE: in current Hermes implementation document has one specific block, which contains all metadata and has same permissions as the document itself.

Hermes is split between two core components: 
- backend (storage)
- frontend (client)

Storage must have 3 separate parts (they can be allocated virtually in any way, but active compartmentation on database side adds extra layer of security):

1. credential storage
2. record set
3. access tokens storage

**go on from here***

Credential store uses for retrieving public_keys by users id. Hermes does not have ability to Credentian storage manipulation, it can`t add, update, delete records. Access to credential storage is read-only.

To manipulate by credential store You need use some PKI system like CA.

record set is main data storage, each record in that logicaly may be represented by next set of fields:

1. document identificator
2. block identificator
3. some meta data (is block private)
3. mac
4. data

Note: if document identificator equal block identificator we assume that block is "specific public block"

access tokens store used for store access tokens each record of each logicaly consist from next set of fields:

1. block identificator
2. user identificator
3. owner identificator
4. token type (read or update)
5. token

For communicate to these storages hermes used next set of interfaces:

record set interface is defined in <hermes/docs_db_interface.h>:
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

credential storage interface is defined in <hermes/users_db_interface.h>

```
users_db_t* users_db_create(const char* endpoint, const char* db_name);
db_status_t users_db_destroy(users_db_t* db);

db_status_t users_db_get_pub_key(users_db_t* db, const char* user_id, buffer_t* res);
```

access tokens storage interface is defined in <hermes/key_db_interface>

```
keys_db_t* keys_db_create(const char* endpoint, const char* db_name);
db_status_t keys_db_destroy(keys_db_t* db);

db_status_t keys_db_get_key(keys_db_t* db, const char* doc_id, const char* user_id, uint8_t** key, size_t* key_length, uint8_t** owner_pub_key, size_t* owner_pub_key_length, int is_update);
db_status_t keys_db_add_key(keys_db_t* db, const char* doc_id, const char* user_id, const uint8_t* key, const size_t key_length, const uint8_t* owner_pub_key, const size_t owner_pub_key_length, int is_update);
db_status_t keys_db_del_key(keys_db_t* db, const char* doc_id, const char* user_id, int is_update);
```