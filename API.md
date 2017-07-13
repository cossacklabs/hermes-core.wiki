# API and processes
Hermes API is a convenient library, which exposes Hermes high-level functions to consumer applications. Internally, it is a small wrapper around Hermes core remote APIs: it serialises requests from consumer applications and forwards them to Hermes core via communication channels. Since the requests may contain sensitive data, the communication channel between Hermes API and Hermes core is encrypted and mutually authenticated using Secure Session from our Themis cryptographic library. Also because Secure Session is a stream-oriented protocol, the channel is also protected from replay attacks and request reordering.

## Create
also prom paper

## Read
READ access – a permission for a user to read a record, decrypting it with a READ key.
It’s assumed that the system user/service is in the possession of the private part of its credential before performing the READ operation. To READ a record, the system user/service performs the following operations:

- downloads and unwraps READ key EU(KR) from the associated keystore;
- downloads and decrypts the encrypted record EKR(R) from the recordset.

The system user/service does not download (nor is permitted to download) the record’s UT, which is considered to be a secret information with respect to the user with READ access

## Update
It’s assumed that the system user/service ejected private part of its credential before performing the UPDATE. To UPDATE a record system, the user/service performs the following operations:

- downloads and unwraps encrypted READ and UPDATE keys – EU(KR), EU(KU) from the associated keystore;
- downloads and decrypts the encrypted record EKR(R) from the recordset;
- calculates current record update tag: UT = MACKU(R);
- processes the record;
- calculates a new update tag for updated record: UTupd = MACKU(Rupd);
- encrypts the updated data with READ key EKR(Rupd);
- uploads UT, EKR(Rupd), UTupd to the recordset.

Upon receiving the above-mentioned data, a recordset will verify that the entity performing the UPDATE possesses a valid UPDATE key by checking UT == UTold. If the equation holds, the data store will overwrite the record with the received EKR(Rupd), UTupd. This way the recordset never processes the records in plain text.


## Delete
Deleting records is a particular simplified case of record UPDATE, where Rupd == NULL, so there is no need for the updater to calculate and send EKR(Rupd).

## Grant access
practically matchess access distr policy in paper

## Revoke access
in paper (in crypto operations)

# Low level API 

Apart from high-level calls, Hermes contains low-level API, which allows the developer to call parts of the process separately, for complex integration cases. It is located in ... 

However, it is far from being documented and is not recommended for use without interaction with Cossack Labs engineers.

