Hermes client consists from two parts:

1. **midhermes** - client backend, that implements main communication functions with hermes-core.
2. **hermes-client** - high level interface to main hermes primitives.

## MidHermes interface

MidHermes interface is declared in ```<hermes/mid-hermes.h>```:

**hermes_client_create** 
```
hermes_client_t* hermes_client_create(const config_t* config);
```
Allocate and initialize main mid-hermes object, which communicates with hermes-core. Parameter config contains configuration structure. 

**hermes_client_destroy**
```
void hermes_client_destroy(hermes_client_t** ctx);
```
Deallocate main mid-hermes object. Should return ```ctx==NULL```.  

**hermes_client_get_public_key**
```
int hermes_client_get_public_key(hermes_client_t* ctx, const char* user_id, uint8_t** res, size_t* res_length);
```
Get public key is the only function to communicate with hermes credential store. Functions to manipulate the hermes credential store not included to hermes functionality. Hermes communicate with credential store only in read-only mode.  

**hermes_client_get_docs_list**
```
int hermes_client_get_docs_list(hermes_client_t* ctx, char** res);
```
list all available documents within the data storage; returns space separated char representation of documents identifiers available for current hermes user.

**hermes_client_read_doc**
```
int hermes_client_read_doc(hermes_client_t* ctx, const char* user_id, const char* id, char** res);
```
retrieve document by id, and return it in string json format.  

**hermes_client_add_doc**
```
int hermes_client_add_doc(hermes_client_t* ctx, const char* user_id, const char* doc, const uint8_t* mac, const size_t mac_length, const uint8_t* rt, const size_t rt_length, const uint8_t* ut, const size_t ut_length, const uint8_t* pub_key, const size_t pub_key_length);
```

adds a new document (in string json format) to hermes record_set, sets MAC and tokens _rt_ and _ut_. 

**hermes_clinet_update_doc**
```
int hermes_client_update_doc(hermes_client_t* ctx, const char* user_id, const char* doc, const uint8_t* mac, const size_t mac_length, const char* doc_id, const uint8_t* old_mac, const size_t old_mac_length);
```
Update document in hermes record_set. Document in hermes record_set may be updated only after reading and decrypting existed document (proof of rights). Hermes record_set will update document only if old_mac is the same as stored in record-set. Old mac must be calculated after reading and decrypting document context. 

**hermes_client_add_public_block**
```
int hermes_client_add_public_block(hermes_client_t* ctx, const char* user_id, const char* doc_id, const uint8_t* mac, const size_t mac_length, const char* name, const uint8_t* block, const size_t block_length);
```
Add public block to document. By default all public blocks can be accessed for reading by any user with read permisions to the document.

**hermes_client_add_private_block**
```
int hermes_client_add_private_block(hermes_client_t* ctx, const char* user_id, const char* doc_id, const uint8_t* mac, const size_t mac_length, const char* name, const uint8_t* block, const size_t block_length);
```
Add private block to document. By default all private blocks can be accessed only by document owner. Record_set stores encrypted private blocks.

**hermes_client_add_access**
```
int hermes_client_add_access(hermes_client_t* ctx, const char* user_id, const char* doc_id, const uint8_t* mac, const size_t mac_length, const char* new_user_name, const uint8_t* ut, const size_t ut_length, const uint8_t* rt, const size_t rt_length, const uint8_t* pubk, const size_t pubk_length);
```
Grant access for user user_id to document (or block) identified by doc_id. Granting access is only available when  mac calculated is equal to mac stored in record_set. Granting access creates read token and update token for certain user. After adding necessary tokens to record_set document (block) can be accessed by new user immidiately.

**hermes_client_rm_access**
```
int hermes_client_rm_access(hermes_client_t* ctx, const char* user_id, const char* doc_id, const uint8_t* mac, const size_t mac_length, const char* new_user_name);
```
Remove specified read (and update) token(s). 

**hermes_client_get_public_block**
```
int hermes_client_get_public_block(hermes_client_t* ctx, const char* user_id, const char* block_id, const char* doc_id, uint8_t** block, size_t* block_length);
```
Retrieve specified public block. 

**hermes_client_get_private_block**
```
int hermes_client_get_private_block(hermes_client_t* ctx, const char* user_id, const char* block_id, const char* doc_id, uint8_t** block, size_t* block_length);
```
Retrieve specified private block. 

**hermes_client_rm_public_block**
```
int hermes_client_rm_public_block(hermes_client_t* ctx, const char* user_id, const char* block_id, const char* doc_id, const uint8_t* mac, const size_t mac_length);
```
Remove specified public block.

**hermes_client_rm_private_block**
```
int hermes_client_rm_private_block(hermes_client_t* ctx, const char* user_id, const char* block_id, const char* doc_id, const uint8_t* mac, const size_t mac_length);
```
Remove specified private block.

### Hermes-client interface

hermes_client interface is declared in ```<hermes/hermes_client.h>```

