# What's so unique about Hermes? 

- Crypto ACL 
- binds over any data structure (almost) 
- works with any network/server/client layout (it's just the data)


> Here I would write what is really unique in HERMES. For example: Hermes represents a practical scheme that takes into account important requirements: only strong end-to-end encryption between entities; provision of enforced security simultaneously with access policy distribution to data compared with algorithmic ways and operational guidelines; processing sensitive data in plain text only in user’s context, storing sensitive data on server-side entities only in encrypted form. Even if some of mentioned requirements are fulfilled, this significantly increase security level of the system. 

# Some scenarios where you can use Hermes

A typical use-case where HERMES could be used is an online medical service where patients securely interact with the staff of the medical institution. For example, a patient would like to share a document with his/her identification data and the results of medical examinations between his/her therapist and the institution’s accountable personal. Thus, the therapist is able to read and modify all documents, while the accountable staff members are only able to read the identification data.

> I would remove "Sharing" and "Enforcing access compartmentation". 

**Sharing**

**Enforcing access control cryptographically**
Access control distribution based on possession of cryptographic key is much stronger than traditional operation guidelines and algorithmic mechanisms.

**Enforcing access compartmentation**

**Providing controlled secure data sharing in environment with limited trust to server**
Hermes allows to use servers with limited trust level. Server is used to store only encrypted sensitive data.

# Why Hermes does it better than...

1. Hermes uses only well-studied, extremely secure cryptographic algorithms;
2. Hermes uses only end-to-end encryption with mutual authentication between entities;
3. Sensitive data is processed in plain text only within client execution environment. Server-side components operate only with encrypted sensitive data;
4. Compromising single server-side component causes only limited damage.

# Strong cryptographic base

Hermes is built on top of Themis(https://github.com/cossacklabs/themis), which is a high-level cryptographic services library that allows you to protect data at rest (in your database, files or wherever you store them in your application) and data in motion (e.g. travelling between client and server, server and server, application and application, etc.)