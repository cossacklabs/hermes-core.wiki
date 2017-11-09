# What is Hermes-core?

## Hermes in a nutshell

Hermes-core is a proof of concept for Hermes – a practical data security scheme with the reference implementation, which enables distributed sharing and collaboration, enforcing access control cryptographically, while the maximum possible number of security guarantees for the protected data is preserved even in the case when one or more parts of the system are compromised.

Hermes is an end-to-end encryption methodology for manipulating structured records with crypto-controlled CRUD rights.
Hermes-core is a proof-of-concept implementation of Hermes as a standalone library, which can be easily embedded into a networked or local application.

Hermes maps privileges — read, write, update, delete — to cryptographic keys, in arbitrary granularity towards protected object’s structure. Hermes does that via cryptographic process, so no attack on Hermes’s execution flow can affect the protected data - in the worst case, it will lead to nothing worse than a denial of service.

Hermes relies on stacking several cryptographic processes (symmetric and asymmetric encryption without interactive key exchange, MACs) and managing keys/data structures/encryption scopes. It uses battle-proven cryptographic algorithms and their implementations and is built using special encryption abstraction [library Themis](https://github.com/cossacklabs/themis/wiki), which allows swapping problematic crypto-primitives or even whole algorithm families without changing a line of high-level code. 

Access is managed via private keys, sharing, and permission set assignments. These procedures rely on the use of Public Key Infrastructure. A bare-bones version of such infrastructure is aimed at [easy integration](https://github.com/cossacklabs/hermes-core/wiki/Building-app-Server#credential-store) using a simple flat file storage because Hermes is aimed at integration with any data and trust sources.

## How Hermes works

Hermes operates with data that is subdivided into records (also named "blocks" in the Hermes-core implementation), which represent the hierarchy of recordsets and groups of recordsets (collections) all contained in the Data store (see illustration and explanation below). Each blob of data (record) is encrypted using a symmetric key, from which a set of hashes is generated. Possession of a symmetric key by a user allows reading and carrying out other processes on hashes (including with writing data).    

Hermes-core is a basic building block for the hierarchic infrastructure of Hermes - in Hermes-core a record (block) is the smallest indivisible data entity that is not combined into higher level hierarchical data structures. 

![](https://github.com/cossacklabs/hermes-core/wiki/images/HHcoredigsnew.png)

There are 3 storage entities in Hermes that constitute the **Server** side: 
- **Data store** contains the hierarchy of encrypted objects.
- **Credential store** stores keys and hashes, asymmetrically encrypted in such a way that can only be decrypted by authorised user’s private key. Those can contain access control key which grants READ permission and Update Tag which allows performing WRITE operations.
- **Keystore** contains the symmetric keys (for READ and UPDATE), with as many copies of these keys as there are users authorised to access the record, where every copy is wrapped (asymmetrically encrypted) with a public credential of the respective authorised user. If the permissions to READ and to WRITE extend to not just records, but to the list of records, they turn into permissions to DELETE/ADD elements. 
The 4th entity of Hermes is **Client**:

**Client** (or clients) is the active entity in the Hermes architecture, the one that actually produces or consumes the data. The Client only possesses the keypair that allows decrypting the asymmetrically encrypted data from the Server. The READ permissions are always checked on Client. The absence of the key for performing READ operations will not allow the Client to decrypt the downloaded piece of data.
The WRITE permissions are checked both on Client and Server so they cannot “fool” each other.

## Glossary of common Hermes' terminology

This is a table of common terms used to describe the processes and notions of Hermes (and, consequently, Hermes-core).

| Term                        | Definition                                                                                                                                |
|-----------------------------------|--------------------------------------------------------|
| Record                      | Atomic (granular) data unit within the Hermes’ scheme.                                                                                     |
| Recordset                   | A document that consists of all records with appropriate Update tags.                                                                     |
| Update tag (UT)             | Message authentication code of a record.  A UT is used for the UPDATE authorisation process.  Belongs to the Data store.                  |
| Access control key (ACK)    | Symmetric key that allows performing operations on data.  Belongs to the Keystore.                                                        |
| Access control policy (ACP) | A combination of access rules set for the specified records.                                                                              |
| READ ACK (READ token)       | ACK for performing READ function on the data.  Belongs to the Keystore.                                                                   |
| UPDATE ACK (UPDATE token)   | Symmetric key for performing UPDATE function on the data.  Belongs to the Keystore.                                                       |
| Key encryption key (KEK)    | Cryptographic key (symmetric or asymmetric) used for encrypting other cryptographic keys in the Hermes’ scheme.  Belongs to the Keystore. |


## Additional information on Hermes

Please see the [scientific document on Hermes](https://github.com/cossacklabs/hermes-core/wiki/Hermes-Scientific-Paper-Redirect#hermes-scientific-paper) for a more detailed theoretical explanation of concepts behind Hermes and the [Implementing Hermes-based Security Systems](https://github.com/cossacklabs/hermes-core/wiki/Hermes-Scientific-Paper-Redirect#implementing-hermes-based-security-systems) document for more additional information on implementing and changing Hermes-core.