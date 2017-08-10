## What is Hermes-core?

Hermes is an end-to-end encryption methodology for manipulating structured records with crypto-controlled CRUD rights.
Hermes-core is a proof-of-concept implementation of a standalone library, which can be easily embedded into a networked or local application.

Hermes maps privileges — read, write, update, delete — to cryptographic keys, in arbitrary granularity towards protected object’s structure. Hermes does that via cryptographic process, so no attack on Hermes’s execution flow can affect the protected data - in the worst case, it will lead to nothing worse than a denial of service.


The protection provided by Hermes enables developers to implement control mechanisms that limit the classic CRUD set of permissions on any arbitrary chunk of protected data, including implementing arbitrary status flags (i.e. execution). It is done cryptographically, so no tampering with protected records changes their access rights. 

When used correctly, Hermes allows slicing a single data structure (say, patient’s medical history collected from multiple hospital departments and doctors) and allowing different parties to access various parts of that data structure with different permissions. This significantly limits the attack surface and threat model on the data. 

What’s more important, no significant alteration of the infrastructure is necessary. The range of tools used by Hermes was built for complementing the existing relationship models, not for coming up with new ones. Built by expert cryptographers and software engineers, it combines strong security guarantees with an API that is easy to use.

Hermes relies on stacking several cryptographic processes (symmetric and asymmetric encryption without interactive key exchange, MACs) and managing keys/data structures/encryption scopes. It uses battle-proven cryptographic algorithms and their implementations and is built using special encryption abstraction [library Themis](https://github.com/cossacklabs/themis/wiki), which allows swapping problematic crypto-primitives or even whole algorithm families without changing a line of high-level code. 

Access is regulated via private keys, sharing, and permission set assignments. These procedures rely on a use of Public Key Infrastructure. A bare-bones version of such infrastructure can be implemented using a simple flat file storage because Hermes is aimed at integration with any data and trust sources.