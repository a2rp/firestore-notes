# Chapter 036: Full-Text Search Patterns

## Learning goal

Cloud Firestore is designed for document queries, not general-purpose full-text search. This chapter explains what Firestore can do, what it cannot do well, and how to choose a search approach for your application.

## Firestore is not a full-text search engine

Firestore can filter exact values, ranges, and array membership. It does not provide built-in stemming, typo tolerance, relevance ranking, phrase search, or arbitrary substring search over long text in the way a search engine does.

For example, an equality filter on `title` can find exactly `"Forest Walk"`; it will not automatically match `"forest"`, `"walks"`, a typo such as `"forst"`, or the phrase inside a long article body.

## Prefix search for small controlled fields

For a small collection with a simple alphabetic name field, you can sometimes model normalized search keys and perform a prefix range query. For example, store `nameLower: "forest cafe"` and query a range corresponding to a typed prefix. This approach has limitations:

- it is generally a prefix match, not arbitrary substring search
- tokenization and punctuation must be handled by your app
- multiple words and typo tolerance are difficult
- Unicode and locale-aware normalization need care
- the range query and index behavior must be tested

Do not present a small prefix trick as full-text search.

## Token arrays for simple categories

For a small searchable tag set, store normalized tokens in an array:

    articles/article-1
      title: "Getting Started with Firestore"
      tags: ["database", "firebase", "beginner"]

Then use `array-contains` for a known token. This works for tags and controlled keywords, not for relevance-ranked search of arbitrary prose. Token arrays can also grow large and need update/index planning.

## Use a dedicated search service for real text search

If users need ranking, typo tolerance, stemming, highlighting, facets, or searching long content, synchronize searchable records to a dedicated search service. A common flow is:

    Firestore write
      -> trusted backend trigger or application service
      -> transform/normalize searchable fields
      -> update search index
      -> search service returns document IDs
      -> app fetches permitted Firestore records

The integration must handle retries, deletes, indexing delay, partial failures, and duplicate events. Keep an idempotent indexing workflow and decide how search results are checked against current access rights.

## Search results and authorization

A search engine's index does not automatically apply Firestore security rules. Do not return private content simply because the search service found a match. Use a trusted backend to enforce authorization, partition indexes appropriately, or fetch and validate returned IDs through a secure design. Never expose service credentials in a client app.

Search results can become stale between indexing and reading. The source document may be deleted, renamed, or become private. Handle missing documents and re-check permissions before display.

## Keep search indexing consistent

Define which fields are searchable and how they are normalized:

    lowercasing rules
    tokenization
    punctuation handling
    language/locale behavior
    fields included in results
    deletion and privacy cleanup

When source data changes, update or remove the search record. A backend trigger may deliver retries, so the operation should be idempotent. Monitor failed syncs and provide a repair/reindex process.

## Example: product catalog

For a small catalog, filters on category, brand, availability, or a bounded tags array may be enough:

    where("categoryId", "==", selectedCategory)
    where("tags", "array-contains", "outdoor")

For a large catalog where shoppers expect typo-tolerant text search and ranking, send the product search to a search engine and store product IDs plus public searchable attributes there. Validate current product availability and permissions from the trusted source before checkout.

## Exercises with answers

### Exercise 1

Does Firestore equality filtering on a title provide typo-tolerant full-text search?

**Answer:** No. It matches supported field values; it does not provide general typo tolerance or relevance ranking.

### Exercise 2

What is the main difference between prefix search and arbitrary substring search?

**Answer:** Prefix search matches text beginning with a value; substring search can match a value appearing anywhere in the text.

### Exercise 3

Are token arrays suitable for a small set of curated tags?

**Answer:** Yes, when tags are bounded and the query is membership-based. They are not a full-text engine for long content.

### Exercise 4

Why should a search index update be idempotent?

**Answer:** Backend triggers and requests can retry; idempotency prevents duplicate or inconsistent indexing effects.

### Exercise 5

Does a search engine result automatically pass Firestore security rules?

**Answer:** No. The search service has its own access model. The app/backend must ensure users only receive permitted records.

### Exercise 6

What should happen if a search result points to a deleted Firestore document?

**Answer:** Handle the missing record gracefully and repair or remove the stale search index entry.

## Solved challenge: choose a search design

**Challenge:** A library app needs exact filtering by genre, starts-with lookup for a small list of authors, and ranked typo-tolerant search across book title and description.

**Solution:** Use Firestore filters for the controlled genre field. For a small author catalog, store a normalized author key and use a tested prefix range if the product requirements are modest. Use a dedicated search service for ranked typo-tolerant title/description search. Sync book IDs and allowed searchable fields through an idempotent backend workflow. Before displaying or opening a result, confirm the book still exists and the current user may read it. Remove or update search entries when books change or are deleted.

## Chapter checklist

- [ ] I know Firestore does not provide general full-text search semantics.
- [ ] I use exact filters and tags only for suitable bounded use cases.
- [ ] I distinguish prefix matching from full-text search.
- [ ] I synchronize a dedicated search index through retry-safe trusted code.
- [ ] I enforce authorization independently from search results.

## References

- [Full-text search](https://firebase.google.com/docs/firestore/solutions/search)
