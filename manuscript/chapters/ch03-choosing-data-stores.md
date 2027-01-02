← [2. Data Modeling](ch02-data-modeling.md) · [Contents](../../README.md) · [4. Storage Architecture](ch04-storage-architecture.md) →

<a id="sec-choosing-data-stores"></a>

# 3. Choosing Data Stores

Ask ten engineers which database to use, and you will hear the names of the databases they know. That is natural, and it is how most estates grew. It is also why so many systems run on a store that fits their first month and fights them for the next ten years. The choice of store is one of the hardest decisions to reverse. It deserves a method that starts from the work the data must do, not from the tools at hand. This chapter starts with access patterns and maps the families of databases. It weighs the cost of many engines, compares ways of hosting and closes with a decision method. Its final section chooses the stores of the retailer’s new order platform.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A new system needs a database and the team proposes the one it used last time.
> - An existing store struggles, and someone suggests moving to a different family.
> - The estate has grown to many engines and you must decide which to keep.
> - You must choose between self-hosted, managed and serverless offers.
> - A licence change of an engine forces a review of where it is used.

> [!TIP]
>
> ### Key Takeaway
>
> Choose a store from the access patterns and quality requirements of the data set, then from the cost of running it. Prefer the engines you already operate unless the workload clearly needs another family. Prove the choice with real data before it becomes hard to undo.

<a id="sec-access-patterns-first"></a>

## 3.1 Access Patterns First

A database is good or bad only for a given way of using it. This section describes how to state that way, the access patterns, before considering any product (<a href="#fig-3-1">Figure 3.1</a>).



<a id="fig-3-1"></a>

![Access patterns come before the choice of family](../../assets/diagrams/rendered/ch03-patterns.png)

*Figure 3.1: Access patterns come before the choice of family*



<a id="sec_3_1_1"></a>

### 3.1.1 Access Pattern

**Definition.** An access pattern is a recurring way in which an application reads or writes data, with its frequency, shape and required response time.

**Purpose.** It is the unit of requirement against which stores are compared.

**What it includes.** Each pattern has a name, a description, a key or filter and the data returned. It also has a frequency at normal and peak load, and a latency target. Examples: “read basket by customer, 2,000 per second at peak, under 10 milliseconds”; “list orders of a customer, newest first, 20 at a time”; “total sales by category and week for two years”. A system usually has ten to thirty important patterns. The rest follow from them.

**Why it is needed.** Teams choose stores by feature lists. Features do not fail in production. Patterns do. A list of patterns with numbers is the only basis on which stores can be tested before they are bought.

<a id="sec_3_1_2"></a>

### 3.1.2 Read and Write Profile

**Definition.** The read and write profile describes the ratio, rate and size of reads and writes of a data set.

**Purpose.** It shows whether a store must be optimized for writing, for reading or for both.

**What it includes.** Read-heavy data, such as a catalogue, benefits from caches, replicas and denormalized shapes. Write-heavy data, such as sensor readings or click streams, benefits from append-only structures such as log-structured merge trees. Balanced transactional data needs both, with strong consistency. The profile includes the size of items, from a few bytes for a counter to megabytes for a document. It also states whether writes update items or only append.

**Why it is needed.** A store tuned for reads collapses under a stream of writes. A store tuned for writes makes reads slow. The ratio is often the first fact that rules families in or out.

<a id="sec_3_1_3"></a>

### 3.1.3 Query Shape

**Definition.** The query shape describes how data is located: by key, by range, by search terms, by similarity, by graph traversal or by scanning and aggregating.

**Purpose.** Each family of databases is built for a few query shapes.

**What it includes.** Lookups by key suit key-value stores. Ranges by time suit time-series and wide-column stores. Free text suits search engines. Similarity suits vector indexes. Paths across many relationships suit graphs. Ad-hoc joins and filters suit relational engines. Large scans and aggregates suit columnar analytical engines. The table maps shapes to families.

<a id="tbl-3-1"></a>



Table 3.1: Query shapes and the store families that fit them

| Query shape | Example | Families that fit well |
|:---|:---|:---|
| Lookup by key | Basket of customer 123 | Key-value, document, wide-column |
| Range by time or order | Readings of fridge 77 last hour | Time-series, wide-column, relational |
| Ad-hoc joins and filters | Orders over 500 EUR with returns | Relational |
| Full-text search | “waterproof jacket size M” | Search engine |
| Similarity | Products like this picture | Vector index |
| Traversal | Accessories compatible with this drill | Graph |
| Scan and aggregate | Sales by region for two years | Columnar warehouse or lakehouse |



**Why it is needed.** A query shape the store does not support becomes code: a loop over keys, a scan instead of an index, a nightly copy to another store. Each workaround is cheap at first and expensive at scale.

<a id="sec_3_1_4"></a>

### 3.1.4 Transactions and Consistency Needs

