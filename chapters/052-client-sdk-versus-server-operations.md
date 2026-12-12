# Chapter 052: Client SDK versus Server Operations

## Learning goal

Firestore can be accessed directly from Web/mobile clients or through a trusted backend. This chapter compares the two models and helps decide which operations belong on each side.

## Direct client SDK access

With a Firebase client SDK, the app communicates with Firestore using the signed-in user's identity. Security Rules evaluate requests, and supported client SDKs can offer realtime listeners and offline cache behavior.

Good client operations often include:

- reading a user's own profile or tasks
- listening to a bounded chat query
- writing a user's draft or preference
- showing offline-capable content

Every client write should be safe under hostile input because users can modify their app. Rules validate access and data shape.

## Server-side operations

A trusted server uses an Admin SDK or server client library with IAM credentials. It can run privileged workflows, integrate with external systems, and keep secrets off the client. Server libraries generally bypass Firestore Security Rules, so the application must authenticate and authorize the caller itself.

Good server operations often include:

- payment, billing, or inventory decisions
- assigning roles and custom claims
- cross-user administration
- trusted price calculations
- secret-backed API integration
- cleanup, migration, or bulk processing

## Choose based on trust, latency, and offline needs

Ask these questions:

    Does the operation need an offline-friendly client experience?
    Can a user safely perform it under strict rules?
    Does it need a secret or privileged cross-user access?
    Does it depend on an authoritative server-side value?
    How much latency does an extra API hop add?
    How will the backend authenticate and authorize each request?

Do not route every read through a server just because it feels safer; direct client access with well-designed rules is a core Firebase pattern. Conversely, do not put trusted business logic in the client just to avoid an API endpoint.

## Hybrid design

A common application uses both:

    Client: read public catalog and user's own records with rules
    Server: verify payment and create an order with Admin SDK
    Client: listen for order status after trusted server update

The client can request an operation, but the server validates the user, recalculates trusted values, and commits authoritative state. The client then reads only the safe fields allowed by rules.

## Security differences to remember

Client SDK:

    Authentication token -> Firestore Security Rules -> operation

Server SDK:

    IAM service identity -> privileged operation; app authorization is your responsibility

An Admin SDK endpoint that trusts a client-supplied UID or amount can be more dangerous than a direct client write. Verify identity tokens, validate inputs, and keep IAM permissions narrow.

## Cost, performance, and operations

Direct reads can reduce server infrastructure and round trips, but rules lookups and listeners may add cost. A backend can batch, cache, or aggregate work, but it adds hosting, monitoring, deployment, and authorization responsibilities. Measure the actual workflow.

Server-side operations typically do not provide client offline persistence. If offline users create intent, the app may queue a request and the server can validate it after reconnecting. Show pending versus completed state accurately.

## Exercises with answers

### Exercise 1

Which SDK model normally uses Firestore Security Rules for access checks: direct Web client or Admin SDK server?

**Answer:** Direct Web/mobile client requests are checked by Security Rules; Admin SDK server calls generally bypass them.

### Exercise 2

Where should a trusted payment total be calculated?

**Answer:** In trusted server code using authoritative catalog/pricing data, not solely in a modifiable client.

### Exercise 3

Can a direct client app safely read a user's own tasks?

**Answer:** Yes, when rules restrict access correctly and queries satisfy those rules.

### Exercise 4

What must a backend do before using Admin SDK for a user's request?

**Answer:** Verify the user's identity, authorize the requested operation, and validate the input because Security Rules will not do it for the backend call.

### Exercise 5

What is a tradeoff of routing all reads through a custom API?

**Answer:** It adds infrastructure and latency, while the backend must handle scaling, auth, monitoring, and caching.

### Exercise 6

Can a server endpoint provide offline persistence to a mobile client automatically?

**Answer:** No. Client offline behavior is handled by client SDK/cache and queued operations; the server endpoint must be contacted when connectivity returns.

## Solved challenge: choose access paths for a store app

**Challenge:** A store app lists public products, lets users save favorites, and completes purchases using current prices and inventory. Choose client or server access.

**Solution:** The client can query public product records and its own favorite records directly under strict rules. A purchase should be sent to a trusted backend that verifies the user's identity, fetches current prices and inventory, checks availability transactionally, creates the order, and records payment through an idempotent workflow. The client can then read permitted order status. Do not let a client write its own final price, payment success state, or stock decrement.

## Chapter checklist

- [ ] I use direct client access for user-scoped operations that rules can secure.
- [ ] I use trusted server code for secrets and authoritative business decisions.
- [ ] I remember server SDKs bypass Firestore Security Rules.
- [ ] I authenticate and authorize every server endpoint.
- [ ] I communicate offline pending state and measure latency/cost tradeoffs.

## References

- [Server client libraries](https://firebase.google.com/docs/firestore/client/libraries)
