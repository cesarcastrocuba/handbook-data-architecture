← [7. Graph, Object and Multi-Model Databases](ch07-graph-object-and-multi-model-databases.md) · [Contents](../../README.md) · [9. Vector Databases and Indexes](ch09-vector-databases-and-indexes.md) →

<a id="sec-time-series-search-ledger-memory"></a>

# 8. Time-Series, Search, Ledger and In-Memory Stores

Some workloads are so common and so particular that they have earned stores of their own. Readings from sensors arrive by the million and are read by device and time. Customers type three words and expect the right product first. Auditors want proof that nobody changed a record after the fact. Delivery zones are shapes on a map. A product page must load in a few milliseconds while thousands of people look at it. A general engine can do each of these, up to a point. Beyond that point, a specialized store does it better, and costs one more engine to run. This chapter covers time-series databases, search engines, ledger and immutable databases, spatial data and in-memory stores and caches. It ends with readings from four thousand refrigerated cabinets.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Data arrives as a stream of measurements with timestamps, from machines, sensors or software.
> - Users search text and expect relevant results, facets and suggestions.
> - Records must be provably unchanged for auditors or partners.
> - Questions involve locations, distances, zones or routes.
> - A hot data set must answer in microseconds or protect a slower store from load.

> [!TIP]
>
> ### Key Takeaway
>
> Specialized stores serve one shape of data far better than general engines. Use them where volume or query shape demands it. Keep a system of record behind each derived store, and count the cost of one more engine.

<a id="sec-time-series-databases"></a>

## 8.1 Time-Series Databases

Time series are sequences of measurements ordered by time. They are written once, read in ranges and aggregated constantly. This section describes stores built for them (<a href="#fig-8-1">Figure 8.1</a>).



<a id="fig-8-1"></a>

![A time-series store ingests points, compresses them and downsamples with age](../../assets/diagrams/rendered/ch08-ts.png)

*Figure 8.1: A time-series store ingests points, compresses them and downsamples with age*



<a id="sec_8_1_1"></a>

### 8.1.1 The Time-Series Model

**Definition.** A time-series database stores points, each with a timestamp, a set of tags that identify the series and one or more measured values.

**Purpose.** It makes the dominant operations, appending points and reading ranges by series and time, very cheap.

**What it includes.** A series is identified by a measurement name and tags, such as “temperature, store 41, cabinet 7”. Points arrive mostly in time order and are rarely changed. Storage is organized by series and time, often in columns. Queries select series by tags, filter a time range and aggregate by intervals: the average per five minutes, the maximum per hour. Some engines are extensions of relational databases. Others are built from the ground up.

**Why it is needed.** A relational table of readings with an index on device and time works for thousands of points per second. At millions, its indexes, row overhead and deletes become the bottleneck. A time-series store removes all three.

<a id="sec_8_1_2"></a>

### 8.1.2 Ingestion and Compression

**Definition.** Ingestion takes points in batches at high rates; compression stores them in a fraction of their raw size.

**Purpose.** Together they decide how much data a store can take in and keep.

**What it includes.** Points arrive through line protocols, client libraries, message queues or collectors. Writes are batched and appended. Compression exploits regularity: timestamps at fixed intervals compress to almost nothing, and values that change slowly compress by encoding differences. The Gorilla paper from Facebook in 2015 described compression to about 1.4 bytes per point. Typical engines reach ten to twenty times reduction.

**Why it is needed.** Ten million points a day at 16 bytes each are 160 megabytes. Compressed, they are less than 15. Over two years the difference decides whether the data fits on one server.

<a id="sec_8_1_3"></a>

### 8.1.3 Downsampling and Retention

**Definition.** Downsampling replaces raw points with aggregates over intervals as data ages; retention deletes data after a set period.

**Purpose.** They keep long histories at a fraction of the cost of raw data.

**What it includes.** Raw points kept for days or weeks. Aggregates per minute, five minutes or hour kept for months or years. Continuous aggregates computed as data arrives. Retention by series or measurement, often by dropping whole time chunks, which is cheap. Aggregates must keep what users need: minimum and maximum, not only the average, or peaks vanish.

<a id="tbl-8-1"></a>



Table 8.1: Downsampling of sensor data by age

| Age | Resolution | Kept values | Use |
|:---|:---|:---|:---|
| 0–30 days | Raw, every 30 seconds | Every reading | Alarms, incident analysis |
| 30 days – 2 years | 5 minutes | Minimum, maximum, average, count | Trends, energy, maintenance |
| Older than 2 years | Deleted or archived to the lake | Daily summaries | Long-term analytics |



**Why it is needed.** A store that keeps every raw point forever grows without limit. A store that averages too early hides the short spike that spoiled a cabinet of fish. The rule of what to keep is a business decision.

<a id="sec_8_1_4"></a>

### 8.1.4 Cardinality

**Definition.** Cardinality in time-series stores is the number of distinct series, which grows with the number of tag combinations.

**Purpose.** It is the main limit on many time-series engines.

**What it includes.** Each unique combination of tags is a series with its own index entry. Tags with many values, such as a request identifier or a user identifier, create millions of series. Memory and index size grow with cardinality, and queries slow down. Values that vary per point belong in fields, not tags. Some engines are designed for high cardinality; most have practical limits.

