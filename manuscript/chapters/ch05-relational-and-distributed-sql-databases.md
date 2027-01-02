← [4. Storage Architecture](ch04-storage-architecture.md) · [Contents](../../README.md) · [6. Key-Value, Document and Wide-Column Stores](ch06-key-value-document-and-wide-column-stores.md) →

<a id="sec-relational-distributed-sql"></a>

# 5. Relational and Distributed SQL Databases

The relational database has been declared obsolete about once a decade since 1980. Each time, it absorbed the new idea and carried on. Objects, XML, JSON, full-text search, columnar storage and now vectors all found a place inside relational engines. Most operational data in most enterprises still lives in tables, queried with SQL. Knowing how these engines work inside is therefore the most useful knowledge a data architect can have. It explains why a query takes nine seconds and why a replica lags. It also explains why a database cannot simply grow and when a distributed engine is worth its cost. This chapter opens the engine, explains indexes and query plans, compares ways of scaling, introduces distributed SQL and gives criteria for choosing an engine. It ends by scaling the retailer’s order database for Black Friday.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An operational system needs a database, and a relational engine is the likely choice.
> - A relational database is slow, and the team needs to know where to look.
> - Load is approaching the limit of one server and the team discusses replicas, partitions or sharding.
> - A distributed SQL engine is proposed and you must judge whether it is needed.
> - The enterprise must choose or reduce its relational engines.

> [!TIP]
>
> ### Key Takeaway
>
> Learn what the engine does with each write and each query: log, pages, indexes, plans. Scale up and out with replicas and partitions before sharding, and choose distributed SQL when writes or regions truly outgrow one primary.

<a id="sec-inside-relational-engine"></a>

## 5.1 Inside a Relational Engine

A relational engine is a stack of components that turn SQL into reads and writes of pages on disk. This section describes the parts that a data architect must understand (<a href="#fig-5-1">Figure 5.1</a>).



<a id="fig-5-1"></a>

![The main components of a relational engine](../../assets/diagrams/rendered/ch05-engine.png)

*Figure 5.1: The main components of a relational engine*



<a id="sec_5_1_1"></a>

### 5.1.1 Pages and Storage Structures

**Definition.** Relational engines store rows in fixed-size pages, organized into heap files or tree structures, with indexes that point to the rows.

**Purpose.** The storage structure decides how fast rows can be found, inserted and updated.

**What it includes.** Pages are typically 8 or 16 kilobytes. A heap file stores rows in no particular order. A clustered index, used by several engines, stores rows in the order of the primary key inside a B-tree. Each row has a header with transaction information. Updates write the new version in place or as a new row, depending on the engine. Large values move to separate storage. Free space inside pages allows updates without moving rows.

**Why it is needed.** The storage structure explains behaviour that otherwise looks random. A table clustered by a random key splits pages constantly and writes many times more than its data. A heap with frequent updates fills with dead rows until they are cleaned.

<a id="sec_5_1_2"></a>

### 5.1.2 The Write-Ahead Log

**Definition.** The write-ahead log records every change before the changed pages are written to the data files.

**Purpose.** It makes committed transactions durable and allows recovery after a crash.

**What it includes.** Each change is appended to the log. A transaction is committed when its log records are on durable storage. Changed pages stay in memory and are written later. After a crash, the engine replays the log from the last checkpoint. The same log feeds replication and change data capture (<a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>). Log writes are sequential and small, so their latency decides commit speed.

**Why it is needed.** The log is the heart of durability, replication and recovery. A log on slow storage slows every commit. A log that is deleted before it is archived breaks point-in-time recovery (<a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a>).

<a id="sec_5_1_3"></a>

### 5.1.3 The Buffer Pool

**Definition.** The buffer pool is the memory area where the engine keeps recently used pages.

**Purpose.** It turns most reads into memory reads instead of disk reads.

**What it includes.** When a query needs a page, the engine looks in the buffer pool first. If the page is absent, it reads it from disk and may evict another. Changed pages, called dirty pages, are written back by checkpoints and background writers. The hit ratio measures how often pages are found in memory. The working set is the part of the data that is used often. If the working set fits in memory, the database is fast. If not, it waits on storage.

**Why it is needed.** Many slowdowns appear when the working set outgrows memory. Nothing in the queries changes. The data grows past a threshold, and latency rises by ten times in a week.

<a id="sec_5_1_4"></a>

### 5.1.4 Concurrency Control

**Definition.** Concurrency control lets many transactions run at once while keeping each one’s view consistent.

**Purpose.** It prevents lost updates and wrong reads without making transactions wait for each other more than necessary.

**What it includes.** Locking makes transactions wait for rows that others change. Multi-version concurrency control, MVCC, keeps several versions of a row so that readers see a snapshot and do not block writers. Old versions must be removed later, by a cleaning process. Isolation levels decide which anomalies are allowed: read committed, repeatable read, snapshot and serializable. The *Software Architecture Handbook* explains the isolation levels and their anomalies ([Section 10.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-transactions)).

