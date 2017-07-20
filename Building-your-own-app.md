# How to build Hermes-based app


Building Hermes-based app starts with understanding the architecture of target solution: do the clients and data stores reside on different servers? Should the app perform remote or local operations? What's trusted and what's not? Depending on these factors, different layouts should be chosen:

> Expand with different architecture descriptions from the eyes of application, not Hermes itself. Might want to use unbiased minds (Mike, Anastasia). 

- **Distributed**, client-server
- **Integrated**, client-server, pieces aligned in a custom 
- **Compact**, single-node

02. Go through the plan - link to the general integration plan. 

03. Understand core components: read the paper to better understand which entities to what. 

