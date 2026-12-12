# Chapter 035: Geospatial Queries with Geohashes

## Learning goal

Firestore documents can store geographic coordinates, but a basic latitude/longitude field is not by itself a built-in radius index in the common Native mode query model. A common approach uses geohashes to find candidate documents, then calculates exact distance and removes false positives.

## Store coordinates and a geohash

For each location document, store latitude, longitude, and a geohash:

    places/place-1
      name: "North Library"
      lat: 18.5204
      lng: 73.8567
      geohash: "...computed string..."

The latitude and longitude support distance calculation. The geohash is an indexed string used to query ranges. Use a well-tested helper library for geohash encoding and bounds calculations instead of implementing the coordinate math from scratch.

For the Web SDK, the `geofire-common` helper package provides geohash and distance utilities. Keep the version in your package manifest and update it through your normal dependency review.

## Why geohashes need multiple range queries

A geohash encodes a rectangle-like region. Nearby coordinates often share a prefix, but closeness does not guarantee that two points fall within the same exact geohash range, especially near cell boundaries. A radius around a point is approximated by several geohash ranges; querying these ranges returns candidate documents.

Some candidates lie in the bounding ranges but outside the true circle. Therefore, the app must calculate exact distance from the center and filter false positives.

## Query candidate bounds in JavaScript

Conceptual modular SDK example:

    import { collection, getDocs, orderBy, query, startAt, endAt } from "firebase/firestore";
    import { distanceBetween, geohashQueryBounds } from "geofire-common";

    const center = [18.5204, 73.8567];
    const radiusInMeters = 5000;
    const bounds = geohashQueryBounds(center, radiusInMeters);

    const snapshots = await Promise.all(bounds.map(([start, end]) => {
      const q = query(
        collection(db, "places"),
        orderBy("geohash"),
        startAt(start),
        endAt(end)
      );
      return getDocs(q);
    }));

Merge candidates from all range queries, then compute exact distance:

    const matchesById = new Map();
    for (const snapshot of snapshots) {
      for (const place of snapshot.docs) {
        const { lat, lng } = place.data();
        const distanceKm = distanceBetween([lat, lng], center);
        if (distanceKm * 1000 <= radiusInMeters) {
          matchesById.set(place.id, place);
        }
      }
    }

The map removes duplicates that may appear in overlapping bounds. Handle invalid or missing coordinates, failed range reads, and location permission errors. Large radii may produce more reads and latency.

## What the approach does not do

- It is not an exact single-query circular filter; the final distance check is required.
- Candidate reads outside the circle still consume reads and time.
- It does not automatically sort results by distance; calculate distance and sort in the app or use a supported specialized query capability.
- It does not replace location privacy rules or consent.

Firestore editions and query APIs evolve. If your selected edition provides native geospatial query operators, evaluate that supported feature and its limits instead of assuming the geohash workaround is always required.

## Security and location privacy

Precise location can be sensitive. Collect only what the feature needs, explain its use, and restrict reads to authorized users. Avoid putting private precise coordinates in broadly readable documents. Rules should validate who can read or write location records; geohashes themselves can also reveal approximate location.

## Exercises with answers

### Exercise 1

Why store both a geohash and latitude/longitude?

**Answer:** The geohash supports indexed candidate-range queries; the coordinates allow exact distance calculation and false-positive filtering.

### Exercise 2

Does a geohash range query return only points inside a perfect circle?

**Answer:** No. It returns candidates from approximate ranges; calculate exact distance and discard false positives.

### Exercise 3

Why merge results by document ID?

**Answer:** Query bounds can overlap, so one document may appear in more than one result set.

### Exercise 4

Does a nearby-place query automatically sort results by distance?

**Answer:** No. Calculate distance and sort the matches, or use an appropriate supported geospatial query feature.

### Exercise 5

What is one cost of a very large search radius?

**Answer:** It can create more geohash bounds and candidate reads, increasing latency and cost.

### Exercise 6

Is a geohash harmless public data because it is not a direct address?

**Answer:** No. It can still reveal approximate location and should be protected according to the feature's privacy needs.

## Solved challenge: find nearby pickup points

**Challenge:** A customer searches within 3 km of their current location. Outline the data and algorithm.

**Solution:** Store each pickup point with `lat`, `lng`, `geohash`, and public display fields. Validate the customer's coordinates and permission. Ask the geohash helper for bounds for the center and 3,000-meter radius. Run one indexed geohash range query per bound, merge snapshots by document ID, calculate exact distance for every candidate, and keep only results at or below 3,000 meters. Sort the matches by computed distance before display. Handle denied location access and query errors, and avoid storing the customer's exact location unless necessary.

## Chapter checklist

- [ ] I store coordinates and a calculated geohash for indexed candidate searches.
- [ ] I query all helper-generated bounds and merge duplicate documents.
- [ ] I calculate exact distance and filter false positives.
- [ ] I understand reads outside the radius can still cost money.
- [ ] I protect location data and verify current edition capabilities.

## References

- [Geo queries](https://firebase.google.com/docs/firestore/solutions/geoqueries)
