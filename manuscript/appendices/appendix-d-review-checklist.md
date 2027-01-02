← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — Data Architecture Review Checklist

This appendix turns the review checks of the chapters into one checklist. It serves three kinds of review: of a new store or platform, of an existing estate, and of the resilience and protection of data. D.1 decides how deep a review should be. The sections after it collect the checks of each part of the book. The last section lists the sentences at which an experienced reviewer asks again.

**How to use it.** Choose the parts that fit the occasion. Ask for evidence, not confirmation: a restore report, a key inventory, a query plan, a cost report. Tick a check only when the evidence exists. Close with at most five findings, each with a reason, an owner and a date.

**Who reviews.** Someone who did not design it. A database engineer reviews engines, a security architect reviews access and keys, and a resilience lead reviews recovery. Policies themselves are reviewed with the checklists of the *Data Governance Handbook*; pipelines with those of the *Data Engineering Handbook*.

<a id="sec_d_1"></a>

## D.1 Occasion and Depth

<a id="tbl-d-1"></a>



Table D.1: Occasion and depth of a review

| Occasion | Parts | Duration |
|:---|:---|:---|
| New store for one system | D.2, D.3 | Two hours, before go-live |
| New analytical or AI platform | D.4, D.5, D.6 | One day with the platform team |
| Migration or consolidation | D.2, D.6 (<a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">Chapter 23</a>) | Half a day per wave |
| After a restore failure or incident | D.5 | Half a day with resilience |
| Yearly review of the estate | D.2, then the weakest part | One day |



<a id="sec_d_2"></a>

## D.2 Part I: Foundations

**<a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a>: Data Architecture Foundations.**

<a id="tbl-d-2"></a>



Table D.2: Review checks from Chapter 1

| Check | Done |
|:---|:---|
| Every data store has an owner, an engine, a version and data classes. | □ |
| Each data set has stated consistency, latency, recovery and cost requirements. | □ |
| Operational, analytical, real-time and AI workloads are separated where they would harm each other. | □ |
| Flows are documented with kind, frequency, owner and direction, including flows that leave the enterprise. | □ |
| Recovery is planned with independent copies, not only replicas. | □ |
| Store decisions have records with options, consequences and cost of exit. | □ |
| Views carry the date they were last checked. | □ |
| Principles and an approved list of engines exist, with a fast exception process. | □ |
| Deletion of a data subject is possible in every store that holds personal data. | □ |



**<a href="../chapters/ch02-data-modeling.md#sec-data-modeling">Chapter 2</a>: Data Modeling.**

<a id="tbl-d-3"></a>



Table D.3: Review checks from Chapter 2

| Check | Done |
|:---|:---|
| A conceptual model with definitions exists before tables are designed. | □ |
| Each physical model traces back to a logical model with shared definitions. | □ |
| Operational models are normalized; denormalization is measured and maintained. | □ |
| Keys are stable when business codes change. | □ |
| Time is modeled where history or corrections matter. | □ |
| Every fact table states its grain. | □ |
| Dimensions state how they handle change. | □ |
| Integration models absorb new sources without redesigning existing tables. | □ |
| Document, key and graph models start from access patterns and aggregates. | □ |
| Measures such as revenue are defined in the logical model, not only in reports. | □ |



**<a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a>: Choosing Data Stores.**

<a id="tbl-d-4"></a>



Table D.4: Review checks from Chapter 3

| Check | Done |
|:---|:---|
| Access patterns are listed with query shape, frequency, peak and latency target. | □ |
| Transactions and consistency needs are stated for each data set. | □ |
| Growth, peaks and retention are known for the expected life of the store. | □ |
| Candidate families are chosen by query shape before engines are named. | □ |
| Supported engines are preferred; a new engine needs a decision record. | □ |
| The full cost of each engine, including skills and operations, is counted. | □ |
| Derived stores have a reliable propagation path, a stated lag and a rebuild. | □ |
| The licence and exit route of each engine are recorded. | □ |
| Hard-to-reverse choices are proved with real data at peak volume. | □ |
| Store decisions are revisited when patterns, volume, licence or support change. | □ |



**<a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a>: Storage Architecture.**

<a id="tbl-d-5"></a>



Table D.5: Review checks from Chapter 4

| Check | Done |
|:---|:---|
| Each data set uses block, file or object storage according to its access pattern. | □ |
| Block storage is sized by latency, IOPS and throughput, with sustained limits known. | □ |
| Restore throughput is calculated for the largest data sets. | □ |
| Lifecycle rules follow access logs and retention classes, not age alone. | □ |
| Retrieval charges and times of cold tiers are known before data is moved. | □ |
| Compression, deduplication and erasure coding are used where they pay. | □ |
| Data on HDFS has a plan to move, archive or delete it. | □ |
| Container databases use storage classes with stated replication and snapshot support. | □ |
| Snapshots are copied to separate storage, account and region. | □ |
| Archived data is partitioned so that a request reads only what it needs. | □ |



<a id="sec_d_3"></a>

## D.3 Part II: Database Families and Distribution

**<a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">Chapter 5</a>: Relational and Distributed SQL Databases.**

<a id="tbl-d-6"></a>



Table D.6: Review checks from Chapter 5

| Check | Done |
|:---|:---|
| The working set of each large database fits in memory, with headroom. | □ |
| The write-ahead log sits on low-latency storage and is archived for point-in-time recovery. | □ |
| Isolation levels or locks protect stock, money and other contested rows. | □ |
| Indexes match access patterns; unused indexes are removed each year. | □ |
| Plans of the slowest queries are monitored, including sudden changes. | □ |
| Large tables are partitioned by a key that matches queries and retention. | □ |
| Each query sent to a replica tolerates the replica’s lag. | □ |
| Connection pooling protects the database from connection storms. | □ |
| Distributed SQL is chosen on measured need for write scale or regional placement. | □ |
| An engine standard names preferred engines, versions, extensions and an upgrade calendar. | □ |



**<a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">Chapter 6</a>: Key-Value, Document and Wide-Column Stores.**

<a id="tbl-d-7"></a>



Table D.7: Review checks from Chapter 6

| Check | Done |
|:---|:---|
| Each key-value, document or wide-column design starts from a list of queries. | □ |
| Partition keys spread load and bound partition size, including at peak. | □ |
| Hot keys are known and handled with sharding, caching or suffixes. | □ |
| Expiry and eviction settings match whether data may be lost. | □ |
| Document shapes are validated and carry a version. | □ |
| Multi-document transactions are used deliberately, not for every change. | □ |
| Every duplicated copy has a writer, an allowed delay and a rebuild path. | □ |
| Consistency levels are chosen per operation, with a reason. | □ |
| Concurrent writes to the same item have a merge rule or version check. | □ |
| Repairs and compaction run and are monitored. | □ |



**<a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">Chapter 7</a>: Graph, Object and Multi-Model Databases.**

<a id="tbl-d-8"></a>



Table D.8: Review checks from Chapter 7

| Check | Done |
|:---|:---|
| Graph projects start from questions that follow relationships across several hops. | □ |
| Edge types have definitions, directions and owners. | □ |
| Graph data is validated with shapes or schema rules. | □ |
| Operational graph queries and graph algorithms run on separate workloads. | □ |
| Graph stores are derived from systems of record unless the graph is the source. | □ |
| A cheap trial proves the value of graph questions before a store is chosen. | □ |
| Inherited object databases have a stable extraction path and a plan for their future. | □ |
| Multi-model engines are tested on their weakest required model first. | □ |
| Standard query languages (<span data-source="iso-iec-39075">GQL</span>, <span data-source="iso-iec-9075-16">SQL/PGQ</span>, SPARQL) are preferred where engines support them. | □ |



**<a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">Chapter 8</a>: Time-Series, Search, Ledger and In-Memory Stores.**

<a id="tbl-d-9"></a>



Table D.9: Review checks from Chapter 8

| Check | Done |
|:---|:---|
| Time-series data has stated raw retention, aggregate resolutions and kept statistics. | □ |
| Tags are limited to what queries filter by; cardinality is estimated. | □ |
| Search indexes are derived stores with a source of record, a lag and a rebuild. | □ |
| Relevance is tested with a set of queries and expected results before changes. | □ |
| Tamper-evident records publish digests to a place the operator cannot change. | □ |
| Personal data in ledgers is kept outside the chain or crypto-shredded. | □ |
| Spatial data uses correct types and coordinate systems; cell sizes respect privacy. | □ |
| Each cache states its pattern, maximum staleness and invalidation method. | □ |
| Stores behind caches survive a cold cache at expected load. | □ |
| Alarm designs detect missing data, not only bad values. | □ |



**<a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a>: Vector Databases and Indexes.**

<a id="tbl-d-10"></a>



Table D.10: Review checks from Chapter 9

| Check | Done |
|:---|:---|
| The embedding model, distance measure and dimensions are recorded with each index. | □ |
| Recall is measured against exact search on a schedule, with the target stated. | □ |
| Small or heavily filtered collections use exact search. | □ |
| Quantization with rescoring is tested before memory is sized. | □ |
| Vectors live in a store that already holds the source data unless scale demands otherwise. | □ |
| Selective filters run during the search, not after it. | □ |
| Hybrid search combines words and vectors for document retrieval. | □ |
| Search quality is evaluated on a judged query set before changes. | □ |
| Indexes can be rebuilt from sources, and the rebuild time is measured. | □ |
| Permissions and document status are filters in retrieval, not instructions in prompts. | □ |



**<a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a>: Distributed Data Systems.**

<a id="tbl-d-11"></a>



Table D.11: Review checks from Chapter 10

| Check | Done |
|:---|:---|
| Each data set states its replication mode and the data loss it allows on failover. | □ |
| Read paths that use replicas tolerate their lag, or use session guarantees. | □ |
| Failover is automatic or manual by decision, includes fencing and is tested. | □ |
| Partition keys spread load and keep transactional data together; skew is monitored per partition. | □ |
| Consistency guarantees are stated per data set and read path, with staleness bounds. | □ |
| Multi-service processes use sagas with compensations, an outbox and idempotency. | □ |
| Reconciliation runs between systems that should agree. | □ |
| Multi-region patterns respect residency rules, including backups and logs. | □ |
| Cross-region latency is known and fits the consistency chosen. | □ |
| Regional failure and return are tested, including offline and buffered sources. | □ |



<a id="sec_d_4"></a>

## D.4 Part III: Analytical Platforms

**<a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">Chapter 11</a>: Data Warehouses.**

<a id="tbl-d-12"></a>



Table D.12: Review checks from Chapter 11

| Check | Done |
|:---|:---|
| The warehouse has layers with rules for who writes and reads each. | □ |
| Reports read the presentation layer or semantic layer, never staging. | □ |
| Columnar tables are clustered or sorted by commonly filtered columns. | □ |
| Distribution keys are checked for skew before use. | □ |
| Compute is isolated per workload, with auto-suspend and visible cost. | □ |
| Key metrics are defined once in a semantic layer with owners and tests. | □ |
| Assistants query data through the semantic layer, not raw tables. | □ |
| Query governance limits runaway queries and reviews the most expensive ones weekly. | □ |
| Freshness is set per table from the decisions it supports. | □ |
| Retirement uses usage windows that cover yearly and regulatory cycles. | □ |



**<a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a>: Data Lakes and the Hadoop Ecosystem.**

<a id="tbl-d-13"></a>



Table D.13: Review checks from Chapter 12

| Check | Done |
|:---|:---|
| Raw, cleaned and curated zones have rules for writers, readers and retention. | □ |
| Every data set in the lake has an owner, a schema and a classification in the catalogue. | □ |
| Columnar formats are used for refined data; small files are compacted. | □ |
| Access is controlled by data set and class, not by open folders. | □ |
| Sandboxes expire by default. | □ |
| Personal data in raw zones and sandboxes is discovered and protected or deleted. | □ |
| Usage analysis covers at least a full business cycle and all access paths. | □ |
| Migrated jobs run in parallel with old ones until outputs match. | □ |
| Unused data is archived or deleted after notice, with retention checked. | □ |
| Decommissioning includes a read-only period, archives and media sanitization. | □ |



**<a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>: Lakehouse and Open Table Formats.**

<a id="tbl-d-14"></a>



Table D.14: Review checks from Chapter 13

| Check | Done |
|:---|:---|
| The lakehouse has a written statement of what it does and does not promise. | □ |
| Tables are organized in layers or domains, with owners and change rules. | □ |
| The table format was chosen for engine and catalog support, with a documented exit. | □ |
| One catalog holds all tables, with an open protocol, backups and tested recovery. | □ |
| Engines receive vended, short-lived credentials; people have no direct storage access. | □ |
| Each table has one reference writer and a maintenance schedule. | □ |
| Snapshot expiry is shorter than the erasure deadline set by governance. | □ |
| Engine upgrades are tested against reference tables before production. | □ |
| The choice between lakehouse and warehouse is recorded with criteria and accepted lock-in. | □ |



**<a href="../chapters/ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>: Data Integration and Streaming.**

<a id="tbl-d-15"></a>



Table D.15: Review checks from Chapter 14

| Check | Done |
|:---|:---|
| Each flow has a style chosen from its required freshness, with owner and contract. | □ |
| Batch loads handle deletes and are reconciled periodically against sources. | □ |
| Orchestration triggers jobs on data readiness, not only on time. | □ |
| CDC flows are accepted by the database owner, with limits on log retention and alerts on lag. | □ |
| Consumers read designed events or outbox tables where the source can change. | □ |
| Topics have keys, partitions, retention and owners chosen on purpose. | □ |
| Event schemas are registered with compatibility rules. | □ |
| Stream jobs use event time and have a rule for late data. | □ |
| Federation is limited to exploration and light queries; heavy reads use copies. | □ |



**<a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a>: Data Mesh, Fabric and Data Products.**

<a id="tbl-d-16"></a>



Table D.16: Review checks from Chapter 15

| Check | Done |
|:---|:---|
| The degree of decentralization was chosen from domain capacity, platform maturity and scale. | □ |
| Every data product has an owner, a contract, output ports and catalog metadata. | □ |
| Shared identifiers, reference data and measures come from governance. | □ |
| Global rules are enforced as policies in the platform. | □ |
| Golden paths exist for the most common kinds of product. | □ |
| Products have versions, deprecation dates and retirement rules. | □ |
| Product observability shows freshness, quality and consumers. | □ |
| Costs are visible per domain and per product. | □ |
| External sharing uses designed patterns with contracts; raw data is not shared by default. | □ |



<a id="sec_d_5"></a>

## D.5 Part IV: Protection, Recovery and Cost

**<a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">Chapter 16</a>: Data Security Architecture.**

<a id="tbl-d-17"></a>



Table D.17: Review checks from Chapter 16

| Check | Done |
|:---|:---|
| Access is enforced in the engine or catalog, and storage access is closed for people. | □ |
| Roles are reviewed by data owners, with usage data, at least every quarter. | □ |
| Columns carry class tags, and tag-based policies mask or tokenize by default. | □ |
| Row policies limit data by country, brand or other attributes where needed. | □ |
| Clear values of personal data require a declared purpose and expire. | □ |
| Masking and tokenization run as shared services with consistent rules. | □ |
| Detokenization is restricted, logged and alerted on volume. | □ |
| Access to restricted data is logged with purpose in an immutable store. | □ |
| Extracts and scheduled jobs run under the requester’s identity, not a shared service account. | □ |



**<a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a>: Encryption and Key Management for Data.**

<a id="tbl-d-18"></a>



Table D.18: Review checks from Chapter 17

| Check | Done |
|:---|:---|
| Each encryption layer is chosen for named threats, and authorized paths are protected by access control. | □ |
| Client, cluster, replication and storage traffic are encrypted and authenticated. | □ |
| Certificates for data services are issued and renewed automatically. | □ |
| Keys form a hierarchy, with root and restricted keys in hardware modules. | □ |
| Confidential data uses customer-managed keys with owners and separation of duties. | □ |
| Every key protecting data is in an inventory with stores, regions, rotation, escrow and destruction rule. | □ |
| Escrow covers all regions and versions and is proven by real restores. | □ |
| Crypto-shredding destroys every copy of a key, with evidence. | □ |
| Encryption in use is adopted only for defined threats, with attestation-based key release. | □ |



**<a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a>: Backup, Restore and Disaster Recovery.**

<a id="tbl-d-19"></a>



Table D.19: Review checks from Chapter 18

| Check | Done |
|:---|:---|
| Every critical data set has an RPO, RTO and retention per scenario, set by governance. | □ |
| Data sets are assigned to recovery tiers with standard designs and test frequencies. | □ |
| Dependencies of recovery, including keys, identity and backup catalogs, are mapped and protected. | □ |
| Backups are independent of production in system, account and administrator. | □ |
| Tier-1 data has immutable copies in compliance mode and pulled copies in an isolated vault. | □ |
| Restore throughput is measured at full scale, including files per second and log replay. | □ |
| Related stores have a rule for consistency after restore. | □ |
| Every restore is validated with recorded checks before return to service. | □ |
| Disaster recovery patterns match tiers and are exercised at least yearly. | □ |



**<a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a>: Performance, Scale and Cost.**

<a id="tbl-d-20"></a>



Table D.20: Review checks from Chapter 19

| Check | Done |
|:---|:---|
| Capacity plans exist for critical stores, with workload models, growth forecasts and limits. | □ |
| Stores are sized for known peaks with headroom, and load tests confirmed it. | □ |
| Reads are scaled with caches, replicas or precomputed results matched to their shape. | □ |
| Large tables are partitioned and clustered for their common filters. | □ |
| Storage tiers, snapshot retention and copies are reviewed against use. | □ |
| Engines suspend when idle and have budget caps; workloads run on isolated compute. | □ |
| Every resource and query cost is attributed to an owner, domain and product. | □ |
| Budgets, forecasts and anomaly alerts exist per domain. | □ |
| Commitments are made only after measurement and cover the base load. | □ |



<a id="sec_d_6"></a>

## D.6 Part V: AI, Operations and Evolution

**<a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a>: Data Architecture for AI.**

<a id="tbl-d-21"></a>



Table D.21: Review checks from Chapter 20

| Check | Done |
|:---|:---|
| Features are defined once, with owners and versions, and served offline and online from one pipeline. | □ |
| Training sets use point-in-time joins on sources with record time where facts are corrected later. | □ |
| Training sets are versioned and linked to model, feature and code versions. | □ |
| Data sets for training are documented, lawful and licensed for the purpose. | □ |
| Embedding pipelines are incremental, versioned by model and carry metadata for filters and deletion. | □ |
| Embeddings inherit the class and retention of their sources. | □ |
| Agents access data through tools that run with the user’s identity, with limits and approvals. | □ |
| Evaluation sets are versioned and separate from training data. | □ |
| Traces and feedback are linked, governed and stored with retention. | □ |



**<a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a>: Retrieval over Enterprise Storage.**

<a id="tbl-d-22"></a>



Table D.22: Review checks from Chapter 21

| Check | Done |
|:---|:---|
| The index covers curated sources with owners; other sources are excluded by default. | □ |
| Extraction is checked per document type, and tables keep their headings. | □ |
| Passages carry metadata for validity, country, language, class and permissions. | □ |
| The choice between ready-made, managed and custom retrieval was tested with real documents and questions. | □ |
| Permissions are synced and applied in retrieval, with a stated maximum delay. | □ |
| Groups that grant broad access to indexed sources are reviewed regularly. | □ |
| Documents with personal data or draft status are excluded or restricted before indexing. | □ |
| Change feeds keep the index fresh, including deletions, with periodic reconciliation. | □ |
| Index health is monitored for freshness, completeness and failures. | □ |



**<a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">Chapter 22</a>: Data Operations and Observability.**

<a id="tbl-d-23"></a>



Table D.23: Review checks from Chapter 22

| Check | Done |
|:---|:---|
| Freshness, volume, schema and distribution are monitored on critical data sets, per source where sources differ. | □ |
| Monitors use baselines that know about weekdays, holidays and promotions. | □ |
| Lineage shows upstream causes and downstream consumers of each alert. | □ |
| Databases are monitored for saturation, errors, latency percentiles and replication lag, with trend alerts. | □ |
| Data incidents have severity levels, containment steps and notices to consumers found by lineage. | □ |
| Critical pipelines stop publication or downstream actions when checks fail. | □ |
| Data products publish service level indicators and objectives in the catalog. | □ |
| Every alert has an owner, a runbook and a severity; alerts without action are reviewed. | □ |
| On-call follows the operational use of data, not the team’s label. | □ |



**<a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">Chapter 23</a>: Evolving Data Architectures.**

<a id="tbl-d-24"></a>



Table D.24: Review checks from Chapter 23

| Check | Done |
|:---|:---|
| Each migration names its kind, strategy, synchronization and verification method. | □ |
| Logic inside databases has an inventory with a decision per procedure. | □ |
| Parallel runs and checksums compare source and target before cutover. | □ |
| Mainframe and Hadoop estates move by offloading and draining, with clear authority per phase. | □ |
| Knowledge of legacy stores is captured before experts leave. | □ |
| Retirement candidates are reviewed regularly from usage, ownership and cost. | □ |
| Observation windows cover a full business cycle, and logic triggered by rare events is dry-run. | □ |
| Retired stores are removed completely, including copies, backups, credentials and keys. | □ |
| A debt register exists with owners, interest and a funded paydown, and new stores cannot be created without owner, class and retention. | □ |



<a id="sec_d_7"></a>

## D.7 Sentences That Call for a Second Question

<a id="tbl-d-25"></a>



Table D.25: Sentences that call for a second question

| Sentence heard | Second question |
|:---|:---|
| “We have backups.” | When did you last restore one, how long did it take, and who checked the data? |
| “It is encrypted.” | With which key, who can use the key, and is the key recoverable? |
| “The database scales automatically.” | What limits the scaling, and what does it cost at peak? |
| “It is only a copy.” | Who owns it, what class is it, and when is it deleted? |
| “The replica is up to date.” | How much lag is there at peak, and which queries cannot tolerate it? |
| “The index respects permissions.” | Show a search by a user who must not see a given document. |
| “We will move it to the lakehouse later.” | What stays on the old platform until then, and who pays for both? |
| “The vector database is fast.” | How good is the recall at that speed, measured on our questions? |
| “It is eventually consistent.” | How long is eventually, and what happens to a user in between? |
| “Nobody uses that report.” | Which owners and calendars did you check besides the query log, including year-end and audits? |

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