**Definition.** Transactions and consistency needs state which changes must happen together and what readers may see during and after them.

**Purpose.** They rule out stores that cannot keep the business correct.

**What it includes.** Single-item atomicity is offered by almost every store. Multi-item transactions within one partition are common. Transactions across partitions or across the whole database are offered by relational and distributed SQL engines and by some others. Isolation levels range from read committed to serializable. Read-your-writes, monotonic reads and bounded staleness describe guarantees for replicated data. <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> treats consistency in depth.

**Why it is needed.** A team chooses a store with single-item atomicity for orders and stock. On the first busy day, an order is saved and its stock reservation fails. Writing code to repair such half-done changes is harder than choosing the right store.

<a id="sec_3_1_5"></a>

### 3.1.5 Growth, Peaks and Retention

**Definition.** Growth, peaks and retention describe how much data the store will hold over time, how load varies and how long data must stay.

**Purpose.** They decide whether a store must scale out, how it is sized and how old data is moved.

**What it includes.** Growth per year in items and bytes. Peak load as a multiple of normal load, with dates: Black Friday, the end of the month, the first sunny weekend. Retention per class, from the *Data Governance Handbook*, [Chapter 16 (Retention Schedules and Legal Hold)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold). It decides whether old data stays in the store, moves to a cheaper tier or is deleted. A store that holds ten years of orders differs from one that holds three months.

**Why it is needed.** Most stores are sized for the first year. Three years later the store is ten times larger, and nobody planned archiving. Stated growth and retention turn a future crisis into a lifecycle rule.

**Example.** The retailer’s ordering team listed 18 access patterns for the new order platform. Two of them surprised the architects. Customer service needed to search orders by part of a postcode and a surname. Marketing wanted all orders containing any product from a list of 3,000. Neither fitted the relational design well. Both went to the search engine that already served the catalogue.

> [!WARNING]
>
> ### Common Pitfall
>
> Designing for the demo. A team builds a prototype with 1,000 rows and chooses the store that felt fastest. In production the table has 900 million rows, and the store has no index type for the main query. Test the patterns at the expected size and peak, not at demo size.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to document access patterns before choosing a store.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Short list in the design document | Small system, familiar workload | Quick; may miss peaks and rare patterns |
> | Pattern catalogue with numbers per pattern | Most new systems | Testable; takes a few days with the product owner |
> | Catalogue plus load model and prototype | High volume or unfamiliar family | Strong evidence; takes weeks |

<a id="sec-families-of-databases"></a>

## 3.2 The Families of Databases

The word NoSQL hides very different stores. This section maps the families of databases by their data model and their strengths, as a guide to Chapters <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a> to 9 (<a href="#fig-3-2">Figure 3.2</a>).



<a id="fig-3-2"></a>

![The families of databases grouped by data model](../../assets/diagrams/rendered/ch03-families.png)

*Figure 3.2: The families of databases grouped by data model*



<a id="sec_3_2_1"></a>

### 3.2.1 The Family Map

**Definition.** A family of databases is a group of engines that share a data model and the query shapes it supports well.

**Purpose.** The map lets a team choose a family first and an engine second.

**What it includes.** Twelve families cover almost all stores in use. The table lists them with their model, strengths and weaknesses, and the chapter that treats each. Many engines belong to more than one family, because they add models over time. The family describes the model that the engine handles natively, not every feature on the list.

<a id="tbl-3-2"></a>



Table 3.2: The family map of data stores

| Family | Data model | Strong at | Weak at | Chapter |
|:---|:---|:---|:---|:---|
| Relational, distributed SQL | Tables, joins, transactions | Ad-hoc queries, correctness | Very large scale-out (classic engines) | <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a> |
| Key-value | Key with opaque value | Fast lookups, simple scale | Queries by anything but the key | <a href="ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a> |
| Document | Nested documents | Aggregates, flexible shape | Joins across documents | <a href="ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a> |
| Wide-column | Rows of sparse columns by key | Huge write rates, ranges | Ad-hoc queries | <a href="ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a> |
| Graph | Nodes and edges | Traversals, paths | Large scans, bulk aggregation | <a href="ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> |
| Object | Objects with identity | Complex object structures | Ad-hoc queries, tools | <a href="ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> |
| Time-series | Points by time | Ingest, ranges, downsampling | General updates | <a href="ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |
| Search | Inverted index | Text, relevance, facets | Transactions, being a system of record | <a href="ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |
| Vector | Embeddings | Similarity search | Exact queries, transactions | <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> |
| Ledger | Append-only, verifiable | Tamper evidence | Updates, high write rates | <a href="ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |
| In-memory | Data structures in memory | Microsecond reads, counters | Size, durability by configuration | <a href="ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |
| Spatial | Geometries and geographies | Distance, containment | General workloads | <a href="ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |



