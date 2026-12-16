---
date: '2025-09-05T09:47:15-06:00'
title: 'I Built a Bloom Filter Data Structure Simulator'
categories:
- databases
- software architecture
coverImage: "images/bloom-filter-visual-simulator.jpg"
seo_title: "I Made a Bloom Filter Visual Simulator For You"
description: Use this Bloom Filter simulator to understand this data structure better; see how it accelerates set membership checks,
  and understand why it produces false positives.
keyword: 'bloom filter'
keywords:
- 'database'
- 'data structures'
- 'redis'
- 'performance'
authors:
- 'Eduardo Zepeda'
---

I built a visual simulator of a bloom filter to make this data structure easier to understand. You can see why it checks membership so quickly, why it can produce false positives, and why it never produces a false negative. That tradeoff makes it useful for huge sets where speed matters more than perfect accuracy.

Suppose you want to check whether a piece of data belongs to a larger set. Say you're Google and you want to know if a URL has been marked as spam. The dumb approach would be to scan every spam URL until you find a match. You could store the spammy sites in a hash map, but a hash map of every spam URL on the internet would take a lot of space.

Even if you index those URLs, the [Big O]({{< ref path="/posts/linux/la-notacion-big-o/index.md" lang="en" >}}) cost is still not great, maybe O(log n) or worse depending on the structure.

A Bloom filter is probabilistic. It does not always give a definite "yes," but the tradeoffs are useful.

## What's a Bloom Filter?

A Bloom filter is a data structure that helps you check if an item might be in a set. It gives fast answers with very little memory. The trade-off is that it can say an item is present when it is not.

This data structure can produce *false positives*. It cannot produce *false negatives*.

Because of this, Bloom filters work well when you care more about speed and space than absolute accuracy.

{{< reactApp id="app-bloom-filter" >}}

### Where can you use Bloom filters?

Bloom filters show up in systems where quick lookups matter:

* **Databases**: To check if a key might be in a table before doing a costly disk read. This matters with millions of records, not tiny databases. Cassandra, HBase, and Redis use them.
* **Web caches**: To test if a page or object might be cached.
* **Distributed systems**: To cut down on network calls when asking if a node has certain data.
* **Security**: To quickly filter known bad URLs or email addresses, like in the spam URL example.
* **Content recommendation systems**: To avoid recommending content a user has already consumed.

![Bloom filter usage by reddit user](https://res.cloudinary.com/dwrscezd2/image/upload/v1757107240/coffee-bytes/bloom-filter-usage_fvyq87.png)

Bloom filters reduce time and resource usage at scale if you can tolerate some false positives.

## How Does a Bloom Filter Work Internally?

A Bloom filter uses:

* A bit array (all values start at 0).
* A set of hash functions.

|     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   | 0   |

When you add an item, the filter runs it through each hash function. Each function gives you an index in the array. You set the bits at those positions to 1.

|     |     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | 0   | 1   | 0   | 0   | 0   | 1   | 1   | 0   | 0   |

{{<adsPanels>}}

{{<ad0>}}

### There are no deletions in classic Bloom filters

Since you are not storing the item itself, only the bit pattern produced by the hash functions, you cannot tell which item set a given bit. That is why you cannot delete an item from a classic Bloom filter.

### You cannot retrieve members from the set

Once you build the Bloom filter, you cannot recover which items produced that pattern. You can only check whether an item might belong to the set or definitely does not belong to it.

### Bloom filter collisions

As you add more elements, the chance of a collision (a false positive) increases.

You can add more hash functions to reduce collisions, but that increases both complexity and memory use.

{{<ad1>}}

### Checking if an item exists

When you check an item, the filter does the same. If all the positions are set to 1, the item *might* be in the set. That is why the data structure is probabilistic. If any position is 0, the item is *definitely* not in the set.

|              |     |     |     |     |     |     |     |     |     |     |
| ------------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bloom Filter | 0   | 0   | 1   | 0   | 1   | 1   | 1   | 1   | 0   | 0   |
| Word         | 0   | 0   | 1*  | 0   | 0   | 0   | 1*  | 1*  | 0   | 0   |

## Basic Bloom filter flow

Here is a simple outline:

{{<ad2>}}

1. Decide the size of the bit array and initialize all elements to 0.
2. Pick a few independent hash functions.
3. To add an item:

   * Run it through each hash function.
   * For each function, mark the bit at the returned index as 1
4. To check an item:

   * Run it through each hash function.
   * If all bits are 1 → item *might* be in the set.
   * If any bit is 0 → item is *not* in the set.

### Bloom filter pseudocode

In pseudocode, it looks like this:

``` python
initialize bit_array of size m with all 0s
choose k hash functions

function add(item):
    for i in 1 to k:
        index = hash_i(item) mod m
        bit_array[index] = 1

function check(item):
    for i in 1 to k:
        index = hash_i(item) mod m
        if bit_array[index] == 0:
            return "not present"
    return "might be present"
```

{{<ad3>}}

### Bloom filter flow chart

As a flow chart, it looks like this:

```mermaid
flowchart TD
    A[Start] --> B[Hash item with k functions]
    B --> C[Get indexes]
    C --> D{Add or Check?}
    D -->|Add| E[Set bits at indexes to 1]
    D -->|Check| F[Are all bits = 1?]
    F -->|Yes| G[Might be present]
    F -->|No| H[Not present]
```

## Why not use hash maps instead?

You could use hash map approaches like buckets or [Swiss tables]({{< ref path="/posts/go/go-maps-o-diccionarios/index.md" lang="en" >}}), but you still have to deal with collisions. A Bloom filter can use several cheap hash functions, while a hash map usually needs a stronger hash function to avoid collisions.

A hash map also stores the data as key-value pairs. A Bloom filter stores only the bit pattern produced by its hash functions, which can save a lot of memory.

## When shouldn't you use them?

- If you need to delete items. Standard Bloom filters only support inserts.
- If the data is small. A hash map is simpler and gives exact answers.
- If the data grows a lot. As more items are added, the false positive rate increases.

I wrote this entry after reading about Bloom filters in the [System Design Interview Book](https://amzn.to/41rodp3#?). I liked seeing a probabilistic data structure in a field where we usually expect deterministic answers.

## Some Bloom filter libraries

There are already community-maintained libraries, so you probably don't need to write your own.

- [bits and blooms (Go)](https://github.com/bits-and-blooms/bloom#?)
- [rbloom (Python)](https://github.com/KenanHanke/rbloom#?)
- [Bloom filters (JavaScript)](https://www.npmjs.com/package/bloom-filters)