Hermes client consists from two parts:

1. midhermes - client backend, that realise main communications primitives with hermes-core
2. hermes-client - hilevel inteface to main hermes functionality.

midhermes have next interfaced functions, declared in ```<hermes/mid-hermes.h>```:

```
hermes_client_t* hermes_client_create(const config_t* config);
```
allocate and initialize main mid-hermes object, that communicate with hermes core. Parameter config in that version of hermes? is represented as structure with main configuration parameters. See [hermes config].

```
void hermes_client_destroy(hermes_client_t** ctx);
```
deallocate main mid-hermes object. On returning ```ctx==NULL```.  

```
int hermes_client_get_public_key(hermes_client_t* ctx, const char* user_id, uint8_t** res, size_t* res_length);
```
is the only function to communicate with hermes credential store. Functions to manipulate the hermes credential store not included to hermes functionality. Hermes communicate with credential store only in read-only mode.  

```
int hermes_client_get_docs_list(hermes_client_t* ctx, char** res);
```
communicate with hermes record set and return space separated char representation of documents ids aailable for current hermes user. 

```
int hermes_client_read_doc(hermes_client_t* ctx, const char* user_id, const char* id, char** res);
```
retrieve document by id, and return it in string json format.  

```
int hermes_client_add_doc(hermes_client_t* ctx, const char* user_id, const char* doc, const uint8_t* mac, const size_t mac_length, const uint8_t* rt, const size_t rt_length, const uint8_t* ut, const size_t ut_length, const uint8_t* pub_key, const size_t pub_key_length);
```
add new document (in string json format) to hermes record_set, with setting mac. read token (rt) and update token (ut). 

```
int hermes_client_update_doc(hermes_client_t* ctx, const char* user_id, const char* doc, const uint8_t* mac, const size_t mac_length, const char* doc_id, const uint8_t* old_mac, const size_t old_mac_length);
```
update document in hermes record set. Document in hermes record_set may be updated only after reading and decripting existed document. Hermes record_set will update document only if old_mac is the same as stored in record-set. Old mac must be calculated after reading and decrypting document context. 

```
int hermes_client_add_public_block(hermes_client_t* ctx, const char* user_id, const char* doc_id, const uint8_t* mac, const size_t mac_length, const char* name, const uint8_t* block, const size_t block_length);
```
add public block to document/ By default all public blocks are can be accessed for reading by any user with read permisions of document.


```
int hermes_client_add_private_block(hermes_client_t* ctx, const char* user_id, const char* doc_id, const uint8_t* mac, const size_t mac_length, const char* name, const uint8_t* block, const size_t block_length);
```
add private block to document/ By default all public blocks are can be accessed only by document owner. Record_set store encrypted private blocks.

```
int hermes_client_add_access(hermes_client_t* ctx, const char* user_id, const char* doc_id, const uint8_t* mac, const size_t mac_length, const char* new_user_name, const uint8_t* ut, const size_t ut_length, const uint8_t* rt, const size_t rt_length, const uint8_t* pubk, const size_t pubk_length);
```
grand access for user (by user_id) to document (or block) identified by doc_id. Granting access is only available then mac data is equal to mac stored in record_set. Granting access is create read token (and update_token) for certain user. After adding necessary tokens to record_set document(block) can be accessed by new user immidiately.

```
int hermes_client_rm_access(hermes_client_t* ctx, const char* user_id, const char* doc_id, const uint8_t* mac, const size_t mac_length, const char* new_user_name);
```
remove specified read (and update) token(s). 

```
int hermes_client_get_public_block(hermes_client_t* ctx, const char* user_id, const char* block_id, const char* doc_id, uint8_t** block, size_t* block_length);
```
retrieve specified public block. 

```
int hermes_client_get_private_block(hermes_client_t* ctx, const char* user_id, const char* block_id, const char* doc_id, uint8_t** block, size_t* block_length);
```
retrieve specified private block. 

```
int hermes_client_rm_public_block(hermes_client_t* ctx, const char* user_id, const char* block_id, const char* doc_id, const uint8_t* mac, const size_t mac_length);
```
remove specified public block

```
int hermes_client_rm_private_block(hermes_client_t* ctx, const char* user_id, const char* block_id, const char* doc_id, const uint8_t* mac, const size_t mac_length);
```
remove specified private block

hermes_client interface is declared in ```<hermes/hermes_client.h>```

