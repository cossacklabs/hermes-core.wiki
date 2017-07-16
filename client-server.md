# How to build Hermes-based client-server app

## Intro

for now hermes-core include examples on C, Python and Go. Main Hermes application architecture require four main system components:
1. Credential Store
2. Data Store
3. Credential Store
4. Client 

Moreover, for security reasons all system components need to be physically distributed (placed on different computers).

## Architecture and design
As an abstract framework, Hermes not include any communication and storage components, only interfaces. communication and storage must be realized before using Hermes.

### communication
There is only one requirement to hermes components communications - security. For this reason Hermes have, a built in wrapper, that create Themis secure session communication channel under abstract transport, that need to be realized by user. Transport can be realized by any available mechanism and must implement next interface (`include/hermes/rpc/transport.h`):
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
simple TCP/IP socket transport realization can be found in examples `docs/examples/c/mid_hermes/common/transport.h` `docs/examples/c/mid_hermes/common/transport.c`

To check transport interfaces for Python and Go see appropriate examples (`docs/examples/python/hermes_client.py` and `docs/examples/go/hermes_client.py`)

## Components

## Step by step