# Strategy

**01. (Make sure you) Understand integration points**.

Hermes doesn't include communication and storage components, only interfaces. Communication and storage must be implemented separately (through external means) before using Hermes.

The only strict requirement that Hermes has towards the components for communication and storage is security.
For this reason, Hermes has a built-in wrapper that creates [Themis](https://github.com/cossacklabs/themis) [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) communication channel under an abstract transport (the transport needs to be implemented by the user). This transport can be implemented through any available mechanism, but it must implement the following interface ([include/hermes/rpc/transport.h](https://github.com/cossacklabs/hermes-core/blob/master/include/hermes/rpc/transport.h)):

Hermes requires three separate storage entities:
- Data store ([`include/hermes/data_store/db.h`](https://github.com/cossacklabs/hermes-core/blob/master/include/hermes/data_store/db.h)):
- Credential store ([`include/hermes/credential_store/db.h`](https://github.com/cossacklabs/hermes-core/blob/master/include/hermes/credential_store/db.h)):
- Keystore ([`include/hermes/key_store/db.h`](https://github.com/cossacklabs/hermes-core/blob/master/include/hermes/key_store/db.h)):

There are no special requirements towards those the storage entities.

**02. Plan out the key life cycle and the trust scheme.**

All the necessary ephemeral key pairs and symmetric keys are only stored in memory when they are needed. After usage, they are securely zero-filled (replaced with zeros). The only secret that the user needs to control him/herself is the private user key. The main requirement for the private key is that it mustn't ever leave the client machine (as in "leak outside the machine").

**03. Integrate Client & Server.**       

Now that all the components backends) are ready, the actual implementation of the client and server parts of the application can be carried out.
Hermes-core includes helper objects for implementing the server side:

- `hm_data_store_service_t`,
- `hm_credential_store_service_t`,
- `hm_key_store_service_t`.

A typical usage of helper objects looks like this:
```
  hm_credential_store_service_t* service=hm_credential_store_service_create(client_transport, db);
  if(!service){
    // handle error
  }
  hm_credential_store_service_start(service);
  hm_credential_store_service_destroy(&service);
```

For implementing the client side, Hermes-core provides an object `mid_hermes_t`, which provides an interface that includes all the necessary functions. You can see an example implementation of `mid_hermes_t` in [docs/examples/c/mid_hermes/client/hermes_client.c](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/c/mid_hermes/client/hermes_client.c#L81)

**04. Implement key lifecycle scheme in Client.**      

The Key Lifecycle scheme on the Client is fully controlled by `mid_hermes_t` instance. 