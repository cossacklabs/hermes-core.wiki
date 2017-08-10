> Note: The following description is aimed at helping you understand the general concept of Hermes. This info holds true for both Hermes-core (which is a PoC version of Hermes). 

# Hermes model

The main goal of Hermes is to cryptographically enforce the data access control policy and to minimise the risks of compromisation of a single Hermes’ component (or a subset of such components). Such enforcements are achieved by:

- reducing the risk of potential damage from a security breach by distributing the components of Hermes;
- limiting/blocking the exposure to sensitive information for each component and in this way securing the perimeter of a potential security breach;
- relying on strong cryptography for proper access control to sensitive information rather than on organisational operational guidelines and proper software implementation and operation;
- using end-to-end encryption to protect communication channels between the components.

# Hermes process

Hermes achieves these security goals by defining cryptographic processes for: 
- creating new records,
- reading records,
- updating records,
- deleting records,
- giving rights,
- revoking rights

in such a way, in which Hermes-generated structure can be accessed only through a Hermes client with corresponding keys (belonging to the users that have corresponding permissions). 

By using these processes through high-level API and implementing certain wrappers for Hermes abstractions and our databases/PKIs/etc., consumer applications can secure their data using Hermes-based access control. 

# Hermes entities

Typical implementations of Hermes include the following entities:

0) **Your application** that provides means to generate and display the data.

1) **Clients** (system user(s)/service(s)): these are active entities in the architecture – the only ones that produce or consume the data. They may be represented by real people interfacing with the system through UI or by automated external services. Clients can be divided into “owners” and “users”:

- “owner” can grant access rights to “user(s)”,
- “user” receives the granted access rights (and turns into an “owner” - see below).

The role of an "owner" is a conditional and transient one. As long as a user possesses the access rights to some data, he/she is considered to be the "owner" of that data and has the right to re-define any rights to that data he/she previously granted to other users. Once this "owner" grants somebody else the UPDATE rights to the data, such "owner" turns into a regular "user" because the new "owner" of the data can revoke the rights from him/her.
It’s assumed that sensitive data should be processed in plain text only within the execution environments of the system users/services. This leads to a need to introduce another nominal client type - the “outsider”. “Outsider” is an entity that has no rights to the data within the Hermes-powered infrastructure.


2) **Data store**: a physical or logical unit for storage of system data (for example, a relational database, a collection of documents, a dictionary, etc.). It is assumed that all data can be divided into pieces (or records). There are no restrictions imposed by Hermes on how to divide the data into records, it is up to the system user/service that creates the data to decide this policy. Hermes provides the ability to set individual access policy on a per-record basis: each record has two corresponding keys in the Keystore (defined below) – the READ key and the UPDATE key. Data store only manipulates the encrypted data and does not have credentials for decrypting it. However, the Data store execution environment is responsible for authorising record updates. This is done through storing and verifying an UT for each record.

> Note: In Hermes-core the data (recordsets in the Data store) can only be divided into documents, a document being the smallest data entity Hermes-core recognises. In Hermes, the documents can be further divided into blocks of various hierarchical level.

3) **Keystore**: a physical or logical unit for storing data access control keys. It implements per-record data access control policy by storing and providing record READ/UPDATE keys. Keys are never processed in plain text and the Keystore itself doesn’t have any credentials to obtain the keys’ values. Instead, for each record, the Keystore has one or more copies of READ and UPDATE keys, where each copy is wrapped (asymmetrically encrypted) with a public credential of the respective authorised user. It is assumed that UPDATE access implies READ access. The Keystore never denies key delivery to a respective user and always fetches the user’s key if it’s available. It’s expected that the user will unwrap the key using their private credentials before processing the actual data. The Keystore is populated by users upon distributing access control policy for the data they produce.

4) **Credential store**: a trusted source of user/service public credentials (and possible Keystore / Data store public credentials). Users use Credential store to wrap ACKs for specific users while distributing access control policy for their data. It’s expected that other entities communicate with the Credential store via authenticated channels.

You can read about Data store, Keystore, and credential store in more details in [Abstract entities](https://github.com/cossacklabs/hermes-core/wiki/Abstract-entities).

