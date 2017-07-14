# What's so unique about Hermes? 

- Access control list (ACL) in Hermes is cryptographic.
- Hermes binds over (almost) any data structure.  
- Hermes works with any network/server/client layout (to Hermes it all is just data).


Hermes represents a practical scheme that takes into account a number of important requirements: 
- only strong end-to-end encryption between entities;
- provision of enforced security simultaneously with access policy distribution to data, compared to algorithmic ways and operational guidelines;
- processing of sensitive data in plain text only in user’s context and storage of sensitive data on server-side entities in encrypted form only. 

Even if some of the aforementioned requirements are fulfilled, it significantly increases the security level of the system. 

# Some scenarios where you can use Hermes

A typical use-case where HERMES could be used is an online medical service where patients securely interact with the staff of the medical institution. For example, a patient would like to share a document with his/her identification data and the results of medical examinations between his/her therapist and the institution’s accountable personal. Thus, the therapist is able to read and modify all documents, while the accountable staff members are only able to read the identification data.


**Enforcing access control cryptographically**
Access control distribution based on possession of cryptographic key is much stronger than traditional operation guidelines and algorithmic mechanisms.

**Provision of controlled secure data sharing in an environment with limited trust to server**
Hermes allows using servers with limited trust level. A server is only used for storage of *encrypted* sensitive data.

# Why Hermes does it better

1. Hermes only uses well-studied, extremely secure cryptographic algorithms;
2. Hermes only uses end-to-end encryption with mutual authentication between the entities;
3. Sensitive data is only ever processed in plain text within the client execution environment. Server-side components only operate  with encrypted sensitive data;
4. Compromisation of a single server-side component causes only limited damage.

# Strong cryptographic base

Hermes is built on top of [Themis](https://github.com/cossacklabs/themis), which is a high-level cryptographic services library that allows you to protect data at rest (in your database, files or wherever you store them in your application) and data in motion (e.g. travelling between client and server, server and server, application and application, etc.).