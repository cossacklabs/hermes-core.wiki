# Strategy

**01. (Make sure you) Understand integration points**.

Hermes doesn't include communication and storage components, only interfaces. Communication and storage must be implemented separately (through external means) before using Hermes.

The only strict requirement that Hermes has towards the components for communication and storage is security.
For this reason, Hermes has a built-in wrapper that creates [Themis](https://github.com/cossacklabs/themis) [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) communication channel under an abstract transport (the transport needs to be implemented by the user). This transport can be implemented through any available mechanism, but it must implement the following interface ([include/hermes/rpc/transport.h](https://github.com/cossacklabs/hermes-core/blob/master/include/hermes/rpc/transport.h)):

Hermes requires three separate storage entities:
- Data store(`include/hermes/data_store/db.h`):
- Credential store(`include/hermes/credential_store/db.h`):
- Key store(`include/hermes/key_store/db.h`):

There are no special requirements towards those the storage entities.

**02. Plan out the key life cycle and the trust scheme.**

All the necessary ephemeral key pairs and symmetric keys are only stored in memory when they are needed and are securely zero-filled (replaced with zeros) after usage. The only secret that the user needs to control him/herself is the private user key. The main requirement for the private key is that it mustn't ever leave the client machine (as in "leak outside the machine").

**03. Integrate Client & Server.**       

**04. Implement key lifecycle scheme in Client.**      

The Key Lifecycle scheme on the Client is fully controlled by `mid_hermes_t` instance. 