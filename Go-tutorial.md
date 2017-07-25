Here there be Go tutorial

In this tutorial we are going to launch storage entities for data, public and encryption keys and will save\delete\edit the data with the help of a Hermes console app, as well as grant/revoke access to the data for other users. All this will be carried out cryptographically. 

## Launching the storage entities

The infrastructure of Hermes is divided into 3 parts (you can read more about each entity here and in the paper):
- Data store (data storage entity),
- Keystore (storage entity for keys with the help of which the data is encrypted),
- Credential store (storage entity for the users' public keys with the help of which the authentification and authorisation take place).
