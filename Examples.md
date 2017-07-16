# Examples

for now hermes-core include examples on C, Python and Go. 
Main Hermes application architecture require four main system components:
1. Credential Store
2. Data Store
3. Credential Store
4. Client
Moreover, for security reasons all system components need to be physically distributed (placed on different computers)

examples in Hermes use file system as storage for credential store, key store and data store. As transport, examples use simple TCP/IP socket communication.

## C  
main C examples are placed in `docs/examples/c/mid_hermes` folder of repository, and consist of:
1. `credential_store_service` - credential store
2. `data_store_service` - data store
3. `key_store_service` - key store
4. `client` - hermes client

to build examples, type:
```
make examples
```
besides of building examples, this command create test database folder structure:
```
$ 
``` 
## Languages

- Python
- Go
