# Hermes model

Hermes acts as a database wrapper, which stores data securely, with certain specific workflow in mind. 
It uses a typical modern data-processing model where data sets are stored in one or more (possibly remote) logical data units (databases, KV stores, files, etc.) and a role-based data-access control policy exists to grant access to specific data.
> Here I would copy paragraphs "Overview and design goals" (partially) and "architecture" from paper:

The main goal of Hermes is to enforce (cryptographically) the data access control policy and minimise the risks of a single (or subset) of the Hermes’ component being compromised. Such enforcements are achieved by:

- reducing the risk of potential damage from a security breach by distributing the components of Hermes;
- limiting/blocking the exposure to sensitive information for each component and in this way securing the perimeter of a potential security breach;
- relying on strong cryptography for proper access control to sensitive information rather than on organisational operational guidelines and proper software implementation and operation;
- using end-to-end encryption to protect communication channels between the components.


Typical Hermes implementation includes the following entities:

1) Clients (system users/services): these are active entities in the architecture – the ones that produce or consume the data. They may be represented by real people interfacing with the system through some kind of UI or by automated external services. It’s assumed that sensitive data should be processed in plain text only within the execution environments of the system users/services.

2) Data store: a physical or logical unit for storage of system data (for example, a relational database, a collection of documents, a dictionary, etc.). It is assumed that all data can be divided into pieces (or records). There are no restrictions imposed by Hermes on how to divide the data into records, it is up to the system user/service that creates the data to decide this policy. Hermes provides the ability to set individual access policy on a per-record basis: each record has two corresponding keys in the Keystore (defined below) – the READ key and the UPDATE key. Data store only manipulates the encrypted data and does not have credentials for decrypting it. However, the Data store execution environment is responsible for authorising record updates. This is done through storing and verifying an UT for each record (described below).

3) Keystore: a physical or logical unit for storing data access control keys. It implements per-record data access control policy by storing and providing record READ/UPDATE keys. Keys are never processed in plain text and the Keystore itself doesn’t have any credentials to obtain the keys’ values. Instead, for each record, the Keystore has one or more copies of READ and UPDATE keys, where each copy is wrapped (asymmetrically encrypted) with a public credential of the respective authorised user. It is assumed that UPDATE access implies READ access. The Keystore never denies key delivery to a respective user and always fetches the user’s key if it’s available. It’s expected that the user will unwrap the key using their private credentials before processing the actual data. The Keystore is populated by users upon distributing access control policy for the data they produce.

4) Credential store: a trusted source of user/service public credentials (and possible Keystore / Data store public credentials). Users use Credential store to wrap ACKs for specific users while distributing access control policy for their data. It’s expected that other entities communicate with the Credential store via authenticated channels.



> I think we should move this paragraph to "Usage ideas"
A typical use-case where HERMES could be used is an online medical service where patients securely interact with the staff of the medical institution. For example, a patient would like to share a document with his/her identification data and the results of medical examinations between his/her therapist and the institution’s accountable personal. Thus, the therapist is able to read and modify all documents, while the accountable staff members are only able to read the identification data.

> I would remove this paragraph or move it somewhere else, but on your opinion
Hermes models data sets as 'documents':

> **A document** is a set of blocks, some of which are 'public', some are 'protected' or 'private' (naming might still fluctuate across Hermes source), and have a shared public ID. 

According to this logic, a JSON document, a row in RDBMS, a file folder, or any other set of data blocks can be considered to be a Hermes document. Right now, blocks are considered to be binary data, yet they can be virtually anything - binaries, strings, blobs.

If a block is private, it is: 
- encrypted with a unique random key
- the key itself is encrypted within Hermes' access structure, which is used to implement access control cryptographically.

By default, the owner (holder of a key, who wrote the data via Hermes) is the only one who has the rights to read and update the block. 

Public blocks are stored in plain form. By default, they inherit permissions from the document, but update permissions of public blocks can be changed individually.

> NOTE: in the current Hermes implementation, a document has one specific block, which contains all metadata and has the same permissions as the document itself.

