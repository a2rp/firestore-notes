# Chapter 045: Validate Fields and Allowed Changes

## Learning goal

Firestore rules can validate document shape, field types, allowed values, and which fields change during an update. This chapter applies those checks to a task document and explains why validation must cover both create and update.

## Create validation checks the proposed document

During a create, `request.resource.data` contains the document the client wants to store. You can require fields and prevent unexpected fields with `keys().hasAll()` and `keys().hasOnly()`.

Example shape:

    allow create: if request.auth != null
      && request.resource.data.keys().hasAll(['title', 'done', 'ownerId'])
      && request.resource.data.keys().hasOnly([
           'title', 'done', 'ownerId', 'createdAt', 'updatedAt'
         ]);

`hasAll` requires the listed fields. `hasOnly` forbids keys outside the allowed list. Combine both when some fields are required and others optional.

## Validate types and values

Rules can check that a value has a type and meets simple constraints:

    request.resource.data.title is string
    request.resource.data.done is bool
    request.resource.data.title.size() > 0
    request.resource.data.title.size() <= 120

You can restrict a status to a set of approved strings:

    request.resource.data.status in ['open', 'in-progress', 'done']

Validation should reflect the actual schema. Avoid allowing arbitrary extra fields for important collections, because future clients may accidentally write privileged values such as `role`, `ownerId`, or `billingStatus`.

## Create and update have different data views

For an update:

- `resource.data` is the current stored document.
- `request.resource.data` is the full proposed document after the update.

An update that changes one field still has the complete resulting document in `request.resource.data`. Use this to validate invariants such as owner ID matching and required fields staying present.

## Restrict changed fields

Compare old and proposed data to find changed keys:

    let changed = request.resource.data.diff(resource.data).affectedKeys();

Then allow only safe fields:

    changed.hasOnly(['title', 'done', 'updatedAt'])

This is stronger than only listing forbidden fields: new protected fields remain disallowed until you intentionally add them to the allowlist. Protected values such as `ownerId`, `createdAt`, `role`, and server-calculated totals should not be user-editable unless the product explicitly requires it.

## Complete example: owner task rules

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /tasks/{taskId} {
          function signedIn() {
            return request.auth != null;
          }

          function validTaskData() {
            return request.resource.data.keys().hasAll(
                     ['title', 'done', 'ownerId'])
              && request.resource.data.keys().hasOnly(
                   ['title', 'done', 'ownerId', 'createdAt', 'updatedAt'])
              && request.resource.data.title is string
              && request.resource.data.title.size() > 0
              && request.resource.data.title.size() <= 120
              && request.resource.data.done is bool;
          }

          allow create: if signedIn()
            && request.resource.data.ownerId == request.auth.uid
            && validTaskData();

          allow get, list: if signedIn()
            && resource.data.ownerId == request.auth.uid;

          allow update: if signedIn()
            && resource.data.ownerId == request.auth.uid
            && request.resource.data.ownerId == resource.data.ownerId
            && request.resource.data.createdAt == resource.data.createdAt
            && request.resource.data.diff(resource.data).affectedKeys()
                 .hasOnly(['title', 'done', 'updatedAt'])
            && validTaskData();

          allow delete: if signedIn()
            && resource.data.ownerId == request.auth.uid;
        }
      }
    }

This is an educational starting point. If `createdAt` is optional or server-controlled, adapt the field requirements. Test the exact rules in the emulator. A list query still needs an owner constraint because rules do not filter results.

## Rules cannot validate every complex schema easily

Rules have expression, function-call, and document-lookup limits. They are not a general-purpose application server. Keep validation focused and use trusted backend code for complex workflows or external checks. Server libraries bypass Firestore Security Rules, so the backend must perform its own authorization and validation.

## Test malformed and malicious writes

Test at least:

- missing required title
- title is a number instead of a string
- title is empty or too long
- `ownerId` is another user's UID
- an unexpected `isAdmin` or `price` field is added
- update attempts to change `createdAt` or `ownerId`
- valid owner update changes `done`

Both allowed and denied cases matter. A rule that accepts the normal form does not automatically reject malicious extra keys.

## Exercises with answers

### Exercise 1

Which data object contains the proposed full document on create?

**Answer:** `request.resource.data`.

### Exercise 2

What does `keys().hasAll(['title', 'done'])` enforce?

**Answer:** The document includes both `title` and `done` keys.

### Exercise 3

What does `keys().hasOnly([...])` enforce?

**Answer:** The document contains no keys outside the listed allowlist.

### Exercise 4

How can a rule determine which fields changed during an update?

**Answer:** Use `request.resource.data.diff(resource.data).affectedKeys()`.

### Exercise 5

Why is an update allowlist often safer than only forbidding `ownerId`?

**Answer:** New fields are denied by default until deliberately allowed, rather than becoming editable automatically.

### Exercise 6

If a user may update `title`, should rules trust that the client form sends a string?

**Answer:** No. Validate the type and length in rules or trusted backend code.

## Solved challenge: protect a review document

**Challenge:** A review requires a numeric score from 1 through 5, text under 1,000 characters, and an `authorId` matching the caller. Authors may edit only score and text after creation.

**Solution:** On create, require `score`, `text`, and `authorId`, allow only those fields plus any deliberate timestamps, check `score is int` and `score >= 1 && score <= 5`, check `text is string` and a maximum length, and require `authorId == request.auth.uid`. On update, require the stored author to match the caller, preserve `authorId` and `createdAt`, allow only `score`, `text`, and perhaps `updatedAt` in `affectedKeys()`, and repeat type/range validation against `request.resource.data`. Test invalid scores, oversized text, extra fields, and another user's write in the emulator.

## Chapter checklist

- [ ] I validate required and allowed fields on create.
- [ ] I check types, lengths, and enumerated values.
- [ ] I understand old versus proposed data on update.
- [ ] I allowlist changed fields and protect server-owned values.
- [ ] I test malformed and unauthorized writes in the emulator.

## References

- [Rules conditions](https://firebase.google.com/docs/firestore/security/rules-conditions)
