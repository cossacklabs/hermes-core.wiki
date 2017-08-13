# How to build a Hermes-based app

1. Building Hermes-based app starts with understanding the architecture of target solution: do the clients and data stores reside on different servers? Should the app perform remote or local operations? What can be trusted and what cannot? Depending on these factors, different layouts should be chosen:

- **Distributed**, client-server;
- **Integrated**, client-server, pieces aligned in a custom way;
- **Compact**, single-node.

For example, let's take one typical use-case for Hermes - [an online medical service where the patients securely interact with the staff of multiple medical institutions](https://github.com/cossacklabs/hermes-core/wiki/Usage-ideas). Let's say, we have patient's (patient's) records that contain a number of medical examination results, and the patient’s personal physician needs to be able to access all of them, while the employees of the medical institutions need to be able to access only the latest results to adjust their activities towards the patient.

![](https://github.com/karenswry/tests_0/blob/master/image_uploaded_from_ios_1024.jpg?raw=true)

Our goal would be to implement such an encryption scheme, where the patient (_"USER"_) is the only one who can read his/her every medical record, and is the one who can further distribute the rights to some pieces of data. The User's MD (_MD1_) gets access to all of the medical data, a surgeon (_MD3_) gets access to most of the User's data, while a nurse (_MD2_) can only see a limited number of records necessary for the upcoming procedures.
We must also decide where we are going to store the records, tokens, users credentials, etc. 

02. Having decided upon the general outline of the Hermes-based app we want to build, we can proceed to the [App building plan](https://github.com/cossacklabs/hermes-core/wiki/App-building-plan).

03. It is highly advisable to familiarise yourself with the scientific Hermes paper to deeply understand the core components - which entities do what. 

