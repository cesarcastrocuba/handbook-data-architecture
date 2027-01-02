← [Appendix B — Data Architecture Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Data Architecture Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the models that the chapters use, in compact form. Each model is a way of looking at a data estate that has proved useful in decisions. None is a standard. Adapt the names to the enterprise, but keep the distinctions, because each distinction prevents a known mistake.

<a id="sec_c_1"></a>

## C.1 A Metamodel for Data Architecture

<a id="tbl-c-1"></a>



Table C.1: Metamodel for data architecture

| Element | Definition | Related to |
|:---|:---|:---|
| Data set | A collection of data with one owner, one meaning and one set of rules | Classes, guarantees, stores |
| Data class | A category from governance that decides protection and retention | Data sets, policies |
| Store | A database, index or storage location that keeps data for one system or a few | Engine, data sets, owner |
| Platform | A shared set of stores and services used by many teams | Stores, platform owner |
| Engine | Software that stores and queries data in one or more models | Family, product |
| Flow | Movement of data from a source to a target with a trigger and a contract | Stores, data sets |
| Copy | Any further instance of a data set: replica, cache, extract, backup, index | Flow, recovery |
| Guarantee | A stated promise on consistency, freshness or recovery for a data set | Data set, tests |
| Decision record | The reasons behind a store, platform or flow choice | Store, platform, flow |



<a id="sec_c_2"></a>

## C.2 Families of Databases by Query Shape

<a id="tbl-c-2"></a>



Table C.2: Families of databases by query shape (Section 3.2)

| Query shape | Families that fit well | Chapter |
|:---|:---|:---|
| Lookup by key | Key-value, document, wide-column | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a> |
| Range by time or order | Time-series, wide-column, relational | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a>, <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |
| Ad-hoc joins and filters | Relational, distributed SQL | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a> |
| Full-text search and relevance | Search engines | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |
| Similarity | Vector indexes in any family | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> |
| Traversal of relationships | Graph | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> |
| Navigation of object structures | Object, multi-model | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> |
| Tamper-evident history | Ledger features and databases | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |
| Scan and aggregate | Columnar warehouse, lakehouse | <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a>, <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a> |



<a id="sec_c_3"></a>

## C.3 Workloads and Their Demands

<a id="tbl-c-3"></a>



Table C.3: Workloads and their demands (Section 1.2)

| Workload | Access | Latency | Freshness | Typical stores |
|:---|:---|:---|:---|:---|
| Operational | Many small reads and writes | Milliseconds | Immediate | Relational, key-value, document |
| Analytical | Large scans and aggregates | Seconds to minutes | Hours to minutes | Warehouse, lakehouse |
| Real-time | Continuous streams | Sub-second to seconds | Seconds | Streaming, time-series |
| AI | Snapshots, features, similarity, retrieval | Milliseconds to hours | Varies by use | Lakehouse, feature store, vector index |



<a id="sec_c_4"></a>

## C.4 Storage Kinds and Tiers

<a id="tbl-c-4"></a>



Table C.4: Storage kinds and tiers (Sections 4.1 and 4.3)

| Kind | Interface | Typical use | Tiers usually available |
|:---|:---|:---|:---|
| Block | Volumes for one host | Databases, virtual machines | Performance classes |
| File | Shared folders over a network | Shared drives, applications | Performance and capacity classes |
| Object | Buckets over HTTP | Lakes, backups, archives, documents | Hot, warm, cold, archive |



<a id="sec_c_5"></a>

## C.5 The Spectrum of Consistency

<a id="tbl-c-5"></a>



Table C.5: The spectrum of consistency (Section 10.3)

| Model | Promise | Cost | Typical data |
|:---|:---|:---|:---|
| Linearizable | Behaves as one copy | Coordination on every operation | Reservations, locks, unique names |
| Snapshot or serializable transactions | Consistent view inside a transaction | Retries, some throughput | Money, orders |
| Causal and session | Causes before effects; users see their own writes | Version tokens | User-facing data |
| Bounded staleness | At most a stated delay | Monitoring of lag | Product pages, dashboards |
| Eventual | Converges at some time | Conflict handling | Counters, logs, recommendations |



<a id="sec_c_6"></a>

## C.6 Layers of an Analytical Platform

<a id="tbl-c-6"></a>



Table C.6: Layers of an analytical platform (Sections 11.1 and 12.3; Chapter 13)

| Layer | Also called | Contents | Rules |
|:---|:---|:---|:---|
| Raw | Staging, bronze | Data as delivered | Immutable, engineers only, retention by class |
| Cleaned | Integration, silver | Typed, conformed, historized | Platform pipelines write; quality checks |
| Curated | Presentation, gold, data products | Modeled sets with owners | Domain owners publish; contracts |
| Semantic | Metrics layer | Definitions of measures | Business owners approve |
| Sandbox | Exploration | Experiments | Expires by default |



<a id="sec_c_7"></a>

## C.7 Recovery Tiers

<a id="tbl-c-7"></a>



Table C.7: Recovery tiers at the reference retailer (Section 18.1)

| Tier | Example data sets | RPO | RTO | Restore test |
|:---|:---|:---|:---|:---|
| 1 | Orders, available stock, payments, customer, product and price, payroll export (pay-run days) | 5 minutes | 1 hour by failover; 4 hours from backup | Quarterly, full restore |
| 2 | Promotions, supplier deliveries | 1 hour | 8 hours | Half-yearly |
| 3 | Reporting marts, collaboration files | 24 hours | 3 days | Yearly sample |
| 4 | Archives, sandboxes | 7 days | Best effort | Yearly sample |



<a id="sec_c_8"></a>

## C.8 Layers of Data Protection

<a id="tbl-c-8"></a>



Table C.8: Layers of data protection

| Layer | Controls | Chapter |
|:---|:---|:---|
| Storage | Private by default, public access blocked, object lock, media sanitization | <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> |
| Engine | Roles, row and column security, auditing | <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> |
| Values | Masking, tokenization, pseudonymization | <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> |
| Encryption | At rest, in transit, in use; customer-managed keys | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| Copies | Backup access separated, immutable and isolated copies | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| Retrieval | Permission and status filters in indexes | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a>, <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |



<a id="sec_c_9"></a>

## C.9 Stores for AI

<a id="tbl-c-9"></a>



Table C.9: Stores for AI workloads

| Need | Store | Chapter |
|:---|:---|:---|
| Training sets with versions | Lakehouse tables with time travel | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a>, <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> |
| Features for training and serving | Feature store with offline and online parts | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> |
| Embeddings and similarity | Vector index in an existing store or dedicated | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> |
| Retrieval over documents | Search engine with hybrid search, indexers over storage | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |
| Facts and connections | Knowledge graph | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a>, <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |
| Feedback and evaluation data | Lakehouse tables with lineage | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> |



<a id="sec_c_10"></a>

## C.10 Seams Between the Data Books and the Other Trilogies

<a id="tbl-c-10"></a>



Table C.10: What the other books supply to this one

| From | What it supplies to this book | Where it is used |
|:---|:---|:---|
| *Data Governance Handbook* | Classes, owners, retention, obfuscation and encryption rules, recovery objectives | Chapters <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a>, <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a>–18 |
| *Data Engineering Handbook* | Pipelines, tests, contracts, masking jobs, restore drills, volumes measured | Chapters <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a>–<a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a>, <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a>, <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> |
| *Enterprise Architecture Handbook* | Data domains, platform direction, first data product ([Section 10.2](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-domains-ownership)) | Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a>, <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> |
| *Solutions Architecture Handbook* | Data in one solution ([Section 9.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_1)) | Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>–<a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a> |
| *Software Architecture Handbook* | Data inside one system ([Section 10.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-data-models)) | Chapters <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a>, <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>, <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a> |
| *Security Architecture Handbook* | Data security, cryptography, cyber recovery ([Section 21.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery)) | Chapters <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a>–<a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| *AI Systems Architecture Handbook* | Data and retrieval of AI systems ([Section 6.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-ingestion-chunking)) | Chapters <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a>, <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a>, <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |



This book returns to them measured facts: sizes, rates, restore times, costs and failures. Where a policy cannot be met by any reasonable design, the architect says so to the policy owner with the evidence.

<a id="sec_c_11"></a>

## C.11 Viewpoints

<a id="tbl-c-11"></a>



Table C.11: Viewpoints for data architecture

| Viewpoint | Question it answers | Main artifacts | Audience |
|:---|:---|:---|:---|
| Estate | What stores exist, who owns them, what they hold? | Inventory (<a href="appendix-b-artifact-templates.md#sec_b_1">B.1</a>) | Chief data officer, security, audit |
| Flow | Where does data come from and go to? | Flow records (<a href="appendix-b-artifact-templates.md#sec_b_4">B.4</a>), lineage | Privacy, incident teams |
| Model | What does the data mean? | Conceptual and logical models, metrics (<a href="appendix-b-artifact-templates.md#sec_b_9">B.9</a>) | Business owners, analysts |
| Store | Why this store and how is it built? | Decision records (<a href="appendix-b-artifact-templates.md#sec_b_3">B.3</a>), designs (<a href="appendix-b-artifact-templates.md#sec_b_8">B.8</a>) | System owners, engineers |
| Protection | Who may see what, under which keys? | Access designs, key hierarchy (<a href="appendix-b-artifact-templates.md#sec_b_11">B.11</a>) | Security, privacy |
| Recovery | How does data come back, how fast? | Recovery designs and tests (<a href="appendix-b-artifact-templates.md#sec_b_12">B.12</a>) | Resilience, operations, auditors |
| Economy | What does data cost, and why? | Cost reports by store and workload | Finance, platform owners |

---

← [Appendix B — Data Architecture Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Data Architecture Review Checklist](appendix-d-review-checklist.md) →
