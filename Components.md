# Component architecture
Current Hermes implementation uses typical client-server interaction.

## Client
The client side is represented by the users.
Main client components is implemented by `mid_hermes_t` class and realize all need operations for Hermes system manipulation. Moreover `hermes-base` repository include wrappers for realization Hermes-based applications on Python and Go.

## Server
The server side of Hermes is represented by Data store, Keystore, and Credential store.
By default server part of Hermes represents by 3 independent standalone servers: Data store, Keystore, and Credential store. For more abstraction hermes-core not include any threads dependent mechanisms. This done because assumption that hermes-base application may be created on any modern programming languages most of which include more comfortable and portable thread control mechanisms than plain POSIX threads.

> for secure reasons hermes recommend to physically distribute Hermes server components in area.   

## Client-server communication

For abstraction reasons hermes-base not include any predefined communication mechanism. Instead hermes include interface `hm_rpc_transport_t` (`include/hermes/rpc/transport.h`) whitch include next function definitions:
```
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

- communication
Implementation of this interface is enough for hermes correctly functionality.
Hermes user themis secure session mechanism for create secure communication channels.

- rpc
For abstract and simplicity all components of hermes use internal RPC protocol.