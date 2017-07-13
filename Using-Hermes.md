Hermes is a library, which enables achieving certain properties within your application. This section is a brief explanation how you can achieve this. 

When creating Hermes, we tried to make it as independent as possible from the way the data is transmitted and stored. For work with transport and storage of data, Hermes includes interfaces, but not implementations.

To use Hermes, a user needs to implement its infrastructure - the means of data transportation and storage. 

For demonstration purpose of using Hermes, the current repository includes a number of examples, the infrastructure of which is implemented in the following manner:

Transport: TCP/IP sockets with Themis Secure Session security.
Storage: File system.