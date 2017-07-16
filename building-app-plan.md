# Strategy

01. Understand integration points

As an abstract framework, Hermes not include any communication and storage components, only interfaces. Communication and storage must be realized before using Hermes.

There is only one requirement to hermes components communications - security. For this reason Hermes have, a built in wrapper, that create Themis secure session communication channel under abstract transport, that need to be realized by user. Transport can be realized by any available mechanism and must implement next interface (`include/hermes/rpc/transport.h`):

There are not any requirements for used storages. Hermes require three separae storages:
- data store(`include/hermes/data_store/db.h`):
- credential store(`include/hermes/credential_store/db.h`):
- key store(`include/hermes/key_store/db.h`):

02. Plan key lifecycle and trust scheme

All necessary ephemeral key pairs and symmetric keys stores in memory only if it needed and securely frees after usage. The only secret, that user need to control himself is private user key. Main requirement is private key in any case must not leave client machine.

03. Integrate client & server



04. Implement key lifecycle scheme in client

Key Lifecycle scheme on client is fully controled by `mid_hermes_t` instance. 