<a id="tbl-5-1"></a>



Table 5.1: Isolation levels, what they prevent and what they allow

| Isolation level | Prevents | Still allows | Typical use |
|:---|:---|:---|:---|
| Read committed | Dirty reads | Non-repeatable reads, lost updates without care | Default in many engines |
| Repeatable read, lock-based | Non-repeatable reads | Phantoms | Reports inside transactions |
| Snapshot isolation | Non-repeatable reads, phantoms | Write skew | Consistent reads with concurrent writes |
| Serializable | All anomalies of concurrency | Nothing; retries needed | Stock reservations, money |



**Why it is needed.** Two customers buy the last jacket at the same moment. Under read committed with a careless check, both orders succeed. The isolation level, or an explicit lock, decides whether the store oversells.

<a id="sec_5_1_5"></a>

### 5.1.5 The Query Processor

**Definition.** The query processor parses SQL, chooses a plan and executes it.

**Purpose.** It decides how a declarative query becomes physical reads, joins and sorts.

**What it includes.** The parser checks syntax and names. The optimizer considers alternative plans: which indexes, which join order, which join method. It estimates costs from statistics about the data. The executor runs the chosen plan. Cost-based optimization was described by Selinger and colleagues for System R in 1979. Its principles remain in every engine.

**Why it is needed.** The same query can run in milliseconds or minutes depending on the plan. Knowing that the optimizer chooses, and on what basis, is the first step in fixing a slow query.

<a id="sec_5_1_6"></a>

### 5.1.6 Maintenance Work

**Definition.** Maintenance work is the background activity that keeps a relational engine healthy: cleaning old row versions, updating statistics, rebuilding indexes and archiving logs.

**Purpose.** It prevents slow degradation of performance and storage.

**What it includes.** Engines with MVCC must remove dead row versions; if this falls behind, tables bloat and transaction counters can approach their limits. Statistics must be refreshed after large changes. Indexes fragment and may need rebuilding. Logs must be archived and pruned. Most engines automate these tasks, with settings that must be tuned for large tables.

**Why it is needed.** A database that was fast for a year becomes slow without any change in code. The cleaning process could not keep up with the update rate, and a table holds three times its live data. Monitoring maintenance is part of running the engine.

**Example.** The retailer’s order database held a status table with frequent updates. Dead row versions accumulated faster than the cleaning process removed them. After six months, the table took 40 gigabytes for 4 gigabytes of live rows. A one-off online rebuild reduced it to 6 gigabytes. Tuned cleaning settings and free space in each page for in-place updates kept it there.

> [!WARNING]
>
> ### Common Pitfall
>
> Memory as an afterthought. A database server is sized for its disk and gets little memory. The working set does not fit, and every query reads from storage. Size memory for the working set, and watch it as data grows.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default isolation level for a new operational system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Read committed with explicit locks | Most systems, skilled team | Fast; correctness depends on the code |
> | Snapshot isolation | Mixed reads and writes | Consistent reads; write skew must be handled |
> | Serializable | Strong correctness needs | No anomalies; retries and some throughput loss |

<a id="sec-indexes-query-plans"></a>

## 5.2 Indexes and Query Plans

Indexes make queries fast and writes slower. Query plans show what the engine actually does. This section covers both (<a href="#fig-5-2">Figure 5.2</a>).



<a id="fig-5-2"></a>

![An index changes the plan from a scan to a lookup](../../assets/diagrams/rendered/ch05-plan.png)

*Figure 5.2: An index changes the plan from a scan to a lookup*



<a id="sec_5_2_1"></a>

### 5.2.1 B-Tree Indexes

**Definition.** A B-tree index is a balanced tree of keys that lets the engine find rows by value or range in a few page reads.

**Purpose.** It is the default index of relational engines and serves most lookups and ranges.

**What it includes.** The tree is shallow: three or four levels cover hundreds of millions of rows. Indexes on several columns serve queries that filter on the leading columns. Covering indexes include extra columns so that the query needs no access to the table. Unique indexes enforce uniqueness. Rudolf Bayer and Edward McCreight described the structure in 1972.

**Why it is needed.** Most slow queries in operational systems lack the right B-tree index. Adding one often reduces a query from seconds to milliseconds. The skill is choosing the columns and their order.

<a id="sec_5_2_2"></a>

### 5.2.2 Other Index Types

**Definition.** Other index types serve query shapes that B-trees handle poorly: hashes, inverted indexes, spatial trees, bitmap indexes, block range indexes and vector indexes.

**Purpose.** They let relational engines serve text, documents, geometry, analytics and similarity.

**What it includes.** Hash indexes serve equality only. Inverted indexes serve full text and the contents of JSON documents. Spatial indexes, such as R-trees, serve geometry. Bitmap indexes suit columns with few values in analytical queries. Block range indexes are tiny and suit columns that follow the physical order, such as timestamps in append-only tables. Vector indexes serve similarity (<a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a>).

