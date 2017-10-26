# Transport (communication between the components) in Hermes-core

As an abstract framework, Hermes-core doesn't include any communication and storage components, only interfaces. Communication and storage entities (Data store, Credential store, Keystore) must be implemented before using Hermes-core.

To create your own Hermes-based app (the one that includes Server, Client, and Transport between the components), use the detailed instruction in [Client-server app (Step by step)](https://github.com/cossacklabs/hermes-core/wiki/Create-your-client-server-app).

There is only one requirement towards the communication between the components of Hermes-core - security.
For this reason, Hermes-core has a built-in wrapper that creates Themis'
[Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) communication
channel under the abstract transport that needs to be implemented by the user. Such transport can be
created using any available mechanism and it must be able to implement the following interface
([`include/hermes/rpc/transport.h`](https://github.com/cossacklabs/hermes-core/blob/master/include/hermes/rpc/transport.h)):
```c
typedef uint32_t(*hm_rpc_transport_send_t)(void *transport, const uint8_t *buffer, const size_t buffer_length);

typedef uint32_t(*hm_rpc_transport_recv_t)(void *transport, uint8_t *buffer, size_t buffer_length);

typedef uint32_t(*hm_rpc_transport_get_remote_id_t)(void *transport, uint8_t **id, size_t *id_length);

typedef struct hm_rpc_transport_type {
    hm_rpc_transport_send_t send;
    hm_rpc_transport_recv_t recv;
    hm_rpc_transport_get_remote_id_t get_remote_id;
    void *user_data;
} hm_rpc_transport_t;
```
A simple TCP/IP socket transport implementation can be found in the following examples:      
* [`docs/examples/c/mid_hermes/common/transport.h`](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/c/mid_hermes/common/transport.h)     
* [`docs/examples/c/mid_hermes/common/transport.c`](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/c/mid_hermes/common/transport.c)

Here are the examples of the way to wrap a simple transport into Secure Session:
* [`docs/examples/c/mid_hermes/client/hermes_client.c`](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/c/mid_hermes/client/hermes_client.c)
* [`docs/examples/c/mid_hermes/credential_store_service/main.c`](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/c/mid_hermes/credential_store_service/main.c)
* [`docs/examples/c/mid_hermes/key_store_service/main.c`](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/c/mid_hermes/key_store_service/main.c)
* [`docs/examples/c/mid_hermes/data_store_service/main.c`](https://github.com/cossacklabs/hermes-core/blob/master/docs/examples/c/mid_hermes/data_store_service/main.c)

To check out the transport interfaces for Python and Go, see the corresponding examples:
- Python examples: [master/pyhermes/transport.c](https://github.com/cossacklabs/hermes-core/blob/master/pyhermes/transport.c) and [master/pyhermes/transport.h](https://github.com/cossacklabs/hermes-core/blob/master/pyhermes/transport.h),
- Golang examples: [master/gohermes/transport.c](https://github.com/cossacklabs/hermes-core/blob/master/gohermes/transport.c) and [master/gohermes/transport.h](https://github.com/cossacklabs/hermes-core/blob/master/gohermes/transport.h).

To see the step-by-step instruction of implementing transport between all the Hermes-core components that need to be connected using transport (with Secure Session), see [Create your client server app(Client-server app (Step by step))](https://github.com/cossacklabs/hermes-core/wiki/Create-your-client-server-app) document.