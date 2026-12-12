# Chapter 022: Update Documents and Nested Fields

## Learning goal

You will update existing documents without accidentally replacing unrelated data. The examples use Firebase's modular Web SDK and explain the difference between `updateDoc` and `setDoc` with merge options.

## Update selected top-level fields

Use `updateDoc` when the document must already exist and you want to change selected fields:

    import { doc, updateDoc } from "firebase/firestore";

    const taskRef = doc(db, "tasks", "task-1");
    await updateDoc(taskRef, {
      done: true,
      updatedAt: new Date()
    });

Other fields such as `title` remain unchanged. If the document does not exist, `updateDoc` fails. Catch and handle the error.

## Set with merge when creation is allowed

Use `setDoc` with `{ merge: true }` when you want to create the document if absent and merge the supplied fields if present:

    import { doc, setDoc } from "firebase/firestore";

    const profileRef = doc(db, "users", userId);
    await setDoc(profileRef, {
      displayName: "Mina R."
    }, { merge: true });

Choose deliberately: if a missing document should be considered an error, `updateDoc` better expresses that rule. If an initial partial record is allowed, merge may be appropriate.

## Update one field inside a map

Suppose a document contains:

    preferences:
      theme: "light"
      emailUpdates: true

Use a dotted field path to update only the theme:

    await updateDoc(userRef, {
      "preferences.theme": "dark"
    });

The `emailUpdates` field remains. If you write the entire map as `preferences: { theme: "dark" }`, you may replace the map and remove other nested keys. For field names that contain special characters, use the SDK's field-path object rather than relying on dot notation.

## Arrays and atomic transforms

For simple membership changes, array transforms can update without a read-modify-write cycle:

    import { arrayRemove, arrayUnion, updateDoc } from "firebase/firestore";

    await updateDoc(userRef, {
      favoriteTopics: arrayUnion("firestore")
    });

    await updateDoc(userRef, {
      favoriteTopics: arrayRemove("old-topic")
    });

These are useful for small arrays. They do not make array entries independently addressable, and they are not a substitute for a subcollection when items grow or need their own fields and permissions.

## Numeric increments and server timestamps

The SDK supports transforms for common updates:

    import { increment, serverTimestamp, updateDoc } from "firebase/firestore";

    await updateDoc(taskRef, {
      viewCount: increment(1),
      updatedAt: serverTimestamp()
    });

Transforms avoid some client-side read/modify/write races. They do not automatically solve high-write contention on one document or validate whether a counter update is authorized. Use rules or trusted backend code to constrain updates.

## Prevent unwanted field changes

A secure update should preserve fields such as `ownerId`, `createdAt`, and server-verified totals. In security rules, compare the before and after document and allow only intended changed keys. Do not accept a whole client document as trustworthy just because the UI only edited one field.

Example rule idea (conceptual):

    allow update when caller owns the task
    and changed keys are limited to title, done, updatedAt
    and field values have approved types

The exact rules syntax is covered in later chapters.

## Handle stale UI and concurrent updates

If two users edit the same field, the last successful write may win. For coordinated state that depends on the current value, use a transaction. For a standalone increment or array membership change, use the corresponding atomic transform when suitable. Tell users when saving is pending and handle rejected writes.

## Example: edit task title safely

    async function renameTask(taskRef, input) {
      const title = input.trim();
      if (!title) throw new Error("Title cannot be empty.");

      await updateDoc(taskRef, {
        title,
        updatedAt: serverTimestamp()
      });
    }

Validate on the client for friendly feedback, and enforce allowed fields and ownership in rules. If the document disappeared, show a useful message rather than silently recreating it.

## Exercises with answers

### Exercise 1

Which method fails if the target document does not exist: `updateDoc` or `setDoc(..., { merge: true })`?

**Answer:** `updateDoc` fails for a missing document; merge-set can create it.

### Exercise 2

How do you change `preferences.theme` without replacing the other preference fields?

**Answer:** Use an update with the nested field path, such as `{ "preferences.theme": "dark" }`.

### Exercise 3

What could go wrong with writing `preferences: { theme: "dark" }` as a whole map?

**Answer:** It may replace the existing map and remove fields such as `emailUpdates`.

### Exercise 4

Which transform can add one to a numeric field without first reading it?

**Answer:** `increment(1)`.

### Exercise 5

Can a client be allowed to update `ownerId` just because the form does not show that field?

**Answer:** No. Rules must prevent clients from changing protected fields, regardless of the UI.

### Exercise 6

When should you prefer a transaction instead of a plain update?

**Answer:** When the write depends on reading the current value and must remain correct under concurrent changes.

## Solved challenge: safe profile preference update

**Challenge:** Update only the user's theme to `"dark"`, set `updatedAt` from the server, and leave all other preferences intact.

**Solution:**

    import { doc, serverTimestamp, updateDoc } from "firebase/firestore";

    const userRef = doc(db, "users", currentUser.uid);
    await updateDoc(userRef, {
      "preferences.theme": "dark",
      updatedAt: serverTimestamp()
    });

Handle errors in the caller. Rules should verify that the user updates only their own profile, that the theme is an allowed string, and that protected fields cannot be modified.

## Chapter checklist

- [ ] I choose `updateDoc` when an existing document is required.
- [ ] I choose merge-set only when create-if-missing behavior is intended.
- [ ] I update nested map fields without erasing siblings.
- [ ] I use transforms where appropriate and understand their limits.
- [ ] I protect ownership and server-controlled fields in rules.

## References

- [Update data](https://firebase.google.com/docs/firestore/manage-data/add-data#update-data)