<a id="tbl-5-2"></a>



Table 5.2: Index types beyond the B-tree

| Index type | Serves | Typical case | Cost |
|:---|:---|:---|:---|
| B-tree | Equality, ranges, sorting | Orders by customer and date | Moderate on writes |
| Hash | Equality | Lookup by token | Low; no ranges |
| Inverted | Text, JSON contents, arrays | Search in product descriptions | High on writes |
| Spatial | Geometry, distance | Stores near a postcode | Moderate |
| Block range | Ranges on ordered data | Readings by time | Very small |
| Vector | Similarity | Products like this one | High memory or build time |



**Why it is needed.** Engines with extensible indexes can serve many specialized needs without a second store. Knowing the index types avoids adding a search or spatial engine for a moderate workload.

<a id="sec_5_2_3"></a>

### 5.2.3 Reading Query Plans

**Definition.** A query plan is the tree of operations that the engine executes for a query, with estimated and actual rows and costs.

**Purpose.** It shows why a query is slow and what would make it faster.

**What it includes.** Plans show scans, index lookups, joins and sorts. Join methods include nested loops, hash joins and merge joins. Each node has estimated rows; an executed plan adds actual rows and time. A large gap between estimated and actual rows points to stale or missing statistics. Commands such as EXPLAIN show the plan. Monitoring tools keep the plans of the slowest queries.

**Why it is needed.** Guessing why a query is slow wastes days. A plan shows it in minutes. Every team that owns a relational store needs one person who reads plans fluently.

<a id="sec_5_2_4"></a>

### 5.2.4 Statistics

**Definition.** Statistics describe the data in tables and indexes, such as row counts, distinct values and distributions, for the optimizer to estimate costs.

**Purpose.** Good statistics lead to good plans.

**What it includes.** Engines collect statistics automatically after enough changes, or on command. Histograms describe skewed columns. Extended statistics capture correlations between columns. Stale statistics after a large load can make the optimizer choose a scan over an index, or the reverse. Plans can change suddenly when statistics cross a threshold.

**Why it is needed.** A query that was fast yesterday becomes slow today without any change in code. The statistics were refreshed, the estimate changed and the optimizer chose a different plan. Monitoring plan changes catches this early.

<a id="sec_5_2_5"></a>

### 5.2.5 The Cost of Indexes

**Definition.** The cost of an index is the extra work on every write, the storage it uses and the memory it competes for.

**Purpose.** It sets a limit on how many indexes a table should have.

**What it includes.** Every insert, update of indexed columns and delete must change each index. Indexes take disk space and buffer pool memory. Unused indexes cost without benefit. Engines record index usage, so unused ones can be found and dropped. Write-heavy tables need fewer, well-chosen indexes. Read-heavy tables can afford more.

**Why it is needed.** Tables with 20 indexes are common in old systems. Half are unused, and inserts take five times longer than needed. A yearly review of index usage pays for itself.

**Example.** Customer service agents followed up late deliveries with a screen that listed open orders by status and date range. The query took nine seconds at peak. The plan showed a scan of the order table filtered by status, because the index was on date only. An index on status and date, newest first, reduced the query to 4 milliseconds. Two unused indexes were dropped at the same time.

> [!WARNING]
>
> ### Common Pitfall
>
> Indexing every column. A team adds an index on each column that appears in any query. Inserts slow down, the buffer pool fills with index pages and some queries still scan, because they filter on two columns together. Design indexes for the access patterns and drop the ones nobody uses.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle a slow query on a large table.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Add or change an index | Plan shows a scan on a selective filter | Fast fix; slower writes |
> | Rewrite the query or the model | Plan shows a poor join or excessive data | Durable fix; needs code change |
> | Move the query to a replica or analytical store | Query is analytical in nature | Protects the primary; data is slightly stale |

<a id="sec-scaling-relational-databases"></a>

## 5.3 Scaling Relational Databases

A relational database on one server can go very far. When it cannot go further, there are several steps before a redesign. This section describes them in order (<a href="#fig-5-3">Figure 5.3</a>).



<a id="fig-5-3"></a>

![Steps for scaling a relational database](../../assets/diagrams/rendered/ch05-scaling.png)

*Figure 5.3: Steps for scaling a relational database*



<a id="sec_5_3_1"></a>

### 5.3.1 Vertical Scaling

**Definition.** Vertical scaling runs the database on a larger server, with more processors, memory and faster storage.

**Purpose.** It is the simplest way to grow and needs no change in applications.

**What it includes.** Modern servers offer hundreds of cores and terabytes of memory. Cloud services resize instances in minutes, sometimes with a short interruption. Licence costs of some engines grow with cores. Vertical scaling has an upper limit and a single point of failure, which replicas address. Many systems never reach the limit.

**Why it is needed.** Teams often move to complex distributed designs years before they need them. A larger server costs less than a redesign and buys time. The limit should be measured, not assumed.

