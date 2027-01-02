← [5. Relational and Distributed SQL Databases](ch05-relational-and-distributed-sql-databases.md) · [Contents](../../README.md) · [7. Graph, Object and Multi-Model Databases](ch07-graph-object-and-multi-model-databases.md) →

<a id="sec-key-value-document-wide-column"></a>

# 6. Key-Value, Document and Wide-Column Stores

In 2007, Amazon described a database it had built because its shopping cart must never refuse an item, even when servers and networks failed. A year earlier, Google had described a store that held the web in rows of sparse columns across thousands of machines. These two papers started a family of databases that gave up joins and, at first, transactions, in return for scale and availability. Two decades later, these stores carry sessions, carts, catalogues, messages and sensor data for many of the busiest services in the world. Most now offer some transactions and secondary indexes. Their core lesson remains: model for the queries you will run, because the store will not run others well. This chapter covers key-value stores, document databases and wide-column stores, then modeling per query and tunable consistency. It ends with one shopping basket built three ways.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A workload reads and writes items by key at a high rate, and joins are rare.
> - Data has a nested shape that changes often, such as a product with variable attributes.
> - Writes arrive at rates that a single relational primary cannot absorb.
> - A team proposes a document or wide-column store and you must check the fit.
> - You need to decide how much consistency a replicated store must give.

> [!TIP]
>
> ### Key Takeaway
>
> Key-value, document and wide-column stores are fast and scalable for the queries they were designed for, and poor at the rest. List the queries first, design keys and documents for them, and choose consistency per operation.

<a id="sec-key-value-stores"></a>

## 6.1 Key-Value Stores

The key-value store is the simplest database: a key goes in, a value comes out. This section shows why such a simple model is so widely used and where it ends (<a href="#fig-6-1">Figure 6.1</a>).



<a id="fig-6-1"></a>

![A key-value store maps keys to values and spreads them over nodes](../../assets/diagrams/rendered/ch06-kv.png)

*Figure 6.1: A key-value store maps keys to values and spreads them over nodes*



<a id="sec_6_1_1"></a>

### 6.1.1 The Key-Value Model

**Definition.** A key-value store keeps values, which the store treats as opaque or lightly structured, under unique keys.

**Purpose.** It offers the fastest possible reads and writes by key, with simple scaling.

**What it includes.** Operations are get, put and delete by key, sometimes with conditional writes and time to live. Keys are hashed or ordered to place them on nodes. Values can be strings, binary objects or small documents. Some stores keep keys in order, which allows range scans. There are no joins and usually no queries by value. Amazon’s Dynamo paper of 2007 shaped many designs.

**Why it is needed.** Many access patterns are lookups by a known key: a session by its token, a basket by customer, a counter by name. A store that does only this does it faster and at larger scale than any general engine.

<a id="sec_6_1_2"></a>

### 6.1.2 In-Memory and Persistent Stores

**Definition.** In-memory key-value stores keep data in memory for microsecond access; persistent stores write data to disk, often through log-structured merge trees.

**Purpose.** The split decides speed, durability and cost per gigabyte.

**What it includes.** In-memory stores answer in well under a millisecond. They persist through snapshots or append-only files, or not at all. A restart without persistence loses data. Persistent stores write to an in-memory table and a log, flush sorted files to disk and merge them in the background. They hold far more data per server and survive restarts. Some services combine both, with memory as a cache over durable storage.

**Why it is needed.** Using an in-memory store as a system of record risks data loss on every restart. Using a persistent store as a microsecond cache wastes its strengths. The role of the store decides which kind fits.

<a id="sec_6_1_3"></a>

### 6.1.3 Data Structures in Key-Value Stores

**Definition.** Some key-value stores offer data structures as values: lists, sets, sorted sets, hashes, streams and counters.

**Purpose.** Data structures let the store perform common operations atomically on the server.

**What it includes.** Sorted sets give leaderboards and time-ordered queues. Counters give rate limits and stock tallies. Lists and streams give simple queues. Hashes give objects with fields. Operations on these structures are atomic, which avoids read-modify-write races in the application. Scripts can combine several operations on the server.

**Why it is needed.** A rate limiter built with gets and puts in application code has race conditions under load. The same limiter built with an atomic counter and expiry is correct and fast. Knowing the structures available avoids writing fragile code.

<a id="sec_6_1_4"></a>

### 6.1.4 Expiry and Eviction

**Definition.** Expiry removes items after a time to live; eviction removes items when memory is full, according to a policy.

**Purpose.** They keep stores of temporary data small without cleanup jobs.

**What it includes.** A time to live set on each item: a session for 30 minutes, a basket for 30 days, a one-time code for five minutes. Eviction policies remove the least recently used or least frequently used items when memory runs out. A store used as a cache can evict freely. A store used for data that must not disappear must not evict, and must alert when memory fills.