**Why it is needed.** A team adds the customer number as a tag to an application metric. The series count jumps from 2,000 to 7 million, and the store runs out of memory overnight. Cardinality is planned like partition keys.

<a id="sec_8_1_5"></a>

### 8.1.5 Queries over Time

**Definition.** Queries over time select series, filter by time and compute aggregates, rates, gaps and comparisons.

**Purpose.** They turn streams of points into alarms, dashboards and analysis.

**What it includes.** Aggregation by time bucket. Rates and derivatives for counters. Gap filling and interpolation for missing points. Comparison with the same period last week. Joins between series, such as temperature and door openings. Languages include SQL with time functions and query languages specific to engines. Alerting rules run queries continuously.

**Why it is needed.** The useful questions are rarely “what was the value at 10:00:00”. They are “how long was the cabinet above five degrees” and “which cabinets warm faster than last month”. The store must answer those efficiently.

<a id="sec_8_1_6"></a>

### 8.1.6 Uses and Market of Time-Series Stores

**Definition.** The uses of time-series stores are workloads dominated by timestamped measurements.

**Purpose.** Naming them helps decide between a time-series store and other options.

**What it includes.** Monitoring of infrastructure and applications. Sensors in buildings, vehicles and refrigeration. Energy and utility meters. Financial ticks. Product analytics events. Observability stacks often include their own time-series stores for metrics (<a href="ch22-data-operations-observability.md#sec-data-operations-observability">Chapter 22</a>).

<a id="tbl-8-2"></a>