**Why it is needed.** A family chosen by name rather than by model leads to surprises. A team chooses a “NoSQL” store for flexibility and finds that it cannot filter by anything but the key.

<a id="sec_3_2_2"></a>

### 3.2.2 The Relational Family

**Definition.** The relational family stores data in tables, queries it with SQL and keeps it correct with constraints and transactions.

**Purpose.** It is the default for operational data whose queries are not all known in advance.

**What it includes.** Classic engines run on one primary server with replicas. Distributed SQL engines spread tables over many nodes while keeping transactions and SQL. Both support joins, secondary indexes, constraints and isolation levels. Most also store documents in JSON columns, full-text indexes and, increasingly, vectors. <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">Chapter 5</a> covers the family.

**Why it is needed.** For a new operational system without unusual demands, a relational engine is rarely the wrong choice. Teams that leave it without a reason often come back, after rewriting joins and constraints in code.

<a id="sec_3_2_3"></a>

### 3.2.3 The Non-Relational Families

**Definition.** The non-relational families, often called NoSQL, give up some relational features to gain scale, speed or a better fit for a data shape.

**Purpose.** They serve patterns that relational engines handle poorly or expensively.

**What it includes.** Key-value stores offer the simplest model and the fastest lookups. Document stores keep nested aggregates. Wide-column stores handle enormous write rates across many nodes. Graph stores make traversals cheap. Many of them were born around 2007 to 2012, after papers on Amazon’s Dynamo and Google’s Bigtable. Most now offer some transactions and secondary indexes. The gap with relational engines has narrowed on both sides.

**Why it is needed.** Non-relational stores solve real problems. Chosen without such a problem, they move work from the database into application code. The question is always which pattern needs them.

<a id="sec_3_2_4"></a>

### 3.2.4 The Specialized Families

**Definition.** The specialized families are built around one kind of data or query: time series, text search, vectors, ledgers, spatial data and in-memory caches.

**Purpose.** They serve a narrow workload far better than a general engine.

**What it includes.** Time-series databases ingest millions of points and downsample them. Search engines rank documents by relevance. Vector indexes find nearest neighbours among embeddings. Ledger databases prove that history was not changed. In-memory stores answer in microseconds. General engines are adding these abilities as extensions, which blurs the line. Chapters <a href="ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> and <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> cover these families.

**Why it is needed.** A specialized store is usually a second store beside a system of record. It must be kept in step, secured and recovered. A capability inside an existing engine is often good enough and saves the second store.

<a id="sec_3_2_5"></a>

### 3.2.5 Engines, Families and Products

**Definition.** An engine is the software that stores and queries data; a product is how an engine is offered, as software, a managed service or both.

**Purpose.** Separating them avoids confusing a data model with an offer.

**What it includes.** One engine can be offered as open-source software, as an enterprise edition and as managed services by several clouds. One managed service can be compatible with an engine’s protocol while using another storage underneath. Compatibility is rarely complete. The question for each product is: which engine version does it behave like, and where does it differ? Chapters <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a> to 9 list market examples per family.

**Why it is needed.** “Compatible with” is a marketing phrase until it is tested. A team that migrates to a compatible service finds that two features it used are missing. The test is the access pattern catalogue, run against the product.

**Example.** The retailer’s estate map of <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> showed nine families on about 310 instances. Relational engines held 70 % of instances. Document, key-value cache, search, time-series, graph, wide-column and vector stores held most of the rest. One object database was inherited inside the warehouse management system. Each family had at least one engine. Relational had four, which was two too many.

> [!WARNING]
>
> ### Common Pitfall
>
> NoSQL as a family. A team writes “we will use NoSQL” in a design. The phrase covers key-value, document, wide-column and graph stores, which have little in common. Name the family and the query shape it serves.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a specialized workload needs its own store.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Feature inside the existing engine | Moderate volume, same owner | One store to run; may hit limits later |
> | Specialized store beside the system of record | High volume or demanding queries | Best fit; synchronization and a second store to run |
> | Specialized store as the system of record | The data lives only in that shape | Simple ownership; weaker general querying |

<a id="sec-polyglot-persistence-cost"></a>

## 3.3 Polyglot Persistence and Its Cost

Using the best store for each job sounds obvious. Each additional engine, however, has a cost that grows with the estate. This section weighs both sides (<a href="#fig-3-3">Figure 3.3</a>).



<a id="fig-3-3"></a>

![Each extra engine adds fit and adds cost](../../assets/diagrams/rendered/ch03-polyglot.png)

*Figure 3.3: Each extra engine adds fit and adds cost*



<a id="sec_3_3_1"></a>

### 3.3.1 Polyglot Persistence

**Definition.** Polyglot persistence is the use of several kinds of data store within one system or estate, each chosen for the workloads it serves best.

**Purpose.** It lets each workload get a store that fits instead of forcing all into one.

