# Chapter 020: Create Documents

## Learning goal

You will create Firestore documents with either a chosen ID or an auto-generated ID, understand when `setDoc` replaces data, and handle write success and failure. Examples use the modular Firebase Web SDK.

## Before writing

Your application must initialize Firebase and obtain a Firestore instance called `db`. The examples assume that setup has already happened. Import functions from `firebase/firestore` and use `await` inside an `async` function.

Choose the document path, required fields, ownership model, and validation rules before sending the write. Firestore is schemaless, but your application should still write a consistent document shape.

## Create with a chosen document ID

Use `doc` and `setDoc` when the ID is known and meaningful:

    import { doc, setDoc } from "firebase/firestore";

    const userId = "user-7";
    const userRef = doc(db, "users", userId);

    await setDoc(userRef, {
      displayName: "Mina",
      joinedAt: new Date()
    });

This writes to `users/user-7`. If that document already exists, `setDoc` without merge options replaces its field data with the data supplied. Do not use it casually when you intend to preserve fields.

You can also create predictable singleton records, such as `appConfig/public`, if the access policy is carefully restricted.

## Create with a generated ID

Use `addDoc` when creating a new independent record and no natural ID exists:

    import { addDoc, collection } from "firebase/firestore";

    const tasksRef = collection(db, "tasks");
    const taskRef = await addDoc(tasksRef, {
      title: "Practice Firestore writes",
      done: false,
      ownerId: currentUser.uid,
      createdAt: new Date()
    });

    console.log("Created task:", taskRef.id);

The returned reference includes the generated ID. Keep it if the app needs to open or update that task immediately. Store a timestamp separately when the app needs chronological sorting; generated IDs should not be treated as timestamps.

## Generate the ID before writing

Sometimes the UI needs the ID before the network write begins. Create a reference with an auto-ID, then write it:

    import { collection, doc, setDoc } from "firebase/firestore";

    const taskRef = doc(collection(db, "tasks"));
    const taskId = taskRef.id;

    await setDoc(taskRef, {
      title: "Prepare a demo",
      done: false,
      ownerId: currentUser.uid
    });

This can support optimistic UI updates, but the interface still needs to show whether the write eventually succeeds.

## Merge selected fields with setDoc

If you want to add or update only fields provided without replacing unrelated existing fields, use merge options:

    await setDoc(
      doc(db, "users", userId),
      { displayName: "Mina R." },
      { merge: true }
    );

This is useful when creating a partial profile record or saving one settings field. Think carefully about nested maps: merge behavior and field paths should match your intent. For an update that must fail if the document is absent, use the update API instead.

## Validate and handle errors

Do basic validation in the UI to give helpful feedback, and enforce important constraints in security rules or trusted server code:

    async function createTask(title) {
      const cleanTitle = title.trim();
      if (cleanTitle.length === 0) {
        throw new Error("Enter a task title.");
      }

      const taskRef = await addDoc(collection(db, "tasks"), {
        title: cleanTitle,
        done: false,
        ownerId: currentUser.uid,
        createdAt: serverTimestamp()
      });
      return taskRef.id;
    }

Call it with error handling:

    try {
      const id = await createTask(titleInput.value);
      showMessage("Task saved: " + id);
    } catch (error) {
      showMessage("Could not save the task. Check your connection and access.");
      console.error(error);
    }

Use `serverTimestamp()` from the SDK when you want the server to assign the timestamp. The client-side `new Date()` is useful for examples and local app data, but the user's device clock may be inaccurate.

## Make writes safe against duplicate submissions

If a user double-clicks “Create,” `addDoc` can create two documents. Disable the submit button while a request is pending or use an idempotency key / stable document ID for an operation that must not duplicate. Backend workflows should also be designed for retries.

Do not place secrets, server credentials, or trusted prices in the client write. A malicious client can modify its own code and send different values. Validate authoritative data on a trusted backend.

## Common mistakes

- Calling `setDoc` on an existing document and unintentionally replacing fields.
- Forgetting to use the returned ID from `addDoc`.
- Assuming generated IDs are chronological.
- Sending an empty or malformed document because validation exists only in the UI.
- Showing success before awaiting the promise.
- Trusting client-supplied ownership or payment values without rules/server checks.

## Exercises with answers

### Exercise 1

Which method is appropriate when the authenticated UID should be the exact profile document ID?

**Answer:** Use `setDoc(doc(db, "users", uid), data)` because the ID is known and stable.

### Exercise 2

Which method can generate a new ID for a task automatically?

**Answer:** `addDoc(collection(db, "tasks"), data)`.

### Exercise 3

What can happen if `setDoc` writes to an existing document without merge options?

**Answer:** Its existing fields can be replaced by the supplied document data.

### Exercise 4

Why should you keep the `DocumentReference` returned by `addDoc`?

**Answer:** It provides the new document's ID and path for navigation, updates, or later operations.

### Exercise 5

Why might `serverTimestamp()` be preferable to trusting a client clock for `createdAt`?

**Answer:** Client clocks may be inaccurate or manipulated; the server timestamp gives a server-assigned time value.

### Exercise 6

Is a UI check that `price > 0` enough to guarantee the stored price is legitimate?

**Answer:** No. Client validation improves the user experience, but authoritative values must be enforced by rules where possible or trusted server code.

## Solved challenge: create a private note

**Challenge:** Write a Web SDK function that creates a note with a generated ID, title, body, owner UID, false `pinned` flag, and server creation timestamp. Return the new ID and handle invalid titles.

**Solution:**

    import { addDoc, collection, serverTimestamp } from "firebase/firestore";

    async function createNote(db, user, title, body) {
      const cleanTitle = title.trim();
      if (!cleanTitle) {
        throw new Error("A note title is required.");
      }

      const noteRef = await addDoc(collection(db, "notes"), {
        title: cleanTitle,
        body,
        ownerId: user.uid,
        pinned: false,
        createdAt: serverTimestamp()
      });

      return noteRef.id;
    }

The app should catch errors when calling the function. Rules must verify the authenticated caller owns the new note and that its fields have allowed types. If the app requires exactly one note per external key, use a deliberate stable ID or idempotency design instead of always generating a new one.

## Chapter checklist

- [ ] I can create records with a chosen ID or generated ID.
- [ ] I understand `setDoc` overwrite versus merge behavior.
- [ ] I retain the generated document reference when needed.
- [ ] I await writes and handle failures.
- [ ] I enforce security and trusted values beyond client-side validation.

## References

- [Add data to Cloud Firestore](https://firebase.google.com/docs/firestore/manage-data/add-data)