<a id="sec_5_3_2"></a>

### 5.3.2 Read Replicas

**Definition.** A read replica is a copy of the database kept up to date from the primary’s log, which serves read queries.

**Purpose.** It spreads read load and provides a standby for failover.

**What it includes.** Asynchronous replicas lag by milliseconds to seconds and may lose recent changes if the primary fails. Synchronous replicas confirm each commit, which adds latency and protects data. Applications must send reads to replicas explicitly or through a proxy. Reads that must see the latest write go to the primary. <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> explains replication in depth.

**Why it is needed.** Most operational workloads read far more than they write. Replicas multiply read capacity. They also introduce stale reads, which must be acceptable for each query sent to them.

<a id="sec_5_3_3"></a>

### 5.3.3 Failover and Replication Slots

**Definition.** Failover promotes a replica to primary when the primary fails; replication slots make the primary keep its log until each replica or reader has consumed it.

**Purpose.** Together they decide how much data a failover can lose and how a stalled reader can fill a disk.

**What it includes.** Physical replication copies the write-ahead log byte for byte; logical replication sends row changes and allows different versions or targets. With asynchronous replicas, a failover loses the changes not yet received, often a fraction of a second, more under load. Synchronous replicas lose nothing but add a round trip to each commit. Slot is PostgreSQL’s term; other engines retain logs by other means. A slot that nobody reads keeps the log growing until the disk is full, so slots need a size limit and an alarm. Promotion needs fencing, so that the old primary cannot accept writes. Large schema changes use online tools or expand-and-contract steps, because a long lock on a large table stops the application.

**Why it is needed.** Most outages of relational databases come from failover and maintenance, not from the engine. Stating the data loss on failover, limiting slots and rehearsing promotion turn them into routine events. <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> shows a stopped reader that nearly filled the order database’s disk.

<a id="sec_5_3_4"></a>

### 5.3.4 Connection Pooling and Caching

**Definition.** Connection pooling shares a limited number of database connections among many application requests; caching keeps frequent results outside the database.

**Purpose.** Both reduce load on the database without changing its design.

**What it includes.** Each database connection costs memory on the server. Hundreds of application instances with their own connections can exhaust the database. A pooler between applications and database keeps a few hundred connections open and assigns them per transaction. A cache in front of the database serves repeated reads, with a rule for staleness. <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> covers caching patterns.

**Why it is needed.** Many outages blamed on the database are connection storms. A scaling event starts 200 new application instances, each opens 20 connections and the database refuses new ones. A pooler prevents this.

<a id="sec_5_3_5"></a>

### 5.3.5 Partitioning inside the Engine

**Definition.** Table partitioning divides a large table into smaller physical parts by a key, such as date, while it remains one table for queries.

**Purpose.** It keeps large tables manageable for queries, maintenance and archiving.

**What it includes.** Range partitioning by month or year suits history. List partitioning by country or channel suits clear categories. Hash partitioning spreads rows evenly. Queries that filter on the partition key read only the relevant parts, called partition pruning. Old partitions can be detached, archived or moved to cheaper storage. Indexes are kept per partition.

**Why it is needed.** A table of two billion orders is hard to index, vacuum and back up. Partitioned by month, each part is small, and dropping old data takes a second instead of a day of deletes.

<a id="sec_5_3_6"></a>

### 5.3.6 Sharding

**Definition.** Sharding spreads the rows of a database across several independent databases by a shard key.

**Purpose.** It scales writes and storage beyond one server.

**What it includes.** The application or a middleware layer routes each request to the right shard. Queries and transactions across shards are hard or unsupported. Rebalancing when shards grow is a project of its own. Extensions and middleware for some engines automate routing and distributed queries. Distributed SQL engines do all of this inside the engine (<a href="#sec-distributed-sql-newsql">Section 5.4</a>).

<a id="tbl-5-3"></a>



Table 5.3: Steps for scaling a relational database

| Step | Scales | Application changes | Main cost |
|:---|:---|:---|:---|
| Larger server | Everything, to a limit | None | Price, licence per core |
| Read replicas | Reads | Route reads | Stale reads |
| Pooling and caching | Connections, repeated reads | Small | Staleness rules |
| Partitioning | Large tables, maintenance | None or small | Design of the key |
| Sharding | Writes, storage | Large | Cross-shard queries and rebalancing |
| Distributed SQL | Writes, storage, regions | Small to moderate | Latency, cost, new engine |



**Why it is needed.** Sharding by hand is a large, permanent cost for the application. It should be the last resort or be replaced by an engine that does it internally.

**Example.** The retailer’s order database grew to <a href="ch02-data-modeling.md#sec-dimensional-modeling">2.3</a> terabytes, with a forecast peak of 4,800 transactions per second. The team partitioned the order and order line tables by month. Queries for recent orders read only the latest partitions. Partitions older than two years moved to a cheaper volume. Three read replicas served customer service and order history.

