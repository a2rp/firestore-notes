# Chapter 011: References, Paths, and Field Paths

## Learning goal

Firestore uses paths to identify documents and collections, references to represent those paths in code, and field paths to identify properties inside documents. These ideas sound similar, but they solve different problems.

## Document paths and collection paths

A path names a location in a Firestore database. The path alternates between collections and documents:

    users/user-7                 collection / document
    users/user-7/orders          collection / document / collection
    users/user-7/orders/order-2  collection / document / collection / document

A document path has an even number of path segments. A collection path has an odd number. In SDK code, you normally use helper functions such as `doc(...)` and `collection(...)` to build references instead of manually concatenating arbitrary strings.

Example in JavaScript modular SDK style:

    const userRef = doc(db, "users", "user-7");
    const ordersRef = collection(db, "users", "user-7", "orders");
    const orderRef = doc(db, "users", "user-7", "orders", "order-2");

The exact import statements depend on the installed SDK version. The important idea is that `userRef` points to one document, `ordersRef` points to a collection, and `orderRef` points to one nested document.

## A reference is a typed pointer

A document reference represents one document location. It can be passed to operations that read, write, listen to, or delete that document. A collection reference represents a collection location and is used to build queries or add documents.

Think of a reference as a structured address. It does not contain the document's data by itself, and it does not grant permission to read that data. The database rules and caller's authentication still determine whether an operation is allowed.

For example, knowing a reference to `users/user-7` does not prove that the current user is user-7. Enforce ownership in security rules or trusted server logic.

## References stored as field values

An application may store a document reference in another document:

    tasks/task-1
      title: "Review notes"
      owner: reference to users/user-7

Or it may store the identifier as text:

    tasks/task-1
      ownerId: "user-7"

Use a document reference when a typed pointer to another Firestore document is useful. Use an ID string when you want a simple portable identifier or your data crosses system boundaries. Neither approach automatically fetches the related document, cascades changes, nor authorizes access to it.

## Field paths

A field path identifies a field within one document. A simple field name might be `status`. A nested map field can be addressed as `address.city` in APIs that accept a dotted field path.

    profile
      address
        city: "Pune"

The nested field path is `address.city`. It identifies a value inside a document; it is not a document path and does not point to another document.

Be careful with field names that contain dots or special characters. A string such as `settings.theme` is often interpreted as a path through nested maps, not as one literal field name containing a dot. Use your SDK's field-path type or escaping mechanism where needed.

## Collection group and document references

Subcollections can share the same name under different parent documents:

    users/user-7/orders/order-1
    users/user-8/orders/order-2

Each `orders` collection has its own parent, though the collection ID is the same. A collection-group query can search documents from every subcollection with that collection ID, subject to query and rules design. The path still uniquely identifies each result.

## Build paths from validated pieces

Avoid accepting an entire arbitrary path from an untrusted client and treating it as proof of ownership. Prefer separately validated IDs and build a reference at the intended location:

    const taskRef = doc(db, "users", currentUser.uid, "tasks", taskId);

Then security rules must independently check that the authenticated user may access the path. Client-side path construction improves clarity; it is not a security boundary.

## Common mistakes

1. **Confusing a reference with fetched data.** A reference identifies a location; perform a read to get a snapshot and its fields.
2. **Confusing a field path with a document path.** `profile.city` describes a nested field, while `users/user-7` identifies a document.
3. **Assuming a reference grants access.** Authorization is checked separately.
4. **Using unvalidated path segments.** Build references from validated IDs and enforce access with rules.
5. **Assuming a relationship auto-loads.** A reference does not automatically include the target document in a read.

## Exercises with answers

### Exercise 1

Is `projects/p-1/tasks/t-1` a collection path or document path?

**Answer:** It is a document path: four segments alternate between collection, document, collection, document.

### Exercise 2

What does a document reference contain: the document's field values or its location?

**Answer:** It represents the document's location. Read the document to obtain its field values.

### Exercise 3

In a document with `address.city`, is that a document path or a nested field path?

**Answer:** It is a nested field path inside one document.

### Exercise 4

Does saving `owner: reference to users/user-7` automatically read that user's profile?

**Answer:** No. It stores a pointer. The application must read the referenced document separately if needed.

### Exercise 5

Does knowing the path `users/user-7` prove that the caller may access it?

**Answer:** No. Security rules or trusted server authorization must decide whether the caller is allowed.

### Exercise 6

Why might `settings.theme` be ambiguous when passed as a plain string to an API?

**Answer:** The API may interpret it as a nested path (`theme` inside `settings`) rather than a literal field name containing a dot. Use the SDK's field-path handling when the literal name is required.

## Solved challenge: create references for a support ticket

**Challenge:** A support app stores a ticket under `customers/{customerId}/tickets/{ticketId}` and a reply under the ticket's `replies` subcollection. Identify each reference and the collection reference.

**Solution:**

    customerRef = document customers/customer-5
    ticketsRef = collection customers/customer-5/tickets
    ticketRef = document customers/customer-5/tickets/ticket-9
    repliesRef = collection customers/customer-5/tickets/ticket-9/replies
    replyRef = document customers/customer-5/tickets/ticket-9/replies/reply-1

The corresponding modular JavaScript construction can be expressed as:

    const customerRef = doc(db, "customers", customerId);
    const ticketsRef = collection(db, "customers", customerId, "tickets");
    const ticketRef = doc(db, "customers", customerId, "tickets", ticketId);
    const repliesRef = collection(db, "customers", customerId, "tickets", ticketId, "replies");
    const replyRef = doc(db, "customers", customerId, "tickets", ticketId, "replies", replyId);

The app should validate IDs and rules should verify the signed-in caller is allowed to access the selected customer and ticket.

## Chapter checklist

- [ ] I can tell a collection path from a document path.
- [ ] I understand that a reference identifies a location and a read returns data.
- [ ] I can distinguish document paths from nested field paths.
- [ ] I do not treat an ID or reference as authorization.
- [ ] I build paths from validated IDs and enforce access independently.
