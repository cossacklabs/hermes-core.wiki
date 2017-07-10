_quick guided tour on hermes-core documentation_

01. [Quickstart](Quickstart) (short about Hermes, getting started, use Hermes Core document as "short about Hermes")



1.1 [Oh, the Places You'll Go](Usage-ideas): what's Hermes useful for.

02. Understanding Hermes (existing document, rewrite/enhance):
2.1 Roles, records, backends, etc.
2.2 Hermes components architecture: what serves which purpose
2.3 Hermes processes and API description
2.4 Hermes security model (brief extract from paper)

03. Using Hermes
3.1 Building Hermes, building and verifying dependencies
3.2 Building and using examples (tutorials: how to build simple object sharing thing w/ Hermes)

04. How to build your own Hermes-based application? 
4.1 General plan / how to approach building Hermes-based apps
4.2 Core components: Hermes client (https://github.com/cossacklabs/hermes-core/wiki/Hermes-client) (from C primitives to Python wrapper)
4.3 Core components: Hermes server (https://github.com/cossacklabs/hermes-core/wiki/Hermes-client_storages_interface) (from C primitives to Python wrapper)

05. Getting really deep
5.1 What's where: define function per file (crypto/utility/infrastructure)
5.2 How to change something in Hermes
5.3 Industrial tests
