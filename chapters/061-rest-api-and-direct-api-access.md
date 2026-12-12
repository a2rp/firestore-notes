# Chapter 061: Firestore REST API and Direct API Access

## What you will learn

This chapter introduces Firestore's HTTP REST API. You will learn what an endpoint is, how requests and responses are shaped, how Firestore represents data in REST JSON, how to authenticate, and when direct HTTP access is a sensible choice. You will also solve practice questions and a small request-design challenge.

## 1. What is a REST API?

An API is a defined way for one program to ask another program to do work. A REST API exposes operations through HTTP requests. A request usually contains:

- an HTTP method such as `GET`, `POST`, `PATCH`, or `DELETE`;
- a URL that identifies the resource or operation;
- headers, such as an authorization token and content type;
- sometimes a JSON request body.

The server returns an HTTP status and often a JSON response. For example, `GET` commonly reads data, `POST` often creates or runs an operation, `PATCH` updates a resource, and `DELETE` removes a resource. Always follow the semantics of the particular endpoint rather than assuming every API uses methods identically.

Firestore also has client libraries. They provide language-friendly APIs and features such as offline behavior and live listeners in supported environments. Direct REST calls can be useful for scripts, simple integrations, or environments where an HTTP request is a natural fit. They do not automatically give an application every client-library feature.

## 2. Firestore resource names and URLs

Firestore identifies a document by its project, database, and path. A REST resource name resembles:

    projects/PROJECT_ID/databases/(default)/documents/collection/documentId

For example:

    projects/study-demo/databases/(default)/documents/books/book-42

A REST endpoint combines an API host, a version, and a resource path. A read is conceptually a `GET` to the document resource; creating a document uses a create endpoint; a query uses an operation endpoint such as `runQuery`. The database name is normally `(default)` unless the project uses another database ID.

When writing commands, replace placeholders with your own project ID and resource path. Do not paste a real access token into a shared file, terminal recording, or source repository.

## 3. A simple document read

An authenticated request to read a document is conceptually:

    GET https://firestore.googleapis.com/v1/projects/PROJECT_ID/databases/(default)/documents/books/book-42
    Authorization: Bearer ACCESS_TOKEN

If the document exists and the caller is authorized, the response includes its resource name and fields. The REST representation is not identical to the object shape returned by every client SDK. A field is wrapped with a type key. For example, a string field can appear like:

    {
      "fields": {
        "title": { "stringValue": "Small Garden" },
        "available": { "booleanValue": true },
        "copies": { "integerValue": "4" }
      }
    }

Notice that `integerValue` can be represented as a JSON string in the REST resource format. Follow the REST schema when manually building bodies; do not assume every value is written as ordinary JSON primitives.

## 4. REST value types

Firestore's REST document format uses typed value objects. Common examples include:

    { "stringValue": "hello" }
    { "booleanValue": false }
    { "integerValue": "12" }
    { "doubleValue": 3.5 }
    { "nullValue": null }
    { "timestampValue": "2026-12-10T12:00:00Z" }
    { "arrayValue": { "values": [ { "stringValue": "red" } ] } }
    { "mapValue": { "fields": { "city": { "stringValue": "Pune" } } } }

This type wrapper is important when you create or update a document manually. The REST API schema defines special representations for timestamps, bytes, references, arrays, maps, and numeric values. Let a maintained client library serialize these values when possible, especially for complex data.

## 5. Creating and updating a document

A create request supplies fields in the REST document shape. A simplified request body could look like:

    {
      "fields": {
        "title": { "stringValue": "Small Garden" },
        "available": { "booleanValue": true },
        "copies": { "integerValue": "4" }
      }
    }

The endpoint determines the collection and can accept a document ID or allow the service to generate one, depending on the method and parameters. A `PATCH` request updates a document. Update masks can constrain which fields are changed; without careful masks and body construction, a caller may replace or affect more data than intended. Read the endpoint's behavior before composing an update.

For instance, if the intent is only to change `available`, design the request so that only that field is updated. Do not accidentally resend a partial object in a way that erases fields you meant to preserve.

## 6. Queries over REST

Firestore query requests are JSON too. A simplified structured query can specify a collection, a filter, and an ordering. Conceptually, to find books whose `available` field is true, the request describes:

    collection: books
    filter: available equals true

The actual REST request uses the structured-query schema with typed field values. The response can stream one result per response object, and an empty query can still return metadata such as a read time. Handle pagination and result limits deliberately; do not assume a query response will contain every record in a large collection.

Indexes and Firestore query constraints still apply to REST requests. Switching from an SDK to REST does not make an unsupported query valid or bypass index requirements.

## 7. Authentication and authorization

