# Hermes model

Hermes acts as a database wrapper, which stores data securely, with certain specific workflow in mind. 

Hermes models data sets as 'documents':

> **A document** is a set of blocks, some of which are 'public', some are 'protected' or 'private' (naming might still fluctuate across Hermes source), and have shared public ID. 

According to this logic, JSON document, a row in RDBMS, a file folder, or any set of data blocks can be considered Hermes document. Right now, blocks are considered to be binary data, yet they can be virtually anything - binaries, strings, blobs.

If the block is private, it is: 
- encrypted with a unique random key
- the key itself is encrypted within Hermes access structure, which is used to implement access control cryptographically.

By default, owner (holder of a key, who wrote the data via Hermes) is the only one who has rights to read and update it. 

Public blocks are stored in plain form. By default, they inherit permissions from the document, but update permissions of public blocks can be changed individually.

> NOTE: in current Hermes implementation document has one specific block, which contains all metadata and has same permissions as the document itself.