> [!WARNING]
>
> ### Common Pitfall
>
> Sharding first. A start-up shards its database across eight servers on day one, expecting growth. Every report needs to query all eight, and a customer moving between countries needs a migration. Growth comes slower than expected. Scale up, replicate and partition before you shard.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to scale writes beyond one primary.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Larger server and partitioning | Headroom exists on hardware | No new engine; limited ceiling |
> | Application-level sharding | Natural shard key, few cross-shard queries | Scales writes; complex application and operations |
> | Distributed SQL engine | Writes or regions outgrow one primary | Transparent scaling; higher latency and a new engine |

<a id="sec-distributed-sql-newsql"></a>

## 5.4 Distributed SQL and NewSQL

Distributed SQL engines keep the relational model and transactions while spreading data over many nodes. This section explains how they work and when they are worth it (<a href="#fig-5-4">Figure 5.4</a>).



<a id="fig-5-4"></a>

![Distributed SQL splits tables into ranges replicated by consensus](../../assets/diagrams/rendered/ch05-distsql.png)

*Figure 5.4: Distributed SQL splits tables into ranges replicated by consensus*



<a id="sec_5_4_1"></a>

### 5.4.1 Distributed SQL

**Definition.** A distributed SQL database stores tables across many nodes, replicates them by consensus and offers SQL with transactions across all of them.

**Purpose.** It scales writes and survives node and zone failures without sharding in the application.

**What it includes.** Google described Spanner in 2012, a globally distributed database with external consistency. Open-source and commercial engines followed. Some call this category NewSQL. Applications see one database. Nodes can be added for capacity. Data can be placed in specific regions for latency or law. Most offer a wire protocol compatible with an existing open-source engine.

**Why it is needed.** Enterprises that outgrew one primary used to shard by hand or give up transactions. Distributed SQL offers a third way, at the cost of more latency per transaction and a more complex engine.

<a id="sec_5_4_2"></a>

### 5.4.2 Ranges and Consensus

**Definition.** Distributed SQL engines split tables into ranges or tablets, each replicated to several nodes and kept consistent by a consensus protocol.

**Purpose.** Consensus makes each range survive the loss of a minority of its replicas without losing committed data.

**What it includes.** Each range has typically three or five replicas. One replica is the leader and orders writes. A write is committed when a majority confirms it. Raft and Paxos are the common protocols (<a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a>). Ranges split when they grow and move between nodes to balance load. Transactions that touch several ranges use a commit protocol across them.

**Why it is needed.** Consensus gives strong guarantees and costs round trips. A transaction that touches ranges in three zones waits for the slowest majority. Placing data close to its users matters more than in a single-server engine.

<a id="sec_5_4_3"></a>

### 5.4.3 Clocks and Timestamps

**Definition.** Distributed SQL engines order transactions with timestamps from synchronized clocks or hybrid logical clocks.

**Purpose.** Ordering lets every node agree on which transaction happened first without central coordination.

**What it includes.** Spanner uses TrueTime, a clock service with bounded uncertainty, and waits out the uncertainty before committing. Other engines use hybrid logical clocks, which combine physical time with counters, and handle uncertainty with retries. Clock skew beyond a limit can make nodes stop serving to protect correctness. Time synchronization becomes part of the database’s health.

**Why it is needed.** In a single server, one clock orders everything. In a distributed engine, clocks disagree. The design that handles this disagreement decides consistency guarantees, latency and failure behaviour.

<a id="sec_5_4_4"></a>

### 5.4.4 Trade-Offs of Distributed SQL

**Definition.** The trade-offs of distributed SQL are the costs paid for horizontal scale and resilience.

**Purpose.** They decide whether the engine fits a workload better than a well-tuned single primary.

**What it includes.** Higher latency per transaction, often several milliseconds more. More hardware for the same load, because of replication by three. Contention on hot rows still limits throughput. Compatibility with existing engines is partial: some features, extensions and performance behaviours differ. Operations, upgrades and cost control are new skills. In return: no manual sharding, survival of zone failures without data loss and placement of data by region.

**Why it is needed.** For most systems, one well-sized primary with replicas is faster and cheaper. Distributed SQL pays when writes, data volume or regional placement exceed what one primary can do.

<a id="sec_5_4_5"></a>

### 5.4.5 Market Examples of Distributed SQL

**Definition.** Market examples of distributed SQL are engines and services available in December 2026.

**Purpose.** They illustrate the category without recommending any product.

**What it includes.** The engines differ in compatibility, licence, hosting and multi-region features. Some are offered only as a service. Licences have changed in recent years: one engine moved its core to an enterprise licence with a free tier in 2024. The licence of each candidate must be read at the time of choice.

<a id="tbl-5-4"></a>



Table 5.4: Market examples of distributed SQL (December 2026)

