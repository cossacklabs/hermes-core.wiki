# Hermes-core, Quickstart

## What is Hermes-core?

Hermes is end-to-end encryption methodology for manipulating structured records with crypto-controlled CRUD rights.

Hermes maps privileges,— read, write, update, delete — to cryptographic keys, in arbitrary granularity towards protected object’s structure. Hermes does that via cryptographic process, so no attack on Hermes’s execution flow can affect protected data, only lead to denial of service.

Hermes comes is a stand-alone library, which can be easily embedded into networked or local application.

Hermes is a software framework that aims at simplification of building end-to-end protected data circulation systems, or at securing an existing one. Hermes has a very flexible structured data model, which makes protection of documents, database records, files, and any other data assets possible. 

The protection provided by Hermes extends beyond read permission - it enables developers to implement control mechanisms that limit read, write, and update (classic CRUD set) permissions on any arbitrary chunk of protected data, including implementing arbitrary status flags (i.e. execution). It is done cryptographically, so no tampering with protected records changes their access rights. 

When used correctly, Hermes allows slicing a single data structure (say, patient’s medical history collected from multiple hospital departments and doctors) and allowing different parties to access various parts of that data structure with different permissions. This significantly limits the attack surface and threat model on the data. 

What’s more important, no significant alteration of the infrastructure is necessary. The range of tools used by Hermes was built for complementing the existing relationship models, not for coming up with new ones. Built by expert cryptographers and regular software engineers, it combines strong security guarantees with an API that is easy to use.

Hermes relies on stacking several cryptographic processes (symmetric and asymmetric encryption without interactive key exchange, MACs) and managing keys/data structures/encryption scopes. It uses battle-proven cryptographic algorithms and their implementations and is built using special encryption abstraction library Themis, which allows swapping problematic crypto-primitives or even whole algorithm families without changing a line of high-level code. 

Access is regulated via private keys, sharing, and permission set assignments. These procedures rely on a use of Public Key infrastructure. A bare bones version of such infrastructure can be implemented using a simple flat file storage because Hermes is aimed at integration with any data and trust sources.
  
## Getting started

To see Hermes working, you need to: 

**Install or build Hermes**

Installing: 
```
apt-get ...
```

Building: 
```
git clone ... 
make ...
```

**Running examples**

Download repository with Hermes source (you can try to build it as well!) and examples: 
```
git clone ...
```

Make examples: 
```
...
```

Run local example: 
```
... 
...
```

Voila! 
Now, as you know that it works, you can:
- study the source code and architectural overview
- understand how things work
- read more in-depth overview of examples
- simply read the docs one by one.