**What it includes.** A typical system uses a relational engine for transactions and a cache for sessions. It adds a search engine for the catalogue and a streaming platform for events. Martin Fowler and others popularized the term around 2011. In a microservices design, each service may choose its own store. The *Software Architecture Handbook* discusses the choice inside one system ([Section 10.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-data-models)).

**Why it is needed.** One store for everything bends workloads into poor shapes. A store per workload multiplies the work of running them. The right number lies between, and it is lower than enthusiasm suggests.

<a id="sec_3_3_2"></a>

### 3.3.2 The Cost of Each Engine

**Definition.** The cost of an engine includes licences and hosting, but also skills, operations, security, backup, patching, monitoring and upgrades.

**Purpose.** It makes the hidden part of the cost visible before a new engine is added.

**What it includes.** Each engine needs people who know it and an on-call rotation. It needs a backup and restore method, a hardening guide, monitoring and an upgrade path. Its security patches must be followed. Its end of support must be planned. Managed services reduce some of this but not all: skills, data modeling, cost control and recovery remain. The retailer’s own estimate puts the running cost of a new engine at a fraction of an engineer for each environment.

**Why it is needed.** The licence of an open-source engine is free. Running it is not. Estates that count only licences grow until the platform team spends its time patching engines instead of improving them.

<a id="sec_3_3_3"></a>

### 3.3.3 Keeping Stores in Step

**Definition.** Keeping stores in step means propagating changes from a system of record to derived stores so that they stay consistent enough.

**Purpose.** It is the price of having data in more than one store.

**What it includes.** Dual writes from the application are simple and fragile: one write can fail. Change data capture reads the log of the system of record and forwards changes reliably. The outbox pattern writes an event in the same transaction as the change. Rebuilding derived stores from the system of record must always be possible. <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> describes the flows. Each derived store has a stated delay, such as “search is at most 30 seconds behind”.

**Why it is needed.** A search index that misses one update in ten thousand shows a product that is no longer sold. Customers order it, and service apologizes. Without a reliable propagation path and a rebuild, derived stores drift.

<a id="sec_3_3_4"></a>

### 3.3.4 Multi-Model Engines as an Alternative

**Definition.** A multi-model engine supports several data models, such as relational, document, graph and vector, in one engine.

**Purpose.** It offers some benefits of polyglot persistence with one engine to run.

**What it includes.** Relational engines with JSON, full-text and vector extensions. Document stores with search and vector indexes. Dedicated multi-model engines that treat several models as equal. The benefit is one engine, one backup and one security model. The risk is that a secondary model is weaker than a specialized engine at scale. <a href="ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">Chapter 7</a> covers multi-model databases.

**Why it is needed.** Many workloads never reach the scale where a specialized engine is needed. Starting with a model inside an existing engine and moving out only on measured need saves years of operating extra stores.

<a id="sec_3_3_5"></a>

### 3.3.5 Limits on the Number of Engines

**Definition.** Limits on the number of engines are explicit rules on how many engines per family the enterprise supports.

**Purpose.** They keep the estate operable while allowing real needs.

**What it includes.** A typical rule: one or two engines per family, chosen by the platform team, with a decision record for exceptions. Each supported engine has an owner, a version policy, a hardening guide and a backup method. Engines outside the list are tolerated with a plan to replace them. The list is reviewed once a year.

<a id="tbl-3-3"></a>



Table 3.3: Supported engines per family and their owners

| Family | Supported engines | Owner | Exception route |
|:---|:---|:---|:---|
| Relational | One open-source, one commercial (legacy) | Database platform team | Decision record, platform review |
| Key-value cache | One | Database platform team | Decision record |
| Document | One | Database platform team | Decision record |
| Search and vector | One search engine with vectors | Search platform team | Decision record and load test |
| Time-series | One | Observability team | Decision record |



**Why it is needed.** Without limits, an estate of 300 instances can run 30 engines. Each has a few experts, and each expert’s holiday is a risk. A short list of engines with owners is the cheapest resilience measure there is.

**Example.** The retailer ran four relational engines: two open source, one commercial and one in a legacy application. The platform team proposed to support one open-source engine for all new work and the commercial engine only for systems that already used it. The legacy engine got a plan to leave it within three years (<a href="ch23-evolving-data-architectures.md#sec-evolving-data-architectures">Chapter 23</a>). The number of relational experts needed on call fell from four rotations to two.

> [!WARNING]
>
> ### Common Pitfall
>
> One store per microservice, one engine per store. A company splits a system into 40 services and lets each choose freely. Two years later, it runs 11 engines, and nobody can restore four of them. Let services own their stores, but choose engines from a short list.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how many engines per family the platform supports.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One engine per family | Small or medium platform team | Deep skills, simple operations; some workloads fit less well |
> | Two engines per family | Large estate, legacy obligations | Covers more cases; doubles skills and patching |
> | Free choice | Very autonomous teams with their own operations | Best local fit; estate becomes hard to secure and recover |

