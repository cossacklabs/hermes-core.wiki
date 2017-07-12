Hermes client API interface:

hermes_client interface is declared in ```<hermes/hermes_client.h>```

hermes_client includes 3 objects to represent all Hermes functions as simple CRUD interface to an abstract storage:
1. hermes_c_t - main Hermes client object used for communication with mid_hermes primitives.
2. hermes_document_t - represents Hermes document as an array of public and private blocks with some meta data.
3. hermes_document_block_t - represents document block - the smallest possible part of a document

##### hermes_c_t

**hermes_c_create** has the following interface interface:
```
hermes_c_t* hermes_c_create(const char* user_id, const uint8_t* private_key, const size_t private_key_length, hermes_storages_t* storages);
```
Creates main Hermes client object for the specified user with a specified private_key. Public key for the user will be retrieved from Credential store. If Credential store does not have appropriate public key, ```hermes_c_create``` will return NULL.

```storages``` parameter using to pass storage objects to *hermes client*. storages' objects must realize necessary interfaces: see ```<hermes/hermes_storages.h>``` for main ```storages object``` and: ```<hermes/hermes_credential_store.h>```, ```<hermes/hermes_record_set_store.h>``` and ```<hermes/hermes_access_key_store.h>``` for necessary subinterfaces of ```storages``` object.
```storages``` object must be created before add accesible in all lifecircle of ```hermes_client``` object.

**hermes_c_destroy**
```
void hermes_c_destroy(hermes_c_t** ctx);
```
Destroys the main Hermes client object

**hermes_c_get_documents_id_list**
```
int hermes_c_get_documents_id_list(hermes_c_t_* ctx, char** docs_ids);
```
Retrieves available document IDs from Hermes' record set. This call will return space-separated C-string with IDs of all documents, which user has a READ token for.

**hermes_c_get_document**
```
int hermes_c_get_document(hermes_c_t_* ctx, const char* doc_id, hermes_document_t** doc);
```
Retrieves Hermes document from Hermes record set by its ID. The document will be retrieved only if access token storage has the necessary READ token for the current user.

**hermes_c_update_document**
```
int hermes_c_update_document(hermes_c_t_* ctx, hermes_document_t* doc);
```
Update document in record set. Updating a document will initiate updating of all modified blocks in the document's hierarchy.

**hermes_c_create_document**
```
int hermes_c_create_document(hermes_c_t_* ctx, hermes_document_t* doc);
```
Adds new document to Record set.

**hermes_c_delete_document**
```
int hermes_c_delete_document(hermes_c_t_* ctx, hermes_document_t* doc);

```
Delete the document from record_set.

NOTE: removing the document from Record set is available only via having a correct MAC of the stored document, which can only be calculated after fully retrieving all document data from record_set. Because of this, deletion by document ID is not supported by Hermes (or needs to be wrapped in higher-level abstraction, as it is done in [Toughbase](https://www.cossacklabs.com/toughbase/).

##### hermes_document_t

**hermes_document_t** represents the main document structure of Hermes. Hermes document stores 2 sets of blocks - private and public:

1. Private blocks are stored in record_set in encrypted form while public blocks are not.
2. Public blocks inherit READ permissions from the parent document. Permissions for each private block are controlled separately. By default, a private block can only be READ, and only the document owner has update permissions.

**hermes_document_t** has the following interface:

**hermes_document_create**
```
hermes_document_t* hermes_document_create(const char* owner_id, const char* name, const char* desc);
```
Creates the main document stucture, with specified name, owner and description.

**hermes_document_create_from_blob**
```
hermes_document_t* hermes_document_create_from_blob(const uint8_t* blob, const size_t blob_length);
```
Creates the main document structure from blob, previously created by ```hermes_document_to_blob``` function.

**hermes_document_to_blob**
```
int hermes_document_to_blob(hermes_document_t* doc, uint8_t** blob, size_t* blob_length);
```
Serialises document to BLOB for storage.

> NOTE: The resulting blob contains only one public block with the document`s meta data. Other blocks must be stored separately.

**hermes_document_destroy**
```
void hermes_document_destroy(hermes_document_t** doc);
```
Destroys all the allocated data including with all the blocks of the document.

**hermes_document_add_block**
```
int hermes_document_add_block(hermes_document_t** doc, hermes_document_block_t* block);
```
Adds block_to document structure.

**hermes_document_update_block**
```
int hermes_document_update_block(hermes_document_t** doc, hermes_document_block_t* block);
```
Updates block in document structure by recursively writing all the changed blocks.

**hermes_document_delete_block**
```
int hermes_document_delete_block(hermes_document_t** doc, hermes_document_block_t* block);
```
Updates block in document structure via document data.

**hermes_document_delete_block_by_id**
```
int hermes_document_delete_block_by_id(hermes_document_t** doc, const char* block_id);
```
Deletes block from document via block_id.

##### hermes_document_block_t

**hermes_document_block_t** represents the smallest possible part of a Hermes document - a binary block.

**hermes_document_block_t** has the following interface:
```
hermes_document_block_t* hermes_document_block_create(const char* owner_id, const char* doc_id, const char* name, const uint8_t* data, const size_t data_length);
```
Creates document (do_id) block with the name and data.

```
hermes_document_block_t* hermes_document_block_create_from_blob(const char* user_id, const uint8_t* blob, const size_t blob_length);
```
Restores block from blob, previously created with hermes_document_block_to_blob.

```
void hermes_document_block_destroy(hermes_document_block_t** block);
```
Deallocates block object.

```
int hermes_document_block_update(hermes_document_block_t* block);
```
Saves block to record_set.

```
int hermes_document_block_grant_access(hermes_document_block_t* block, const char* user_id, const uint32_t rights_mask);
```
Grants access to the block.

```
int hermes_document_block_to_blob(hermes_document_block_t* block, uint8_t** blob, size_t* blob_length);
```
Serialises the block to blob.