hermes_client include 3 object to represent all hermes functions as simple CRUD interface to abstract storage:
1. hermes_c_t - main hermes client object used for communicate with mid_hermes primitives.
2. hermes_document_t - represent hermes document as array of public and private blocks with some meta data.
3. hermes_document_block_t - represents document block - minimal part of document

**** hermes_c_t

hermes_c_t has next interface:
```
hermes_c_t* hermes_c_create(const char* user_id, const uint8_t* private_key, const size_t private_key_length);
```
create main hermes client object for specified user with specefied private_key. Public key for user will retrieve from credential store. If Credential store does not have necessary public key ```hermes_c_create``` will return NULL. 

```
void hermes_c_destroy(hermes_c_t** ctx);
```
destroy main hermes client object

```
int hermes_c_get_documents_id_list(hermes_c_t_* ctx, char** docs_ids);
```
retrieve available documents ids from hermes record set. This call will return space separated C string represented ids of all documents witch have necessary read token for current hermes user. 

```
int hermes_c_get_document(hermes_c_t_* ctx, const char* doc_id, hermes_document_t** doc);
```
retrieve hermes document from hermes record set by it id. Document will be retrieved only if key servise have necessary read token for current user.

```
int hermes_c_update_document(hermes_c_t_* ctx, hermes_document_t* doc);
```
update document in record set. Updating document will initiate updating of all modified blocks in document hierarchy. 

```
int hermes_c_create_document(hermes_c_t_* ctx, hermes_document_t* doc);
```
add new document to record set


```
int hermes_c_delete_document(hermes_c_t_* ctx, hermes_document_t* doc);

```
delete document from record_set. Note removing document from record set is available only by having correct mac of stored document, witch can only be calculated arter fully retrieving all document data from record set. By this reason deletion by document identificator is not supported by hermes.

**** hermes_document_t

hermes_document_t represent main document structure of hermes. Generaly hermes document represent 2 sets of blocks - private and public. There is two main differences of private and public blocks:

1. private blocks stored in record set in encrypted form and public blocks not.
2. public blocks inherit read permisions from parent document. permisions for each private block controls separately. By default private block have only read and update permisions for document owner.

hermes_document_t have next interface:

```
hermes_document_t* hermes_document_create(const char* owner_id, const char* name, const char* desc);
```
Create main document stucture, with specified name, owner and description. 


```
hermes_document_t* hermes_document_create_from_blob(const uint8_t* blob, const size_t blob_length);
```
Create main document structure form blob, previously created by ```hermes_document_to_blob``` function.

```
int hermes_document_to_blob(hermes_document_t* doc, uint8_t** blob, size_t* blob_length);
```
Serialize document to BLOB for store. Note resulting blob is contain only one public block with document`s meta data. Other blocks, must be stored separately.

```
void hermes_document_destroy(hermes_document_t** doc);
```
destroy all allocated data including all blocks of document.

```
int hermes_document_add_block(hermes_document_t** doc, hermes_document_block_t* block);
```
add block_to document structure.


```
int hermes_document_update_block(hermes_document_t** doc, hermes_document_block_t* block);
```
update block in document structure. Updating document is initialize saving document to record set. Saving the document is recursively initiate saving of all include blocks.

```
int hermes_document_delete_block(hermes_document_t** doc, hermes_document_block_t* block);
```
update block in document structure. Updating document is initialize saving document to record set.

```
int hermes_document_delete_block_by_id(hermes_document_t** doc, const char* block_id);
```
delete block from document

**** hermes_document_block_t

hermes_document_block_t represent minimal part of hermes document - binary block.

hermes_document_bloc_t have next interface:

```
hermes_document_block_t* hermes_document_block_create(const char* owner_id, const char* doc_id, const char* name, const uint8_t* data, const size_t data_length);
```
create document (do_id) block with name and data

```
hermes_document_block_t* hermes_document_block_create_from_blob(const char* user_id, const uint8_t* blob, const size_t blob_length);
```
Restore block from blob, previously created with hermes_document_block_to_blob 

```
void hermes_document_block_destroy(hermes_document_block_t** block);
```
deallocate block object

```
int hermes_document_block_update(hermes_document_block_t* block);
```
save block to record_set

```
int hermes_document_block_grant_access(hermes_document_block_t* block, const char* user_id, const uint32_t rights_mask);
```

grant access to block. Granting access will 

```
int hermes_document_block_to_blob(hermes_document_block_t* block, uint8_t** blob, size_t* blob_length);
```
serialize block to blob