<a id="sec-managed-self-hosted-serverless"></a>

## 3.4 Managed, Self-Hosted and Serverless

The same engine can be run in very different ways. This section compares the hosting models and the licence questions that come with them (<a href="#fig-3-4">Figure 3.4</a>).



<a id="fig-3-4"></a>

![Responsibility shifts from the enterprise to the provider](../../assets/diagrams/rendered/ch03-hosting.png)

*Figure 3.4: Responsibility shifts from the enterprise to the provider*



<a id="sec_3_4_1"></a>

### 3.4.1 Self-Hosted Databases

**Definition.** A self-hosted database is an engine installed and run by the enterprise on its own servers, virtual machines or container platform.

**Purpose.** It gives full control over versions, configuration, location and cost.

**What it includes.** The enterprise installs, configures, patches, backs up, monitors and scales the engine. It chooses the version and the extensions. It may run in the data centre or on cloud virtual machines. Operators for container platforms automate parts of the work. Self-hosting suits engines without a good managed offer, special configurations, strict location rules or very large steady workloads where managed prices are high.

**Why it is needed.** Self-hosting gives control and takes people. A team that self-hosts an engine without the skills for failover and restore will learn them during an outage.

<a id="sec_3_4_2"></a>

### 3.4.2 Managed Database Services

**Definition.** A managed database service is an engine run by a provider, who handles installation, patching, backups, replicas and failover.

**Purpose.** It moves routine operation to the provider so that the enterprise can focus on data.

**What it includes.** The provider runs the servers and the engine. The enterprise chooses size, version range, network and settings within limits. Backups and point-in-time recovery are usually included. Some extensions and settings are not available. Managed services may differ from the open-source engine in storage and replication. The table lists examples of managed relational and non-relational services offered by large clouds.

<a id="tbl-3-4"></a>



Table 3.4: Market examples of managed database services of large clouds (December 2026)

| Provider | Relational services | Non-relational services |
|:---|:---|:---|
| Amazon Web Services | <span data-product="amazon-aurora">Amazon Aurora</span>, <span data-product="amazon-rds">Amazon RDS</span> | <span data-product="amazon-documentdb">Amazon DocumentDB</span>, <span data-product="amazon-dynamodb">Amazon DynamoDB</span>, <span data-product="amazon-keyspaces">Amazon Keyspaces</span> |
| Google Cloud | <span data-product="google-alloydb">AlloyDB for PostgreSQL</span>, <span data-product="google-cloud-sql">Cloud SQL</span>, <span data-product="google-cloud-spanner">Spanner</span> | <span data-product="google-cloud-bigtable">Bigtable</span>, <span data-product="google-cloud-firestore">Firestore</span>, <span data-product="google-cloud-memorystore">Memorystore</span> |
| Microsoft Azure | <span data-product="azure-database-for-mysql">Azure Database for MySQL</span>, <span data-product="azure-database-for-postgresql">Azure Database for PostgreSQL</span>, <span data-product="azure-sql-database">Azure SQL Database</span> | <span data-product="azure-cosmos-db">Azure Cosmos DB</span>, <span data-product="azure-managed-redis">Azure Managed Redis</span> |
| Oracle Cloud | <span data-product="oracle-autonomous-database">Autonomous Database</span>, <span data-product="mysql">MySQL</span> HeatWave | <span data-product="oracle-nosql-database-cloud-service">Oracle NoSQL Database Cloud Service</span> |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Most enterprises lack the people to run dozens of engines well. Managed services make high availability and backups the default. They do not make recovery tests, access control or cost control unnecessary.

<a id="sec_3_4_3"></a>

### 3.4.3 Serverless Databases

**Definition.** A serverless database scales capacity automatically with load, down to zero or near zero, and charges per use.

**Purpose.** It suits workloads with uneven or unknown load, and small workloads that do not justify a running server.

**What it includes.** Capacity is measured in requests, compute units or seconds. Storage and compute are separated. Some engines pause when idle and resume within seconds. Costs follow use, which is cheap for small or spiky workloads and expensive for steady heavy ones. Limits on connections, request rates and cold starts must be checked against the access patterns.

**Why it is needed.** Serverless removes capacity planning but not cost planning. A query in a loop that runs all night can cost more than a month of a fixed server. Budgets and alerts are part of every serverless design.

<a id="sec_3_4_4"></a>

### 3.4.4 Licences of Database Engines

**Definition.** The licence of a database engine states how it may be used, changed, distributed and offered as a service.

**Purpose.** It decides whether the enterprise may run, change or host the engine and what happens if the terms change.