| Kind | Examples | Compatible with |
|:---|:---|:---|
| Distributed SQL engines | <span data-product="cockroachdb">CockroachDB</span> (proprietary licence since 2024), <span data-product="tidb">TiDB</span>, <span data-product="yugabytedb">YugabyteDB</span> | PostgreSQL or MySQL protocols, partly |
| Cloud distributed SQL services | <span data-product="amazon-aurora-dsql">Amazon Aurora DSQL</span>, <span data-product="google-cloud-spanner">Spanner</span> (Google Cloud) | PostgreSQL protocol, partly, or a PostgreSQL dialect |
| Sharding extension or layer for an engine | <span data-product="citus">Citus for PostgreSQL</span>, <span data-product="vitess">Vitess</span> for MySQL | The base engine, with sharding added |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** The category is young and moving. A choice made on last year’s feature list or licence may already be wrong. A proof with the access pattern catalogue settles compatibility (<a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a>).

**Example.** The retailer’s architects evaluated distributed SQL for the new order platform. The proof showed that one larger primary with replicas met the forecast peak with 40 % headroom, at half the cost. Distributed SQL was recorded as the option for the day the retailer would need active stores in two regions. <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> shows that day for stock.

> [!WARNING]
>
> ### Common Pitfall
>
> Distributed SQL as a faster database. A team expects a distributed engine to make its queries faster. Single-row transactions become slower by several milliseconds, and the team’s chatty application, with 30 queries per request, becomes three times slower. Distributed engines scale out; they do not speed up each query.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a system needs distributed SQL.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Single primary with replicas | Writes fit one server with headroom | Fastest per transaction, cheapest |
> | Distributed SQL in one region | Writes or size exceed one server | Scale and zone resilience; more latency and cost |
> | Distributed SQL across regions | Users or law need data in several regions | Placement and survival of a region; highest latency and cost |

<a id="sec-choosing-relational-engine"></a>

## 5.5 Choosing a Relational Engine

Most enterprises run several relational engines and should run fewer. This section gives criteria for choosing one and for reducing the number (<a href="#fig-5-5">Figure 5.5</a>).



<a id="fig-5-5"></a>

![Criteria for choosing a relational engine](../../assets/diagrams/rendered/ch05-choose.png)

*Figure 5.5: Criteria for choosing a relational engine*



<a id="sec_5_5_1"></a>

### 5.5.1 Criteria for a Relational Engine

**Definition.** The criteria for a relational engine are the properties that distinguish engines for a given workload and enterprise.

**Purpose.** They turn a debate about favourite engines into a comparison.

**What it includes.** Workload fit: transaction rate, data size, query complexity. Features: JSON, full-text, spatial, vector, partitioning, replication. Extensions and ecosystem. Managed offers on the clouds in use. Skills available in the team and the market. Licence model and total cost. Tools for backup, monitoring and migration. Compatibility with the engines already in the estate.

**Why it is needed.** Engine choices are often made by habit or by the last vendor visit. Criteria let the enterprise make one choice that most systems can follow.

<a id="sec_5_5_2"></a>

### 5.5.2 Open-Source and Commercial Engines

**Definition.** Open-source engines are licensed for free use and change; commercial engines are licensed for a fee, often per core or per instance.

**Purpose.** The choice affects cost, support, features and exit.

**What it includes.** Mature open-source engines now run critical workloads in banks, retailers and governments. Commercial engines offer features such as advanced partitioning, compression, built-in high availability and support contracts. Managed services blur the line: an open-source engine run by a cloud is paid for by use. Licence audits of commercial engines can bring unplanned costs, especially on virtualized hardware.

<a id="tbl-5-5"></a>



Table 5.5: Market examples of relational engines (December 2026)

| Kind | Examples | Notes |
|:---|:---|:---|
| Open-source relational engines | <span data-product="mariadb">MariaDB</span>, <span data-product="mysql">MySQL</span>, <span data-product="postgresql">PostgreSQL</span> | Large ecosystems; many managed offers |
| Commercial relational engines | <span data-product="ibm-db2">IBM Db2</span>, <span data-product="microsoft-sql-server">Microsoft SQL Server</span>, <span data-product="oracle-database">Oracle Database</span> | Advanced features; licences per core or subscription |
| Embedded relational engines | <span data-product="duckdb">DuckDB</span> (analytical), <span data-product="sqlite">SQLite</span> | Run inside the application process |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** The engine decides much of the cost of a system for its whole life. A careful choice once saves licence negotiations every three years.

<a id="sec_5_5_3"></a>

### 5.5.3 Extensions

**Definition.** Extensions are modules that add data types, index types, functions or storage methods to an engine.

**Purpose.** They let one engine serve workloads that would otherwise need another store.

**What it includes.** Spatial types and indexes. Vector types and similarity indexes. Time-series partitioning and compression. Distributed tables. Foreign data wrappers to query other stores. Extensions differ in maturity and support. Managed services allow only a list of them. Each extension is a dependency that must be upgraded with the engine.

**Why it is needed.** An extension can save a whole second store. An unsupported extension can block an upgrade for years. The list of allowed extensions is part of the engine standard.

