_quick guided tour on hermes-core documentation_

**Hermes** – an implementation of practical data security scheme, where the maximum possible number of security guarantees are preserved even in the case when one or more parts of the system are compromised.

**Hermes-core** is a proof of concept...

# Getting started
1. [Quickstart](Quickstart) (short about Hermes, getting started, use Hermes Core document as "short about Hermes")
* 1.1 [Oh, the Places You'll Go](Usage-ideas): what's Hermes useful for.

# Understanding Hermes
2. [Understanding Hermes](Understanding-Hermes) (existing document, rewrite/enhance):
* 2.1. [Abstract entities](Abstract-entities): Roles, records, backends, etc.
* 2.2. [Hermes components architecture](Components): what serves which purpose
* 2.3. [API](API): Hermes processes and API description
* 2.4. [Hermes security model](Security-model) (brief extract from paper)

# Using Hermes
3. [Using Hermes](Using-Hermes)
* 3.1. [Building Hermes](Building-Hermes), building and verifying dependencies
* 3.2. Building and using [example](Examples) apps: 
  * 3.2.1. [Local](example-local)
  * 3.2.2. [Client-server](client-server)

# Customising Hermes
4. How to [build your own](building-your-own-app) Hermes-based application? 
* 4.1. [General plan](building-app-plan) / how to approach building Hermes-based apps
* 4.2. [Core components: Hermes client](building-app-client) (from C primitives to Python wrapper)
* 4.3. [Core components: Hermes server](building-app-server) (https://github.com/cossacklabs/hermes-core/wiki/Hermes-storages-interfaces) (from C primitives to Python wrapper)

# Tutorials
* 4.4  [Python tutorial](https://github.com/cossacklabs/hermes-core/wiki/Python-tutorial)
* 4.5  [C tutorial](https://github.com/cossacklabs/hermes-core/wiki/C-tutorial)

#  Getting really deep
5. Getting really deep
* 5.1. [What's where](file-map): define function per file (crypto/utility/infrastructure)
* 5.2. [How to change something in Hermes](changes)
* 5.3. [Industrial tests](testing-hermes)