**What it includes.** Permissive and copyleft open-source licences allow use without fees. Since 2018, several vendors have moved engines to source-available licences that restrict offering the engine as a service. Elasticsearch, MongoDB and Redis took such steps. Forks followed: OpenSearch from Elasticsearch and Valkey from Redis, both under open-source licences. Some vendors later added an open-source licence option again. The licence of each engine in use is recorded in the inventory and reviewed when it changes.

**Why it is needed.** A licence change can turn a free engine into a compliance question overnight. Enterprises that knew where each engine ran could decide in weeks. Others spent months finding their instances first.

<a id="sec_3_4_5"></a>

### 3.4.5 Exit and Portability

**Definition.** Exit and portability describe how easily data and workloads can move from one engine or provider to another.

**Purpose.** They keep a choice reversible enough to change it if prices, terms or needs change.

**What it includes.** Standard interfaces and formats ease exit: SQL, open file formats, open table formats, standard wire protocols. Proprietary features, stored procedures and provider-specific services make exit harder. Data volume and egress charges matter. The European <span data-source="eu-regulation-2023-2854">Data Act</span> requires providers of data processing services to support switching, with switching charges phased out by January 2027. An exit plan states how data would be exported, how long it would take and what would be lost.

**Why it is needed.** Exit is cheapest to plan on the day of entry. A team that writes 1,400 stored procedures in a proprietary dialect has decided its next twenty years, whether it meant to or not (<a href="ch23-evolving-data-architectures.md#sec-evolving-data-architectures">Chapter 23</a>).

**Example.** The retailer’s platform team compared self-hosting the open-source relational engine with two managed services for the new order platform. Self-hosting was 30 % cheaper in hosting. Adding two engineers for operations made it 40 % more expensive. The managed service was chosen. The team kept the option to leave by avoiding provider-specific extensions, and it wrote an exit plan of two pages.

> [!WARNING]
>
> ### Common Pitfall
>
> Managed means backed up and recoverable. A team relies on the automatic backups of a managed service. A deleted account removes the database and its backups together. Keep an independent copy outside the service and test restoring it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to host a new operational database.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Self-hosted | Special needs, strong team, steady large load | Full control, lowest licence cost; most people |
> | Managed service | Most operational databases | Less operation; some limits and provider dependence |
> | Serverless | Uneven or small load | Pay per use, no capacity planning; cost surprises at steady high load |

<a id="sec-decision-method-stores"></a>

## 3.5 A Decision Method

Choosing a store combines everything above. This section describes a method that is short enough to use and strong enough to defend (<a href="#fig-3-5">Figure 3.5</a>).



<a id="fig-3-5"></a>

![Six steps from patterns to a recorded decision](../../assets/diagrams/rendered/ch03-method.png)

*Figure 3.5: Six steps from patterns to a recorded decision*



<a id="sec_3_5_1"></a>

### 3.5.1 Steps of the Method

**Definition.** The decision method is a sequence of six steps from access patterns to a recorded decision.

**Purpose.** It makes the choice repeatable and its reasons visible.

**What it includes.** First, list access patterns and quality requirements. Second, rule families in or out by query shape and consistency. Third, list candidate engines, starting with those already supported. Fourth, agree criteria and weights with the owners. Fifth, prove the leading candidates with real data and real queries. Sixth, record the decision with options, evidence and consequences. Small decisions may skip the fifth step. Hard-to-reverse decisions never do.

**Why it is needed.** Without a method, the decision goes to the most persuasive person in the room. With one, the room argues about criteria and evidence, which is where the argument belongs.

<a id="sec_3_5_2"></a>

### 3.5.2 Criteria and Weights

**Definition.** Criteria and weights state what matters in the choice and how much.

**Purpose.** They make trade-offs explicit and agreed before options are scored.

**What it includes.** Typical criteria: fit to the access patterns, consistency, latency at peak, scalability, recoverability, security features, operational effort, skills, cost over three years, licence and exit. Weights depend on the data set. For orders, consistency and recoverability weigh most. For a recommendation cache, latency and cost do. Criteria that every option must meet are listed as constraints, not scored.

<a id="tbl-3-5"></a>



Table 3.5: Criteria and weights for the order platform and the basket cache

| Criterion | Weight for orders | Weight for basket cache | Constraint or scored |
|:---|:---|:---|:---|
| Strong consistency for reservations | — | — | Constraint for orders |
| Fit to access patterns | 25 % | 30 % | Scored |
| Latency at peak | 15 % | 30 % | Scored |
| Recoverability (RPO, RTO) | 20 % | 5 % | Scored |
| Operational effort and skills | 20 % | 15 % | Scored |
| Cost over three years | 10 % | 15 % | Scored |
| Exit and licence | 10 % | 5 % | Scored |



**Why it is needed.** Unweighted scoring rewards the option with the most features. Weights agreed in advance stop people from adjusting them after they see the result.

<a id="sec_3_5_3"></a>

### 3.5.3 Proof with Real Data