<a id="sec_5_5_4"></a>

### 5.5.4 Cloud-Native Storage Architectures

**Definition.** Cloud-native relational architectures separate the database’s compute from a distributed storage layer.

**Purpose.** They give faster failover, more replicas and storage that grows automatically.

**What it includes.** The compute layer runs the engine. The storage layer receives the log and builds pages itself, replicated across zones. Replicas share the same storage and need no copy of the data. Some designs let compute scale to zero and branch databases for testing in seconds. Amazon described such a design for Aurora in 2017. Others followed.

**Why it is needed.** These architectures change the economics of replicas, backups and test copies. They also differ from the base engine in performance and failure behaviour. They must be tested, not assumed to behave like the open-source engine.

<a id="sec_5_5_5"></a>

### 5.5.5 Hybrid Transactional and Analytical Engines

**Definition.** A hybrid transactional and analytical engine keeps data in a row format for transactions and in a column format for analysis, inside one database.

**Purpose.** It answers analytical questions on fresh operational data without a copy to another platform.

**What it includes.** The row store takes inserts and updates as usual. A column store, in memory or on disk, is kept in step from the log. The optimizer sends short transactions to rows and large scans to columns. Some commercial engines offer column stores as an option. Some distributed SQL engines add columnar replicas. Some open-source engines add columnar storage through extensions. The analytical capacity is limited to what the operational cluster can carry.

**Why it is needed.** Many questions need fresh data but not a whole analytical platform: stock by store now, orders in the last hour. A hybrid engine answers them without a pipeline. Heavy analysis across many sources still belongs on a warehouse or lakehouse (Chapters <a href="ch11-data-warehouses.md#sec-data-warehouses">11</a> and <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a>).

<a id="sec_5_5_6"></a>

### 5.5.6 The Engine Standard

**Definition.** The engine standard is the enterprise’s decision on which relational engines are supported, in which versions and with which extensions.

**Purpose.** It reduces the number of engines and makes skills, tools and recovery consistent.

**What it includes.** One preferred engine for new systems. Commercial or legacy engines kept only where systems depend on them, with a plan for each. Supported major versions and an upgrade calendar, tied to the engine’s support policy. Allowed extensions. Standard configurations for backup, monitoring and security. A route for exceptions with a store decision record (<a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a>).

**Why it is needed.** An enterprise with four relational engines needs four sets of experts, tools and runbooks. One preferred engine with a plan for the others halves that within a few years.

**Example.** The retailer’s engine standard named one open-source engine for all new systems. A managed service was the default, with a list of seven allowed extensions. The commercial engine remained for the finance system and the old merchandising system. Major versions must be upgraded before the community’s end of support, with a target of the previous major version within a year of each release. The first upgrade wave moved 41 instances in four months.

> [!WARNING]
>
> ### Common Pitfall
>
> Versions left behind. An enterprise standardizes on an engine and then never upgrades. Five years later, 60 instances run versions out of support, and an upgrade needs testing of every system at once. Plan upgrades on a calendar from the first day.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the preferred relational engine for new systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One open-source engine, managed | Cloud-first enterprise, broad needs | Low licence cost, many offers; skills to build |
> | One commercial engine | Existing estate, special features needed | Support and features; licence cost and lock-in |
> | Two preferred engines | Very different workloads or legacy obligations | Broader fit; double skills and tooling |

<a id="sec-scaling-order-database"></a>

## 5.6 Worked Example — Scaling the Order Database

**Context and constraints.** The retailer’s new order platform used the preferred open-source engine as a managed service. After its first year, the order database held about 2.3 terabytes, including three years of history migrated from the old system. At the previous Black Friday it had reached about 3,100 transactions per second with 70 % processor use. The forecast for the next peak was 4,800. The architects had four months and a rule: no change to application code beyond configuration.

**Alternatives considered.** Three options were assessed.

<a id="tbl-5-6"></a>



Table 5.6: Options considered for scaling the order database

| Option | Effect on capacity | Effort | Risk |
|:---|:---|:---|:---|
| Larger instance only | About 1.6 times | Days | Ceiling reached next year |
| Larger instance, partitions, replicas, pooler | About 2.5 times for the peak mix | Weeks | Partition design |
| Move to distributed SQL | Scales with nodes | Months | New engine, latency, compatibility |



**Decision.** Larger instance, partitions, replicas and a pooler. Each step was tested separately under a replay of the previous peak at 160 % volume.

**Outcome.** The changes and their measured effects were recorded.

<a id="tbl-5-7"></a>



Table 5.7: Changes to the order database and their measured effects

| Change | Measured effect at 4,800 transactions per second |
|:---|:---|
| Instance with twice the memory | Working set in memory; hit ratio from 91 to 99.6 % |
| Monthly partitions on orders and order lines | Recent-order queries read 1 of 48 partitions |
| Index on status and date | Follow-up query from 9 s to 4 ms |
| Three read replicas for service and history | 45 % of reads moved off the primary |
| Connection pooler | Connections on primary from 2,400 to 300 |





