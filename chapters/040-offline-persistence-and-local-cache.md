# Chapter 040: Offline Persistence and Local Cache

## Learning goal

Firestore client SDKs can use local cache so apps can show previously accessed data and queue supported writes while offline. This chapter explains what the cache does, what it does not guarantee, and how to consider privacy and platform differences.

## Cache and persistence are related but different

The SDK may keep data in memory for the current running app. Persistent cache keeps data on device storage so it can survive app restarts. The exact defaults and configuration differ by platform and SDK version.

For example, Android and Apple client SDKs commonly enable persistence by default. On the Web, persistent offline storage is not enabled by default in the current Firebase setup; memory cache is the default unless configured otherwise. Verify behavior for your exact SDK and target platform.

## What can work offline?

With the appropriate client cache enabled, the app can often:

- read documents already cached on that device
- run queries against locally available cached data
- attach listeners that reflect local cache changes
- queue supported writes for synchronization after reconnecting

The cache only contains data the app has previously received or locally written. A user searching offline cannot retrieve arbitrary documents that were never downloaded.

If a one-time read is attempted offline, behavior differs depending on whether cached data exists. A query can return an empty result if no matching cached documents are available; a document read may fail if the specific document is not cached. Handle these states explicitly.

## Cache data may be stale or incomplete

A cached snapshot may not include the newest server changes. Snapshot metadata such as `fromCache` can help the app show whether data came from cache. When important operations require server confirmation, wait for the write/read result and communicate pending state.

Do not treat cached data as proof of current permissions, inventory, price, or account status. Trusted decisions must be checked against current server state.

## Web persistent-cache configuration

Recent modular Web SDK versions configure persistent local cache when initializing Firestore. The API has evolved, so use the initialization options supported by the Firebase package version installed in your project. Conceptually, a persistent local cache is selected during Firestore initialization, with single-tab or multi-tab management according to your app's needs.

Persistent web cache can remain on a shared computer between sessions. If the app handles sensitive information, consider whether persistent cache is appropriate, ask about trusted devices, scope/clear state when accounts change, and follow the documented cache clearing behavior for your SDK. Do not enable persistence blindly on public or shared devices.

## Multiple tabs and storage constraints

Browser storage may be unavailable, evicted, or restricted. Multiple tabs can require a supported multi-tab persistence configuration. Handle initialization failures gracefully and continue with a memory-cache experience when persistence cannot be enabled, if the product allows it.

## Cache is not a backup

Local cache is not a reliable backup or source of truth. Users can clear browser data, uninstall the app, lose the device, or have cache eviction. Keep server copies and backups according to your data policy.

## Offline writes and conflict behavior

Client writes may be applied locally and synchronized later. If multiple writes affect the same document, Firestore's synchronization behavior and conflict model should be understood; commonly, multiple changes to the same document resolve using last-write-wins behavior. Use transactions for server-coordinated conditional updates, but client transactions do not provide an offline transaction guarantee.

For important business workflows, represent pending commands explicitly and confirm server acceptance before marking the workflow final.

## Improve offline query performance

Offline queries operate over local cached data. If the cache grows large, scanning it can be slow; some SDKs support local query indexes or cache configuration. This is separate from server-side Firestore indexes. Test offline behavior with representative cached data.

## Example: resilient reading list

An e-reader may cache recently opened book summaries so the shelf appears offline. It can queue a “last opened” update and synchronize later. The app should show that the shelf is from cache when appropriate, avoid assuming every book is downloaded, and clear user-specific cached data on sign-out where required by its privacy design.

## Exercises with answers

### Exercise 1

Can an offline query return documents that the device never cached?

**Answer:** No. Offline results are limited to data available in local cache and local pending changes.

### Exercise 2

Does `fromCache: true` mean the data is definitely current with the server?

**Answer:** No. It means the snapshot is from cache and may be stale or incomplete.

### Exercise 3

Is Firestore's local cache a backup?

**Answer:** No. It can be cleared or evicted and should not be treated as a reliable backup.

### Exercise 4

Why be careful enabling persistent cache on a shared browser?

**Answer:** Sensitive data can remain on the device between sessions and could be visible to another person using the same browser profile.

### Exercise 5

Can a client transaction be relied on to commit while offline?

**Answer:** No. Transactions require server coordination and are not an offline transaction mechanism.

### Exercise 6

Are server indexes and local cache indexes the same thing?

**Answer:** No. Server indexes support backend queries; local indexes, where available, can improve query execution over the on-device cache.

## Solved challenge: offline travel checklist

**Challenge:** Design an offline-friendly checklist app that lets travelers view saved checklists and mark items done without a connection.

**Solution:** Cache checklist and item documents that the traveler explicitly opens or downloads. Use listeners to render local state and show pending/sync indicators. Queue supported item updates while offline and allow synchronization on reconnect. Do not assume a checklist never changed on another device; refresh from the server and define conflict behavior. Keep the collection bounded or paginate downloads. On shared Web devices, avoid persistent cache unless the user trusts the device and provide a sign-out/data-clearing plan. For booking, payment, or inventory decisions, wait for server confirmation.

## Chapter checklist

- [ ] I understand the difference between memory cache and persistent local cache.
- [ ] I know offline reads are limited to cached data.
- [ ] I show stale/pending state when freshness matters.
- [ ] I consider shared-device privacy before enabling persistent Web cache.
- [ ] I do not treat the cache as a backup or server-authoritative state.

## References

- [Access data offline](https://firebase.google.com/docs/firestore/manage-data/enable-offline)