**Definition.** A proof with real data tests candidate stores with a realistic sample, the main access patterns and the expected peak.

**Purpose.** It replaces claims with measurements on the enterprise’s own workload.

**What it includes.** Load a sample at the expected size, or a scaled sample with the same distribution. Run the main patterns at peak rate. Measure latency percentiles, throughput, resource use and cost. Test a failover and a restore. Test one schema change. Limit the proof to one or two weeks and two or three candidates. Personal data in samples is masked, as decided by governance.

**Why it is needed.** Problems that kill a store in production are visible in a week of proof: a missing index type, a hot partition, a restore that takes ten hours. Finding them later costs a migration.

<a id="sec_3_5_4"></a>

### 3.5.4 The Store Decision Record

**Definition.** The store decision record is the document that captures the decision, its context, options, evidence and consequences.

**Purpose.** It preserves the reasons for future teams and makes review possible.

**What it includes.** It contains the access pattern catalogue or a link to it, the candidate families and engines, and the criteria with weights. It adds the proof results, the decision, the consequences, the cost of exit and the date of the next review. It is stored with the system’s code. A short template keeps it to two or three pages.

**Why it is needed.** The reasons for a store choice are forgotten within a year. The next team then either keeps a store that no longer fits or replaces one that still does. The record settles the question in minutes.

<a id="sec_3_5_5"></a>

### 3.5.5 Revisiting a Store Decision

**Definition.** Revisiting a store decision means checking, at set times or on set signals, whether its reasons still hold.

**Purpose.** It catches the moment when a store no longer fits, before it becomes a crisis.

**What it includes.** Several signals call for a review. Access patterns have changed, or volume has grown beyond the tested range. The engine nears end of support, or its licence or price changes. A new requirement, such as vector search, appears. A yearly review checks the main stores against their records. The outcome is keep, adjust or plan a move.

**Why it is needed.** A store chosen well ten years ago may fit badly today. Without a review, the first sign is an outage on the peak day.

**Example.** The retailer’s catalogue team revisited its search engine when vector search was requested for product discovery. The record of five years earlier listed text relevance and facets as the main patterns. The new pattern, similarity, was supported by the engine’s current version. A two-week proof confirmed acceptable recall at the expected size. The team stayed with its engine and avoided a second store.

> [!WARNING]
>
> ### Common Pitfall
>
> The proof as theatre. A team runs a proof designed so that the favourite wins: a tiny sample, the favourite’s best queries, no failover test. The record looks thorough and proves nothing. Agree the proof plan, the patterns and the success criteria before any candidate is tested.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much evidence a store decision needs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pattern catalogue and record only | Reversible choice, known engine | Fast; risk of untested surprises |
> | Plus scoring with weights | Several plausible options | Agreed trade-offs; no measurements |
> | Plus proof with real data | Hard to reverse, high volume or new family | Strong evidence; one to three weeks |

<a id="sec-choosing-stores-order-platform"></a>

## 3.6 Worked Example — Choosing Stores for the New Order Platform

**Context and constraints.** The retailer was replacing its old ordering system, which ran on one commercial relational database shared with three other systems. The new order platform had to take about 38,000 orders a day and 190,000 on Black Friday. The order database would start at about 2 terabytes, with three years of history migrated from the old system. The first-year peak was estimated at about 3,100 database transactions per second, reads included. A campaign start brings about 60 orders a second, each with about 15 writes for lines, reservations, payment and status. Status updates from warehouses and carriers add about 600 per second, and history and tracking views about 1,600. Customer service, marketing and the web shop all had demands. The platform team supported one open-source relational engine, one key-value cache, one search engine and one streaming platform.

**Alternatives considered.** The team listed 18 access patterns and grouped them by query shape. Three designs were compared.

<a id="tbl-3-6"></a>



Table 3.6: Options considered for the stores of the new order platform

| Design | Stores | Strength | Weakness |
|:---|:---|:---|:---|
| One relational engine for all | Relational with JSON and full-text | One store to run | Basket traffic and search load on the order database |
| Supported engines per workload | Relational, key-value, search, streaming | All engines already run by the platform | Synchronization between four stores |
| Distributed SQL plus search | Distributed SQL, search | Scales writes beyond one primary | New engine, new skills, higher cost |



**Decision.** Supported engines per workload. Orders and payments in the relational engine as system of record. Baskets in the key-value store, because they are read and written by key, at high rate, and expire. Order search and catalogue in the search engine, fed by change data capture. Order events on the streaming platform for analytics, stock and service.

**Outcome.** The proof ran for two weeks with masked data at Black Friday volume.

<a id="tbl-3-7"></a>



Table 3.7: Access patterns of the order platform measured at peak