<a id="fig-5-6"></a>

![The order database at 4,800 transactions per second, and the replica lag that duplicated orders. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch05-order-scale.png)

*Figure 5.6: The order database at 4,800 transactions per second, and the replica lag that duplicated orders. Dashed arrows: the failure path*



**Costs and measures.** The larger instance and replicas raised the database cost by about 60 %. The work took seven weeks for two engineers. At Black Friday, the database peaked at 4,650 transactions per second with 58 % processor use. Checkout latency stayed under 80 milliseconds at the 99th percentile (<a href="#fig-5-6">Figure 5.6</a>).

**Failure scenario.** At 11:40 on Black Friday, customers began to complain that orders they had just placed were missing from “My orders”. Service agents saw the same. The orders were in the database. The order history screen read from the replicas, which lagged by up to 40 seconds under the peak write load. Customers who did not see their order placed it again. About 1,650 duplicate orders were created before 13:00 (<a href="#fig-5-7">Figure 5.7</a>).



<a id="fig-5-7"></a>

![Sequence of the duplicate orders on Black Friday](../../assets/diagrams/rendered/ch05-lag-sequence.png)

*Figure 5.7: Sequence of the duplicate orders on Black Friday*



The team routed “My orders” to the primary for 60 seconds after a customer placed an order, using a marker in the session. Other history reads stayed on replicas. A check for identical orders within two minutes was added at checkout, with a question to the customer. Replica lag became a monitored service level, with an alert at ten seconds. Each query sent to a replica now carries a statement of how much staleness it tolerates.

> [!NOTE]
>
> ### Review Checklist — Relational and Distributed SQL Databases
>
> - □ The working set of each large database fits in memory, with headroom.
> - □ The write-ahead log sits on low-latency storage and is archived for point-in-time recovery.
> - □ Isolation levels or locks protect stock, money and other contested rows.
> - □ Indexes match access patterns; unused indexes are removed each year.
> - □ Plans of the slowest queries are monitored, including sudden changes.
> - □ Large tables are partitioned by a key that matches queries and retention.
> - □ Each query sent to a replica tolerates the replica’s lag.
> - □ Connection pooling protects the database from connection storms.
> - □ Distributed SQL is chosen on measured need for write scale or regional placement.
> - □ An engine standard names preferred engines, versions, extensions and an upgrade calendar.

*Developed as a case:* [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html).

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- The write-ahead log, the buffer pool and MVCC explain most relational behaviour.
- Most slow queries need a better index or a better plan, not a new database.
- Scale up, replicate, pool and partition before sharding.
- Replicas multiply reads and introduce stale reads; route only tolerant queries to them.
- Distributed SQL scales writes and survives zones, at the cost of latency per transaction.
- An engine standard with an upgrade calendar keeps the estate supportable.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  Why does a write-ahead log on slow storage slow down every transaction (<a href="#sec-inside-relational-engine">Section 5.1</a>)?
2.  What does a large gap between estimated and actual rows in a plan suggest (<a href="#sec-indexes-query-plans">Section 5.2</a>)?
3.  In which order would you apply the steps for scaling a relational database, and why (Section 5.3)?
4.  Why can a distributed SQL engine make a chatty application slower (<a href="#sec-distributed-sql-newsql">Section 5.4</a>)?
5.  What caused the duplicate orders on Black Friday, and how was staleness made explicit (Section 5.6)?

<a id="sec_5_8"></a>

## 5.8 Further Reading

<!-- library:further-reading ch05 -->

- Gray, J. and Reuter, A. *Transaction Processing: Concepts and Techniques*. Morgan Kaufmann, 1992.
- Hellerstein, J. M., Stonebraker, M. and Hamilton, J. “Architecture of a Database System”. *Foundations and Trends in Databases*, 2007.
- Selinger, P. G. et al. “Access Path Selection in a Relational Database Management System”. *SIGMOD*, 1979.
- Bayer, R. and McCreight, E. “Organization and Maintenance of Large Ordered Indexes”. *Acta Informatica*, 1972.
- Corbett, J. C. et al. “Spanner: Google’s Globally-Distributed Database”. *OSDI*, 2012.
- Verbitski, A. et al. “Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases”. *SIGMOD*, 2017.
- Taft, R. et al. “CockroachDB: The Resilient Geo-Distributed SQL Database”. *SIGMOD*, 2020.
- Huang, D. et al. “TiDB: A Raft-based HTAP Database”. *PVLDB*, 2020.
- Winand, M. *SQL Performance Explained*. Self-published, 2012.
- Petrov, A. *Database Internals*. O’Reilly, 2019.

<!-- /library -->

---

← [4. Storage Architecture](ch04-storage-architecture.md) · [Contents](../../README.md) · [6. Key-Value, Document and Wide-Column Stores](ch06-key-value-document-and-wide-column-stores.md) →
