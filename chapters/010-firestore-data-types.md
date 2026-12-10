# Chapter 010: Firestore Data Types

## Learning goal

In this chapter you will choose suitable Firestore value types, understand the difference between a field's name and its value, and avoid common type mismatches that break queries and application code. The examples use JavaScript-style values for readability; SDK constructors and serialization details vary by platform.

## A document is made of fields and values

A Firestore document is a map of field names to values. For example, a task might be represented as:

    title: "Read chapter"
    done: false
    priority: 2
    tags: ["study", "today"]
    owner: { uid: "user-7", displayName: "Mina" }

The field name `priority` is text identifying a property. Its value `2` is a number. Similar-looking values can still have different types: the number `2` is not the string `"2"`, and the Boolean `false` is not the string `"false"`.

## Common scalar types

### Strings

Strings hold text such as names, labels, email addresses, and status values.

    title: "Buy rice"
    status: "open"

Use a consistent set of values for fields such as status. For example, prefer `"open"`, `"in-progress"`, and `"done"` over mixing `"Done"`, `"finished"`, and `"complete"` for the same meaning.

### Numbers

Numbers are suitable for counts, scores, prices, and measurements. Firestore supports integer and floating-point number values; exact SDK representations can differ.

    quantity: 3
    rating: 4.5
    priceCents: 1299

For currency, storing integer minor units such as cents can avoid some floating-point rounding surprises. For example, represent $12.99 as `1299` cents and format it for display in the app.

### Booleans

Booleans represent a true-or-false state:

    isPublished: true
    isArchived: false

Do not save these as strings unless the text itself is actually needed. A Boolean field is easier to test and reason about than values such as `"yes"` and `"no"`.

### Null

`null` means a field is deliberately present with no value. It is different from a missing field. Use it only when that distinction is useful to your application. For example, a profile may have `middleName: null` while a draft profile may not have a `middleName` field at all.

## Structured values: maps and arrays

### Maps

A map groups named values inside a document:

    address:
      city: "Pune"
      postalCode: "411001"

Maps work well for small groups of properties that are read with their parent document. They are not a replacement for a separately growing collection of records.

### Arrays

An array stores an ordered list of values:

    tags: ["work", "urgent"]
    scores: [8, 9, 10]

Array elements should have a predictable type and meaning. A list that mixes user IDs, timestamps, and unrelated labels is difficult to validate and maintain. If list items need their own permissions, queries, or frequent independent updates, model them as documents instead.

## Time and location types

### Timestamps

A timestamp represents a point in time. It is appropriate for fields such as `createdAt`, `updatedAt`, and `dueAt`. Use timestamp values rather than storing formatted date text when you need chronological ordering or comparisons.

    createdAt: timestamp value
    dueAt: timestamp value

For a creation time assigned by the server, use the relevant server-timestamp transform in your SDK. It is a write operation instruction; after the write is committed, the stored field is a timestamp. A timestamp is not the same as a string like `"2026-12-10"`.

### Geopoints

A geopoint stores latitude and longitude as one geographic value:

    officeLocation: GeoPoint(18.5204, 73.8567)

Geopoints can represent a coordinate, but they do not automatically provide a full radius-search feature. Nearby-place queries usually need a deliberate geospatial indexing approach.

## References, bytes, and other specialized values

A document reference points to another Firestore document, for example a reference to `users/user-7`. References are useful when the relationship should be explicit, but they do not automatically copy the target document or enforce access to it.

Byte values store binary data. They have size constraints and are usually not the best place for large images or files; store those in an object-storage service and keep a path or URL plus metadata in Firestore.

Some SDKs also expose special value classes, such as document references, timestamps, and geopoints. Construct them with the SDK instead of guessing their internal serialized shape.

## Missing fields, null, and type consistency

These three records have different meanings:

    task-a: dueAt is absent
    task-b: dueAt is null
    task-c: dueAt is a timestamp

The first may mean “not configured,” the second may mean “explicitly cleared,” and the third is an actual due time. Decide which meaning your app needs and apply it consistently. Queries and security rules should be designed for the actual stored type and field presence.

Avoid changing a field's type over time. If `price` is a number in some documents and text in others, comparisons and sorting become surprising. When migrating a type, update readers and stored documents in a planned sequence.

## Example: a consistent event document

    events/event-42
      title: "Study group"
      startsAt: timestamp
      attendeeCount: 12
      isPublic: true
      tags: ["learning", "online"]
      host: reference to users/user-7
      location:
        city: "Pune"
        room: "A-3"

This design uses strings for labels, a timestamp for time, a number for a count, a Boolean for visibility, an array for a small set of tags, a reference for the host, and a map for compact location details.

## Exercises with answers

### Exercise 1

Should a task's `done` field be the Boolean `false` or the string `"false"`?

**Answer:** Use the Boolean `false`. It directly represents a true-or-false state and can be queried consistently.

### Exercise 2

You need to sort orders by when they were placed. Should `placedAt` be a formatted string or a timestamp?

**Answer:** Use a timestamp. It represents time as data and supports chronological comparisons without relying on string formatting.

### Exercise 3

Is a missing `phoneNumber` the same as `phoneNumber: null`?

**Answer:** No. One field is absent; the other is present with an explicit null value. Choose based on the meaning your application needs.

### Exercise 4

An item's price is $7.25. Give one safe integer-minor-unit representation.

**Answer:** Store `priceCents: 725`, and convert it to a display amount in the application.

### Exercise 5

Where should a 20 MB video usually be stored: as a Firestore bytes field or in file storage with metadata in Firestore?

**Answer:** Store the video in file/object storage and keep its path, owner, size, and other searchable metadata in Firestore.

### Exercise 6

What problem can occur if one document stores `rating` as `4` and another stores it as `"4"`?

**Answer:** They have different types. Numeric sorting, comparisons, validation, and application code may behave inconsistently.

## Solved challenge: model a book record

**Challenge:** A library needs each book to store a title, page count, availability, genres, publication time, and a small publisher address. Choose a type for each value.

**Solution:**

    books/book-123
      title: "The Quiet Forest"
      pageCount: 248
      isAvailable: true
      genres: ["fiction", "nature"]
      publishedAt: timestamp
      publisherAddress:
        city: "Delhi"
        country: "India"

Title and address text use strings; page count is a number; availability is a Boolean; genres are a small array of strings; publication time is a timestamp; and the compact address is a map. If publisher records need independent profiles or queries, store a publisher document and reference it instead.

## Chapter checklist

- [ ] I can distinguish a field name from its value and type.
- [ ] I use strings, numbers, Booleans, null, maps, and arrays for clear purposes.
- [ ] I use timestamps for time-based data and understand server timestamps as write transforms.
- [ ] I keep the same field type and meaning consistent across similar documents.
- [ ] I store large files outside Firestore and save their metadata or location in Firestore.
