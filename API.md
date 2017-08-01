# API and processes
Hermes API is a convenient library, which exposes the high-level functions of Hermes to consumer applications. Internally, it is a small wrapper around the Hermes-core remote APIs: it serialises requests from the consumer applications and forwards them to Hermes-core via communication channels. Since the requests may contain sensitive data, the communication channel between Hermes API and Hermes-core is encrypted and mutually authenticated through Secure Session from our [Themis cryptographic library](https://github.com/cossacklabs/themis). Since Secure Session is a stream-oriented protocol, the channel is also protected from replay attacks and request reordering.

Hermes mostly operates on data blocks/records (combined into documents/recordsets) bound to each other by semantic and context relationships. Access control can be assigned on per-record (per-block) basis, in other words – with record granularity. However, there are no restrictions on how to divide a recordset into records. Using the cryptographic operations outlined below, we can define all the 4 classic data manipulation algorithms (CRUD) and their rights management:

## Create (and grant access)
Creating a record consists of two phases:
- encrypting record data and putting it into the recordset (in an appropriate place of the Data store);
- distributing access control policy for that specific record.

> The process of granting access [...].

## Read
READ access – a permission for a user to read a record, decrypting it with a READ key.
It’s assumed that the system user/service is in the possession of the private part of its credential before performing the READ operation. To READ a record, the system user/service performs the following operations:

- downloads and unwraps READ key EU(KR) from the associated Keystore;
- downloads and decrypts the encrypted record EKR(R) from the recordset.

The system user/service does not download (nor is permitted to download) the record’s UT, which is considered to be a secret information with respect to the user with READ access.

## Update
It’s assumed that the system user/service ejected private part of its credential before performing the UPDATE. To UPDATE a record system, the user/service performs the following operations:

- downloads and unwraps encrypted READ and UPDATE keys – EU(KR), EU(KU) from the associated Keystore;
- downloads and decrypts the encrypted record EKR(R) from the recordset;
- calculates current record update tag: UT = MACKU(R);
- processes the record;
- calculates a new update tag for updated record: UTupd = MACKU(Rupd);
- encrypts the updated data with READ key EKR(Rupd);
- uploads UT, EKR(Rupd), UTupd to the recordset.

Upon receiving the abovementioned data, a recordset will verify that the entity performing the UPDATE possesses a valid UPDATE key by checking UT == UTold. If the equation holds, the data store will overwrite the record with the received EKR(Rupd), UTupd. This way the recordset never processes the records in plain text.


## Delete
Deleting records is a particular simplified case of record UPDATE, where Rupd == NULL, so there is no need for the updater to calculate and send EKR(Rupd).



## Revoke access
Abstractly speaking, if a system user/service A (who has READ/UPDATE access rights) wants to revoke READ or READ/UPDATE access rights from B to the record Ri, A should reconstruct current access control policy to Ri, then revoke all the READ or READ/UPDATE access rights for each system users/services who have certain access rights, and finally set a new access control policy to Ri, based on the former policy.

# Low-level API 

Apart from high-level calls, Hermes contains low-level API, which allows the developer to call parts of the process separately, for complex integration cases. The headers are located [here](https://github.com/cossacklabs/hermes-core/tree/master/include/hermes/mid_hermes_ll) and the implementations can be found [here](https://github.com/cossacklabs/hermes-core/tree/master/src/mid_hermes_ll).

However, the low-level API is not documented for the time being, and it is not recommended for use without interaction with Cossack Labs engineers. If you would still like to have your way with low-level API, contact us via info@cossacklabs.com. 

