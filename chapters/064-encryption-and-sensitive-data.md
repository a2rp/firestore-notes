# Chapter 064: Encryption and Sensitive Data

## What you will learn

This chapter explains encryption in transit and at rest, the difference between default encryption and customer-managed keys, when application-side encryption may be useful, and how to avoid storing unnecessary sensitive information. Encryption is one part of security; it does not replace access control, safe key handling, or careful data design.

## 1. What encryption does

Encryption transforms readable data into a form that cannot be understood without the correct cryptographic key. It helps protect data if someone obtains access to a communication channel or storage media without authorization.

Encryption does not decide whether a logged-in user should read a document. If an application gives the wrong person permission, the service decrypts the document for that authorized request. Therefore, a secure system combines encryption with authentication, authorization, least privilege, monitoring, and data minimization.

## 2. Encryption in transit

When an application communicates with Firestore over a protected HTTPS connection, Transport Layer Security (TLS) helps protect data while it travels across the network. This reduces risks such as passive interception or modification in transit.

Your application still needs to:

- use the official SDK or a correctly configured HTTPS client;
- avoid sending data through an untrusted proxy;
- keep authentication tokens out of URLs and logs;
- validate server certificates rather than disabling certificate checks;
- avoid exposing private data in analytics or error messages.

TLS protects the connection. It does not hide data from the application endpoint or authorized database service that processes the request.

## 3. Encryption at rest

Cloud Firestore encrypts stored data at rest by default. In the default model, the service manages the encryption keys. The application does not need to encrypt each ordinary field manually to receive this storage protection.

Default at-rest encryption is useful, but it should not be confused with field-level secrecy from the application, database administrators, or an incorrectly authorized service identity. When an authorized request reads a document, the service returns its data in usable form.

## 4. Customer-managed encryption keys

Some organizations need to manage the keys that protect database data at rest. A customer-managed encryption key (CMEK) uses a key managed through a cloud key-management service. The organization can apply key access controls, auditing, and key lifecycle procedures according to the product's supported configuration.

CMEK adds operational responsibility. If the key is disabled, unavailable, misconfigured, or access is revoked, the database can become unavailable for reads and writes. Key rotation, recovery, IAM, and incident procedures must be tested. Availability and configuration options can depend on the Firestore edition, database location, and current product support; verify those before designing around CMEK.

CMEK protects specific at-rest data according to the documented scope. It does not mean every piece of metadata, in-memory value, or network transmission is encrypted with the customer key. Understand the exact scope and exceptions for your selected product configuration.

## 5. Application-side encryption

An application can encrypt selected values before writing them to Firestore. This can reduce exposure of those values to a database reader that lacks the application key. However, it introduces difficult responsibilities:

- keys must be generated, stored, rotated, backed up, and recovered safely;
- every authorized client or service needs a safe decryption path;
- lost keys may make data permanently unreadable;
- encrypted values are difficult to filter, sort, aggregate, or search;
- logs and error handling must not reveal plaintext;
- encryption must use a reviewed, standard cryptographic library and a suitable authenticated encryption mode.

Do not invent a cipher or use a password as an encryption key without a proper key-derivation design. Do not place a shared encryption key in client source code: an attacker can inspect downloaded code. For applications that need this design, use a security-reviewed key-management plan and test access, rotation, and recovery before production.

## 6. Choose which data to store

The safest sensitive value is often the one you do not collect. Before adding a field, ask whether the feature truly needs it, how long it is needed, and which roles need access. Store a reference or limited token rather than a complete credential when an integrated provider can safely handle the secret.

For example, a payment application should generally use a payment provider's approved tokenization flow rather than storing raw card credentials in an ordinary Firestore document. A profile may need a time zone but not a precise home address. A support record may need a masked identifier instead of a full authentication token.

Classify fields so rules and backend code can treat them appropriately:

    publicProfile: displayName, avatarReference
    privateProfile: contactEmail, preferences
    highlySensitive: regulated or secret values, if truly required

Avoid mixing fields with very different access needs into one document if that makes safe rules or reads difficult. Firestore reads are document-oriented, so granting access to one field does not necessarily mean other fields in that same document are hidden. Separate data by access boundary when necessary.

## 7. Key and credential handling

Never commit private keys, service-account files, signing secrets, or encryption keys to source control. Do not embed privileged credentials in browser or mobile application code. Use a managed secret store or the platform's workload identity mechanism for server applications. Grant each service identity only the permissions it needs.

Use a different key for a different purpose where appropriate. Plan rotation before a real incident. A safe rotation often includes accepting old and new keys during a controlled migration, rewriting or re-encrypting data, verifying access, then retiring the old key. The exact process depends on the encryption design; test it with non-production data.

## 8. Threat-model example

Suppose a document stores a private note:

    users/{uid}/privateNotes/{noteId}
      text: "..."
      createdAt: Timestamp

First, Security Rules should ensure only the owner or an explicitly authorized service can read the note. Server IAM should be restricted. Logs should avoid note text. Default encryption at rest and TLS protect storage and transport. If policy requires protection from a class of database operators or privileged service access, evaluate client-side encryption and its key lifecycle, indexing, and recovery tradeoffs. Do not add client-side encryption merely as a substitute for correct authorization.

## 9. Exercises with answers

### Exercise 1

Does encryption at rest automatically stop an authorized but over-privileged backend from reading a document?

**Answer:** No. The service decrypts data for authorized requests. Use least-privilege IAM and application authorization in addition to encryption.

### Exercise 2

What is the purpose of TLS for a Firestore request?

**Answer:** It protects data as it travels between the client or service and the API, including confidentiality and integrity protections for the connection.

### Exercise 3

Name one risk introduced by application-side encryption.

**Answer:** Losing the key can make data unrecoverable; key distribution, rotation, search, and indexing also become more complex.

### Exercise 4

Should a service-account private key be included in a web application's JavaScript bundle?

**Answer:** No. Browser code is visible to users. Keep privileged credentials in a trusted server environment and use least-privilege access.

### Exercise 5

Why might highly sensitive fields belong in a separate document from public profile fields?

**Answer:** Firestore rules grant access at the document level. Separating fields by access boundary can prevent a user who may read a public profile from also reading private values.

### Exercise 6

What can happen if a CMEK becomes unavailable or permissions are revoked?

**Answer:** The database may fail operations that need the key and become unavailable. Key access, recovery, monitoring, and incident procedures must be designed and tested.

## Solved design challenge

**Challenge:** A team wants to store a third-party service secret so that its mobile application can call that service directly. Propose a safer design.

**Solution:** Do not store the privileged secret in Firestore for the mobile app to read, and do not embed it in the mobile bundle. Keep the secret in a managed secret store accessible only to a trusted backend. The mobile app authenticates the user and calls the backend. The backend verifies the user, checks authorization and input, then calls the third-party service using the secret. Store only the minimum result data needed in Firestore, apply access rules, and ensure logs omit the secret and sensitive request contents. Rotate the credential through a tested process.

## Chapter checklist

- [ ] I can distinguish encryption in transit from encryption at rest.
- [ ] I know default encryption does not replace access control.
- [ ] I understand CMEK adds key availability and lifecycle responsibilities.
- [ ] I will minimize sensitive data and separate fields by access boundary.
- [ ] I will keep privileged credentials out of client code and source control.
- [ ] I will use reviewed cryptographic libraries and plan key recovery before application-side encryption.

## References

- [Firestore security](https://firebase.google.com/docs/firestore/security/overview)
