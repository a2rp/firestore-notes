# Chapter 071: Caching Strategies and Stale Data

## What you will learn

This chapter explains why applications cache data, the difference between Firestore's local cache and an application-level cache, and how to tell users when data might be stale. You will learn a simple freshness policy and solve a caching design challenge.

## 1. Why cache data?

A cache stores a copy of data that can be reused without immediately asking the source again. Caching can make an application feel faster, reduce repeated network work, and allow some screens to work offline.

The tradeoff is freshness. A cached value may be older than the latest server value. Your application needs to decide how old is acceptable for each kind of data.

Examples:

- A user's profile picture may be acceptable if it is several minutes old.
- A dashboard summary may tolerate a short delay.
- A stock count or permission decision may require a server-confirmed value before an important action.

There is no single cache policy that fits every field.

## 2. Firestore's local cache

Firebase-integrated Firestore SDKs for supported mobile and web platforms can keep data locally for offline use. The cache can provide documents the app has previously received and can synchronize local writes when the device reconnects. The precise defaults and configuration differ by platform; check the SDK you use.

An offline query only knows about documents present in the local cache. An empty result from the cache does not necessarily prove that the server has no matching document. Likewise, cached data may be stale or incomplete.

Snapshots expose metadata that can indicate whether a result came from cache. In supported SDKs, a `fromCache` flag helps the UI distinguish cached data from a server-confirmed snapshot. If your screen depends on this metadata, configure listeners to deliver metadata changes as needed.

Example UI states:

    Loading saved data…
    Showing saved data from 10:42; reconnecting…
    Up to date
    Could not refresh. Showing the last saved version.

Clear, understandable labels are better than silently presenting old data as current.

## 3. Cache on web and shared devices

On the web, memory cache and persistent local cache have different lifetimes. Persistent data can remain on a device between browser sessions. This can be useful on a trusted personal device, but sensitive applications should consider shared-device behavior, sign-out handling, and whether persistence should be enabled.

Do not assume signing out from your UI securely erases every locally cached copy unless the SDK and your implementation explicitly guarantee that behavior. Choose cache settings based on the sensitivity of the data, and avoid storing sensitive documents locally when the device context is not trusted.

## 4. Application-level caches

An application may also keep data in memory, a local database, a backend cache, or a CDN. This is separate from Firestore's own client cache. If multiple cache layers exist, define which layer is authoritative and how each one becomes fresh.

A simple policy might be:

    Profile summary: show cached immediately, refresh in background.
    Task list: show local data offline, mark pending changes.
    Permission check: ask the trusted server before granting a sensitive action.
    Inventory purchase: validate availability in a transaction at commit time.

The cache can help render a screen, but it must not become the authority for critical authorization or inventory correctness.

## 5. Freshness and invalidation

Cache invalidation means deciding when a cached value should be replaced or treated as stale. Common approaches include:

- **Time-based freshness:** revalidate after a configured duration.
- **Event-based invalidation:** refresh after a write or known change event.
- **Version-based freshness:** compare a revision or update timestamp.
- **Stale-while-revalidate:** show a cached value immediately while requesting a fresh one.
- **Server-only for critical actions:** fetch current state before a consequential operation.

Avoid using the client's clock as the only authority for sensitive expiration or permission decisions. Client clocks can be wrong or manipulated. Use trusted server timestamps and backend checks where correctness or security depends on time.

## 6. Multi-device edits and conflicts

One user may edit the same data on a phone and laptop. Both devices may have cached copies. When they reconnect, concurrent writes can conflict. Firestore SDKs have defined synchronization behavior for offline writes, but the application's product semantics still matter.

For independent fields, a merge may be acceptable. For a collaborative document, you may need a revision number, transaction, change log, or conflict-resolution workflow. For a payment or inventory action, do not trust a stale local cache to make the final decision.

Show pending or unsynchronized changes when helpful. Do not tell a user “saved” when the only change is still local and has not reached the server; distinguish “saved on this device” from “synced.”

## 7. Cache only what the screen needs

Large caches consume device storage and may increase privacy risk. Keep cached records focused, and avoid loading entire collections for convenience. Use pagination and targeted queries. Remove application-level cache entries when the user signs out or changes tenant if those records are no longer appropriate to display.

For a multi-tenant application, include the tenant or account context in cache keys. A stale cache entry from the previous account must not be displayed to the next signed-in user.

## 8. Example: a task list with freshness status

Suppose a task screen displays locally cached tasks immediately and starts a server refresh. The UI can:

1. Render cached tasks with a “Saved data” label.
2. Show pending local edits separately.
3. Update the list when a server snapshot arrives.
4. Replace the label with “Up to date” when metadata indicates server-backed data.
5. Keep the last good data and show an error if refresh fails.

For an action such as deleting a task, the app can use normal rules and SDK behavior. For an action that transfers ownership or changes billing, the trusted backend should validate current permissions and state instead of relying on an old screen snapshot.

## 9. Exercises with answers

### Exercise 1

What is the main tradeoff introduced by caching?

**Answer:** The app can reuse data quickly or offline, but that data may be stale, incomplete, or out of sync with another device.

### Exercise 2

An offline query returns no documents. Does this prove there are no matching documents on the server?

**Answer:** No. The local cache may not contain all matching documents. A server query is needed when the application requires confirmation.

### Exercise 3

Why might a web app avoid persistent caching on a shared public computer?

**Answer:** Cached data may remain between sessions and could be exposed to another person using the device. Cache behavior and sign-out handling must match the data sensitivity.

### Exercise 4

Should an inventory purchase be approved using only a cached stock count?

**Answer:** No. A stale cached count can be wrong. Validate current inventory with a trusted atomic workflow before confirming the purchase.

### Exercise 5

What should a UI say when a write is pending offline?

**Answer:** It should make clear that the change is saved locally or pending synchronization, rather than claiming it has already been confirmed by the server.

### Exercise 6

Why should a cache key include tenant or account context in a multi-tenant app?

**Answer:** It prevents data cached for one tenant or signed-in account from being mistakenly reused or displayed in another tenant's session.

## Solved caching challenge

**Challenge:** Design a cache policy for a team task dashboard. Users should see the last task list while offline, but must not act on stale permissions or stale inventory.

**Solution:** Enable the platform's supported Firestore local cache for the task-list experience and render cached records with an explicit stale or offline status. Show pending writes as unsynchronized until the server confirms them. Scope any separate application cache by tenant and clear or partition it on account changes. Before sensitive actions such as changing workspace ownership or reserving inventory, call trusted backend logic that validates current membership and inventory state. If refresh fails, keep the last good list but explain that it may be outdated. This gives the dashboard offline resilience without using cached data as the authority for consequential decisions.

## Chapter checklist

- [ ] I can distinguish Firestore's local cache from an application cache.
- [ ] I can explain that offline query results may be incomplete.
- [ ] I show users when data is cached, stale, pending, or server-confirmed.
- [ ] I do not use stale caches as the authority for critical permissions or inventory.
- [ ] I consider shared-device persistence and tenant-aware cache keys.
- [ ] I have a freshness or invalidation policy for each important data type.

## References

- [Firestore offline persistence](https://firebase.google.com/docs/firestore/manage-data/enable-offline)
