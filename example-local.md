# Local CLI example

The main Hermes client class is `mid_hermes_t` located in `include/hermes/mid_hermes/mid_hermes.t`, and We recomend to use only this class for hermes-based application. However, in some cases using of `mid_hermes_t` is not very comfortable. In this cases low level mid_hermes (include/hermes/mid_hermes_ll/...) may be more useful.

## low level mid_hermes
low level interface of mid_hermes include next 4 classes:

1. `mid_hermes_ll_block_t` - main data block type
2. `mid_hermes_ll_buffer_t` - {data, size} type
3. `mid_hermes_ll_user_t` - user type
4. `mid_hermes_ll_tocken_t` - read/update token type

Using of low level interface, require to control all communication and data, keys and tokens storage by user. Use it very carefully.

hermes-core repository include example of usage low level mid_hermes in `docs/examples/c/mid_hermes_low_level` directory.

example not use any communication and assume that all parts of hermes are located on local machine.
to build low level example type:
```
$ cd docs/examples/c/mid_hermes_low_level
$ make
$ docs/examples/c/mid_hermes_low_level/hermes_client_ll --help
using: hermes_client_low_level <user id> <base64 encoded user private key> <command> <name of file for proceed> <meta> <for user>.
           <user id>                         - user identifier (user needs to be registered in Credential store);
           <base64 encoded user private key> - base64 encoded private key of the user;
           <command>                         - executes the command to be performed by the client, see below;
           <name of file to be processed>    - filename of the file to be processed (file name is used as block ID in Hermes);
           <meta>                            - some data associated with a file that is stored in the database in plaintext;
           <for user>                        - identifier of the user for which permissions are provided/revoked from (this information is needed by some commands).

commands:
           ba -  add <name of file to be processed> block with <meta> to Hermes system
           br -  read <name of file to be processed> block with <meta> from Hermes system
           bu -  update <name of file to be processed> block with <meta> in Hermes system
           bd -  delete <name of file to be processed> block from Hermes system
           u -   rotate <name of file to be processed> block from Hermes system
           rgr - grant read access for <for user> to <name of file to be processed> block in Hermes system
           rgu - grant update access for <for user> to <name of file to be processed> block in Hermes system
           rdr - deny read access for <for user> to <name of file to be processed> block in Hermes system
           rdu - deny update access for <for user> to <name of file to be processed> block in Hermes system
```