> Note: The following description is aimed at helping you understand the general concept of Hermes. This info holds true for Hermes-core (which is a PoC version of Hermes). 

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

in such a way that Hermes-generated structure can be accessed only through a Hermes Client with corresponding keys (belonging to the users that have corresponding permissions). 

By using these processes through high-level API and implementing certain wrappers for Hermes abstractions and our databases/PKIs/etc., consumer applications can secure their data using Hermes-based access control. 

# Hermes entities

Typical implementations of Hermes include the following entities:

0) **Your application** that provides means for generating and displaying the data.

1) **Client(s)** (system users/services): these are active entities in the architecture – the only ones that produce or consume the data.  Clients can be both real users or system processes, communicating with Hermes infrastructure via pre-defined API after presenting the keys.

Clients are divided into these groups:

- “owner” – initial data provider. Has all the ACKs to provided data by default;
- “user” – data consumer who possess at least one ACK;
- “outsider” – nominal (initially registered in the system) user who possess no ACKs to the data within the Hermes-powered infrastructure.


> Security note: The role of an "owner" is a conditional and transient one. As long as a user possesses the access rights to some data, he/she is considered to be the owner of that data and has the right to re-define any rights to that data he/she previously granted to other users. When the data is created, the owner is the only user with READ and UPDATE access rights to it. Once he/she grants somebody else the UPDATE (and READ) right to the data, the owner turns into a regular user because now there are two users with UPDATE rights (which include revoking access). In other words, for Hermes a user is an owner at the moment of adding a record (block) to Hermes. Once the record is added, and the rights to it are set (initially – READ and UPDATE rights for the user who added the record) owner becomes simple user with READ and UPDATE rights.


2) **Data store**: a physical or logical unit for storage and distribution of secure data – for example, a relational database, a collection of documents, a filesystem. It is assumed that all protected data can be divided into pieces (or records). There are no restrictions imposed by Hermes on how to divide the data into records, it is up to the system user/service that creates the data to define and express this policy. 

Hermes provides the ability to set individual access policy on a per-record basis. Data store only manipulates the encrypted data and does not have keys to decrypt it. However, the Data store execution environment is responsible for authorising record updates. This is done through storage and verification of a special Update Tag (UT) for each record (described below).

> Note: The smallest data entity recognised by Hermes-core is a record (sometimes called "block") that is not further divided into records. In Hermes, recordsets are divided into records or combined into groups/collections of various hierarchical levels.

3) **Keystore**: a physical or logical unit for storing data access control keys. It implements per-record data access control policy by storing and providing record READ/UPDATE keys. Keys are never processed in plain text and the Keystore itself doesn’t have any credentials that would allow obtaining the keys’ values. Instead, for each record, the Keystore has one or more copies of READ and UPDATE keys, where each copy is wrapped (encrypted with asymmetric ECDH-based scheme, see below) with a public credential of the respective authorised client. It is assumed that UPDATE access implies READ access. The Keystore never denies key delivery to a respective user and always fetches the user’s key if it’s available. It’s expected that the user will unwrap the key using their private credentials before processing the actual data. The Keystore is populated by users upon distributing access control policy for the data they produce.

4) **Credential store**: a trusted source of user/service public credentials (and possible Keystore / Data store public credentials). Users use Credential store to wrap ACKs for specific users while distributing access control policy for their data. It’s expected that other entities communicate with the Credential store via authenticated channels.

You can read about Data store, Keystore, and credential store in more details in [Abstract entities](https://github.com/cossacklabs/hermes-core/wiki/Abstract-entities).

For a deeper understanding of the concepts behind Hermes, please read the [scientific document on Hermes](https://github.com/cossacklabs/hermes-core/wiki/Hermes-Scientific-Paper-Redirect#hermes-scientific-paper).
