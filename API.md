## API and processes

Hermes-core API is a convenient library, which exposes the high-level functions of Hermes-core to consumer applications.     
Internally, it is a small wrapper around the Hermes-core remote APIs: it serialises requests from the consumer applications and forwards them to Hermes-core via communication channels. Since the requests may contain sensitive data, the communication channel between Hermes API and Hermes-core is encrypted and mutually authenticated through Secure Session from our [Themis cryptographic library](https://github.com/cossacklabs/themis). Since Secure Session is a stream-oriented protocol, the channel is also protected from replay attacks and request reordering.

## Records and blocks

Hermes operates on documents (recordsets) bound to each other by semantic and context relationships. Documents and blocks that are stored in the Data store's database. Each of the documents is an infinite tree of blocks, and a block - the smallest data entity in Hermes’ terminology - is an indivisible data blob, recognized and processed by Hermes.
  
An analogy with a filesystem can be drawn - a document is a certain catalogue which can contain other catalogues (documents) and flies (blocks). A document in Hermes is not a physical, but a logical structure. A document is still a block, which contains not just a binary blob of data, but has some “content”. In the most basic case, such document-that-is-a-block would contain a list of block identifiers for the next-level (if we move from the “root” to the “leaves” of an abstract filesystem “tree”) of the corresponding subtree. Access control can be assigned on a per-document/per-block basis, in other words – with record granularity. 

Such representation of documents allows implementing infinitely complex hierarchical structures while using (and building on) the basic unified tool which is Hermes-core. In Hermes-core the smallest indivisible entity is a document (recordset). Documents are stored in the Data store.

Operations on documents in Hermes come down to 4 classic data manipulation algorithms (CRUD) and their rights management:

- Document creation - CREATE block with special content;
- Reading document structure - READ block;
- Adding a block to a document - UPDATE block;
- Deleting block from a document - UPDATE block;
- Updating the document structure - UPDATE block;
- Deleting a block - DELETE block.

The distribution of CRUD permissions to data blocks in Hermes is carried out cryptographically and described in details below. All this works similarly in Hermes-core, with the only exception that documents do not subdivide further into blocks.

## Processes

### CREATE (and grant access)
The CREATE process for a Hermes' record consists of two phases:
1. Encrypting record data and putting it into the recordset (in an appropriate place of the Data store);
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

### Read
READ access – a permission for a user to read a record, decrypting it with a READ key.
It’s assumed that the system user/service is in the possession of the private part of its credential before performing the READ operation. To READ a record, the system user/service performs the following operations:

- downloads and unwraps READ key _E_<sub>U</sub>(_K_<sub>R</sub>) from the associated Keystore;
- downloads and decrypts the encrypted record E<sub>_K_<sub>R</sub></sub>(_R_<sub></sub>) from the recordset.

The system user/service does not download (nor is permitted to download) the record’s UT, which is considered to be a secret information with respect to the user with READ access.

### Update
It’s assumed that the system user/service ejected private part of its credential before performing the UPDATE. To UPDATE a record system, the user/service performs the following operations:

- downloads and unwraps encrypted READ and UPDATE keys – _E_<sub>_U_</sub>(_K_<sub>R</sub>), _E_<sub>U</sub>(_K_<sub>U</sub>) from the associated Keystore;
- downloads and decrypts the encrypted record E<sub>_K_<sub>R</sub></sub>(R<sub>i</sub>) from the Data store;
- calculates current record update tag: UT<sub>old</sub> = MACKU(R);
- processes the record;
- calculates a new update tag for updated record: UTupd = MAC<sub>_K_<sub>U</sub></sub>(_R_<sub>i_upd</sub>);
- encrypts the updated data with READ key E<sub>_K_<sub>R</sub></sub>(_R_<sub>i_upd</sub>);
- uploads _UT_<sub>old</sub>, E<sub>_K_<sub>R</sub></sub>(_R_<sub>i_upd</sub>), _UT_<sub>upd</sub> to the recordset.

Upon receiving the abovementioned data, a recordset will verify that the entity performing the UPDATE possesses a valid UPDATE key by checking UT<sub>old</sub> == UT<sub>stored</sub>. If the equation holds, the data store will overwrite the record with the received  E<sub>_K_<sub>R</sub></sub>(_R_<sub>i_upd</sub>), UT<sub>upd</sub>. This way the recordset never processes the records in plain text.

### Delete
Deleting records is a particular simplified case of record UPDATE, where _R_<sub>upd</sub> == NULL, so there is no need for the updater to calculate and send _E_<sub>_K_<sub>_R_</sub></sub>(_R_<sub>i_upd</sub>).

### Revoke access
Abstractly speaking, if a system user/service A (who has READ/UPDATE access rights) wants to revoke READ or READ/UPDATE access rights from B to the record Ri, A should reconstruct current access control policy to Ri, then revoke all the READ or READ/UPDATE access rights for each system users/services who have certain access rights, and finally set a new access control policy to Ri, based on the former policy.

Please see the Hermes scientific paper for more details and illustrations for the processes described above.
