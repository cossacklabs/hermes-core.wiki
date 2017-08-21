# Architecture of Hermes-core components
The current Hermes implementation (Hermes-core) uses typical client-server interaction.

## Client

The Client-side is represented by the users. The main Client-side components are implemented by `mid_hermes_t` class (can be found in [`mid_hermes/mid_hermes.h`](https://github.com/cossacklabs/hermes-core/blob/a1abea3bd18e4c211c161c25291e3b05028667c3/include/hermes/mid_hermes/mid_hermes.h#L31) and [`mid_hermes/client/hermes_client.c`](https://github.com/cossacklabs/hermes-core/blob/4ea127fe16d1c2071308807caef2037e7aec6333/docs/examples/c/mid_hermes/client/hermes_client.c#L81)) and carry out all the operations necessary for the functioning of Hermes-core. Moreover, the [`hermes-core` repository](https://github.com/cossacklabs/hermes-core) includes wrappers for implementing Hermes-based applications with [Python](https://github.com/cossacklabs/hermes-core/tree/master/pyhermes) and [Go](https://github.com/cossacklabs/hermes-core/tree/master/gohermes).

## Server

By default, the Server-side part of Hermes-core is represented by 3 physically independent standalone servers: Data store, Keystore, and Credential store. For more abstraction, Hermes-core doesn't include thread-dependent mechanisms. This is done because we assume that Hermes-bases application may be created using any modern programming language, most of which include more comfortable and portable thread control mechanisms than plain POSIX threads.

## Client-server communication

For the reasons of abstraction, Hermes-core doesn't include predefined communication mechanisms. Instead, Hermes-core contains an interface `hm_rpc_transport_t` (see [`include/hermes/rpc/transport.h`](https://github.com/cossacklabs/hermes-core/blob/4ea127fe16d1c2071308807caef2037e7aec6333/docs/examples/c/mid_hermes/client/hermes_client.c)), which includes the following function definitions:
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

- Communication     
Implementation of this interface is enough for Hermes-core to function correctly.
Hermes-core uses [Themis' Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) mechanism to create secure communication channels.

- Remote Procedure Call     
For abstraction and simplicity, all the components of Hermes-core use internal remote procedure call protocol.