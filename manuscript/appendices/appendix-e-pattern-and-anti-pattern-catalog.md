← [Appendix D — Data Architecture Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalog collects the patterns and anti-patterns that the chapters describe. A pattern is a solution to a recurring problem that has worked in a known context, with known consequences. An anti-pattern looks reasonable at first and leads to the same trouble again and again. The entries are short on purpose. The cited section gives the reasons and the conditions.

**Using the catalog.** Start from the problem, not from the name. Each pattern has a price, often another copy, another engine or more operations. Use the anti-patterns as questions in a review: “Are we doing this?” Almost every estate does several of them.

<a id="sec_e_1"></a>

## E.1 Patterns for Foundations

<a id="tbl-e-1"></a>



Table E.1: Patterns for Foundations

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Estate inventory | Nobody knows which stores exist or who owns them | One row per store with owner, classes, copies and recovery tier | <a href="../chapters/ch01-data-architecture-foundations.md#sec-mapping-retailer-data-estate">1.6</a> |
| Guarantees per data set | Each consumer assumes a different freshness or consistency | Written promises on consistency, freshness and recovery | <a href="../chapters/ch01-data-architecture-foundations.md#sec-quality-attributes-data-systems">1.3</a> |
| One concept, three models | Business meaning gets lost in physical design | Conceptual, logical and physical models kept in step | <a href="../chapters/ch02-data-modeling.md#sec-conceptual-logical-physical">2.1</a> |
| Star schema | Analysts write slow, error-prone joins | Facts at a declared grain with conformed dimensions | <a href="../chapters/ch02-data-modeling.md#sec-dimensional-modeling">2.3</a> |
| Hubs, links and satellites | Many changing sources must be integrated with history | A data vault layer below the presentation layer | <a href="../chapters/ch02-data-modeling.md#sec-data-vault-integration-models">2.4</a> |
| Access patterns first | A store is chosen by fashion | List the reads and writes with rates before naming a family | <a href="../chapters/ch03-choosing-data-stores.md#sec-access-patterns-first">3.1</a> |
| Default family with exceptions | Every team picks its own engine | One default per family; exceptions by decision record | <a href="../chapters/ch03-choosing-data-stores.md#sec-polyglot-persistence-cost">3.3</a> |
| Lifecycle rules by class | Cold data stays on expensive storage | Automatic tiering and deletion tied to data classes | <a href="../chapters/ch04-storage-architecture.md#sec-storage-tiers-lifecycle">4.3</a> |



<a id="sec_e_2"></a>

## E.2 Patterns for Database Families and Distribution

<a id="tbl-e-2"></a>



Table E.2: Patterns for Database Families and Distribution

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Index for the access pattern | Queries scan large tables | Composite indexes matched to filters and sorts; unused ones dropped | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-indexes-query-plans">5.2</a> |
| Scale up, replicate, partition, then shard | Load nears the limit of one server | Cheaper steps first; sharding only with a natural key | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-scaling-relational-databases">5.3</a> |
| Engine standard with calendar | Many versions become unsupported | Approved engines, versions and upgrade dates | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-choosing-relational-engine">5.5</a> |
| Single-table design per query | Key-value queries need joins | Store items shaped for each read path | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-modeling-per-query">6.4</a> |
| Quorum per operation | One consistency level fits no workload | Choose read and write quorums per operation | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-tunable-consistency">6.5</a> |
| Graph beside the system of record | Relationship queries are slow in tables | A graph store fed from the source for traversals | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-when-graph-worth-it">7.5</a> |
| Raw retention with aggregates | Time-series volume grows without limit | Raw data for days, downsampled aggregates for years | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-databases">8.1</a> |
| Cache-aside with expiry | Reads overload the database | Cache on read, expire by time, invalidate on write | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-in-memory-databases-caches">8.5</a> |
| Vectors where the data already lives | A new engine is added for small vector needs | Vector index in the existing database until scale demands more | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-kinds-of-vector-stores">9.3</a> |
| Hybrid search with filters | Similarity alone returns irrelevant or forbidden results | Keyword plus vector ranking, filtered by metadata and permissions | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-hybrid-search-filters">9.4</a> |
| Saga with compensation | A business transaction spans services | Local transactions with compensating steps and idempotent handlers | <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-transactions-sagas">10.4</a> |
| Home region per record | Writes conflict across regions | Each record is written in one region and read anywhere | <a href="../chapters/ch10-distributed-data-systems.md#sec-multi-region-data">10.5</a> |



<a id="sec_e_3"></a>

## E.3 Patterns for Analytical Platforms

<a id="tbl-e-3"></a>



Table E.3: Patterns for Analytical Platforms

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Semantic layer | Each tool defines revenue differently | Metrics defined once, used by every tool | <a href="../chapters/ch11-data-warehouses.md#sec-semantic-layers">11.4</a> |
| Workload isolation | Heavy jobs slow down dashboards | Separate compute or queues per workload class | <a href="../chapters/ch11-data-warehouses.md#sec-workload-management">11.5</a> |
| Zones with rules | A lake becomes a swamp | Raw, cleaned and curated zones with owners and expiry | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-zones-organization">12.3</a> |
| Open table format | Files on storage lack transactions and history | Table E.3 with snapshots, schema evolution and time travel | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-open-table-formats">13.2</a> |
| Compaction and file sizing | Small files slow every query | Scheduled compaction to target sizes | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-one-lakehouse-three-divisions">13.6</a> |
| Change data capture from the log | Batch extracts load sources and arrive late | Read the database log and publish changes | <a href="../chapters/ch14-data-integration-streaming.md#sec-change-data-capture">14.2</a> |
| Outbox | A service must update its store and publish an event | Write the event to an outbox table in the same transaction | <a href="../chapters/ch14-data-integration-streaming.md#sec-change-data-capture">14.2</a> |
| Data product with contract | Consumers break when producers change | An owner, a contract, guarantees and versions per product | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-product-architecture">15.3</a> |
| Self-serve platform | Each domain builds its own plumbing | Shared storage, catalog, pipelines and policies as a service | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-self-serve-data-platform">15.4</a> |



<a id="sec_e_4"></a>

## E.4 Patterns for Protection, Recovery and Cost

<a id="tbl-e-4"></a>



Table E.4: Patterns for Protection, Recovery and Cost

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Policies in the platform | Access rules are copied into each tool | Row, column and tag policies enforced by the engine | <a href="../chapters/ch16-data-security-architecture.md#sec-row-column-attribute-security">16.2</a> |
| Tokenization service | Many systems need a value without the value | Tokens in systems; the vault re-identifies under control | <a href="../chapters/ch16-data-security-architecture.md#sec-masking-and-tokenization-services">16.3</a> |
| Envelope encryption | Large data cannot be re-encrypted for each key change | Data keys encrypted by key-encryption keys | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| Escrowed keys for backups | A lost key makes a backup worthless | Keys for backups held and tested apart from production | <a href="../chapters/ch17-encryption-key-management-data.md#sec-crypto-shredding-key-rotation">17.5</a> |
| Crypto-shredding | Deleting a subject’s data in every copy is impossible | One key per subject or set; destroy the key | <a href="../chapters/ch17-encryption-key-management-data.md#sec-crypto-shredding-key-rotation">17.5</a> |
| Recovery tiers | Every system claims the shortest recovery | Few tiers with objectives, tests and costs | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-recovery-objectives-data-classes">18.1</a> |
| Immutable, isolated copy | Ransomware encrypts backups too | Object lock and a separate account or site | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-immutable-backups-and-ransomware">18.3</a> |
| Restore tests with timing | Backups exist but restores fail | Scheduled restores measured against the objective | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-consistent-recovery-point-in-time">18.4</a> |
| Cost per workload | The bill grows and nobody owns it | Tags, budgets and reports per team and workload | <a href="../chapters/ch19-performance-scale-cost.md#sec-cost-governance-data-platforms">19.5</a> |



<a id="sec_e_5"></a>

## E.5 Patterns for AI, Operations and Evolution

<a id="tbl-e-5"></a>



Table E.5: Patterns for AI, Operations and Evolution

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Point-in-time features | Training uses data unknown at prediction time | Feature values joined as recorded and known before each prediction | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-feature-stores">20.1</a> |
| Versioned training sets | A model cannot be reproduced | Snapshots of data with lineage to the model | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-training-data-architecture">20.2</a> |
| Re-embedding plan | A model change makes old vectors useless | Versioned embeddings and a planned rebuild | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-embedding-pipelines">20.3</a> |
| Indexer over storage | Documents for retrieval are copied by hand | Indexers that read storage, chunk, embed and follow changes | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-indexers-over-object-and-file-storage">21.1</a> |
| Permissions in the index | Retrieval shows documents a user may not see | Access lists stored with chunks and filtered at query time | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-permission-aware-retrieval">21.3</a> |
| Freshness monitor | Data arrives late while jobs report success | Checks on arrival time and volume, not job status | <a href="../chapters/ch22-data-operations-observability.md#sec-data-observability">22.1</a> |
| Data service levels | Consumers learn of problems from reports | Objectives for freshness and completeness with alerts | <a href="../chapters/ch22-data-operations-observability.md#sec-service-levels-for-data">22.4</a> |
| Strangler migration | A large database cannot be moved at once | Move use cases one by one behind a stable interface | <a href="../chapters/ch23-evolving-data-architectures.md#sec-database-migration">23.1</a> |
| Retirement with evidence | Old stores live forever | Query logs, owner sign-off, archive and deletion date | <a href="../chapters/ch23-evolving-data-architectures.md#sec-retiring-data-stores">23.3</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part I — Foundations

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns from Chapters 1–4

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Data architecture as a diagram | A team draws a picture of boxes and arrows, calls it the data architecture and never changes it. | <a href="../chapters/ch01-data-architecture-foundations.md#sec-what-data-architecture-decides">1.1</a> |
| One store for every workload | A team picks a powerful database and runs transactions, reports and searches on it. | <a href="../chapters/ch01-data-architecture-foundations.md#sec-operational-analytical-ai-workloads">1.2</a> |
| Durability mistaken for recoverability | A team runs three replicas across zones and calls its data safe. | <a href="../chapters/ch01-data-architecture-foundations.md#sec-quality-attributes-data-systems">1.3</a> |
| Documentation as a project | A team spends three months drawing a complete picture of all stores and flows. | <a href="../chapters/ch01-data-architecture-foundations.md#sec-views-and-documentation">1.4</a> |
| The approved list as a wall | An approved list without an exception process forces teams to bend their workload to the list. | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architects-decisions">1.5</a> |
| Starting with tables | A team opens a database tool and creates tables in the first meeting. | <a href="../chapters/ch02-data-modeling.md#sec-conceptual-logical-physical">2.1</a> |
| Normalization as a goal in itself | A team normalizes an analytical model to fifth normal form. | <a href="../chapters/ch02-data-modeling.md#sec-relational-modeling-normalization">2.2</a> |
| Mixed grain | A team adds order-level discounts to a fact table of order lines. | <a href="../chapters/ch02-data-modeling.md#sec-dimensional-modeling">2.3</a> |
| The vault as a reporting layer | A team builds a Data Vault and gives analysts access to it directly. | <a href="../chapters/ch02-data-modeling.md#sec-data-vault-integration-models">2.4</a> |
| Schemaless means modelless | A team chooses a document database “so we do not need a model”. | <a href="../chapters/ch02-data-modeling.md#sec-modeling-documents-keys-graphs">2.5</a> |
| Designing for the demo | A team builds a prototype with 1,000 rows and chooses the store that felt fastest. | <a href="../chapters/ch03-choosing-data-stores.md#sec-access-patterns-first">3.1</a> |
| NoSQL as a family | A team writes “we will use NoSQL” in a design. | <a href="../chapters/ch03-choosing-data-stores.md#sec-families-of-databases">3.2</a> |
| One store per microservice, one engine per store | A company splits a system into 40 services and lets each choose freely. | <a href="../chapters/ch03-choosing-data-stores.md#sec-polyglot-persistence-cost">3.3</a> |
| Managed means backed up and recoverable | A team relies on the automatic backups of a managed service. | <a href="../chapters/ch03-choosing-data-stores.md#sec-managed-self-hosted-serverless">3.4</a> |
| The proof as theatre | A team runs a proof designed so that the favourite wins: a tiny sample, the favourite’s best queries, no failover test. | <a href="../chapters/ch03-choosing-data-stores.md#sec-decision-method-stores">3.5</a> |
| Folders on object storage | A team migrates a Hadoop job that renames a temporary folder at the end of each run. | <a href="../chapters/ch04-storage-architecture.md#sec-block-file-object-storage">4.1</a> |
| Sizing for capacity only | A team chooses a volume by the terabytes needed. | <a href="../chapters/ch04-storage-architecture.md#sec-storage-performance">4.2</a> |
| Tiering by age without access data | A team moves all data older than 90 days to an archive tier. | <a href="../chapters/ch04-storage-architecture.md#sec-storage-tiers-lifecycle">4.3</a> |
| Small files | A team copies a Hadoop directory of 30 million small files to object storage. | <a href="../chapters/ch04-storage-architecture.md#sec-distributed-file-systems-hdfs">4.4</a> |
| Snapshots in the same place | A team relies on volume snapshots for its database backups. | <a href="../chapters/ch04-storage-architecture.md#sec-storage-containers-vms">4.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part II — Database Families and Distribution

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns from Chapters 5–10

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Memory as an afterthought | A database server is sized for its disk and gets little memory. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-inside-relational-engine">5.1</a> |
| Indexing every column | A team adds an index on each column that appears in any query. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-indexes-query-plans">5.2</a> |
| Sharding first | A start-up shards its database across eight servers on day one, expecting growth. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-scaling-relational-databases">5.3</a> |
| Distributed SQL as a faster database | A team expects a distributed engine to make its queries faster. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-distributed-sql-newsql">5.4</a> |
| Versions left behind | An enterprise standardizes on an engine and then never upgrades. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-choosing-relational-engine">5.5</a> |
| The cache as a system of record | A team keeps baskets only in an in-memory cache without persistence. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-stores">6.1</a> |
| Joins rebuilt in code | A team stores customers, orders and products in three collections and joins them in the application for every screen. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-document-databases">6.2</a> |
| Queries without the partition key | A team designs a wide-column table by member and later needs “all members who used coupon X”. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-wide-column-stores">6.3</a> |
| Designing for today’s queries only | A team builds a store for three queries. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-modeling-per-query">6.4</a> |
| Last writer wins by default | A team stores customer preferences in a multi-region store with default settings. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-tunable-consistency">6.5</a> |
| Edges without meaning | Several teams add edges to a shared graph with names such as “related”, “linked” and “assoc”. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-property-graphs-rdf">7.1</a> |
| Graph algorithms on the live store | A team runs community detection every hour on the operational graph. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-queries-use-cases">7.2</a> |
| Leaving without reading the classes | A team plans to migrate an object database by exporting its files. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-object-oriented-databases">7.3</a> |
| Every model at once | A team chooses a multi-model engine and uses five models in the first release because it can. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-multi-model-databases">7.4</a> |
| A graph because it looks good | A team shows a graph visualization of customers and products in a steering meeting. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-when-graph-worth-it">7.5</a> |
| High-cardinality tags | A team tags every reading with the identifier of the message that carried it, for tracing. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-databases">8.1</a> |
| The search engine as database | A team stores customer reviews only in the search engine, because it is where they are shown. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-search-engines-inverted-indexes">8.2</a> |
| Blockchain for an audit trail | A project proposes a blockchain among the retailer’s own departments to record price changes. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-ledger-immutable-databases">8.3</a> |
| Flat-earth distances | A store locator computes distances from latitude and longitude with a flat formula. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-spatial-data">8.4</a> |
| The cache hides the true load | A team measures the database at 20 % load and reduces its size. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-in-memory-databases-caches">8.5</a> |
| Speed without recall | A vendor demonstration shows search over a billion vectors in two milliseconds. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vectors-and-similarity">9.1</a> |
| Default parameters forever | A team builds an HNSW index with default settings on 100,000 vectors. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-index-algorithms">9.2</a> |
| A vector database before a use case | A platform team installs a dedicated vector database “for AI”, before any team has a workload. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-kinds-of-vector-stores">9.3</a> |
| Post-filtering with selective filters | An assistant searches procedures and filters by the user’s country after the vector search. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-hybrid-search-filters">9.4</a> |
| Vectors without sources | A team embeds documents from a file share, keeps only the vectors and passages in the store and later deletes the share. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-indexes-at-scale">9.5</a> |
| Replicas as backups | A team keeps three replicas and no other copies. | <a href="../chapters/ch10-distributed-data-systems.md#sec-replication">10.1</a> |
| Time as the leading key | A team partitions sensor data by timestamp range. | <a href="../chapters/ch10-distributed-data-systems.md#sec-partitioning-sharding">10.2</a> |
| Eventual without a bound | A design says “eventually consistent” and stops. | <a href="../chapters/ch10-distributed-data-systems.md#sec-consistency-models-consensus">10.3</a> |
| Compensation as rollback | A team designs a saga whose compensation deletes the order. | <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-transactions-sagas">10.4</a> |
| Active-active by default | A team designs every service for multi-region writes because “it is more resilient”. | <a href="../chapters/ch10-distributed-data-systems.md#sec-multi-region-data">10.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part III — Analytical Platforms

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns from Chapters 11–15

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Reports on staging | An analyst builds a popular report directly on staging tables because the integrated model lacks one column. | <a href="../chapters/ch11-data-warehouses.md#sec-warehouse-architecture">11.1</a> |
| A skewed distribution key | A team distributes the sales fact by customer. | <a href="../chapters/ch11-data-warehouses.md#sec-columnar-mpp">11.2</a> |
| Clusters that never sleep | A team migrates to a cloud warehouse and creates clusters for each department with auto-suspend disabled, “so dashboards are fast in the morning”. | <a href="../chapters/ch11-data-warehouses.md#sec-cloud-warehouses">11.3</a> |
| The semantic layer as an afterthought | A team migrates tables first and plans the semantic layer “later”. | <a href="../chapters/ch11-data-warehouses.md#sec-semantic-layers">11.4</a> |
| Real time for everything | A team loads all tables every five minutes because the platform can. | <a href="../chapters/ch11-data-warehouses.md#sec-workload-management">11.5</a> |
| Raw forever, refined never | A team loads everything raw and expects users to make sense of it. | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lake-idea">12.1</a> |
| Forgotten serving data | A team decommissions a Hadoop cluster after moving its analytical jobs. | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-hadoop-ecosystem">12.2</a> |
| Sandboxes that never expire | Analysts create copies of large tables in their sandboxes for an experiment. | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-zones-organization">12.3</a> |
| Migrating the swamp | A team moves the entire Hadoop lake to object storage, unchanged, to meet a hardware deadline. | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-lakes-became-swamps">12.4</a> |
| Big-bang cut-over | A team moves all jobs in one weekend and switches the cluster off on Monday. | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-leaving-hadoop">12.5</a> |
| The lakehouse as a lake with a new name | A team moves its files to object storage, calls the result a lakehouse and adds no table format, catalog or maintenance. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-architecture">13.1</a> |
| Format chosen by benchmark | A team runs one query benchmark, picks the fastest format and discovers later that its streaming engine cannot write it. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-open-table-formats">13.2</a> |
| The forgotten catalog | A team protects petabytes of files with replication and backups but runs the catalog on a single small database without backup. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-catalogs-for-open-tables">13.3</a> |
| Every engine writes everywhere | A platform lets each team write any table with any engine. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-engines-over-open-data">13.4</a> |
| Open files, closed everything else | A team claims “no lock-in” because data sits in open files. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-or-warehouse">13.5</a> |
| Batch for everything, or streaming for everything | One team runs nightly copies even for stock and fraud. | <a href="../chapters/ch14-data-integration-streaming.md#sec-batch-integration-and-elt">14.1</a> |
| CDC as a free lunch | A team adds a CDC connector to a production database without asking its owner. | <a href="../chapters/ch14-data-integration-streaming.md#sec-change-data-capture">14.2</a> |
| The streaming platform as a database | A team keeps all history in topics and queries them like tables. | <a href="../chapters/ch14-data-integration-streaming.md#sec-event-streaming-platforms">14.3</a> |
| Processing time for business facts | A team builds stock and sales dashboards on processing time because it is simpler. | <a href="../chapters/ch14-data-integration-streaming.md#sec-stream-processing-architecture">14.4</a> |
| Federation as a shortcut to a platform | A team avoids building pipelines by putting a virtualization layer over every source. | <a href="../chapters/ch14-data-integration-streaming.md#sec-virtualization-and-federation">14.5</a> |
| Mesh as a reorganization only | An enterprise renames its data team “data mesh”, assigns data sets to domains on paper and changes nothing else. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-architecture">15.1</a> |
| The fabric as a product to buy | An enterprise buys a platform labelled “data fabric” and expects integration to happen by itself. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-fabric">15.2</a> |
| Every table a product | A domain labels all its tables as data products to meet a target. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-product-architecture">15.3</a> |
| A platform built before its users | A platform team spends a year building a complete data platform before any domain uses it. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-self-serve-data-platform">15.4</a> |
| Sharing raw data to save time | A team gives a partner access to a detailed table because building an aggregate takes weeks. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-sharing-and-data-spaces">15.5</a> |



<a id="sec_e_9"></a>

## E.9 Anti-Patterns in Part IV — Protection, Recovery and Cost

<a id="tbl-e-9"></a>



Table E.9: Anti-patterns from Chapters 16–19

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Security by obscurity in the platform | A team keeps sensitive tables in a schema with a hidden name and assumes nobody will find them. | <a href="../chapters/ch16-data-security-architecture.md#sec-access-control-in-data-systems">16.1</a> |
| Row security on the table, not on the path | A team secures the customer table with row filters. | <a href="../chapters/ch16-data-security-architecture.md#sec-row-column-attribute-security">16.2</a> |
| Masking in test only | A team masks data for test environments and leaves analysts with clear values in production copies, because “they are internal”. | <a href="../chapters/ch16-data-security-architecture.md#sec-masking-and-tokenization-services">16.3</a> |
| Logs without purpose | A platform logs every query but never records why the data was read. | <a href="../chapters/ch16-data-security-architecture.md#sec-auditing-data-access">16.4</a> |
| The platform account as a master key | A team gives its main platform service account owner rights on every data store “to avoid permission issues”. | <a href="../chapters/ch16-data-security-architecture.md#sec-securing-the-analytics-platform">16.5</a> |
| Encrypted, therefore protected | A team reports to auditors that all data is encrypted at rest and stops there. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-at-rest-layer-by-layer">17.1</a> |
| Verification disabled to make it work | A team cannot connect a reporting tool to a database with encryption, so it sets “trust any certificate” and moves on. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-in-transit-data-platforms">17.2</a> |
| The key as a forgotten dependency | A team enables customer-managed keys for a database and never records the key in its recovery plan. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| Confidential computing as a privacy guarantee | A team runs an analysis in a trusted environment and claims that no personal data can leak. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-in-use-confidential-computing">17.4</a> |
| Crypto-shredding with keys in escrow | A team destroys a data set’s key to complete an erasure and reports the data deleted. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-crypto-shredding-key-rotation">17.5</a> |
| One RPO for everything | A team sets “RPO 24 hours” for the whole estate because the backup tool runs nightly. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-recovery-objectives-data-classes">18.1</a> |
| Replication as backup | A team replicates its database to a second region and calls it disaster recovery and backup in one. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-types-and-topologies">18.2</a> |
| Immutable, but deletable through the side door | A team locks its backup bucket with a retention policy in governance mode. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-immutable-backups-and-ransomware">18.3</a> |
| Restore tested on a small copy | A team tests restores each month with a 50-gigabyte sample and reports success. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-consistent-recovery-point-in-time">18.4</a> |
| Disaster recovery for compute only | A team builds infrastructure as code to recreate its services in another region within an hour. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-disaster-recovery-patterns">18.5</a> |
| Capacity by average | A team sizes its database for the average daily load and adds autoscaling for “the rest”. | <a href="../chapters/ch19-performance-scale-cost.md#sec-capacity-planning-for-data">19.1</a> |
| Cache as a fix for a slow query | A team caches the result of a query that takes 40 seconds because an index is missing. | <a href="../chapters/ch19-performance-scale-cost.md#sec-caching-and-read-scaling">19.2</a> |
| Optimizing storage while compute burns | A team spends months moving data to cheaper tiers and saves a few percent of the bill. | <a href="../chapters/ch19-performance-scale-cost.md#sec-query-and-storage-cost">19.3</a> |
| Serverless for steady load | A team moves a database with constant heavy traffic to a serverless offering to avoid sizing. | <a href="../chapters/ch19-performance-scale-cost.md#sec-elastic-and-serverless-data">19.4</a> |
| Cost reports as blame | A platform team sends domains monthly reports of their costs with red figures and no context. | <a href="../chapters/ch19-performance-scale-cost.md#sec-cost-governance-data-platforms">19.5</a> |



<a id="sec_e_10"></a>

## E.10 Anti-Patterns in Part V — AI, Operations and Evolution

<a id="tbl-e-10"></a>



Table E.10: Anti-patterns from Chapters 20–23

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Features computed twice | Data scientists build features in a notebook and hand a document to engineers, who write a production version. | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-feature-stores">20.1</a> |
| The training set in a notebook folder | A data scientist exports a training set to a personal folder, trains a model and leaves. | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-training-data-architecture">20.2</a> |
| One giant index for everything | A team embeds all documents of the enterprise into one index without metadata for country, validity or permissions. | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-embedding-pipelines">20.3</a> |
| The agent with a database password | A team connects an assistant to the data warehouse with a technical account so that it can “answer any question”. | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-access-for-agents">20.4</a> |
| Feedback stored without context | A team collects thumbs up and down for an assistant in a separate tool, without system version or trace. | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-evaluation-and-feedback-data">20.5</a> |
| Indexing everything | A team points an indexer at all file shares and drives to “make all knowledge searchable”. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-indexers-over-object-and-file-storage">21.1</a> |
| The search service as a black box | A team configures a managed service with default settings and never inspects its passages. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-managed-ai-search-services">21.2</a> |
| Trusting the model to keep secrets | A team indexes all documents and instructs the model “do not reveal confidential information”. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-permission-aware-retrieval">21.3</a> |
| Deletions forgotten | A team configures incremental indexing for new and changed documents and forgets deletions. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-freshness-and-change-feeds">21.4</a> |
| A graph to fix bad passages | A team builds a knowledge graph because the assistant’s answers are poor. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-knowledge-graphs-graph-based-retrieval">21.5</a> |
| Green pipelines as proof | A team reports that all pipelines succeeded and assumes the data is right. | <a href="../chapters/ch22-data-operations-observability.md#sec-data-observability">22.1</a> |
| Averages on dashboards | A team watches average query latency, which stays at 20 milliseconds while checkout times out for one user in a hundred. | <a href="../chapters/ch22-data-operations-observability.md#sec-database-monitoring">22.2</a> |
| The quiet fix | An engineer finds a bug that doubled some sales figures for three days, fixes the pipeline and backfills quietly. | <a href="../chapters/ch22-data-operations-observability.md#sec-incidents-in-data-systems">22.3</a> |
| Objectives without measurement | A data contract promises freshness of 15 minutes. | <a href="../chapters/ch22-data-operations-observability.md#sec-service-levels-for-data">22.4</a> |
| Alerts without owners | A platform team adds monitors to every table and sends all alerts to one shared channel. | <a href="../chapters/ch22-data-operations-observability.md#sec-runbooks-and-ownership">22.5</a> |
| Lift and shift of the logic | A team converts 900 stored procedures automatically to the target dialect and declares the migration done. | <a href="../chapters/ch23-evolving-data-architectures.md#sec-database-migration">23.1</a> |
| Modernization as a copy of the past | A team moves a Hadoop cluster to the cloud with the same tables, jobs and zones, including data nobody has read in years. | <a href="../chapters/ch23-evolving-data-architectures.md#sec-modernizing-mainframe-hadoop">23.2</a> |
| Switched off, not retired | A team stops a database server and marks it retired. | <a href="../chapters/ch23-evolving-data-architectures.md#sec-retiring-data-stores">23.3</a> |
| The debt register as a museum | A team lists every debt it finds, with careful descriptions, and never removes one. | <a href="../chapters/ch23-evolving-data-architectures.md#sec-debt-in-data-architecture">23.4</a> |
| Chasing every trend | A team rebuilds its platform for each new idea: first a lake, then a mesh, then a fabric, then an agent platform. | <a href="../chapters/ch23-evolving-data-architectures.md#sec-emerging-directions">23.5</a> |

---

← [Appendix D — Data Architecture Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
