# Chapter 016: Relationships and Denormalization

## Learning goal

Relational databases often connect tables with joins. Firestore applications commonly model relationships through document paths, references, IDs, and sometimes copied fields. This chapter introduces those choices and the consistency tradeoffs of denormalization.

## Firestore does not automatically join related documents

Imagine a task and its owner:

    tasks/task-1
      title: "Prepare slides"
      ownerId: "user-7"

    users/user-7
      displayName: "Mina"

Reading `tasks/task-1` gives the task fields. It does not automatically fetch `users/user-7`. The application must read the user document separately if it needs the owner's profile.

A reference can encode the relationship:

    owner: reference to users/user-7

An ID field can also encode it:

    ownerId: "user-7"

Choose the form that makes your queries, rules, and code clearest. A plain ID is often convenient for filters and access checks; a reference is a typed pointer. Neither creates a join or permission automatically.

## One-to-one relationships

If one user has exactly one preferences record, it can be embedded as a map or stored at a stable child path:

    users/user-7
      preferences:
        theme: "dark"

or:

    users/user-7/preferences/main
      theme: "dark"

Embed it when small and commonly read with the profile. Separate it when it has a distinct security policy, size, update pattern, or lifecycle.

## One-to-many relationships

A user can have many tasks. Common structures include:

    users/user-7/tasks/task-1

or a top-level collection:

    tasks/task-1
      ownerId: "user-7"

The nested version naturally groups tasks under their owner. The top-level version can make global moderation, admin reports, or cross-user queries straightforward. Compare all important queries and authorization rules before choosing.

## Many-to-many relationships

Suppose users can join many teams, and teams can contain many users. Possible models include membership documents:

    teams/team-1/members/user-7
      role: "editor"
      joinedAt: timestamp

Membership documents provide a place for role and joined date. A small list of member IDs embedded in each team can be simpler for a tiny fixed group, but large or frequently changing membership generally deserves documents. If users also need to list their teams efficiently, maintain a user-side membership index or design a collection-group query with appropriate fields.

## Normalization and denormalization

Normalization keeps one canonical copy of a value. Denormalization copies data to make common reads simpler.

Normalized:

    users/user-7: displayName = "Mina"
    tasks/task-1: ownerId = "user-7"

To show the task owner's current name, the app must also read the user record (or use a cache/read model).

Denormalized:

    tasks/task-1: ownerId = "user-7", ownerName = "Mina"

The task list can render the name from one query, but a rename may require updating many task documents. Decide whether historical tasks should preserve the old name or display the current name.

## Choose copied fields with an update policy

Before copying a field, answer:

1. Which record is the source of truth?
2. Is the copy a historical snapshot or must it stay current?
3. What updates the copies when the source changes?
4. Can a background job repair missed copies?
5. Are the read savings worth the extra writes and complexity?

For an order, copying a product's name and unit price into the order line can be intentional: the invoice should preserve what the buyer purchased at that time. This is a historical snapshot, not a stale cache.

## Avoid unbounded relationship arrays

An array of every follower ID on one profile may become large and cause contention as it changes. Store each follow relationship as a document when the set can grow, needs pagination, or changes frequently. Use aggregate counters carefully; one frequently updated counter can become a hotspot at scale.

## Relationships and security

A relationship field does not prove permission. If a task has `ownerId: user-7`, rules should compare that value to the authenticated caller for private operations. For team records, rules may need to verify membership. Avoid relying only on a client-side read of a related profile to authorize a write.

## Exercises with answers

### Exercise 1

Does storing `ownerId` on a task automatically load the owner profile?

**Answer:** No. The application must read the user document separately or copy the needed display field into the task.

### Exercise 2

When is a copied product price on an order line useful?

**Answer:** When the order should preserve the price at purchase time, even if the current catalog price changes.

### Exercise 3

Why can copying a user's display name into every task create work later?

**Answer:** The app must decide whether to update all copies on a name change, preserve historical names, or accept stale display values.

### Exercise 4

How might a many-to-many team membership be represented when roles and join dates matter?

**Answer:** Use membership documents, for example `teams/{teamId}/members/{userId}` with `role` and `joinedAt` fields.

### Exercise 5

Is a `members: ["user-1", ...]` array always best for team membership?

**Answer:** No. It may work for a small bounded set but is less suitable for large, changing memberships that need queries, pagination, or per-member metadata.

### Exercise 6

If a task's `ownerId` equals the signed-in user's ID, can the app skip security rules?

**Answer:** No. Rules must enforce access on the server side; client-side checks can be modified or bypassed.

## Solved challenge: model product orders

**Challenge:** Buyers create orders containing several products. Product catalog names and prices can change later, but old receipts must remain accurate. Support order history by buyer.

**Solution:**

    orders/{orderId}
      buyerId: "user-7"
      placedAt: timestamp
      status: "paid"

    orders/{orderId}/items/{itemId}
      productId: "product-3"
      productNameAtPurchase: "Canvas bag"
      unitPriceCentsAtPurchase: 2400
      quantity: 2

Store the buyer ID and timestamp on the order for filtering and ordering. Store product ID for the relationship, plus the name and price snapshot that the receipt must preserve. If buyer history must be efficient, query orders by `buyerId` or place them in a buyer-scoped path; choose indexes and rules to fit that query. Validate prices on a trusted server rather than trusting a client-provided amount.

## Chapter checklist

- [ ] I know Firestore does not automatically join documents.
- [ ] I can model one-to-one, one-to-many, and many-to-many relationships.
- [ ] I distinguish a canonical value from a deliberate snapshot or copied read field.
- [ ] I define how denormalized data changes over time.
- [ ] I enforce relationship-based access in security rules or trusted server code.

## References

- [Structure data in Firestore](https://firebase.google.com/docs/firestore/manage-data/structure-data)
