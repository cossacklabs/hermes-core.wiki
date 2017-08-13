# **HERMES-CORE OFFICIAL DOCUMENTATION**

**Hermes** is a unified key/encryption management scheme that provides a number of security guarantees through access compartmentalization and distribution of CRUD permissions to data blocks cryptographically.

**Hermes-core** is a proof of concept for Hermes – a practical data security scheme with the reference implementation, which enables distributed sharing and collaboration, enforcing access control cryptographically, while the maximum possible number of security guarantees for the protected data is preserved even in the case when one or more parts of the system are compromised.

# INDEX
## Getting started
* 1.1 [What is Hermes-core](https://github.com/cossacklabs/hermes-core/wiki/What-is-Hermes-core)      
* 1.2 [Quickstart](Quickstart)       
* 1.3 [Oh, the Places You'll Go](Usage-ideas): What's Hermes useful for.     

## Understanding Hermes-core
2. [Understanding Hermes](Understanding-Hermes)
* 2.1. [Abstract entities](Abstract-entities): Roles, records, backends, etc.
* 2.2. [Architecture of Hermes-core components](Components): What serves which purpose.
* 2.3. [API](API): Hermes processes and API description.
* 2.4. [Low-level API](https://github.com/cossacklabs/hermes-core/wiki/Low-level-API)
* 2.5. [Hermes security model](Security-model)

## Using Hermes-core
3. [Using Hermes-core](https://github.com/cossacklabs/hermes-core/wiki/Using-Hermes-core)
* 3.1.[Installing from repository](https://github.com/cossacklabs/hermes-core/wiki/Installing-Hermes-core)
* 3.2. [Building Hermes-core](https://github.com/cossacklabs/hermes-core/wiki/Building-Hermes-core) - building and verifying dependencies.
* 3.3. Building and using [usage example apps](https://github.com/cossacklabs/hermes-core/wiki/Usage-examples): 
  * 3.3.1. [Local CLI example](https://github.com/cossacklabs/hermes-core/wiki/Local-CLI-example): Low-level all-in-one approach.
  * 3.3.2. [Client-server](https://github.com/cossacklabs/hermes-core/wiki/Client-server)

## Customising Hermes-core
4. How to [build your own](building-your-own-app) Hermes-based application (Theory). 
* 4.1. [General plan](https://github.com/cossacklabs/hermes-core/wiki/App-building-plan) - how to approach building Hermes-based apps (Getting to practice).
* 4.2. [Building main components: Hermes-core Client](https://github.com/cossacklabs/hermes-core/wiki/Building-app-Client)
* 4.3. [Building main components: Hermes-core Server](https://github.com/cossacklabs/hermes-core/wiki/Building-app-Server)

## Tutorials
* 5.1  [Python tutorial](https://github.com/cossacklabs/hermes-core/wiki/Python-tutorial)
* 5.2  [C tutorial](https://github.com/cossacklabs/hermes-core/wiki/C-tutorial)
* 5.3  [Go tutorial](https://github.com/cossacklabs/hermes-core/wiki/Go-tutorial)

##  Getting really deep
* 6.1. [What's where (Infrastructure/File-map)](file-map)
* 6.2. [How to change something in Hermes-core](https://github.com/cossacklabs/hermes-core/wiki/Changes-in-Hermes-core)
* 6.3. [Industrial tests](https://github.com/cossacklabs/hermes-core/wiki/Testing-Hermes-core)