**Why it is needed.** A basket store configured as a cache evicts baskets on the peak day, when memory is tight. Customers return to empty baskets. The eviction policy is a business decision, not a default.

<a id="sec_6_1_5"></a>

### 6.1.5 Uses of Key-Value Stores

**Definition.** The uses of key-value stores are the workloads for which their model fits best.

**Purpose.** Naming them helps teams recognize the fit, and the misfit.

**What it includes.** Sessions and authentication tokens. Shopping baskets. Caches of query results and rendered pages. Counters, rate limits and feature flags. Leaderboards and simple queues. Configuration and service discovery, in strongly consistent stores. Device state in internet of things systems. The table shows the main families of products.

<a id="tbl-6-1"></a>



Table 6.1: Market examples of key-value stores (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| In-memory stores | <span data-product="memcached">Memcached</span>, <span data-product="redis">Redis</span> (AGPL option since 2025), <span data-product="valkey">Valkey</span> | Microsecond access; data structures; persistence optional |
| Persistent distributed stores | <span data-product="aerospike">Aerospike</span>, <span data-product="foundationdb">FoundationDB</span> | Large data per node; strong or tunable consistency |
| Cloud key-value services | <span data-product="amazon-dynamodb">Amazon DynamoDB</span>, <span data-product="azure-cosmos-db">Azure Cosmos DB</span>, <span data-product="google-cloud-memorystore">Google Cloud Memorystore</span> | Managed scaling; pricing by throughput or capacity |
| Consistent stores for configuration | <span data-product="etcd">etcd</span>, <span data-product="apache-zookeeper">ZooKeeper</span> | Small data; consensus; used by platforms |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** The licence of one popular in-memory store changed in 2024, and an open-source fork followed under the Linux Foundation; a later version added an open-source licence option. Teams that knew where they used it could choose calmly (<a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a>).

<a id="sec_6_1_6"></a>

### 6.1.6 Limits of the Key-Value Model

**Definition.** The limits of the key-value model are the queries and guarantees it does not offer.

**Purpose.** They show when a key-value store will push work into the application.

**What it includes.** No queries by value without a secondary index or a scan. No joins. Limited or no transactions across keys, depending on the store. Values that grow without limit become slow to read and write. Reporting and analytics need a copy elsewhere. A key design that does not spread load creates hot nodes (<a href="#sec-modeling-per-query">Section 6.4</a>).

**Why it is needed.** A team that later needs “all baskets containing product X” finds that the store cannot answer without reading every basket. Knowing the limits early means planning a second path, such as events to an analytical store.

**Example.** The retailer’s web shop stored sessions in its relational order database. On Black Friday, session writes took a third of the database’s capacity. Moving sessions to an in-memory key-value store, with a time to live of 30 minutes and no eviction, freed that capacity. Sessions now answer in under a millisecond.

> [!WARNING]
>
> ### Common Pitfall
>
> The cache as a system of record. A team keeps baskets only in an in-memory cache without persistence. A routine restart during a patch loses 400,000 baskets on a Sunday evening. Decide whether data may be lost; if not, enable persistence or use a durable store.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to keep data that is read and written by key at a high rate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In-memory store with persistence | Microsecond latency, data fits in memory | Fastest; memory cost, careful persistence settings |
> | Persistent key-value service | Large data, durability needed | Durable and scalable; millisecond latency |
> | Relational table with a cache in front | Moderate rate, relational system exists | One system of record; cache invalidation to design |

<a id="sec-document-databases"></a>

## 6.2 Document Databases

Document databases store nested structures that match the objects of applications. This section covers their model, queries, transactions and the competition from relational engines with JSON (<a href="#fig-6-2">Figure 6.2</a>).



<a id="fig-6-2"></a>

![A document holds an aggregate with nested parts, with the retailer’s example](../../assets/diagrams/rendered/ch06-doc.png)

*Figure 6.2: A document holds an aggregate with nested parts, with the retailer’s example*



<a id="sec_6_2_1"></a>

### 6.2.1 The Document Model

**Definition.** A document database stores documents, usually in JSON or a binary form of it, grouped in collections and identified by keys.

**Purpose.** It keeps aggregates together and lets their shape vary between documents.

**What it includes.** A document can nest objects and arrays to any depth. Documents in one collection need not share a shape, though most do. Each document is read and written as a unit, which makes it the natural boundary of atomic change. Documents map directly to objects in code, without a mapping layer. <a href="ch02-data-modeling.md#sec-data-modeling">Chapter 2</a> explains how to model documents (<a href="ch02-data-modeling.md#sec-modeling-documents-keys-graphs">Section 2.5</a>).

**Why it is needed.** Many entities are naturally nested: an order with lines, a product with variants and attributes, a form with sections. Storing them as documents avoids joining ten tables for one screen.

<a id="sec_6_2_2"></a>

### 6.2.2 Querying and Indexing Documents

**Definition.** Document databases query documents by their fields, including nested ones, and support secondary indexes on any field.

**Purpose.** They allow flexible queries beyond the key, unlike pure key-value stores.

**What it includes.** Filters on fields and nested fields. Projections that return parts of a document. Aggregation pipelines that group and compute. Secondary indexes on single fields, compound fields, arrays and text. Some stores add vector and geospatial indexes. Joins between collections exist in some stores but are slower than relational joins.

**Why it is needed.** A document store without indexes on the queried fields scans whole collections. With them, it answers like a relational engine for queries inside one collection. Queries across collections remain the weak point.

<a id="sec_6_2_3"></a>

### 6.2.3 Transactions in Document Databases

**Definition.** Transactions in document databases range from atomic changes of one document to multi-document transactions with snapshot isolation.

**Purpose.** They decide whether related changes in several documents can be made safely.

**What it includes.** Every document store makes changes to one document atomic. Many now offer multi-document transactions within a replica set or across shards. These transactions cost more than single-document writes and have time and size limits. Good document design keeps most changes within one document, and uses transactions for the rest.

**Why it is needed.** Early document databases lacked multi-document transactions, and many teams wrote fragile compensation code. Today the feature exists, but relying on it for every change gives up the main advantage of the model.

<a id="sec_6_2_4"></a>

### 6.2.4 Limits of Transactions across Documents

**Definition.** Transactions across documents group writes to several documents or collections into one atomic unit.

**Purpose.** They let a document store keep invariants that span aggregates, at a known cost.

**What it includes.** Most document databases now offer such transactions, often with limits on duration, size and the number of documents. They take locks or use optimistic checks across shards, so latency and abort rates rise with contention. Sharded transactions coordinate across nodes, like distributed SQL. Isolation is usually snapshot-based, so write skew remains possible. A model that needs them for every common operation was probably cut along the wrong aggregate boundary.

**Why it is needed.** Transactions across documents are a safety net, not a design style. Keep each common write inside one document, and use transactions for the rare operation that must change two. If most writes need them, a relational engine fits better.

<a id="sec_6_2_5"></a>

### 6.2.5 Schema Validation

**Definition.** Schema validation checks documents against rules for required fields, types and values when they are written.

**Purpose.** It keeps a flexible store from filling with inconsistent data.

**What it includes.** Validation rules in the store, often in <span data-source="json-schema-2020-json-schema-specification">JSON Schema</span>. Validation in the application, with a shared library. Migration strategies for changing shapes: lazy migration on read, background migration jobs or versions in each document. Each document can carry a schema version field.

**Why it is needed.** Without validation, a document store accumulates every mistake that any version of any application ever made. Reports and migrations then spend most of their effort on exceptions.

<a id="sec_6_2_6"></a>

### 6.2.6 JSON in Relational Engines

**Definition.** JSON in relational engines stores documents in columns, with operators, indexes and sometimes binary formats for querying them.

**Purpose.** It lets a relational system keep some data as documents without a second store.

**What it includes.** Binary JSON types with indexes on paths or on the whole document. Functions for querying and updating parts of a document. The <span data-source="iso-iec-9075">SQL standard</span> added JSON functions in 2016 and a JSON type in 2023. Tables can mix relational columns for keys and joins with JSON columns for flexible attributes. Performance for document-centric workloads can approach document stores.

**Why it is needed.** A product with 300 possible attributes fits poorly in columns and well in a JSON column beside its key columns. A system that needs this for one table should not need a second database.

<a id="sec_6_2_7"></a>

### 6.2.7 Uses and Market of Document Databases

**Definition.** The uses of document databases are workloads where aggregates, variable shape and queries inside one collection dominate.

**Purpose.** Naming them supports the choice between a document store and JSON in a relational engine.

**What it includes.** Catalogues with variable attributes. Content management. User profiles and preferences. Mobile and offline-first applications that synchronize documents. Event and form data with evolving shape. The table lists product families.

<a id="tbl-6-2"></a>



Table 6.2: Market examples of document databases (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Document databases | <span data-product="apache-couchdb">Apache CouchDB</span>, <span data-product="couchbase">Couchbase</span> Server (Business Source License), <span data-product="mongodb">MongoDB</span> (Server Side Public License) | Rich queries and indexes; synchronization for mobile in some |
| Cloud document services | <span data-product="amazon-documentdb">Amazon DocumentDB</span>, <span data-product="azure-cosmos-db">Azure Cosmos DB</span>, <span data-product="google-cloud-firestore">Google Firestore</span> | Managed; compatibility with a common protocol varies |
| Document interface on a relational engine | <span data-product="ferretdb">FerretDB</span> | Common document protocol over PostgreSQL |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** The decision between a document store and a relational engine with JSON rarely depends on features alone. It depends on the share of the workload that is document-shaped, the team’s skills and the engines already run.

**Example.** The retailer’s catalogue held about 85,000 products with variable attributes: fabric for clothes, wattage for lamps, voltage for tools. The relational model had a table of attribute values with 40 million rows, and product pages needed 14 joins. Moving products to documents with attributes nested made product pages a single read.

> [!WARNING]
>
> ### Common Pitfall
>
> Joins rebuilt in code. A team stores customers, orders and products in three collections and joins them in the application for every screen. Each page makes 50 queries. Model documents for the screens, or keep relational data in a relational engine.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to store entities with variable attributes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Document database | Most data is document-shaped, few joins | Natural fit; a second engine if the rest is relational |
> | JSON columns in the relational engine | Some tables need flexibility | One engine; less optimized for heavy document work |
> | Attribute-value tables | Strict relational tools required | Works anywhere; complex queries, poor performance |

<a id="sec-wide-column-stores"></a>

## 6.3 Wide-Column Stores

Wide-column stores were built for write rates and data volumes that no single server can handle. This section explains their model and their write path (<a href="#fig-6-3">Figure 6.3</a>).



<a id="fig-6-3"></a>

![A wide-column table groups rows by partition key and orders them by clustering key, with the retailer’s example](../../assets/diagrams/rendered/ch06-wide.png)

*Figure 6.3: A wide-column table groups rows by partition key and orders them by clustering key, with the retailer’s example*



<a id="sec_6_3_1"></a>

### 6.3.1 The Wide-Column Model

**Definition.** A wide-column store groups the rows of a table by a partition key and orders them by clustering columns. Each row holds only the columns it uses.

**Purpose.** It supports huge write rates and fast range reads within a partition.

**What it includes.** Google’s Bigtable paper of 2006 described the model: a sparse, distributed, sorted map. Open-source stores combined it with the replication of Dynamo. A partition holds all rows with the same partition key, stored together and replicated together. Within a partition, rows are sorted by clustering columns, such as time. Queries must name the partition key. Rows can have different columns.

**Why it is needed.** Wide-column stores also explain much of the history of big data. Many systems of the Hadoop era stored their serving data in them, and some still do. Sensor readings, events, messages and logs arrive in enormous numbers and are read by entity and time. The wide-column model stores them in exactly that order, so writes and reads are both cheap.

<a id="sec_6_3_2"></a>

### 6.3.2 Log-Structured Merge Trees

**Definition.** A log-structured merge tree, LSM tree, writes changes to a memory table and a log. It flushes them as sorted immutable files and merges these files in the background.

**Purpose.** It turns random writes into sequential ones, which makes writing very fast.

**What it includes.** Writes go to the commit log and the memory table. When full, the memory table is written as a sorted string table, SSTable. Reads check the memory table and then SSTables, helped by Bloom filters that skip files without the key. Compaction merges SSTables, removes overwritten values and deleted markers. Compaction strategies trade write amplification against read speed. Patrick O’Neil and colleagues described the structure in 1996.

**Why it is needed.** LSM trees explain both the strength and the quirks of these stores. Writes are fast, but reads may touch several files, and compaction uses disk and processor in the background. Capacity planning must include compaction headroom.

<a id="sec_6_3_3"></a>

### 6.3.3 Partition and Clustering Keys

**Definition.** The partition key decides which node holds a row; clustering keys decide the order of rows within a partition.

**Purpose.** Together they are the primary access path, and the only fast one.

**What it includes.** A good partition key spreads data and load evenly and bounds partition size. Time buckets keep partitions bounded: “cabinet 77, day 2026-03-01” instead of “cabinet 77” alone. Clustering keys support ranges and ordering within a partition, such as the latest readings first. Queries that do not name the partition key need a secondary index or a full scan, both slow at scale.

**Why it is needed.** An unbounded partition grows until it slows every read and compaction on its nodes. A partition key without time buckets is the most common design error in these stores.

<a id="sec_6_3_4"></a>

### 6.3.4 Deletes and Tombstones

**Definition.** In LSM-based stores, a delete writes a marker called a tombstone, which hides older values until compaction removes both.

**Purpose.** Tombstones make deletes fast and replication safe, but they have side effects.

**What it includes.** Tombstones must survive long enough to reach all replicas, or deleted data reappears. Reads that scan many tombstones slow down sharply. Time-to-live columns create tombstones when they expire. Queue-like patterns, with many inserts and deletes in one partition, accumulate tombstones. Erasure of personal data must account for the time until compaction removes the data physically.

**Why it is needed.** A team uses a wide-column table as a queue. After a week, every read scans thousands of tombstones and times out. Knowing the delete mechanism avoids designs that fight it.

<a id="sec_6_3_5"></a>

### 6.3.5 Uses and Market of Wide-Column Stores

**Definition.** The uses of wide-column stores are workloads with very high write rates and reads by entity and range.

**Purpose.** Naming them helps decide when the operational cost of these stores is justified.

**What it includes.** Sensor and telemetry data. Messaging and activity feeds. Event histories by entity. Personalization data at web scale. Fraud features keyed by account. The stores are operated as clusters of many nodes, with repair, compaction and capacity work. Managed services reduce that work.

<a id="tbl-6-3"></a>



Table 6.3: Market examples of wide-column stores (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source wide-column stores | <span data-product="apache-cassandra">Apache Cassandra</span>, <span data-product="apache-hbase">Apache HBase</span> | Large clusters; HBase runs on HDFS |
| Source-available or commercial | <span data-product="ibm-datastax-enterprise">IBM DataStax Enterprise</span>, <span data-product="scylladb">ScyllaDB</span> | Performance and management features; licence terms differ |
| Cloud wide-column services | <span data-product="amazon-keyspaces">Amazon Keyspaces</span>, <span data-product="azure-managed-instance-for-apache-cassandra">Azure Managed Instance for Apache Cassandra</span>, <span data-product="google-cloud-bigtable">Google Bigtable</span> | Managed; compatibility with Cassandra or HBase interfaces |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** For moderate write rates, a relational engine with partitioning or a time-series store is simpler to run. Wide-column stores pay when writes or data exceed what those can absorb.

**Example.** The retailer’s loyalty programme logged every interaction of its 4.6 million members: views, coupons, points. About 90 million events arrived on a busy day. A relational table could not keep up. A managed wide-column service stored events by member and day, read newest first. The marketing screen for one member answered in 6 milliseconds.

> [!WARNING]
>
> ### Common Pitfall
>
> Queries without the partition key. A team designs a wide-column table by member and later needs “all members who used coupon X”. The store scans the whole cluster and times out. Design one table per query, or send events to an analytical store for questions across partitions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the partition key of a wide-column table for readings by device.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Device only | Few readings per device, bounded forever | Simplest; partitions may grow without limit |
> | Device and day | Many readings per device | Bounded partitions; reads across days need several partitions |
> | Device, day and hash bucket | Very hot devices | Even load; reads must combine buckets |

<a id="sec-modeling-per-query"></a>

## 6.4 Modeling per Query

In relational design, the model comes first and queries follow. In these stores, queries come first and the model follows. This section explains the method and its consequences (<a href="#fig-6-4">Figure 6.4</a>).



<a id="fig-6-4"></a>

![Each query gets its own table or item collection](../../assets/diagrams/rendered/ch06-perquery.png)

*Figure 6.4: Each query gets its own table or item collection*



<a id="sec_6_4_1"></a>

### 6.4.1 Query-First Design

**Definition.** Query-first design starts from the list of queries and designs keys, tables and documents so that each query reads one partition or one item.

**Purpose.** It makes every important query fast and predictable at any scale.

**What it includes.** List the access patterns with their keys and sort orders (<a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a>). For each, define the table or item collection that serves it. Choose partition and sort keys. Check the size and heat of each partition. Write down how each write updates every table that holds the data. Review the design whenever a new query appears.

**Why it is needed.** A store designed without the queries will not answer them fast. Adding a query later may need a new table and a backfill. Query-first design front-loads this work into the design, where it is cheapest.

<a id="sec_6_4_2"></a>

### 6.4.2 Duplication by Design

**Definition.** Duplication by design stores the same data in several tables or documents, each shaped for one query.

**Purpose.** It gives up storage and write work in return for fast reads.

**What it includes.** An order written to “orders by customer” and “orders by product”. A product name copied into order lines. The application or a stream processor writes all copies. Copies must be updated together or tolerate a delay. Storage is cheap; inconsistent copies are not. A rebuild from the source of truth must be possible.

**Why it is needed.** Relational habits treat duplication as an error. In these stores, it is the method. The discipline lies in knowing every copy and how it is kept in step.

<a id="sec_6_4_3"></a>

### 6.4.3 Single-Table Design

**Definition.** Single-table design stores several entity types in one table, with generic key attributes whose values encode the type and relationships.

**Purpose.** It lets related items be read together in one request, which these stores reward.

**What it includes.** Keys such as “CUSTOMER#123” with sort keys “PROFILE”, “ORDER#2026-03-01#987” and “ADDRESS#home”. One query on the partition returns the customer with recent orders and addresses. Secondary indexes with other key attributes serve further patterns. The design is efficient and hard to read. Tools and documentation are essential.

**Why it is needed.** Single-table design reduces requests and cost in services that charge per request. It also makes the data opaque to anyone who did not design it. Teams should adopt it deliberately and document the key patterns.

<a id="sec_6_4_4"></a>

### 6.4.4 Secondary Indexes

**Definition.** Secondary indexes in these stores let queries use attributes other than the primary key.

**Purpose.** They add query paths without a full table per query, at a cost.

**What it includes.** Local indexes stay within a partition and are consistent with it. Global indexes span partitions and are usually updated asynchronously. Each index adds write cost and storage. Some services limit the number of indexes per table. Sparse indexes include only items that have the attribute, which makes them useful for flags such as “open orders”.

**Why it is needed.** A global index that lags means a just-written item may not be found by the index for a moment. Queries that must see their own writes go to the primary key.

<a id="sec_6_4_5"></a>

### 6.4.5 Hot Partitions

**Definition.** A hot partition receives far more traffic than others and becomes a bottleneck.

**Purpose.** Avoiding hot partitions keeps the scalability that the store promises.

**What it includes.** Causes: a popular product on Black Friday, a celebrity account, a counter shared by all, a time-based key where all writes go to “now”. Several remedies exist. Add a random or calculated suffix to spread writes, and combine the parts on read. Cache hot reads. Split counters into shards and sum them. Choose keys with high cardinality. Some services spread hot partitions automatically within limits.

**Why it is needed.** A store scaled to 100 nodes still fails if one node takes all the traffic. The busiest moment is when hot keys appear, so testing must include them.

**Example.** The retailer’s stock counters for flash sales started as one item per product. A sale of a game console sent 30,000 updates per second to one partition. The service throttled it, and the sale stopped for eight minutes. The counter was split into 50 shards, each holding part of the stock. Reads summed the shards. The next sale ran without throttling.

> [!WARNING]
>
> ### Common Pitfall
>
> Designing for today’s queries only. A team builds a store for three queries. A fourth arrives in month two, then a fifth. Each needs a new table and a backfill of hundreds of millions of items. Spend a day asking product owners for the queries of the next year, and plan an analytical path for the unforeseen.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to serve a new query on an existing key-value or wide-column design.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | New table or index with backfill | Query is frequent and needs low latency | Fast query; write cost and backfill work |
> | Copy to an analytical or search store | Query is ad-hoc or analytical | No change to the store; results are delayed |
> | Scan with filters | Query is rare and data is small | No design work; slow and expensive at scale |

<a id="sec-tunable-consistency"></a>

## 6.5 Tunable Consistency

Replicated stores let each operation choose how many replicas must agree. This section explains the quorum mechanism, conflict handling and how to choose (<a href="#fig-6-5">Figure 6.5</a>).



<a id="fig-6-5"></a>

![With N=3, W=2 and R=2 and strict quorums, every read meets a replica with the latest successful write](../../assets/diagrams/rendered/ch06-quorum.png)

*Figure 6.5: With N=3, W=2 and R=2 and strict quorums, every read meets a replica with the latest successful write*



<a id="sec_6_5_1"></a>

### 6.5.1 Quorums

**Definition.** A quorum is the number of replicas that must acknowledge a read or a write for it to succeed.

**Purpose.** Quorums let operations choose between speed, availability and freshness.

**What it includes.** N is the number of replicas. W is the number that must confirm a write, and R the number that must answer a read. When R plus W is greater than N, every read overlaps with at least one replica that holds the latest successful write. With N of 3, W of 2 and R of 2, the store tolerates one failed replica for both. Lower values are faster and more available, and may return old data. Overlap alone does not make a store linearizable. Sloppy quorums, concurrent writes and failed writes that reached some replicas can still return old or mixed values.

<a id="tbl-6-4"></a>



Table 6.4: Quorum settings for three replicas

| Setting (N=3) | Read sees latest write? | Survives one replica down? | Latency |
|:---|:---|:---|:---|
| W=1, R=1 | Not guaranteed | Yes | Lowest |
| W=2, R=2 | Yes | Yes | Moderate |
| W=3, R=1 | Yes | Reads yes, writes no | Writes slow |
| W=1, R=3 | Yes | Writes yes, reads no | Reads slow |



**Why it is needed.** Quorums make consistency a setting per operation. A basket write can use a quorum. A recommendation read can use one replica. Choosing per operation gives each its own trade-off.

<a id="sec_6_5_2"></a>

### 6.5.2 Consistency Levels in Practice

**Definition.** Consistency levels are the named settings by which stores expose quorums and related guarantees.

**Purpose.** They translate quorum theory into choices that application code makes.

**What it includes.** Levels such as ONE, QUORUM, LOCAL_QUORUM and ALL in Cassandra-style stores. Strong, bounded staleness, session, consistent prefix and eventual in some cloud services. Strongly consistent reads as an option per request in others. Levels for multi-region setups distinguish local and global quorums. <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> explains the underlying models.

**Why it is needed.** The names differ between stores and mean subtly different things. A team that moves from one store to another must map levels carefully, or its guarantees change silently.

<a id="sec_6_5_3"></a>

### 6.5.3 Conflicts and Their Resolution

**Definition.** A conflict arises when replicas accept different writes to the same item; resolution decides which value survives or how values merge.

**Purpose.** It prevents silent loss of data in stores that accept writes on several replicas.

**What it includes.** Last writer wins keeps the write with the latest timestamp and silently drops the other. Version vectors detect concurrent writes and return both to the application. Conflict-free replicated data types, CRDTs, merge automatically: counters add, sets combine. The Dynamo paper merged shopping carts by union, so an item added was never lost, though a removed one could reappear.

**Why it is needed.** Last writer wins is the default in many stores, and it loses data when clocks differ or writes are concurrent. For data where loss matters, a merge rule or a single writer is needed.

<a id="sec_6_5_4"></a>

### 6.5.4 Repair Mechanisms

**Definition.** Repair mechanisms bring replicas back into agreement after failures and missed writes.

**Purpose.** They make eventual consistency actually converge.

**What it includes.** Hinted handoff stores writes for a failed replica on another node and delivers them later. Read repair fixes replicas that return old values during a read. Anti-entropy repair compares replicas with Merkle trees and copies differences. Repairs must run regularly, especially before tombstones expire. Managed services run them automatically.

**Why it is needed.** A cluster whose repairs have not run for weeks returns deleted data and inconsistent reads. Repair is part of operating these stores, like vacuum in relational engines.

<a id="sec_6_5_5"></a>

### 6.5.5 Backup and Restore of Distributed NoSQL Stores

**Definition.** Backup of a distributed NoSQL store is the capture of a consistent copy of data spread over many nodes and partitions.

**Purpose.** It protects against deletion, corruption and bad deployments, which replication copies faithfully to every replica.

**What it includes.** Self-hosted clusters take snapshots node by node, so the copy is consistent per node and not across the cluster. Restoring it needs the same topology or a tool that streams data back. Managed services offer continuous backup with restore to a point in time, usually into a new table. Restores of large tables take hours, and secondary indexes and settings may need to be recreated. Tombstones and expiry rules also apply to restored data.

**Why it is needed.** Replication with three copies is often mistaken for a backup. A delete issued by a faulty release is replicated in milliseconds. Only a backup with a restore tested at the table’s real size gives a recovery time that can be promised (<a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a>).

<a id="sec_6_5_6"></a>

### 6.5.6 Choosing Consistency per Operation

**Definition.** Choosing consistency per operation assigns each read and write the level its business meaning needs.

**Purpose.** It avoids paying for strong consistency everywhere or risking errors anywhere.

**What it includes.** Money, stock reservations and unique names need strong or quorum levels, or a different store. Baskets need writes that are never lost and reads that see the customer’s own changes. Counters of views tolerate eventual consistency. Each operation in the access pattern catalogue receives a level and a reason.

**Why it is needed.** A store set to the weakest level for speed will one day show a basket without the item just added. A store set to the strongest level will be slow and fail when one replica is down. The level belongs to the operation.

**Example.** The retailer’s loyalty events used LOCAL_QUORUM for writes, so that events survived a node failure. Marketing reads used ONE, because a few seconds of delay did not matter. Point balances were not computed from events in this store. They lived in the relational loyalty system, where redemptions needed transactions.

> [!WARNING]
>
> ### Common Pitfall
>
> Last writer wins by default. A team stores customer preferences in a multi-region store with default settings. A customer changes their language in the app and their newsletter choice on the web within a second. One change is lost, and nobody knows which. For data with concurrent writers, choose a merge rule or one home region per item.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a replicated store handles concurrent writes to the same item.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Last writer wins | Lost updates are tolerable | Simple; silent loss under concurrency |
> | Version vectors with application merge | Loss is unacceptable, merges are domain-specific | No silent loss; application complexity |
> | CRDTs | Data fits counters, sets or registers | Automatic merge; limited data types |

<a id="sec-basket-in-three-stores"></a>

## 6.6 Worked Example — A Shopping Basket in Three Stores

**Context and constraints.** The retailer’s basket service had to hold about 1.2 million active baskets on the peak day. Each was read and written by key many times per session. Baskets expired after 30 days without activity. A basket must never lose an item added by the customer. Analytics wanted all basket changes for abandonment studies. The team compared three stores, because each was already supported by the platform.

**Alternatives considered.** Each store was prototyped with the same access patterns.

<a id="tbl-6-5"></a>



Table 6.5: Stores prototyped for the shopping basket

| Store | Model | Strength | Weakness |
|:---|:---|:---|:---|
| Key-value with persistence | One item per basket, time to live 30 days | Fastest, simplest | Analytics needs a separate path |
| Document database | One document per basket | Queries inside baskets | Slower writes at peak, more cost |
| Wide-column store | Rows per basket change | Full history of changes | Reads must assemble the current basket |



**Decision.** Key-value store for the current basket, with persistence on, no eviction and a time to live of 30 days. Every change was also published as an event to the streaming platform, where analytics read it. The wide-column store was not needed, because events gave the history.

**Outcome.** The prototype and the first peak gave these measures.

<a id="tbl-6-6"></a>



Table 6.6: Targets and results of the shopping basket at peak

| Measure                              | Target      | Result at peak |
|:-------------------------------------|:------------|:---------------|
| Basket read, 99th percentile         | Under 10 ms | 2 ms           |
| Basket write, 99th percentile        | Under 15 ms | 3 ms           |
| Active baskets                       | 1.2 million | 1.26 million   |
| Memory used                          | Under 70 %  | 54 %           |
| Change events delivered to analytics | Within 60 s | Within 6 s     |





<a id="fig-6-6"></a>

![The basket in a key-value store, and the lost update from two devices. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch06-basket.png)

*Figure 6.6: The basket in a key-value store, and the lost update from two devices. Dashed arrows: the failure path*



**Costs and measures.** The key-value cluster cost about a third of the document database option at the same peak. The prototype took three weeks. Persistence used append-only files synced every second, so a crash of one node could lose about one to two seconds of changes. Replicas in two zones took over within ten seconds. Replication was asynchronous, so a failover could also lose the replica lag, measured at under 200 milliseconds. Basket adds therefore waited for one replica to confirm, which added 2 milliseconds. A failover could still lose writes the confirming replica had not yet persisted, a window the team accepted (<a href="#fig-6-6">Figure 6.6</a>).

**Failure scenario.** In the spring, customers began to report baskets that contained items they had removed. The service team found that the app and the web shop sometimes wrote the same basket within milliseconds. The app read the basket, removed an item and wrote it back. The web shop, open in another tab, had read the same basket a moment earlier, added a different item and wrote it back. The second write restored the removed item. The store’s last-write behaviour did exactly what it was told.

The team changed basket writes to operations on a hash of items, so that adding and removing were separate atomic commands, not whole-basket overwrites. Writes that still replaced the whole basket carried a version, and the store rejected them if the version had changed. The rate of complaints fell to zero within a week. The access pattern catalogue now records concurrent writers per item, with the rule used to merge their changes.

> [!NOTE]
>
> ### Review Checklist — Key-Value, Document and Wide-Column Stores
>
> - □ Each key-value, document or wide-column design starts from a list of queries.
> - □ Partition keys spread load and bound partition size, including at peak.
> - □ Hot keys are known and handled with sharding, caching or suffixes.
> - □ Expiry and eviction settings match whether data may be lost.
> - □ Document shapes are validated and carry a version.
> - □ Multi-document transactions are used deliberately, not for every change.
> - □ Every duplicated copy has a writer, an allowed delay and a rebuild path.
> - □ Consistency levels are chosen per operation, with a reason.
> - □ Concurrent writes to the same item have a merge rule or version check.
> - □ Repairs and compaction run and are monitored.

*Developed as a case:* [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html).

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- Key-value stores give the fastest access by key and nothing else; know which you need.
- Document stores keep aggregates together; joins across documents remain the weak point.
- Wide-column stores absorb enormous write rates for reads by partition and range.
- Design keys and tables from the queries, and duplicate data on purpose.
- Hot partitions defeat scale-out; test with the peak’s hot keys.
- Consistency is a setting per operation; last writer wins loses data under concurrency.
- Expiry, eviction and tombstones are business decisions with technical side effects.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  Why must a basket store not use an eviction policy designed for caches (<a href="#sec-key-value-stores">Section 6.1</a>)?
2.  When is a JSON column in a relational engine a better choice than a document database (Section 6.2)?
3.  Why does a partition key without a time bucket cause trouble in a wide-column store (Section 6.3)?
4.  How would you handle a flash-sale counter that receives 30,000 updates per second (<a href="#sec-modeling-per-query">Section 6.4</a>)?
5.  What caused removed items to reappear in baskets, and which two changes fixed it (<a href="#sec-basket-in-three-stores">Section 6.6</a>)?

<a id="sec_6_8"></a>

## 6.8 Further Reading

<!-- library:further-reading ch06 -->

- DeCandia, G. et al. “Dynamo: Amazon’s Highly Available Key-value Store”. *SOSP*, 2007.
- Chang, F. et al. “Bigtable: A Distributed Storage System for Structured Data”. *OSDI*, 2006.
- Lakshman, A. and Malik, P. “Cassandra: A Decentralized Structured Storage System”. *ACM SIGOPS Operating Systems Review*, 2010.
- O’Neil, P. et al. “The Log-Structured Merge-Tree (LSM-Tree)”. *Acta Informatica*, 1996.
- Shapiro, M. et al. “Conflict-Free Replicated Data Types”. *SSS*, 2011.
- Sadalage, P. J. and Fowler, M. *NoSQL Distilled*. Addison-Wesley, 2012.
- DeBrie, A. *The DynamoDB Book*. Self-published, 2020.
- Bloom, B. H. “Space/Time Trade-offs in Hash Coding with Allowable Errors”. *Communications of the ACM*, 1970.
- JSON Schema. *JSON Schema Specification*, Draft 2020-12.

<!-- /library -->

---

← [5. Relational and Distributed SQL Databases](ch05-relational-and-distributed-sql-databases.md) · [Contents](../../README.md) · [7. Graph, Object and Multi-Model Databases](ch07-graph-object-and-multi-model-databases.md) →
