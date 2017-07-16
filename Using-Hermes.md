Hermes is a library, which enables achieving certain properties within your application. This section is a brief explanation how you can achieve this.

To use Hermes, 4 components need to be implemented:
1. Transport(s) - the transport_t interface interface (see include/hermes/rpc/transport.h). In fact, each instance of communication between the components of the system can be carried out with the help of different transports.     
2. Data database - data storage entity, which implements the hm_ds_db_t  interface (see include/hermes/data_store/db.h).    
3. Credential database - data storage entity, which implements the hm_cs_db_t interface (see include/hermes/credential_store/db.h).    
Keys’ database (Keystore) - data storage entity, which implements the hm_ks_db_t interface (see include/hermes/key_store/db.h).        

After implementing these 4 components, assembly of the Hermes’ parts follows:
1. Client. It consists of mid_hermes (with all corresponding dependencies) and transport.        
2. Credential store. It includes credential database, transport and credential store server (see include/hermes/credential_store/server.h).    
3. Data store. It includes data database, transport, and data store server (see include/hermes/data_store/server.h).    
4. Keystore. It includes keys’ database, transport, and keystore server (see include/hermes/key_store/server.h).    

