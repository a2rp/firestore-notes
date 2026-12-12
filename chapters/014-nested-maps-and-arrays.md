# Chapter 014: Nested Maps and Arrays

## Learning goal

Maps and arrays let one Firestore document hold structured values. This chapter explains how to read and update them, when they are convenient, and when a separate collection is a better fit.

## Maps group named fields

A map is a set of named values nested inside a document. For example:

    users/user-7
      displayName: "Mina"
      preferences:
        theme: "dark"
        weeklySummary: true

The nested values can be read as `preferences.theme` and `preferences.weeklySummary` in SDK APIs that accept nested field paths. A map helps keep related, bounded settings together with the profile.

Maps may contain other maps, but keep nesting understandable. A very deep shape can make rules, updates, and application code harder to follow.

## Arrays store ordered lists

An array is useful for a short, bounded list where the whole list is usually read together:

    tags: ["work", "urgent"]
    colorPalette: ["navy", "teal", "cream"]

Array order is meaningful for display. For membership checks, Firestore SDKs provide query operators such as array-contains for supported cases. Arrays are not relational tables: you cannot treat a large array as an independently queryable collection of records.

## Updating a nested map safely

Suppose a profile has:

    preferences:
      theme: "light"
      emailUpdates: true

If you want to change only `theme`, update the nested field path when using an update API that supports field paths:

    updateDoc(userRef, { "preferences.theme": "dark" });

Replacing the entire `preferences` map with only `{ theme: "dark" }` can remove `emailUpdates`. If you intend to replace the whole map, explicitly provide all desired keys. Check the semantics of the specific SDK method you use: setting a document, merging a map, and updating a dotted field path are different operations.

When literal field names contain special characters, use the SDK's field-path object or escaping mechanism instead of assuming a dotted string means a literal name.

## Updating arrays

An array update can replace the full array or use an atomic array transform supported by the SDK, such as adding/removing matching elements. For example, a user's saved topics might be:

    savedTopics: ["security", "databases"]

An array transform can be useful for small membership lists. Avoid reading the array, editing it only in client memory, and writing the whole array back when multiple clients may update it at the same time; concurrent whole-array writes can overwrite one another.

Array transforms do not turn array elements into separate documents. If each item needs independent permissions, its own status, frequent updates, pagination, or queries, make it a document instead.

## Limits and growth considerations

Firestore documents have size and other limits. Arrays and nested maps contribute to document size and index entries. A list that grows continually can eventually make the parent document too large or expensive to update. Exact current limits can change, so verify the platform's limits during production design.

Good embedded values:

    profile.preferences (small, bounded settings)
    product.colors (small known list)
    task.labels (small tags)

Poor candidates for an ever-growing embedded array:

    chat.messages
    project.auditHistory
    article.comments

Those records usually deserve their own documents so the app can query, paginate, secure, and update them independently.

## Arrays of maps: use carefully

An array can contain maps:

    contacts: [
      { name: "Asha", phone: "..." },
      { name: "Dev", phone: "..." }
    ]

This can work for a few simple embedded entries, but updating one entry by a stable subfield can be awkward. Firestore does not make array map items into independently addressable records. If the contact list must be searched, edited individually, or grow freely, use a `contacts` subcollection instead.

## Example: settings and checklist

    tasks/task-1
      title: "Prepare demo"
      display:
        color: "purple"
        pinned: false
      labels: ["class", "practice"]
      checklist:
        showHints: true
        compact: false

The small maps group display-related settings, and the labels list is short. If the task's checklist becomes a long list with per-item deadlines and history, a separate subcollection may be easier to manage.

## Exercises with answers

### Exercise 1

Would `preferences.theme` be a map field or a separate document path?

**Answer:** It is a nested field path inside a document's `preferences` map.

### Exercise 2

You want to change only `preferences.theme`. Why could replacing the whole map cause a bug?

**Answer:** If the replacement includes only `theme`, other fields such as `emailUpdates` may be removed. Update the nested field or include all fields that should remain.

### Exercise 3

Is an array of 5 fixed color labels a reasonable array use?

**Answer:** Yes. It is small and bounded, and the values are commonly read together.

### Exercise 4

Should a continuously growing chat history be an array on one room document?

**Answer:** Usually no. Store messages as individual documents so they can be paginated and updated independently.

### Exercise 5

What risk comes from two clients reading an array, changing different entries locally, then each writing the whole array back?

**Answer:** The later whole-array write can overwrite the earlier client's change. Use atomic transforms when appropriate, transactions for coordinated reads and writes, or separate documents.

### Exercise 6

Can an array of maps be queried and updated exactly like a subcollection?

**Answer:** No. Array elements are embedded values, not independently addressable documents with their own paths and lifecycle.

## Solved challenge: model a profile and reading list

**Challenge:** A profile has a display theme, two notification preferences, a short set of favorite genres, and a growing history of books the reader opened.

**Solution:**

    users/user-7
      preferences:
        theme: "dark"
        emailUpdates: true
        pushUpdates: false
      favoriteGenres: ["history", "science"]

    users/user-7/recentBooks/book-51
      openedAt: timestamp

Preferences are a small map and favorite genres are a bounded list. Reading history can grow, so individual documents with timestamps allow the app to query the most recent entries and paginate older ones. If one book may appear many times, use a generated history-entry ID or a deliberate uniqueness key rather than overwriting the same book record accidentally.

## Chapter checklist

- [ ] I use maps for small groups of related named fields.
- [ ] I use arrays for short, bounded lists read together.
- [ ] I update only the nested field I intend to change.
- [ ] I understand concurrent whole-array writes can overwrite changes.
- [ ] I move growing or independently managed items into documents.

## References

- [Firestore data types](https://firebase.google.com/docs/firestore/manage-data/data-types)
