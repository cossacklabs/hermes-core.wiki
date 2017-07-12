# Security model

Brief outline of security model.


Hermes cryptographically enforces the data access control policy and minimises the risks of compromisation of a single component. Such enforcements are achieved by:

- reducing the risk of potential damage from a security breach by distributing the components of HERMES;
- limiting/blocking the exposure to sensitive information for each component and in this way securing the perimeter of a potential security breach;
- relying on strong cryptography for proper access control to sensitive information rather than on organisational operational guidelines and proper software implementation and operation;
- using end-to-end encryption to protect communication channels between the components.

Threat model
HERMES operates in a very restrictive threat model:
- each system entity can be compromised;
- protected data can be partially leaked;
- passive/active attacker may be present in communication channels;
- data store can be dumped;
- data object model can be leaked.

Some possible risks are out of the scope of HERMES, i.e. if authorized users deliberately leak sensitive information via out-of-band channels or when the basic execution environment (hardware and/or operating system) has been compromised.

Security guarantees

1) Compromisation of a single entity from the system causes only limited damage;
2) All sensitive information appears in plain text only in system user/service’s context;
3) Data is protected in granular form (per record);
4) All communications are protected with end-to-end encryption.
5) Data store imports/stores/exports data only in encrypted form;
6) Keystore imports/stores/exports ACKs only in encrypted form;
7) Credential store imports/stores/exports only system user/service’s public credentials;
8) Each data record is protected with a unique key;
9) Each data record may have its own flexible access control policy.