The REST API requires an accepted credential. A Firebase Authentication ID token represents a signed-in user. Google OAuth credentials are commonly used by trusted server applications and administrative tooling. Send the credential in an `Authorization` header using the bearer-token form.

For requests authenticated as a Firebase user, Firestore Security Rules apply. A request is allowed only when the rules permit that user to perform the operation on that resource. A server using privileged Google credentials or an Admin SDK operates under server-side IAM permissions and does not rely on client Security Rules in the same way. Keep privileged credentials on trusted servers; never embed service-account credentials in a browser or mobile application.

An API key identifies a project for some Firebase APIs; it is not a secret password and does not replace user authentication or database authorization. Do not treat an API key as proof that a caller may read or write a document.

Tokens expire. A robust integration obtains and refreshes credentials through the proper identity flow, handles an authentication error safely, and never logs raw tokens.

## 8. HTTP status codes and error handling

The HTTP status gives an initial clue:

- `200` or another success status: the request completed;
- `400`: the request body, path, or parameter may be invalid;
- `401`: the credential is missing, invalid, or expired;
- `403`: the caller is authenticated but not permitted, or lacks required permission;
- `404`: the resource may not exist;
- `429`: a request or quota limit may have been reached;
- `5xx`: a server-side or transient service problem may have occurred.

Read the response body too: it usually contains structured error details. Do not retry every failure blindly. A malformed request will keep failing; a permission denial needs a policy change; a transient failure may be retryable with exponential backoff and jitter. For writes, make retries safe by using stable document IDs or an idempotent workflow where appropriate.

## 9. Choosing REST, SDK, or server library

Use a client SDK when you need the platform's integrated user authentication, local cache, offline support, listeners, or idiomatic query APIs. Use REST when a small HTTP integration or controlled script benefits from direct requests and you can correctly handle credentials, serialization, pagination, and retries. Use an Admin/server library for trusted backend work where IAM-based access, server validation, and privileged operations are appropriate.

Avoid adding a custom REST layer just to make a browser talk to Firestore if a supported SDK already meets the need. A custom layer creates more places to get token refresh, serialization, errors, and access control wrong.

## 10. Safe request checklist

Before sending a request, check:

1. Is the project and database resource name correct?
2. Is the HTTP method appropriate for the operation?
3. Is the body encoded using the REST typed-value schema?
4. Is the bearer token current and appropriate for this caller?
5. Are Security Rules or server IAM permissions set up as intended?
6. Are result limits, pagination, and retries handled?
7. Are secrets excluded from logs, screenshots, and committed files?

## Exercises with answers

### Exercise 1

What are the main parts of an HTTP request to a Firestore REST endpoint?

**Answer:** The method, resource URL, headers such as authorization and content type, and a request body when that endpoint requires one.

### Exercise 2

In a manually constructed REST document, how should you represent a string field named `title` with value `"Notebook"`?

**Answer:** Use the typed REST form: `"title": { "stringValue": "Notebook" }` inside the document's `fields` map.

### Exercise 3

Does a Firebase API key by itself authorize a caller to read a private Firestore document?

**Answer:** No. Authentication and authorization are separate. The request needs an accepted credential, and Security Rules or server-side IAM must permit the operation.

### Exercise 4

You receive `401`. Name two reasonable checks before changing database rules.

**Answer:** Check that the bearer token is present and has not expired, and confirm that the integration obtained the right kind of token for the endpoint.

### Exercise 5

Does using REST remove the need for a composite index when a query requires one?

**Answer:** No. REST uses the same Firestore query model and index requirements.

### Exercise 6

Why should an application avoid retrying every `400` response automatically?

**Answer:** A `400` usually indicates a malformed request or invalid parameter. Repeating the same request will not fix it and can waste quota or create noisy logs.

## Solved request-design challenge

**Challenge:** A small trusted service needs to read `books/book-42`, while a browser client should read only books allowed by its signed-in user's rules. Explain the credential approach for each and one safety rule.

**Solution:** The browser obtains a Firebase Authentication ID token for the signed-in user and sends it as a bearer credential. The request is evaluated under Firestore Security Rules for that user. The trusted service uses a server identity with the required IAM permissions and keeps its credentials only in a protected server environment. It must not copy its privileged credential into browser code. Both callers should handle expired credentials and should avoid logging tokens.

## Chapter checklist

- [ ] I can describe an HTTP request and response.
- [ ] I understand that REST document fields use typed JSON values.
- [ ] I can distinguish authentication from authorization.
- [ ] I know REST does not bypass rules, indexes, or query constraints.
- [ ] I can choose between an SDK, REST, and a trusted server library based on the job.

## References

- [Firestore REST API](https://firebase.google.com/docs/firestore/use-rest-api)
