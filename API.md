## API and processes

Hermes-core API is a convenient library, which exposes the high-level functions of Hermes-core to consumer applications.    
     
Internally, it is a small wrapper around the Hermes-core remote APIs: it serialises requests from the consumer applications
and forwards them to Hermes-core via communication channels. Since the requests may contain sensitive data, the communication channel between Hermes API and Hermes-core should be encrypted and mutually authenticated. This can be done using the [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) from
our [Themis cryptographic library](https://github.com/cossacklabs/themis) with our [wrapper](https://github.com/cossacklabs/hermes-core/blob/master/include/hermes/secure_transport/transport.h) over raw transport. Since Secure Session is a stream-oriented protocol, the channel will be also protected from replay attacks and request reordering. 
Alternatively, you may choose to leave the communication channel unencrypted (which is not recommended for the reasons outlined above) or use a secure transport method of your choice (i.e. TLS, etc.).

Hermes-core operates on records (blocks) that are stored in the Data store's database.
Operations on records in Hermes-core come down to 4 classic data manipulation algorithms (CRUD) and their rights management:

- Document creation - CREATE block with special content;
- Reading document structure - READ block;
- Adding a block to a document - UPDATE block;
- Deleting block from a document - UPDATE block;
- Updating the document structure - UPDATE block;
- Deleting a block - DELETE block.

The distribution of CRUD permissions to data blocks in Hermes-core is carried out cryptographically and described in details below. 

## Processes

### CREATE (and grant access)
The CREATE process for a Hermes-core record consists of two phases:
1. Encrypting record data and putting it into an appropriate place of the Data store;
2. Distributing access control policy for that specific record.

The overall record creation and acces distribution process looks like this:         
**Data owner** (authorised Hermes user):
* creates a record _R_<sub>i</sub>;
* generates READ and UPDATE (symmetric) keys - _K_<sub>R</sub> and _K_<sub>U</sub> respectively, which allow READ and UPDATE operations (for the record);
* encrypts _R_<sub>i</sub> with _K_<sub>R</sub> and produces E<sub>_K_<sub>R</sub></sub>(R<sub>i</sub>);
* calculates MAC (cryptographically secure message authentication code) with _K_<sub>U</sub>: MAC<sub>K<sub>U</sub></sub>(_R_<sub>i</sub>);
* sends E<sub>_K_<sub>R</sub></sub>(R<sub>i</sub>) and MAC<sub>K<sub>U</sub></sub>(_R_<sub>i</sub>)(Update tag) to Data store;
* requests user’s/service’s public credential U (public key U) from Credential store;
* receives the requested public key U from Credential store;
* for READ access, wraps _K_<sub>R</sub> for user with public key U: _E_<sub>U</sub>(_K_<sub>R</sub>);
* for READ access, publishes wrapped ACKs _E_<sub>U</sub>(_K_<sub>R</sub>) to Keystore;
* for UPDATE access (UPDATE and DELETE), wraps _K_<sub>U</sub> for user with public key U: _E_<sub>U</sub>(_K_<sub>U</sub>);
* for UPDATE access, publishes _E_<sub>U</sub>(_K_<sub>U</sub>) to the Keystore.

**Create block**
```c
hermes_status_t mid_hermes_read_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        uint8_t **block, size_t *block_length,
        uint8_t **meta, size_t *meta_length);
```

### Read
READ access – a permission for a user to read a record, decrypting it with a READ key.
It’s assumed that the system user/service is in the possession of the private part of its credential before performing the READ operation. To READ a record, the system user/service performs the following operations:

- downloads and unwraps READ key _E_<sub>U</sub>(_K_<sub>R</sub>) from the associated Keystore;
- downloads and decrypts the encrypted record E<sub>_K_<sub>R</sub></sub>(_R_<sub></sub>) from the Data store.

The system user/service does not download (nor is permitted to download) the record’s UT, which is considered to be a secret information with respect to the user with READ access.

**Read block**
```c
hermes_status_t mid_hermes_read_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        uint8_t **block, size_t *block_length,
        uint8_t **meta, size_t *meta_length);
```

**Grant read access**

```c
hermes_status_t mid_hermes_grant_read_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```

### Update
It’s assumed that the system user/service ejected private part of its credential before performing the UPDATE. To UPDATE a record system, the user/service performs the following operations:

- downloads and unwraps encrypted READ and UPDATE keys – _E_<sub>_U_</sub>(_K_<sub>R</sub>), _E_<sub>U</sub>(_K_<sub>U</sub>) from the associated Keystore;
- downloads and decrypts the encrypted record E<sub>_K_<sub>R</sub></sub>(R<sub>i</sub>) from the Data store;
- calculates current record update tag: UT<sub>old</sub> = MACKU(R);
- processes the record;
- calculates a new update tag for updated record: UTupd = MAC<sub>_K_<sub>U</sub></sub>(_R_<sub>i_upd</sub>);
- encrypts the updated data with READ key E<sub>_K_<sub>R</sub></sub>(_R_<sub>i_upd</sub>);
- uploads _UT_<sub>old</sub>, E<sub>_K_<sub>R</sub></sub>(_R_<sub>i_upd</sub>), _UT_<sub>upd</sub> to the Data store.

Upon receiving the abovementioned data, Data store will verify that the entity performing the UPDATE possesses a valid UPDATE key by checking UT<sub>old</sub> == UT<sub>stored</sub>. If the equation holds, the Data store will overwrite the record with the received  E<sub>_K_<sub>R</sub></sub>(_R_<sub>i_upd</sub>), UT<sub>upd</sub>. This way the Data store never processes the records in plain text.

**Update block**
```c
hermes_status_t mid_hermes_update_block(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t block_id_length,
        const uint8_t *block, const size_t block_length,
        const uint8_t *meta, const size_t meta_length);
```

**Grant update access**   

```c
hermes_status_t mid_hermes_grant_update_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```

### Delete
Deleting records is a particular simplified case of record UPDATE, where _R_<sub>upd</sub> == NULL, so there is no need for the updater to calculate and send _E_<sub>_K_<sub>_R_</sub></sub>(_R_<sub>i_upd</sub>).

**Delete block**
```c
hermes_status_t mid_hermes_delete_block(
        mid_hermes_t *mid_hermes, 
        const uint8_t *block_id, const size_t block_id_length);
```

### Revoke access
Abstractly speaking, if a system user/service A (who has READ/UPDATE access rights) wants to revoke READ or READ/UPDATE access rights from B to the record Ri, A should reconstruct current access control policy to Ri, then revoke all the READ or READ/UPDATE access rights for each system users/services who have certain access rights, and finally set a new access control policy to Ri, based on the former policy.

**Revoke read access**

```c
hermes_status_t mid_hermes_deny_read_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```

**Revoke update access**
```c
hermes_status_t mid_hermes_deny_update_access(
        mid_hermes_t *mid_hermes,
        const uint8_t *block_id, const size_t bloc_id_length,
        const uint8_t *user_id, const size_t user_id_length);
```

Please see the [Hermes scientific paper](https://github.com/cossacklabs/hermes-core/wiki/Hermes-Scientific-Paper-Redirect#hermes-scientific-paper) for more details and illustrations for the processes described above.
