← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards and Specifications](appendix-g-standards-and-specifications.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalog lists the recurring decisions from the Decision & Trade-off callouts of each chapter, with the options that the chapter compares. It is a starting point for a decision record. Find the decision, then read the options and their consequences in the cited section. Record the choice with its reasons, the source of its numbers and the event that would reopen it (<a href="appendix-b-artifact-templates.md#sec_b_3">Appendix B.3</a>).

**Using the catalog.** Go through one part of the book per meeting. Mark the decisions that your estate has already taken without anyone noticing. These are the interesting ones. The default setting of a managed service is a decision as well, taken by someone who did not know your data.

**Which decisions are hard to reverse.** Most choices here can be changed within weeks. A few cannot. They concern the model of a large data set and the engine under a system of record. They also concern the region where data lives, the keys that encrypt backups and the table format of a lake. Moving many terabytes or many applications takes months. Spend the time on these.

**Which decisions expire.** Choices of products and managed services are valid for a year or two. Decisions on models, ownership, recovery tiers and key hierarchies are valid for many years. Write the expiry into the record.

<a id="sec_f_1"></a>

## F.1 Chapter 1: Data Architecture Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where data architecture decisions are made. | Central data architecture team; Architects in each domain, with shared principles; Platform team decides platforms, teams decide stores | <a href="../chapters/ch01-data-architecture-foundations.md#sec-what-data-architecture-decides">1.1</a> |
| Decide how to separate analytical from operational workloads for a data set. | Read replica of the operational store; Copy to a warehouse or lakehouse; Hybrid engine | <a href="../chapters/ch01-data-architecture-foundations.md#sec-operational-analytical-ai-workloads">1.2</a> |
| Decide the consistency level for a data set. | Strong consistency everywhere; Strong for writes, eventual for reads; Eventual consistency | <a href="../chapters/ch01-data-architecture-foundations.md#sec-quality-attributes-data-systems">1.3</a> |
| Decide how the data estate inventory is maintained. | Manual register reviewed each quarter; Generated from cloud accounts and monitoring; Generated plus mandatory fields at change time | <a href="../chapters/ch01-data-architecture-foundations.md#sec-views-and-documentation">1.4</a> |
| Decide how strictly the approved list of engines is enforced. | Advisory list; List with fast exception process; Mandatory list, exceptions by board only | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architects-decisions">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: Data Modeling

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how much of the model is shared across systems. | Full canonical model; Shared core of key concepts; No shared model, mappings per interface | <a href="../chapters/ch02-data-modeling.md#sec-conceptual-logical-physical">2.1</a> |
| Decide the key strategy for a new operational model. | Natural keys; Surrogate keys with unique natural key; Time-ordered unique identifiers | <a href="../chapters/ch02-data-modeling.md#sec-relational-modeling-normalization">2.2</a> |
| Decide how to handle history in a dimension. | Type 1, overwrite; Type 2, new row per change; Type 2 plus current columns | <a href="../chapters/ch02-data-modeling.md#sec-dimensional-modeling">2.3</a> |
| Decide the integration model of an analytical platform. | Dimensional bus directly on sources; Data Vault with stars on top; Cleaned tables with wide tables on top | <a href="../chapters/ch02-data-modeling.md#sec-data-vault-integration-models">2.4</a> |
| Decide how to model a one-to-many relationship in a document store. | Embed the children; Reference the children; Embed a summary, reference the rest | <a href="../chapters/ch02-data-modeling.md#sec-modeling-documents-keys-graphs">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Choosing Data Stores

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to document access patterns before choosing a store. | Short list in the design document; Pattern catalogue with numbers per pattern; Catalogue plus load model and prototype | <a href="../chapters/ch03-choosing-data-stores.md#sec-access-patterns-first">3.1</a> |
| Decide whether a specialized workload needs its own store. | Feature inside the existing engine; Specialized store beside the system of record; Specialized store as the system of record | <a href="../chapters/ch03-choosing-data-stores.md#sec-families-of-databases">3.2</a> |
| Decide how many engines per family the platform supports. | One engine per family; Two engines per family; Free choice | <a href="../chapters/ch03-choosing-data-stores.md#sec-polyglot-persistence-cost">3.3</a> |
| Decide how to host a new operational database. | Self-hosted; Managed service; Serverless | <a href="../chapters/ch03-choosing-data-stores.md#sec-managed-self-hosted-serverless">3.4</a> |
| Decide how much evidence a store decision needs. | Pattern catalogue and record only; Plus scoring with weights; Plus proof with real data | <a href="../chapters/ch03-choosing-data-stores.md#sec-decision-method-stores">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Storage Architecture

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the kind of storage for unstructured documents that will be indexed for an assistant. | File share; Object storage; Collaboration suite | <a href="../chapters/ch04-storage-architecture.md#sec-block-file-object-storage">4.1</a> |
| Decide how to provision block storage for a production database. | Size-based performance; Provisioned IOPS and throughput; Local NVMe with replication | <a href="../chapters/ch04-storage-architecture.md#sec-storage-performance">4.2</a> |
| Decide how data moves between tiers. | Fixed rules by age; Automatic tiering by access; Rules by retention class and tag | <a href="../chapters/ch04-storage-architecture.md#sec-storage-tiers-lifecycle">4.3</a> |
| Decide where to keep data from an existing HDFS cluster. | Keep HDFS and grow the cluster; Move to object storage; Archive cold data, move the rest | <a href="../chapters/ch04-storage-architecture.md#sec-distributed-file-systems-hdfs">4.4</a> |
| Decide where databases run on a container platform. | Managed database outside the platform; Database on the platform with replicated storage; Database on dedicated virtual machines | <a href="../chapters/ch04-storage-architecture.md#sec-storage-containers-vms">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Relational and Distributed SQL Databases

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the default isolation level for a new operational system. | Read committed with explicit locks; Snapshot isolation; Serializable | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-inside-relational-engine">5.1</a> |
| Decide how to handle a slow query on a large table. | Add or change an index; Rewrite the query or the model; Move the query to a replica or analytical store | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-indexes-query-plans">5.2</a> |
| Decide how to scale writes beyond one primary. | Larger server and partitioning; Application-level sharding; Distributed SQL engine | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-scaling-relational-databases">5.3</a> |
| Decide whether a system needs distributed SQL. | Single primary with replicas; Distributed SQL in one region; Distributed SQL across regions | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-distributed-sql-newsql">5.4</a> |
| Decide the preferred relational engine for new systems. | One open-source engine, managed; One commercial engine; Two preferred engines | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-choosing-relational-engine">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Key-Value, Document and Wide-Column Stores

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where to keep data that is read and written by key at a high rate. | In-memory store with persistence; Persistent key-value service; Relational table with a cache in front | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-stores">6.1</a> |
| Decide where to store entities with variable attributes. | Document database; JSON columns in the relational engine; Attribute-value tables | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-document-databases">6.2</a> |
| Decide the partition key of a wide-column table for readings by device. | Device only; Device and day; Device, day and hash bucket | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-wide-column-stores">6.3</a> |
| Decide how to serve a new query on an existing key-value or wide-column design. | New table or index with backfill; Copy to an analytical or search store; Scan with filters | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-modeling-per-query">6.4</a> |
| Decide how a replicated store handles concurrent writes to the same item. | Last writer wins; Version vectors with application merge; CRDTs | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-tunable-consistency">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Graph, Object and Multi-Model Databases

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide which graph model to use. | Property graph; RDF with ontologies; Property graph over relational tables | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-property-graphs-rdf">7.1</a> |
| Decide where graph algorithms run. | In the operational graph database; In an analytical graph engine over snapshots; In the lakehouse with graph libraries | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-queries-use-cases">7.2</a> |
| Decide what to do with an inherited object database. | Keep it, with a stable extraction interface; Wrap it with change events to other stores; Replace the system or migrate the data | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-object-oriented-databases">7.3</a> |
| Decide between a multi-model engine and specialized stores. | Extend the existing engine; Native multi-model engine; Specialized stores per model | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-multi-model-databases">7.4</a> |
| Decide how to store a graph needed by one system. | Edge table in the relational engine; Graph extension in an existing engine; Dedicated graph database as derived store | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-when-graph-worth-it">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Time-Series, Search, Ledger and In-Memory Stores

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where to store timestamped measurements. | Relational engine with time-series extension; Dedicated time-series database; Lakehouse tables with event-time partitions | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-databases">8.1</a> |
| Decide how to provide product search. | Full-text in the relational engine; Search engine as derived store; Search service | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-search-engines-inverted-indexes">8.2</a> |
| Decide how to make a set of records tamper-evident. | Append-only table with protected audit logs; Ledger table or ledger database with external digests; Permissioned blockchain | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-ledger-immutable-databases">8.3</a> |
| Decide where to store and query spatial data. | Spatial extension of the relational engine; Geospatial features of the search engine; Analytical engine with spatial functions | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-spatial-data">8.4</a> |
| Decide the caching pattern for prices shown on product pages. | Cache-aside with short expiry; Event-based invalidation; No cache, scaled read replicas | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-in-memory-databases-caches">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Vector Databases and Indexes

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide whether a collection needs an approximate index. | Exact search; Approximate index with high recall; Approximate index plus exact rerank of candidates | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vectors-and-similarity">9.1</a> |
| Decide how to reduce memory for a large vector index. | Scalar quantization with rescoring; Shorter vectors from the same model; Disk-based index | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-index-algorithms">9.2</a> |
| Decide where to store the vectors of a new workload. | Extension of the store that holds the source data; Search engine with vectors; Dedicated vector database or service | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-kinds-of-vector-stores">9.3</a> |
| Decide how to combine words and vectors in document retrieval. | Vector search only; Hybrid with rank fusion; Hybrid plus reranking | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-hybrid-search-filters">9.4</a> |
| Decide how to recover a large vector index after loss. | Rebuild from sources; Restore from index snapshots; Replicas in another zone or region | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-indexes-at-scale">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Distributed Data Systems

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the replication mode of an operational database. | Asynchronous followers only; One synchronous follower, others asynchronous; Consensus-based replication | <a href="../chapters/ch10-distributed-data-systems.md#sec-replication">10.1</a> |
| Decide how to partition a large operational data set. | Range partitioning on a natural key; Hash partitioning on an entity key; Composite: hash on entity, order on time | <a href="../chapters/ch10-distributed-data-systems.md#sec-partitioning-sharding">10.2</a> |
| Decide the consistency guarantee for a read path. | Linearizable read; Session guarantee; Bounded staleness | <a href="../chapters/ch10-distributed-data-systems.md#sec-consistency-models-consensus">10.3</a> |
| Decide how to keep a multi-service process correct. | Distributed transaction; Orchestrated saga with outbox and reconciliation; Choreographed saga | <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-transactions-sagas">10.4</a> |
| Decide the multi-region pattern for a data set. | Active-passive; Active-active with home regions; Active-active multi-writer | <a href="../chapters/ch10-distributed-data-systems.md#sec-multi-region-data">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Data Warehouses

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the integration approach of a new warehouse. | Normalized enterprise core with marts; Conformed dimensional marts (bus); Vault integration with marts on top | <a href="../chapters/ch11-data-warehouses.md#sec-warehouse-architecture">11.1</a> |
| Decide how to speed up a slow analytical query. | Cluster or sort by filtered columns; Materialized aggregate; More compute | <a href="../chapters/ch11-data-warehouses.md#sec-columnar-mpp">11.2</a> |
| Decide the compute model for a cloud warehouse. | Provisioned clusters per workload with auto-suspend; Serverless per query; Capacity commitment plus serverless overflow | <a href="../chapters/ch11-data-warehouses.md#sec-cloud-warehouses">11.3</a> |
| Decide where business measures are defined. | In each reporting tool; In an independent semantic layer; In the data platform’s native metrics | <a href="../chapters/ch11-data-warehouses.md#sec-semantic-layers">11.4</a> |
| Decide how to keep loads from slowing reports. | Separate compute for loading; Load windows outside business hours; Resource groups in one cluster | <a href="../chapters/ch11-data-warehouses.md#sec-workload-management">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Data Lakes and the Hadoop Ecosystem

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the role of a lake beside a warehouse. | Lake for raw data, warehouse for modeled data; Lake as the single store, engines on top; Warehouse only, no lake | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lake-idea">12.1</a> |
| Decide the processing engine for batch jobs moved from Hadoop. | SQL engine on the lakehouse; Spark on managed service; Keep MapReduce on a managed Hadoop service | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-hadoop-ecosystem">12.2</a> |
| Decide how strictly the curated zone is governed. | Open to anyone who builds data sets; Domain-owned data sets with documentation and checks; Central team curates everything | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-zones-organization">12.3</a> |
| Decide how to handle data sets nobody claims. | Delete after notice; Archive to cold storage after notice; Keep until someone decides | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-lakes-became-swamps">12.4</a> |
| Decide the pace of leaving a Hadoop cluster. | Fast lift to managed Hadoop, then modernize; Migrate data set by data set to the target; Keep the cluster for legacy, build new elsewhere | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-leaving-hadoop">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Lakehouse and Open Table Formats

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to organize lakehouse tables. | Medallion layers with fixed names; Layers per domain, shared naming rules; Flat tables with tags for maturity | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-architecture">13.1</a> |
| Decide the strategy for row-level changes in a table. | Copy-on-write; Merge-on-read with scheduled compaction; Mixed: merge-on-read for hot partitions, rewrite later | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-open-table-formats">13.2</a> |
| Decide how engines access lakehouse storage. | Each engine with its own broad storage role; Catalog grants, broad roles kept for engines; Catalog with credential vending, no direct access | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-catalogs-for-open-tables">13.3</a> |
| Decide who runs table maintenance. | Platform team, central schedules; Table F.13 with platform tools; Automatic maintenance by the platform service | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-engines-over-open-data">13.4</a> |
| Decide the shape of the analytical platform. | Cloud warehouse with its own storage; Lakehouse on open tables and an open catalog; Warehouse engine over open tables | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-or-warehouse">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Data Integration and Streaming

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide between ETL and ELT for a source. | ELT: load raw, transform in the platform; ETL: transform before loading; ELT with masking at ingestion | <a href="../chapters/ch14-data-integration-streaming.md#sec-batch-integration-and-elt">14.1</a> |
| Decide what a CDC flow publishes. | Raw table changes; Outbox events; Raw changes reshaped into events by a stream job | <a href="../chapters/ch14-data-integration-streaming.md#sec-change-data-capture">14.2</a> |
| Decide how to run the event streaming platform. | Managed service from a cloud or vendor; Self-hosted open source on Kubernetes or VMs; Several clusters per domain | <a href="../chapters/ch14-data-integration-streaming.md#sec-event-streaming-platforms">14.3</a> |
| Decide how to combine streaming and batch results. | Lambda: separate streaming and batch paths; Kappa: one streaming path, replay to reprocess; Unified engine writing shared tables | <a href="../chapters/ch14-data-integration-streaming.md#sec-stream-processing-architecture">14.4</a> |
| Decide how a partner gets access to a data set. | Scheduled extract file; Zero-copy share of tables or views; Interface with queries per request | <a href="../chapters/ch14-data-integration-streaming.md#sec-virtualization-and-federation">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Data Mesh, Fabric and Data Products

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the degree of decentralization for analytical data. | Central data team and platform; Partial mesh: willing domains own products; Full mesh: all domains own products | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-architecture">15.1</a> |
| Decide the main integration approach for a varied estate. | Consolidate into one platform; Fabric over existing platforms; Mesh products on one platform, fabric for the rest | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-fabric">15.2</a> |
| Decide what qualifies as a data product. | Any published table with an owner; Owner, contract and observability required; Certified tier on top of published data | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-product-architecture">15.3</a> |
| Decide how domains pay for the data platform. | Central funding, no cost visibility; Showback per domain and product; Chargeback per domain and product | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-self-serve-data-platform">15.4</a> |
| Decide how to exchange data with many suppliers. | Bilateral files or interfaces per supplier; Shares of one aggregate product; Join a sector data space | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-sharing-and-data-spaces">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Data Security Architecture

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where data access is enforced in a lakehouse. | In each engine separately; In the catalog, with credential vending; In an external policy engine integrated with engines | <a href="../chapters/ch16-data-security-architecture.md#sec-access-control-in-data-systems">16.1</a> |
| Decide the access model for a large analytical platform. | Roles only; Roles plus tag-based column policies; Attribute-based and purpose-based policies | <a href="../chapters/ch16-data-security-architecture.md#sec-row-column-attribute-security">16.2</a> |
| Decide how analysts receive personal identifiers. | Clear values with access controls; Deterministic tokens, detokenization on request; Aggregates and generalized data only | <a href="../chapters/ch16-data-security-architecture.md#sec-masking-and-tokenization-services">16.3</a> |
| Decide how access to restricted data is monitored. | Native logs reviewed on request; Central log store with rule-based alerts; Activity monitoring with behavior baselines | <a href="../chapters/ch16-data-security-architecture.md#sec-auditing-data-access">16.4</a> |
| Decide how analysts reach platform data from notebooks. | Shared clusters with a broad role; Clusters with user identity passed to the catalog; Separate environment for restricted analysis | <a href="../chapters/ch16-data-security-architecture.md#sec-securing-the-analytics-platform">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Encryption and Key Management for Data

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the encryption layer for a sensitive data set. | Storage or volume encryption only; Engine or table encryption with customer-managed keys; Field-level encryption for selected fields | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-at-rest-layer-by-layer">17.1</a> |
| Decide how data services obtain certificates. | Manual issuance with calendar reminders; Automated issuance from an internal authority; Short-lived workload certificates from the platform | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-in-transit-data-platforms">17.2</a> |
| Decide where keys for confidential data live. | Provider-managed keys; Customer-managed keys in the provider’s key service; External key manager under customer control | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| Decide how to process a restricted data set with an external party. | Share data under contract and audit; Clean room with confidential computing and attestation; Cryptographic computation, such as private set intersection | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-in-use-confidential-computing">17.4</a> |
| Decide the key scope for deletion by crypto-shredding. | Per backup generation and data set; Per tenant or partner; Per person for selected data | <a href="../chapters/ch17-encryption-key-management-data.md#sec-crypto-shredding-key-rotation">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Backup, Restore and Disaster Recovery

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how recovery objectives are set. | One standard for all stores; Tiers with standard designs; Objectives per data set, designs per store | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-recovery-objectives-data-classes">18.1</a> |
| Decide the backup topology for a tier-1 store. | Snapshots and backups in the same account; Backups in a separate account and region; Additional pulled copy in an isolated vault | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-types-and-topologies">18.2</a> |
| Decide how to protect backups against ransomware. | Backups in a separate account with governance-mode locks; Compliance-mode immutable copies in a separate account; Isolated vault with pulled, immutable copies and clean room | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-immutable-backups-and-ransomware">18.3</a> |
| Decide how related stores are brought to a consistent state after a restore. | Restore all to a common time; Restore each to its best point, reconcile by rules; Replay events into all stores from a shared log | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-consistent-recovery-point-in-time">18.4</a> |
| Decide the disaster recovery pattern for a tier-1 data set. | Backup and restore in a second region; Warm standby with asynchronous replication; Active-active across regions | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-disaster-recovery-patterns">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Performance, Scale and Cost

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to prepare a critical data store for a known peak. | Size permanently for the peak; Scale up before the peak, down after; Rely on automatic scaling | <a href="../chapters/ch19-performance-scale-cost.md#sec-capacity-planning-for-data">19.1</a> |
| Decide how to serve heavy, repeated dashboard queries. | Run them on detailed tables each time; Read replica or separate compute for reports; Precomputed aggregates with freshness in the contract | <a href="../chapters/ch19-performance-scale-cost.md#sec-caching-and-read-scaling">19.2</a> |
| Decide the compute pricing model for an analytical engine. | Usage-based: pay per bytes scanned; Capacity-based: pay for engine hours; Committed capacity for base load, usage for peaks | <a href="../chapters/ch19-performance-scale-cost.md#sec-query-and-storage-cost">19.3</a> |
| Decide how to provide compute for analytical workloads. | One shared engine for all; Separate engines per workload kind; Separate engines per domain and workload | <a href="../chapters/ch19-performance-scale-cost.md#sec-elastic-and-serverless-data">19.4</a> |
| Decide how domains are made responsible for data platform costs. | Central budget, reports for information; Showback with budgets and anomaly alerts; Chargeback to domain budgets | <a href="../chapters/ch19-performance-scale-cost.md#sec-cost-governance-data-platforms">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Data Architecture for AI

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to provide features to models. | Versioned lakehouse tables only; Feature store over the lakehouse with online serving; Features computed in each model’s pipeline | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-feature-stores">20.1</a> |
| Decide how training data is versioned. | Lakehouse snapshots and tags; Data version control over object storage; Full copies per training run | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-training-data-architecture">20.2</a> |
| Decide how to keep an embedding index current. | Nightly full rebuild; Incremental updates from change feeds; Event-driven updates per item | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-embedding-pipelines">20.3</a> |
| Decide how an assistant accesses enterprise data. | Free queries with a service account; Defined tools over data products, user identity; Read-only free queries in a masked sandbox | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-access-for-agents">20.4</a> |
| Decide where traces and feedback of AI systems are stored. | In the AI tool’s own store; In the lakehouse, restricted zone, linked to the catalog; Both: tool for debugging, lakehouse as record | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-evaluation-and-feedback-data">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Retrieval over Enterprise Storage

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide which sources an assistant’s index includes. | Everything the indexer can reach; Curated libraries with owners and review dates; Curated libraries plus search of other sources on request | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-indexers-over-object-and-file-storage">21.1</a> |
| Decide how to build retrieval for an assistant over documents. | Ready-made enterprise search product; Managed search index with custom enrichment; Fully custom pipeline and search engine | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-managed-ai-search-services">21.2</a> |
| Decide how retrieval enforces document permissions. | Early binding with frequent sync; Early filter plus late check of shown results; Separate indexes per audience | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-permission-aware-retrieval">21.3</a> |
| Decide how the index learns about source changes. | Scheduled full scans; Change feeds with periodic reconciliation; Event-driven updates with immediate indexing | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-freshness-and-change-feeds">21.4</a> |
| Decide whether an assistant needs a knowledge graph. | Passages and tools only; Small graph for selected entity types; Broad enterprise knowledge graph | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-knowledge-graphs-graph-based-retrieval">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Data Operations and Observability

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how data observability is introduced. | Tests in pipelines only; Freshness and volume everywhere, full signals on critical sets; Full observability platform on all data sets | <a href="../chapters/ch22-data-operations-observability.md#sec-data-observability">22.1</a> |
| Decide where database metrics and alerts live. | Each team uses its engine’s own tools; Central monitoring platform for all stores; Central platform plus specialist tools for critical engines | <a href="../chapters/ch22-data-operations-observability.md#sec-database-monitoring">22.2</a> |
| Decide when a pipeline stops publishing on failed checks. | Publish always, alert on failures; Stop publication on critical checks, keep last good version; Publish with a warning flag consumers must check | <a href="../chapters/ch22-data-operations-observability.md#sec-incidents-in-data-systems">22.3</a> |
| Decide how strict the service levels of a data product are. | Best effort, no objectives; Objectives with reporting, no budget policy; Objectives with error budgets and agreed actions | <a href="../chapters/ch22-data-operations-observability.md#sec-service-levels-for-data">22.4</a> |
| Decide who is on call for data products. | Platform team for everything; Domain teams for their products, platform for services; Follow-the-use: on call only where data feeds operations | <a href="../chapters/ch22-data-operations-observability.md#sec-runbooks-and-ownership">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Evolving Data Architectures

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the migration strategy for a critical database. | Big bang in a maintenance window; Incremental with change data capture and waves of consumers; Strangler: new functions on target, old ones drained | <a href="../chapters/ch23-evolving-data-architectures.md#sec-database-migration">23.1</a> |
| Decide how to modernize a mainframe data estate. | Rewrite and migrate all applications at once; Offload data for reads, migrate functions over years; Rehost on emulation in the cloud | <a href="../chapters/ch23-evolving-data-architectures.md#sec-modernizing-mainframe-hadoop">23.2</a> |
| Decide what happens to the data of a retired store. | Keep the old system running read-only; Archive to open formats with documentation; Delete after confirming no retention need | <a href="../chapters/ch23-evolving-data-architectures.md#sec-retiring-data-stores">23.3</a> |
| Decide how to fund the paydown of data debt. | Only in crises and migrations; Fixed share of team capacity; Dedicated campaigns per form of debt | <a href="../chapters/ch23-evolving-data-architectures.md#sec-debt-in-data-architecture">23.4</a> |
| Decide how to plan the evolution of the data estate. | Fixed target architecture with a multi-year plan; Yearly direction with decisions per change; No central plan, decisions per project | <a href="../chapters/ch23-evolving-data-architectures.md#sec-emerging-directions">23.5</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards and Specifications](appendix-g-standards-and-specifications.md) →