| Pattern | Store | Target at peak | Measured at peak (99th percentile) |
|:---|:---|:---|:---|
| All order transactions, reads included | Relational | 3,100 per second, under 80 ms | 61 ms |
| Read and update basket | Key-value | 12,000 operations per second, under 10 ms | 3 ms |
| Search orders by postcode and name | Search | 200 queries per second, under 300 ms | 140 ms |
| Order event to analytics | Streaming | Under 60 seconds | 9 seconds |





<a id="fig-3-6"></a>

![Four engines for the order platform, and the lane that kept search fresh. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch03-order-stores.png)

*Figure 3.6: Four engines for the order platform, and the lane that kept search fresh. Dashed arrows: the failure path*



**Costs and measures.** The proof cost about 18,000 euros in cloud resources and three weeks of four engineers. No new engine was introduced. The four stores were added to the inventory with owners, recovery objectives and restore tests. Search was allowed to lag the order database by at most 30 seconds (<a href="#fig-3-6">Figure 3.6</a>).

**Failure scenario.** On the first Black Friday, the search engine lagged by 14 minutes from mid-morning. Customer service could not find new orders, and callers were asked to ring back. The change data capture flow was healthy. The search engine was not overloaded either. Marketing had added a campaign that updated the status of 2.1 million old orders to mark them for a survey. The updates entered the same flow, ahead of new orders, and the search engine indexed them one by one.

The team split the flow into two lanes: new and changed orders in a priority lane, bulk updates in a slow lane with its own limit. Bulk changes to orders now need a ticket that names the lane. The access pattern catalogue received a nineteenth pattern, “bulk status update of old orders”, with its own rate. The search lag alert had been set at 15 minutes to avoid noise. It was lowered to two minutes, with a page to the on-call engineer.

> [!NOTE]
>
> ### Review Checklist — Choosing Data Stores
>
> - □ Access patterns are listed with query shape, frequency, peak and latency target.
> - □ Transactions and consistency needs are stated for each data set.
> - □ Growth, peaks and retention are known for the expected life of the store.
> - □ Candidate families are chosen by query shape before engines are named.
> - □ Supported engines are preferred; a new engine needs a decision record.
> - □ The full cost of each engine, including skills and operations, is counted.
> - □ Derived stores have a reliable propagation path, a stated lag and a rebuild.
> - □ The licence and exit route of each engine are recorded.
> - □ Hard-to-reverse choices are proved with real data at peak volume.
> - □ Store decisions are revisited when patterns, volume, licence or support change.

*Developed as a case:* [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html).

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- Choose from access patterns and qualities, then from the cost of running the store.
- Families differ by data model and query shape; NoSQL is not a family.
- Every additional engine costs skills, operations, security and recovery work.
- Derived stores need reliable propagation, a stated lag and a way to rebuild.
- Managed services reduce operation but not responsibility for recovery and access.
- Licences change; know where every engine runs.
- Prove hard-to-reverse choices with real data at peak volume.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  Which two access patterns of the order platform did not fit the relational design, and where did they go (<a href="#sec-access-patterns-first">Section 3.1</a>)?
2.  Why is “NoSQL” not a useful answer to the question of which store to use (<a href="#sec-families-of-databases">Section 3.2</a>)?
3.  What costs of a new engine remain when it is offered as a managed service (Sections <a href="#sec-polyglot-persistence-cost">3.3</a> and <a href="#sec-managed-self-hosted-serverless">3.4</a>)?
4.  Which criteria are constraints rather than scored criteria in the order example (<a href="#sec-decision-method-stores">Section 3.5</a>)?
5.  What caused the search lag on Black Friday, and how was it prevented afterwards (<a href="#sec-choosing-stores-order-platform">Section 3.6</a>)?

<a id="sec_3_8"></a>

## 3.8 Further Reading

<!-- library:further-reading ch03 -->

- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 
- Sadalage, P. J. and Fowler, M. *NoSQL Distilled*. Addison-Wesley, 2012.
- DeCandia, G. et al. “Dynamo: Amazon’s Highly Available Key-value Store”. *SOSP*, 2007.
- Chang, F. et al. “Bigtable: A Distributed Storage System for Structured Data”. *OSDI*, 2006.
- Stonebraker, M. and Çetintemel, U. “‘One Size Fits All’: An Idea Whose Time Has Come and Gone”. *ICDE*, 2005.
- Stonebraker, M. and Pavlo, A. “What Goes Around Comes Around… And Around…”. *ACM SIGMOD Record*, 2024.
- Regulation (EU) 2023/2854. *Data Act*. 2023.
- Petrov, A. *Database Internals*. O’Reilly, 2019.
- Amazon Web Services, Google Cloud, Microsoft Azure, Oracle. Database service documentation. 2026.

<!-- /library -->

---

← [2. Data Modeling](ch02-data-modeling.md) · [Contents](../../README.md) · [4. Storage Architecture](ch04-storage-architecture.md) →