Table 8.2: Market examples of time-series stores (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Time-series databases | <span data-product="influxdb">InfluxDB</span>, <span data-product="questdb">QuestDB</span>, <span data-product="timescaledb">TimescaleDB</span> (Apache and Timescale licences) | General time series; SQL or own languages |
| Metrics stores for monitoring | <span data-product="prometheus">Prometheus</span>, <span data-product="victoriametrics">VictoriaMetrics</span> | Pull or push metrics; alerting ecosystem |
| Cloud time-series services | <span data-product="amazon-timestream">Amazon Timestream for InfluxDB</span>, <span data-product="azure-data-explorer">Azure Data Explorer</span>, InfluxDB Cloud | Managed; ingestion from cloud devices |
| Analytical engines for events | <span data-product="apache-druid">Apache Druid</span>, <span data-product="clickhouse">ClickHouse</span> | Fast aggregation over very large event tables |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** A relational engine with a time-series extension often suffices for moderate volumes and keeps one engine. Dedicated stores pay for very high ingestion or cardinality.

**Example.** The retailer’s energy team stored readings from about ten meters in each of 220 shops in a relational table. It held one row per reading every 15 minutes. After three years, the table held about 230 million rows, and monthly reports took 20 minutes. A time-series extension in the same engine added compression and continuous aggregates. It reduced the table to a tenth of its size and the reports to seconds.

> [!WARNING]
>
> ### Common Pitfall
>
> High-cardinality tags. A team tags every reading with the identifier of the message that carried it, for tracing. Each reading becomes its own series, and the store’s index fills memory in a day. Put identifiers that vary per point in fields, and keep tags to what you filter by.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to store timestamped measurements.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Relational engine with time-series extension | Moderate volume, relational skills | One engine, SQL; limits at very high ingestion |
> | Dedicated time-series database | High ingestion or cardinality | Best fit; one more engine to run |
> | Lakehouse tables with event-time partitions | Analysis over long periods, few live queries | Cheap storage; slow for live alarms |

<a id="sec-search-engines-inverted-indexes"></a>

## 8.2 Search Engines and Inverted Indexes

Search engines find documents by words and rank them by relevance. They power product search, document search, log search and much of retrieval for assistants. This section explains how they work (<a href="#fig-8-2">Figure 8.2</a>).



<a id="fig-8-2"></a>

![An inverted index maps terms to the documents that contain them](../../assets/diagrams/rendered/ch08-inverted.png)

*Figure 8.2: An inverted index maps terms to the documents that contain them*



<a id="sec_8_2_1"></a>

### 8.2.1 The Inverted Index

**Definition.** An inverted index maps each term to the list of documents that contain it, often with positions and frequencies.

**Purpose.** It finds all documents containing given words in milliseconds, however many documents exist.

**What it includes.** Documents are split into terms. For each term, the index keeps a postings list of document identifiers. A query for several terms intersects or merges their lists. Positions allow phrase queries. Frequencies feed relevance scores. Segments are written as immutable files and merged in the background, like LSM trees. Columnar structures beside the index serve sorting and aggregation.

**Why it is needed.** A relational LIKE query scans every row. An inverted index jumps to the matching documents. For text search at any scale, it is the only practical structure.

<a id="sec_8_2_2"></a>

### 8.2.2 Text Analysis

**Definition.** Text analysis turns raw text into the terms stored in the index and used in queries.

**Purpose.** It decides whether “Jackets”, “jacket” and “veste” match the same query.

**What it includes.** Tokenization splits text into words. Normalization lowercases and removes accents. Stemming or lemmatization reduces words to their base form. Stop words may be removed. Synonyms expand queries. Each language needs its own analysis: compound words in German, no spaces in Japanese. The retailer operates in nine countries, so analysis is chosen per language field.

**Why it is needed.** A search that finds “jacket” but not “jackets” loses sales. A search with poor synonyms finds nothing for “trainers” when the catalogue says “sneakers”. Analysis is where most relevance problems start.

<a id="sec_8_2_3"></a>

### 8.2.3 Relevance and Ranking

**Definition.** Relevance ranking orders matching documents by how well they fit the query.

**Purpose.** It puts the best results first, which is all most users read.

**What it includes.** BM25 scores documents by term frequency, rarity of the term and document length. It has been the standard text ranking function since the 1990s. Boosts raise fields such as product name over description. Business signals, such as stock, margin or popularity, adjust the order. Learning-to-rank models train ranking on click data. Semantic and hybrid search add vector similarity (<a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a>). Reranking models reorder the top results.

**Why it is needed.** A search that returns the right product on page three has failed. Relevance is a product feature with owners, tests and metrics, not a database setting.

<a id="sec_8_2_4"></a>

### 8.2.4 Facets and Aggregations

**Definition.** Facets count matching documents by attribute values; aggregations compute statistics over matches.

**Purpose.** They let users narrow results and let analysts explore text data.

**What it includes.** Facets such as brand, size, colour and price range, with counts that update as filters change. Aggregations such as average rating or price histogram. Columnar doc values make them fast. Facets on attributes with many values need limits. Log and event analytics use the same aggregations at large scale.

**Why it is needed.** Product search without facets leaves users to scroll. Facets that count wrongly, because the index lags the catalogue, show sizes that are sold out.

<a id="sec_8_2_5"></a>

### 8.2.5 Search as a Derived Store

**Definition.** A search index is usually a derived store, fed from a system of record and rebuilt when needed.

**Purpose.** It keeps the search engine replaceable and its data trustworthy.

**What it includes.** Changes flow from the catalogue or document store by change data capture or events (<a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>). The index has a stated lag, such as 30 seconds. A full rebuild from the source must be possible, often into a new index that replaces the old one by an alias switch. Search engines are not designed as systems of record: their durability and transaction guarantees are weaker than databases.

**Why it is needed.** Teams that write data only to the search engine lose it when an index breaks. A mapping change that needs a rebuild has the same effect. The system of record must hold everything the index holds.

<a id="sec_8_2_6"></a>

### 8.2.6 Operating Search Clusters

**Definition.** Operating search clusters means sizing shards and replicas, managing mappings and keeping relevance under test.

**Purpose.** It keeps search fast, available and correct as data and queries grow.

**What it includes.** An index is split into shards spread across nodes, with replicas for availability and read capacity. Too many small shards waste memory; too few large ones limit parallelism. Mappings define field types and analysis; changing them often requires reindexing. Hot and warm nodes tier data by age, for logs. Relevance tests with a set of queries and expected results run before each change.

<a id="tbl-8-3"></a>



Table 8.3: Market examples of search engines and services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source and source-available search engines | <span data-product="apache-solr">Apache Solr</span>, <span data-product="elasticsearch">Elasticsearch</span> (AGPL option since 2024), <span data-product="opensearch">OpenSearch</span>, <span data-product="vespa">Vespa</span> | Self-hosted or managed; full control over relevance |
| Search services | <span data-product="algolia">Algolia</span>, <span data-product="amazon-opensearch-service">Amazon OpenSearch Service</span>, <span data-product="elastic-cloud">Elastic Cloud</span> | Managed; varying control and pricing |
| Lightweight search engines | <span data-product="meilisearch">Meilisearch</span>, <span data-product="typesense">Typesense</span> | Simple to run; smaller scale |
| AI search services of clouds | <span data-product="amazon-bedrock-knowledge-bases">Amazon Bedrock Knowledge Bases</span>, <span data-product="azure-ai-search">Azure AI Search</span>, <span data-product="search-gemini-enterprise-agent-platform">Agent Search in Gemini Enterprise Agent Platform</span> (formerly Vertex AI Search) | Indexers, vectors and ranking models built in (<a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a>) |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** A search cluster with default shard settings works for the first year. Then the catalogue triples, queries slow down and reindexing takes a weekend. Capacity and mapping changes must be planned like database migrations.

**Example.** The retailer’s product search returned no results for 11 % of queries. An analysis of the zero-result queries found three causes: missing synonyms between countries, misspellings and queries for sizes in a format the index did not know. Synonym lists per language, fuzzy matching on product names and a size normalizer reduced zero results to 3 %. Conversion from search rose measurably in the following quarter.

> [!WARNING]
>
> ### Common Pitfall
>
> The search engine as database. A team stores customer reviews only in the search engine, because it is where they are shown. A mapping change requires a reindex, and there is no source to reindex from. Keep the system of record elsewhere, and make every index rebuildable.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to provide product search.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full-text in the relational engine | Small catalogue, simple queries | No new store; weak relevance and facets |
> | Search engine as derived store | Large catalogue, relevance matters | Best search; flows and a cluster to run |
> | Search service | Small team, standard needs | Little operation; less control, data leaves to the provider |

<a id="sec-ledger-immutable-databases"></a>

## 8.3 Ledger and Immutable Databases

Some records must be provably unchanged. Ledger databases make history tamper-evident. This section explains how they work and how they differ from blockchains (<a href="#fig-8-3">Figure 8.3</a>).



<a id="fig-8-3"></a>

![A ledger chains records with hashes so that changes become evident](../../assets/diagrams/rendered/ch08-ledger.png)

*Figure 8.3: A ledger chains records with hashes so that changes become evident*



<a id="sec_8_3_1"></a>

### 8.3.1 The Ledger Idea

**Definition.** A ledger database keeps an append-only history of changes in which each entry is linked cryptographically to the previous ones.

**Purpose.** It lets anyone with a published digest verify that no past entry was altered or removed.

**What it includes.** Every change is written as a new entry. Entries are hashed, and each hash includes the previous one, forming a chain or a Merkle tree. A digest, the hash at a point in time, can be stored elsewhere or given to an auditor. Verification recomputes hashes and compares them with the digest. Current state is derived from the history.

**Why it is needed.** Ordinary databases let administrators change any row without trace, unless audit logs are separate and protected. A ledger makes tampering detectable by design, which matters for financial, legal and supply chain records.

<a id="sec_8_3_2"></a>

### 8.3.2 Cryptographic Verification

**Definition.** Cryptographic verification proves that a record exists in the ledger and that the ledger has not changed since a digest.

**Purpose.** It turns trust in the operator into trust in mathematics.

**What it includes.** Hash functions such as SHA-256 make each entry’s fingerprint. Merkle trees allow proofs that one entry is included without reading the whole ledger. Digests are published periodically to an independent place: another account, a partner, a public timestamping service. Verification can be run by auditors without access to the operator’s systems.

**Why it is needed.** A ledger whose digests are kept only by its operator proves little, because the operator could rewrite both. The value lies in placing digests where the operator cannot change them.

<a id="sec_8_3_3"></a>

### 8.3.3 Ledgers and Blockchains

**Definition.** A blockchain is a ledger replicated among parties who do not trust each other and who agree on new entries through consensus.

**Purpose.** The distinction shows when a centralized ledger is enough and when a shared one is needed.

**What it includes.** A centralized ledger has one operator and gives tamper evidence. A permissioned blockchain has known parties, such as members of a supply chain, each holding a copy. A public blockchain has open participation and economic incentives. Blockchains add consensus, governance between parties and complexity. Most enterprise needs for tamper evidence are met by a centralized ledger with external digests.

**Why it is needed.** Many enterprise blockchain projects of the late 2010s needed only an audit trail. A ledger database or immutable table would have delivered it at a fraction of the cost.

<a id="sec_8_3_4"></a>

### 8.3.4 Immutable Tables in General Engines

**Definition.** Immutable or ledger tables in general engines are tables that forbid updates and deletes or record them in a verifiable history.

**Purpose.** They give tamper evidence to selected tables without a separate store.

**What it includes.** Several commercial relational engines offer ledger or blockchain tables with hash chains and digest management. Append-only tables can be enforced by permissions and triggers. Object storage with object lock in compliance mode makes files immutable until a date (<a href="ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a>). Event stores keep immutable histories by design.

<a id="tbl-8-4"></a>



Table 8.4: Market examples of ledger features and databases (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Ledger features in relational engines | Oracle Blockchain Tables, <span data-product="microsoft-sql-server">SQL Server</span> ledger tables | Tamper evidence inside an existing engine |
| Ledger databases and services | <span data-product="azure-confidential-ledger">Azure Confidential Ledger</span>, <span data-product="immudb">immudb</span> | Dedicated verifiable stores |
| Permissioned blockchain platforms | <span data-product="hyperledger-fabric">Hyperledger Fabric</span> | Shared ledger among known parties |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** One cloud provider’s dedicated ledger database reached its end of support in July 2025, and its users had to migrate. Choosing a ledger feature inside an engine already run reduces that kind of risk.

<a id="sec_8_3_5"></a>

### 8.3.5 Uses of Ledgers

**Definition.** The uses of ledgers are records whose integrity must be provable to others.

**Purpose.** Naming them helps avoid both overuse and neglect.

**What it includes.** Financial postings and reconciliations. Records of consent and its withdrawal. Chain of custody for evidence and samples. Supply chain events, such as origin and temperature of food. Access logs to sensitive data. Configuration changes in regulated systems. Each case needs a statement of who must verify and how.

**Why it is needed.** Integrity questions arrive late: in an audit, a dispute or a court case. A ledger set up at the start answers them in hours. Reconstructing integrity afterwards is usually impossible.

<a id="sec_8_3_6"></a>

### 8.3.6 Erasure and Ledgers

**Definition.** Erasure and ledgers describes how personal data can be removed from systems designed never to forget.

**Purpose.** It reconciles tamper evidence with the right to erasure.

**What it includes.** Store personal data outside the ledger and keep only references or hashes inside. Encrypt personal data with per-subject keys and destroy the key to erase it, called crypto-shredding (<a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a>). Some ledger features allow redaction with a recorded proof. The *Data Governance Handbook*, <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> (Privacy Governance) decides which records must be erasable.

**Why it is needed.** A ledger that holds names and addresses in its entries cannot honour an erasure request without breaking its chain. The design must separate identity from the immutable record from the start.

**Example.** The retailer’s food safety team had to prove cabinet temperatures to inspectors after a recall. The readings lived in a time-series store that administrators could change. Daily digests of the readings were added to an immutable ledger table, with digests copied to the compliance account. An inspector can now verify that the readings for any day are those recorded at the time.

> [!WARNING]
>
> ### Common Pitfall
>
> Blockchain for an audit trail. A project proposes a blockchain among the retailer’s own departments to record price changes. All parties belong to one company and trust the same administrators. A ledger table with external digests gives the same evidence. Use a shared ledger only when independent parties must agree.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to make a set of records tamper-evident.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Append-only table with protected audit logs | Internal assurance only | Simple; trust in administrators remains |
> | Ledger table or ledger database with external digests | Auditors or regulators must verify | Provable integrity; design for erasure needed |
> | Permissioned blockchain | Several independent parties must share and agree | Shared trust; consensus, governance and cost |

<a id="sec-spatial-data"></a>

## 8.4 Spatial Data

Many retail questions are about places: the nearest store, the delivery zone, the catchment of a new shop. This section covers how databases store and query spatial data (<a href="#fig-8-4">Figure 8.4</a>).



<a id="fig-8-4"></a>

![Spatial queries combine geometry, indexes and standards](../../assets/diagrams/rendered/ch08-spatial.png)

*Figure 8.4: Spatial queries combine geometry, indexes and standards*



<a id="sec_8_4_1"></a>

### 8.4.1 Spatial Data Types

**Definition.** Spatial data types represent geometries, such as points, lines and polygons, and geographies on the curved earth.

**Purpose.** They let databases store locations and shapes and compute relations between them.

**What it includes.** Points for stores and addresses. Lines for routes and roads. Polygons for zones, regions and buildings. Geometry types work on a flat plane in a coordinate system. Geography types work on the sphere or ellipsoid with distances in metres. Coordinate reference systems, identified by codes such as EPSG 4326 for latitude and longitude, define what numbers mean.

**Why it is needed.** Distances computed on raw latitude and longitude as if flat are wrong east to west by a factor of about 1/cos(latitude). At 60 degrees north, that is about double. Correct types and coordinate systems avoid such errors.

<a id="sec_8_4_2"></a>

### 8.4.2 Spatial Standards

**Definition.** Spatial standards define geometry models, functions and formats so that spatial data works across tools.

**Purpose.** They make spatial data portable and functions consistent.

**What it includes.** The Open Geospatial Consortium’s Simple Features, also published as ISO 19125, define geometry types and functions such as within, intersects and distance. SQL/MM Spatial defines them for SQL. Formats include well-known text and binary, GeoJSON, GeoPackage and GeoParquet for analytics. Most spatial databases follow these standards closely.

**Why it is needed.** A delivery zone drawn in one tool and loaded into another must mean the same shape. Standards make that routine.

<a id="sec_8_4_3"></a>

### 8.4.3 Spatial Indexes

**Definition.** Spatial indexes organize geometries so that queries by location do not compare every shape.

**Purpose.** They make nearest and containment queries fast.

**What it includes.** R-trees group nearby shapes in nested rectangles. Grid and space-filling curve indexes map locations to cells, such as geohashes or quadkeys. Hexagonal hierarchical grids, such as H3, divide the earth into cells of fixed sizes, convenient for aggregation and analytics. A query first uses the index to find candidates, then checks exact geometry.

**Why it is needed.** Finding stores within ten kilometres of 7 million customers is too slow by brute force for online queries. An index makes it quick. Hexagonal grids also make maps of demand easy to compute and compare.

<a id="sec_8_4_4"></a>

### 8.4.4 Spatial Capabilities of Databases

**Definition.** The spatial capabilities of databases are the types, functions and indexes that engines offer for spatial data.

**Purpose.** They decide whether spatial needs can be met in existing stores.

**What it includes.** Relational engines offer spatial extensions or built-in types. Document databases and search engines offer geospatial indexes for points and shapes. Analytical engines offer spatial functions over large tables. Dedicated spatial servers add map rendering and raster data. For most enterprise needs, an extension in an existing engine is enough.

<a id="tbl-8-5"></a>



Table 8.5: Market examples of spatial capabilities (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Spatial extensions of relational engines | Oracle Spatial, <span data-product="postgis">PostGIS</span>, <span data-product="microsoft-sql-server">SQL Server</span> spatial types | Full Simple Features; mature functions |
| Geospatial in document and search stores | <span data-product="elasticsearch">Elasticsearch</span>, <span data-product="mongodb">MongoDB</span>, <span data-product="opensearch">OpenSearch</span> | Points and shapes for search and filters |
| Spatial in analytical engines | <span data-product="google-bigquery">BigQuery</span> GIS, <span data-product="duckdb">DuckDB</span> spatial extension, <span data-product="snowflake">Snowflake</span> geospatial | Spatial joins over very large tables |
| Spatial grid libraries | <span data-product="h3">H3</span>, <span data-product="s2-geometry">S2 Geometry</span> | Cell systems for indexing and aggregation |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Spatial needs often appear in one system and spread. Choosing an engine with good spatial support, or one extension across the estate, avoids a map of incompatible tools.

<a id="sec_8_4_5"></a>

### 8.4.5 Uses of Spatial Data

**Definition.** The uses of spatial data are business questions that depend on location.

**Purpose.** Naming them helps plan where spatial capabilities are needed.

**What it includes.** Store locator and nearest pickup point. Delivery zones and slot capacity by area. Catchment analysis for new stores. Routing of vans. Fraud checks comparing card and delivery locations. Heat maps of demand. Planograms inside stores use local coordinates. Spatial data often contains personal data, because a home address locates a person.

**Why it is needed.** Location is personal data. A heat map with cells small enough to identify one house discloses where customers live. Cell size is a privacy decision.

<a id="sec_8_4_6"></a>

### 8.4.6 Raster and Imagery

**Definition.** Raster data represents space as grids of values, such as satellite images, elevation models or heat maps.

**Purpose.** It serves analysis that vector shapes cannot.

**What it includes.** Grids stored as tiles in image formats or in arrays. Cloud-optimized formats allow reading parts of large images over object storage. Databases with raster support compute statistics over areas. Retail use is limited: footfall estimates, solar potential of store roofs, flood risk of sites.

**Why it is needed.** Raster data is large and specialized. It usually belongs in object storage with analytical tools, not in an operational database.

**Example.** The retailer’s delivery service defined zones as postcodes in a table. When it introduced two-hour delivery from stores, postcodes were too coarse: some crossed rivers without bridges. Zones were redrawn as polygons from travel times and stored with spatial types in the relational engine. The check “is this address in a two-hour zone” became one indexed query at checkout.

> [!WARNING]
>
> ### Common Pitfall
>
> Flat-earth distances. A store locator computes distances from latitude and longitude with a flat formula. In the northern countries of the retailer, stores to the east or west appear much farther away than they are. A store to the north is wrongly ranked nearer. Use geography types or a projected coordinate system suitable for the area.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to store and query spatial data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Spatial extension of the relational engine | Operational spatial queries, moderate scale | Full functions, one engine |
> | Geospatial features of the search engine | Location filters inside search | Fast filters; limited functions |
> | Analytical engine with spatial functions | Large spatial analysis | Scale; not for operational checks |

<a id="sec-in-memory-databases-caches"></a>

## 8.5 In-Memory Databases and Caches

Memory answers in about 100 nanoseconds, a flash disk in tens of microseconds and a hard disk in milliseconds. Memory is also much more expensive. This section covers stores that live in memory and the caches that protect slower stores (<a href="#fig-8-5">Figure 8.5</a>).



<a id="fig-8-5"></a>

![Caching patterns place a fast copy in front of a store](../../assets/diagrams/rendered/ch08-cache.png)

*Figure 8.5: Caching patterns place a fast copy in front of a store*



<a id="sec_8_5_1"></a>

### 8.5.1 In-Memory Databases

**Definition.** An in-memory database keeps its primary copy of data in memory and uses disk only for durability.

**Purpose.** It gives the lowest latency and highest throughput for data that fits in memory.

**What it includes.** Data structures designed for memory rather than pages. Durability through logs, snapshots and replication. Some engines are relational with SQL; others are key-value or data grid stores. Some analytical engines hold columnar data in memory for fast queries. Memory costs limit size, though servers with terabytes of memory are common.

<a id="tbl-8-6"></a>



Table 8.6: Market examples of in-memory databases (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| In-memory relational and analytical engines | <span data-product="sap-hana">SAP HANA</span>, <span data-product="singlestore">SingleStore</span>, <span data-product="volt-active-data">Volt Active Data</span> | SQL; transactions and analytics in memory |
| In-memory data grids | <span data-product="apache-ignite">Apache Ignite</span>, <span data-product="hazelcast">Hazelcast</span> | Distributed memory, computation near data |
| In-memory key-value stores | <span data-product="redis">Redis</span> (AGPL option since 2025), <span data-product="valkey">Valkey</span> | Data structures, caching, sessions (<a href="ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">Chapter 6</a>) |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Some workloads need microsecond answers on large data: pricing engines, fraud scoring, trading. In-memory databases serve them. For most workloads, a disk-based engine with enough buffer memory is nearly as fast and much cheaper.

<a id="sec_8_5_2"></a>

### 8.5.2 Caches and Caching Patterns

**Definition.** A cache is a fast store that holds copies of data from a slower system of record; caching patterns define how copies are read and written.

**Purpose.** Caches reduce latency and protect stores from load.

**What it includes.** Cache-aside: the application reads the cache, and on a miss reads the store and fills the cache. Read-through: the cache itself reads the store on a miss. Write-through: writes go to the cache and the store together. Write-behind: writes go to the cache and reach the store later, with a risk of loss. The *Software Architecture Handbook* covers caching inside a system ([Section 10.6](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-caching)).

<a id="tbl-8-7"></a>



Table 8.7: Caching patterns and their risks

| Pattern | Reads | Writes | Risk |
|:---|:---|:---|:---|
| Cache-aside | App fills cache on miss | App writes store, invalidates cache | Stale reads between write and invalidation |
| Read-through | Cache fills itself | App writes store | Same as cache-aside |
| Write-through | Cache always current | Cache and store together | Slower writes |
| Write-behind | Cache always current | Store updated later | Loss of writes if cache fails |



**Why it is needed.** Caches are among the most effective performance tools and the most common source of subtle errors. The pattern must be chosen consciously, with its risk stated.

<a id="sec_8_5_3"></a>

### 8.5.3 Invalidation and Staleness

**Definition.** Invalidation removes or updates cached copies when the source changes; staleness is the age of data a reader may see.

**Purpose.** They decide whether cached data is correct enough.

**What it includes.** Time to live expires entries after a fixed period. Event-based invalidation removes entries when a change event arrives. Versioned keys make old entries unreachable. Each cached data set has a stated maximum staleness. Prices and stock need short staleness or event-based invalidation. Product descriptions tolerate hours.

**Why it is needed.** A cached price that outlives a price change charges customers the wrong amount. Invalidation is where caching designs fail, so it gets the most attention.

<a id="sec_8_5_4"></a>

### 8.5.4 Cache Stampedes

**Definition.** A cache stampede occurs when many requests miss the cache at once and all hit the system of record.

**Purpose.** Preventing it keeps a cache failure or expiry from overloading the store.

**What it includes.** Causes: a popular entry expires, the cache restarts empty or a deployment clears it. Remedies: request coalescing, so one request refills and others wait; early refresh before expiry; random jitter on expiry times; warming the cache before traffic arrives. The store must survive a cold cache at expected load, or the cache becomes a single point of failure.

**Why it is needed.** A cache that hides a store’s real capacity is dangerous. When the cache fails, the store receives ten times its normal load and fails too. Planning for a cold cache is part of the design.

<a id="sec_8_5_5"></a>

### 8.5.5 Near and Distributed Caches

**Definition.** A near cache lives inside each application instance; a distributed cache is a shared cluster used by all instances.

**Purpose.** The choice balances speed against consistency and memory.

**What it includes.** Near caches answer in nanoseconds but hold separate copies in each instance, which may disagree. Distributed caches answer in under a millisecond and hold one copy. Combinations keep a small near cache in front of a distributed one. Content delivery networks cache pages and assets at the edge, near users.

**Why it is needed.** Ten instances with near caches can show ten different prices for a minute after a change. For data that must agree across instances, a distributed cache or short expiry is safer.

<a id="sec_8_5_6"></a>

### 8.5.6 Sizing In-Memory Stores

**Definition.** Sizing in-memory stores estimates the memory needed for data, overhead, replicas and growth.

**Purpose.** It prevents evictions, swapping and failures when memory runs out.

**What it includes.** Data size times overhead for keys and structures, often 1.5 to 3 times the raw values. Replicas multiply memory. Persistence and snapshots may need extra memory during writes. Growth over the planning period. Headroom for peaks. Monitoring alerts well before limits. Eviction policies must match the store’s role (<a href="ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">Chapter 6</a>).

**Why it is needed.** An in-memory store that reaches its limit evicts data or refuses writes, often on the peak day. Sizing and alerts prevent the surprise.

**Example.** The retailer’s product pages read prices from the pricing service, which read the relational database. On Black Friday, a cache-aside layer with a 60-second expiry absorbed 97 % of price reads. At 09:00, a scheduled price change for 40,000 products expired their cached prices at the same moment. The pricing database received 40,000 reads in one second and slowed checkout for three minutes. Request coalescing and jittered expiry were added before the next sale.

> [!WARNING]
>
> ### Common Pitfall
>
> The cache hides the true load. A team measures the database at 20 % load and reduces its size. The cache restarts during a deployment, and the smaller database collapses under the full load. Size the store for a cold cache, or protect it with limits and warming.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the caching pattern for prices shown on product pages.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cache-aside with short expiry | Prices change rarely, staleness of a minute is acceptable | Simple; stale prices up to the expiry |
> | Event-based invalidation | Prices must update within seconds | Fresh; needs reliable change events |
> | No cache, scaled read replicas | Staleness unacceptable, load moderate | Always current; higher database cost |

<a id="sec-sensor-data-fridges"></a>

## 8.6 Worked Example — Sensor Data from Four Thousand Fridges

**Context and constraints.** The retailer’s shops had about 4,000 refrigerated cabinets and cold rooms. Each sent a temperature reading every 30 seconds, about 11.5 million readings a day, plus door openings and defrost cycles. Food safety rules required evidence of temperatures. Shop staff needed alarms within two minutes when a cabinet warmed. Maintenance wanted trends to predict compressor failures. The old system stored readings in files on each shop’s server and kept them for 30 days.

**Alternatives considered.** The architects compared three designs.

<a id="tbl-8-8"></a>



Table 8.8: Options considered for the sensor data

| Option | Strength | Weakness |
|:---|:---|:---|
| Relational table with partitions | One engine, SQL skills | Ingestion and storage limits at two years of history |
| Time-series extension in the relational engine | Compression, continuous aggregates, same engine | Ingestion near limits on peak defrost cycles |
| Dedicated time-series service | Ingestion headroom, retention built in | One more engine; team must learn it |



**Decision.** Time-series extension in the existing relational engine, after a load test at three times the expected rate. Raw readings kept for 30 days, five-minute aggregates with minimum, maximum and average kept for two years. Daily digests of readings written to a ledger table for inspectors. Alarms computed by stream processing from the same events, not by queries.

**Outcome.** The design met its targets in the first year.

<a id="tbl-8-9"></a>



Table 8.9: Targets and results of the sensor data design

| Measure | Target | Result |
|:---|:---|:---|
| Ingestion | 11.5 M readings a day, peaks 3x | 34 M a day in load test |
| Storage for two years | Under 1 TB | About 420 GB with compression and aggregates |
| Alarm delay after threshold | Under 2 minutes | 40 seconds at the 95th percentile |
| Query: cabinet history for a day | Under 1 s | 120 ms |
| Inspector verification of a day | Possible without administrator rights | Digest check in minutes |





<a id="fig-8-6"></a>

![4,000 cabinets, 11.5 million readings a day, and the alarm that missing data did not raise. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch08-fridges.png)

*Figure 8.6: 4,000 cabinets, 11.5 million readings a day, and the alarm that missing data did not raise. Dashed arrows: the failure path*



**Costs and measures.** The extension added no licence cost. Storage and compute cost about 2,500 euros a month. The project took three months for two engineers and one data architect. In the first year, maintenance replaced 31 compressors before failure, based on trends of rising run time (<a href="#fig-8-6">Figure 8.6</a>).

**Failure scenario.** In August, a store lost a cabinet of seafood worth about 4,000 euros. The alarm had not fired. The cabinet’s readings in the store showed a rise from 2 to 9 degrees over 50 minutes. The time-series tables showed the same rise, but the alarm rule received no events for that cabinet during that time. The store gateway had lost its connection to the cloud. It buffered readings locally and sent them all when the connection returned, an hour later. The stream processor treated the late readings as history and did not alarm.

The team added three things. The gateway now raises a local alarm on the store’s own panel when a cabinet crosses a threshold, independent of the cloud. A heartbeat per cabinet raises an alarm in the cloud when no reading arrives for five minutes: silence is itself a signal. The stream processor alarms on late data that crosses thresholds, with a mark that it is late. The architects wrote a rule for all alarm designs: the absence of data must be detected, not only bad values.

> [!NOTE]
>
> ### Review Checklist — Time-Series, Search, Ledger and In-Memory Stores
>
> - □ Time-series data has stated raw retention, aggregate resolutions and kept statistics.
> - □ Tags are limited to what queries filter by; cardinality is estimated.
> - □ Search indexes are derived stores with a source of record, a lag and a rebuild.
> - □ Relevance is tested with a set of queries and expected results before changes.
> - □ Tamper-evident records publish digests to a place the operator cannot change.
> - □ Personal data in ledgers is kept outside the chain or crypto-shredded.
> - □ Spatial data uses correct types and coordinate systems; cell sizes respect privacy.
> - □ Each cache states its pattern, maximum staleness and invalidation method.
> - □ Stores behind caches survive a cold cache at expected load.
> - □ Alarm designs detect missing data, not only bad values.

*Developed as a case:* [A product graph and four thousand fridges](https://cesarcastrocuba.github.io/docforge-data-architecture/site/specialized-stores/index.html).

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- Time-series stores win on ingestion, compression and downsampling; cardinality is their limit.
- Search engines rank by relevance; analysis and tests decide quality, not the engine.
- Every search index is derived and must be rebuildable from a system of record.
- Ledgers prove integrity only when digests leave the operator’s control.
- Spatial data needs correct types, indexes and coordinate systems.
- Caches multiply capacity and hide true load; design for the cold cache.
- A specialized store inside an existing engine is often good enough.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  Why must downsampled aggregates keep minimum and maximum, not only averages (<a href="#sec-time-series-databases">Section 8.1</a>)?
2.  What makes a search engine unsuitable as a system of record (<a href="#sec-search-engines-inverted-indexes">Section 8.2</a>)?
3.  When is a blockchain needed rather than a ledger table with external digests (<a href="#sec-ledger-immutable-databases">Section 8.3</a>)?
4.  Why can cell size in a spatial heat map be a privacy decision (<a href="#sec-spatial-data">Section 8.4</a>)?
5.  Why did the seafood cabinet raise no alarm, and which rule followed from it (<a href="#sec-sensor-data-fridges">Section 8.6</a>)?

<a id="sec_8_8"></a>

## 8.8 Further Reading

<!-- library:further-reading ch08 -->

- Pelkonen, T. et al. “Gorilla: A Fast, Scalable, In-Memory Time Series Database”. *PVLDB*, 2015.
- Jensen, S. K., Pedersen, T. B. and Thomsen, C. “Time Series Management Systems: A Survey”. *IEEE Transactions on Knowledge and Data Engineering*, 2017.
- Manning, C. D., Raghavan, P. and Schütze, H. *Introduction to Information Retrieval*. Cambridge University Press, 2008.
- Robertson, S. and Zaragoza, H. “The Probabilistic Relevance Framework: BM25 and Beyond”. *Foundations and Trends in Information Retrieval*, 2009.
- Turnbull, D. and Berryman, J. *Relevant Search*. Manning, 2016.
- Merkle, R. C. “A Digital Signature Based on a Conventional Encryption Function”. *CRYPTO*, 1987.
- Open Geospatial Consortium. *OpenGIS Implementation Standard for Geographic Information — Simple Feature Access*. Also ISO 19125.
- Guttman, A. “R-Trees: A Dynamic Index Structure for Spatial Searching”. *SIGMOD*, 1984.
- Nishtala, R. et al. “Scaling Memcache at Facebook”. *NSDI*, 2013.

<!-- /library -->

---

← [7. Graph, Object and Multi-Model Databases](ch07-graph-object-and-multi-model-databases.md) · [Contents](../../README.md) · [9. Vector Databases and Indexes](ch09-vector-databases-and-indexes.md) →