hermes_client includes 3 objects to represent all Hermes functions as simple CRUD interface to abstract storage:
1. hermes_c_t - main Hermes client object used for communication with mid_hermes primitives.
2. hermes_document_t - represent Hermes document as an array of public and private blocks with some meta data.
3. hermes_document_block_t - represents document block - minimal part of document

##### hermes_c_t

**hermes_c_create** has the following interface interface:
```
hermes_c_t* hermes_c_create(const char* user_id, const uint8_t* private_key, const size_t private_key_length);
```
Creates main Hermes client object for specified user with specified private_key. Public key for user will be retrieved from credential store. If Credential store does not have appropriate public key ```hermes_c_create``` will return NULL. 

**hermes_c_destroy**
```
void hermes_c_destroy(hermes_c_t** ctx);
```
Destroys main Hermes client object

**hermes_c_get_documents_id_list**
```
int hermes_c_get_documents_id_list(hermes_c_t_* ctx, char** docs_ids);
```
Retrieve available document ids from Hermes record set. This call will return space separated C string with ids of all documents, which user has read token for.

**hermes_c_get_document**
```
int hermes_c_get_document(hermes_c_t_* ctx, const char* doc_id, hermes_document_t** doc);
```
Retrieve Hermes document from Hermes record set by its id. The document will be retrieved only if access token storage has necessary read token for the current user.

**hermes_c_update_document**
```
int hermes_c_update_document(hermes_c_t_* ctx, hermes_document_t* doc);
```
Update document in record set. Updating document will initiate updating of all modified blocks in document hierarchy. 

**hermes_c_create_document**
```
int hermes_c_create_document(hermes_c_t_* ctx, hermes_document_t* doc);
```
Add new document to record set.

**hermes_c_delete_document**
```
int hermes_c_delete_document(hermes_c_t_* ctx, hermes_document_t* doc);

```
Delete the document from record_set. 

NOTE: removing the document from record set is available only via having a correct MAC of stored document, which  can only be calculated after fully retrieving all document data from record_set. Because of this, deletion by document id is not supported by Hermes (or needs to be wrapped in higher-level abstraction, as it is done in [Toughbase](https://www.cossacklabs.com/toughbase/).

##### hermes_document_t

**hermes_document_t** represents main document structure of Hermes. Hermes document stores 2 sets of blocks - private and public:

1. private blocks are stored in record_set in encrypted form and public blocks are not.
2. public blocks inherit read permissions from parent document. Permissions for each private block are controlled  separately. By default, private block is only read, and only document owner has update permissions.

**hermes_document_t** has the following interface:

**hermes_document_create**
```
hermes_document_t* hermes_document_create(const char* owner_id, const char* name, const char* desc);
```
Create main document stucture, with specified name, owner and description. 

**hermes_document_create_from_blob**
```
hermes_document_t* hermes_document_create_from_blob(const uint8_t* blob, const size_t blob_length);
```
Create main document structure from blob, previously created by ```hermes_document_to_blob``` function.

**hermes_document_to_blob**
```
int hermes_document_to_blob(hermes_document_t* doc, uint8_t** blob, size_t* blob_length);
```
Serialize document to BLOB for storage. 

> NOTE: resulting blob contains only one public block with document`s meta data. Other blocks must be stored separately.

**hermes_document_destroy**
```
void hermes_document_destroy(hermes_document_t** doc);
```
Destroy all allocated data including all blocks of document.

**hermes_document_add_block**
```
int hermes_document_add_block(hermes_document_t** doc, hermes_document_block_t* block);
```
Add block_to document structure.

**hermes_document_update_block**
```
int hermes_document_update_block(hermes_document_t** doc, hermes_document_block_t* block);
```
Update block in document structure by recursively writing all changed blocks. 

**hermes_document_delete_block**
```
int hermes_document_delete_block(hermes_document_t** doc, hermes_document_block_t* block);
```
Update block in document structure via document data.

**hermes_document_delete_block_by_id**
```
int hermes_document_delete_block_by_id(hermes_document_t** doc, const char* block_id);
```
Delete block from document via block_id.

##### hermes_document_block_t

**hermes_document_block_t** represents minimal part of Hermes document - binary block.

**hermes_document_block_t** has the following interface:
```
hermes_document_block_t* hermes_document_block_create(const char* owner_id, const char* doc_id, const char* name, const uint8_t* data, const size_t data_length);
```
Create document (do_id) block with name and data.

```
hermes_document_block_t* hermes_document_block_create_from_blob(const char* user_id, const uint8_t* blob, const size_t blob_length);
```
Restore block from blob, previously created with hermes_document_block_to_blob.

```
void hermes_document_block_destroy(hermes_document_block_t** block);
```
Deallocate block object.

```
int hermes_document_block_update(hermes_document_block_t* block);
```
Save block to record_set.

```
int hermes_document_block_grant_access(hermes_document_block_t* block, const char* user_id, const uint32_t rights_mask);
```
Grant access to block. 

```
int hermes_document_block_to_blob(hermes_document_block_t* block, uint8_t** blob, size_t* blob_length);
```
Serialize block to blob.
