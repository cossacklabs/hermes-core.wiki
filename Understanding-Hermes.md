# Hermes model

Hermes acts as a database wrapper, which stores data securely, with certain specific workflow in mind. 
It uses a typical modern data-processing model where data sets are stored in one or more (possibly remote) logical data units (databases, KV stores, files, etc.) and a role-based data-access control policy exists to grant access to specific data.

A typical use-case where HERMES could be used is an online medical service where patients securely interact with the staff of the medical institution. For example, a patient would like to share a document with his/her identification data and the results of medical examinations between his/her therapist and the institution’s accountable personal. Thus, the therapist is able to read and modify all documents, while the accountable staff members are only able to read the identification data.

Hermes models data sets as 'documents':

> **A document** is a set of blocks, some of which are 'public', some are 'protected' or 'private' (naming might still fluctuate across Hermes source), and have a shared public ID. 

According to this logic, a JSON document, a row in RDBMS, a file folder, or any other set of data blocks can be considered to be a Hermes document. Right now, blocks are considered to be binary data, yet they can be virtually anything - binaries, strings, blobs.

If a block is private, it is: 
- encrypted with a unique random key
- the key itself is encrypted within Hermes' access structure, which is used to implement access control cryptographically.

By default, the owner (holder of a key, who wrote the data via Hermes) is the only one who has the rights to read and update the block. 

Public blocks are stored in plain form. By default, they inherit permissions from the document, but update permissions of public blocks can be changed individually.

> NOTE: in the current Hermes implementation, a document has one specific block, which contains all metadata and has the same permissions as the document itself.

