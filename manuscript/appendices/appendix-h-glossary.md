← [Appendix G — Standards and Specifications](appendix-g-standards-and-specifications.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms and Acronyms

Terms are listed alphabetically, followed by the acronyms. The last column points to the section that defines or discusses each term. Terms of data policy, such as retention class or legal hold, are explained in the *Data Governance Handbook*. Terms of pipeline practice, such as idempotent load or backfill, belong to the *Data Engineering Handbook*. General terms of software design are explained in the *Software Architecture Handbook*.

The definitions describe how this book uses a term. Vendors often use the same words differently, above all for lakehouse, fabric and vector database. Ask for the meaning before you compare products.

<a id="sec_h_1"></a>

## H.1 Terms

<!-- library:glossary terms -->

<a id="tbl-h-1"></a>



Table H.1: Terms

| Term | Meaning | Defined in |
|:---|:---|:---|
| 3-2-1 rule | Three copies of data, on two kinds of media, with one copy off site; often extended with an immutable or isolated copy. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-types-and-topologies">18.2</a> |
| Access pattern | A read or write that a system performs, with its key, filter, rate and latency. | <a href="../chapters/ch03-choosing-data-stores.md#sec-access-patterns-first">3.1</a> |
| Active-active | A design in which more than one region accepts writes for the same data. | <a href="../chapters/ch10-distributed-data-systems.md#sec-multi-region-data">10.5</a> |
| Active-passive | A design in which one region writes and another stands by with a replica. | <a href="../chapters/ch10-distributed-data-systems.md#sec-multi-region-data">10.5</a> |
| Approximate nearest neighbour search | A search that finds most of the closest vectors quickly, trading some recall for speed. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vectors-and-similarity">9.1</a> |
| Archive tier | The cheapest storage tier, often with retrieval times of hours and minimum storage periods. | <a href="../chapters/ch04-storage-architecture.md#sec-storage-tiers-lifecycle">4.3</a> |
| Attestation | Evidence from hardware that a trusted execution environment runs the expected code, checked before keys are released. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-in-use-confidential-computing">17.4</a> |
| Block storage | Storage presented to one host as a volume of fixed-size blocks. | <a href="../chapters/ch04-storage-architecture.md#sec-block-file-object-storage">4.1</a> |
| Buffer pool | The memory where a database engine keeps pages of tables and indexes. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-inside-relational-engine">5.1</a> |
| Cache-aside | A pattern in which the application reads the cache first and loads from the database on a miss. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-in-memory-databases-caches">8.5</a> |
| CAP theorem | The statement that, during a network partition, a system must choose between consistency and availability. | <a href="../chapters/ch10-distributed-data-systems.md#sec-consistency-models-consensus">10.3</a> |
| Catalog (for open tables) | The service that names tables and points to their current metadata. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-catalogs-for-open-tables">13.3</a> |
| Change data capture | Reading changes from a database’s log and publishing them as events. | <a href="../chapters/ch14-data-integration-streaming.md#sec-change-data-capture">14.2</a> |
| Change feed | A stream of changes from a source system that downstream stores and indexers consume. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-freshness-and-change-feeds">21.4</a> |
| Chunk | A passage of a document stored and retrieved as one unit for search. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-indexers-over-object-and-file-storage">21.1</a> |
| Clean restore environment | An isolated environment where restored data and systems are checked before reconnection. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-immutable-backups-and-ransomware">18.3</a> |
| Clean room (data) | An environment where parties combine data for agreed analyses without seeing each other’s raw records. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-sharing-and-data-spaces">15.5</a> |
| Column-level security | A rule that hides or masks columns for some users. | <a href="../chapters/ch16-data-security-architecture.md#sec-row-column-attribute-security">16.2</a> |
| Columnar storage | Storage that keeps values of one column together, which speeds scans. | <a href="../chapters/ch11-data-warehouses.md#sec-columnar-mpp">11.2</a> |
| Compaction (files) | Rewriting many small files or segments into fewer large ones. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-one-lakehouse-three-divisions">13.6</a> |
| Conceptual model | A model of business concepts and their relations, without technology. | <a href="../chapters/ch02-data-modeling.md#sec-conceptual-logical-physical">2.1</a> |
| Confidential computing | Processing data in hardware-protected memory that the operator cannot read. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-in-use-confidential-computing">17.4</a> |
| Consensus | A protocol by which a group of nodes agrees on one value despite failures. | <a href="../chapters/ch10-distributed-data-systems.md#sec-consistency-models-consensus">10.3</a> |
| Consistency model | The promise a system makes about what reads can observe. | <a href="../chapters/ch10-distributed-data-systems.md#sec-consistency-models-consensus">10.3</a> |
| Crypto-agility | The ability to change algorithms and keys in data systems without redesigning them. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-crypto-shredding-key-rotation">17.5</a> |
| Crypto-shredding | Making data unreadable by destroying the key that encrypts it. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-crypto-shredding-key-rotation">17.5</a> |
| Customer-managed key | A key controlled by the customer in a key service, not by the provider alone. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| Cyber recovery | Recovery from an attack that may have reached production and backups, using isolated and immutable copies. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-immutable-backups-and-ransomware">18.3</a> |
| Data architecture | The structure of an enterprise’s data, its stores and flows, and the decisions behind them. | <a href="../chapters/ch01-data-architecture-foundations.md#sec-what-data-architecture-decides">1.1</a> |
| Data contract | An agreement on schema, meaning and guarantees between a producer and its consumers. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-product-architecture">15.3</a> |
| Data estate | All data stores, platforms and copies of an enterprise. | <a href="../chapters/ch01-data-architecture-foundations.md#sec-views-and-documentation">1.4</a> |
| Data fabric | An architecture that connects data across stores through metadata, virtualization and automation. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-fabric">15.2</a> |
| Data lake | Storage of raw and prepared files in open formats for many uses. | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lake-idea">12.1</a> |
| Data Masking | Replacing values with altered values so that the original cannot be seen. | <a href="../chapters/ch16-data-security-architecture.md#sec-masking-and-tokenization-services">16.3</a> |
| Data mesh | An approach in which domains own and publish data as products on a shared platform. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-architecture">15.1</a> |
| Data observability | Monitoring of freshness, volume, schema, distribution and lineage of data sets. | <a href="../chapters/ch22-data-operations-observability.md#sec-data-observability">22.1</a> |
| Data product | A data set with an owner, a contract, guarantees and consumers. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-product-architecture">15.3</a> |
| Data space | A federation for sharing data between organizations under common rules, identities and usage policies. | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-sharing-and-data-spaces">15.5</a> |
| Data swamp | A lake whose data nobody can find, trust or delete. | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-lakes-became-swamps">12.4</a> |
| Data vault | An integration model of hubs, links and satellites that keeps history. | <a href="../chapters/ch02-data-modeling.md#sec-data-vault-integration-models">2.4</a> |
| Data warehouse | A store organized for analysis, with integrated, historized and modeled data. | <a href="../chapters/ch11-data-warehouses.md#sec-warehouse-architecture">11.1</a> |
| Dimensional model | A model of facts at a grain with dimensions that describe them. | <a href="../chapters/ch02-data-modeling.md#sec-dimensional-modeling">2.3</a> |
| Disaster recovery | Restoring service after the loss of a site, region or system. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-disaster-recovery-patterns">18.5</a> |
| Distributed SQL | Relational databases that spread data over nodes with consensus and keep SQL transactions. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-distributed-sql-newsql">5.4</a> |
| Document database | A store of self-contained records, usually JSON, addressed by key and queried by fields. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-document-databases">6.2</a> |
| Early binding (permissions) | Copying access rights into an index at indexing time. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-permission-aware-retrieval">21.3</a> |
| Embedding | A vector of numbers that represents the meaning of a text, image or record. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vectors-and-similarity">9.1</a> |
| Embedding pipeline | The pipeline that chunks content, computes embeddings and writes them to a vector index with metadata. | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-embedding-pipelines">20.3</a> |
| Encryption at rest | Encryption of stored data on disks, files or objects. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-at-rest-layer-by-layer">17.1</a> |
| Envelope encryption | Encrypting data with a data key and the data key with a key-encryption key. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| Erasure coding | Storing data as fragments plus parity so that lost fragments can be rebuilt. | <a href="../chapters/ch04-storage-architecture.md#sec-distributed-file-systems-hdfs">4.4</a> |
| Error budget | The amount of failure that a service level objective allows in a period. | <a href="../chapters/ch22-data-operations-observability.md#sec-service-levels-for-data">22.4</a> |
| Eventual consistency | A promise that replicas converge if writes stop, with no bound on when. | <a href="../chapters/ch10-distributed-data-systems.md#sec-replication">10.1</a> |
| External key management | Keeping keys in a key manager outside the provider, which the data service calls for each use. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| Feature store | A store of features with an offline part for training and an online part for serving. | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-feature-stores">20.1</a> |
| Fencing | Preventing an old leader or isolated node from writing after another has taken over. | <a href="../chapters/ch10-distributed-data-systems.md#sec-consistency-models-consensus">10.3</a> |
| File storage | Storage presented as shared folders and files over a network protocol. | <a href="../chapters/ch04-storage-architecture.md#sec-block-file-object-storage">4.1</a> |
| FinOps | The practice of managing cloud cost together by engineering, finance and business. | <a href="../chapters/ch19-performance-scale-cost.md#sec-cost-governance-data-platforms">19.5</a> |
| FOCUS | A common format for cloud cost and usage data, published by the FinOps Foundation. | <a href="../chapters/ch19-performance-scale-cost.md#sec-cost-governance-data-platforms">19.5</a> |
| Graph database | A store of nodes and edges optimized for traversing relationships. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-property-graphs-rdf">7.1</a> |
| GraphRAG | Retrieval that uses a graph of entities and relations, often built from documents, to answer questions. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-knowledge-graphs-graph-based-retrieval">21.5</a> |
| Hadoop | An ecosystem of distributed storage and processing, built around HDFS and YARN. | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-hadoop-ecosystem">12.2</a> |
| HNSW | A graph-based index for approximate nearest neighbour search. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-index-algorithms">9.2</a> |
| Hybrid logical clock | A clock that combines physical time with a logical counter to order events across nodes. | <a href="../chapters/ch10-distributed-data-systems.md#sec-consistency-models-consensus">10.3</a> |
| Hybrid search | Combining keyword and vector ranking in one query. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-hybrid-search-filters">9.4</a> |
| Idempotency | The property that repeating an operation has the same effect as doing it once. | <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-transactions-sagas">10.4</a> |
| Immutable backup | A backup that cannot be changed or deleted before its retention ends. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-immutable-backups-and-ransomware">18.3</a> |
| In-memory database | A database that keeps its working data in memory for low latency. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-in-memory-databases-caches">8.5</a> |
| Indexer | A service that reads documents from storage, splits, enriches and indexes them. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-indexers-over-object-and-file-storage">21.1</a> |
| Inverted index | An index from words to the documents that contain them. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-search-engines-inverted-indexes">8.2</a> |
| IOPS | Input and output operations per second, a measure of storage performance. | <a href="../chapters/ch04-storage-architecture.md#sec-storage-performance">4.2</a> |
| Isolation level | The degree to which concurrent transactions see each other’s changes. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-inside-relational-engine">5.1</a> |
| Key escrow | Holding copies of keys, or the means to recover them, apart from production. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-crypto-shredding-key-rotation">17.5</a> |
| Key hierarchy | The structure of root, key-encryption and data keys with their owners. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| Key-value store | A store that reads and writes values by a unique key. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-stores">6.1</a> |
| Knowledge graph | A graph of entities and facts used for search, reasoning or retrieval. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-knowledge-graphs-graph-based-retrieval">21.5</a> |
| Lakehouse | A platform that adds table transactions and management to open files on object storage. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-architecture">13.1</a> |
| Late binding (permissions) | Checking access rights at query time against the source system. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-permission-aware-retrieval">21.3</a> |
| Ledger database | A store whose history is append-only and verifiable by cryptographic hashes. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-ledger-immutable-databases">8.3</a> |
| Lifecycle rule | A rule that moves or deletes objects by age or other conditions. | <a href="../chapters/ch04-storage-architecture.md#sec-storage-tiers-lifecycle">4.3</a> |
| Linearizability | A promise that operations appear to take effect at one moment, as on one copy. | <a href="../chapters/ch10-distributed-data-systems.md#sec-consistency-models-consensus">10.3</a> |
| Logical model | A model of entities, attributes and keys, independent of a product. | <a href="../chapters/ch02-data-modeling.md#sec-conceptual-logical-physical">2.1</a> |
| LSM tree | A storage structure that writes sequentially and merges sorted files in the background. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-wide-column-stores">6.3</a> |
| Massively parallel processing | Splitting a query over many nodes that each process part of the data. | <a href="../chapters/ch11-data-warehouses.md#sec-columnar-mpp">11.2</a> |
| Medallion layers | Raw, cleaned and curated layers of an analytical platform, also called bronze, silver and gold. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-architecture">13.1</a> |
| ML-KEM | The post-quantum key encapsulation standard FIPS 203. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-crypto-shredding-key-rotation">17.5</a> |
| Multi-model database | One engine that offers more than one data model. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-multi-model-databases">7.4</a> |
| MVCC | Multi-version concurrency control: readers see a snapshot while writers create new versions. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-inside-relational-engine">5.1</a> |
| Normalization (database) | Organizing tables so that each fact is stored once. | <a href="../chapters/ch02-data-modeling.md#sec-relational-modeling-normalization">2.2</a> |
| Object database | A store that keeps objects of a programming language with their references. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-object-oriented-databases">7.3</a> |
| Object lock | A storage setting that prevents changes or deletion of objects for a period. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-immutable-backups-and-ransomware">18.3</a> |
| Object storage | Storage of objects in buckets, addressed by key over HTTP. | <a href="../chapters/ch04-storage-architecture.md#sec-block-file-object-storage">4.1</a> |
| Open table format | A specification for table metadata over files, with snapshots and schema evolution. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-open-table-formats">13.2</a> |
| Outbox | A table written in the same transaction as business data, from which events are published. | <a href="../chapters/ch14-data-integration-streaming.md#sec-change-data-capture">14.2</a> |
| Partitioning | Dividing a table or data set into parts by a key. | <a href="../chapters/ch10-distributed-data-systems.md#sec-partitioning-sharding">10.2</a> |
| Permission-Aware Retrieval | Retrieval that returns only passages the asking user may read. | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-permission-aware-retrieval">21.3</a> |
| Physical model | A model of tables, indexes, partitions and storage for one engine. | <a href="../chapters/ch02-data-modeling.md#sec-conceptual-logical-physical">2.1</a> |
| Pilot light | A disaster recovery pattern with data replicated and minimal systems ready to scale up. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-disaster-recovery-patterns">18.5</a> |
| Point-in-time join | A join that uses the values known at the time of each event. | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-feature-stores">20.1</a> |
| Point-in-time restore | Restoring a database to a chosen moment from backups and logs. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-consistent-recovery-point-in-time">18.4</a> |
| Polyglot persistence | Using several kinds of store, each for the workload it fits. | <a href="../chapters/ch03-choosing-data-stores.md#sec-polyglot-persistence-cost">3.3</a> |
| Post-quantum cryptography (PQC) | Algorithms designed to resist attacks by quantum computers, for key exchange and signatures. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-crypto-shredding-key-rotation">17.5</a> |
| Property graph | A graph whose nodes and edges carry labels and properties. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-property-graphs-rdf">7.1</a> |
| Quantization | Compressing vectors by reducing the precision of their values. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-index-algorithms">9.2</a> |
| Query plan | The steps an engine chooses to execute a query. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-indexes-query-plans">5.2</a> |
| Quorum | The number of replicas that must answer for a read or write to succeed. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-tunable-consistency">6.5</a> |
| RDF | A model of data as subject, predicate and object triples. | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-property-graphs-rdf">7.1</a> |
| Read replica | A copy of a database that serves reads and follows the primary. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-scaling-relational-databases">5.3</a> |
| Recall | The share of truly relevant results that a search returns. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-index-algorithms">9.2</a> |
| Recovery point objective | The largest acceptable loss of data, measured in time. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-recovery-objectives-data-classes">18.1</a> |
| Recovery Tiers | A class of data sets with the same recovery objectives and tests. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-recovery-objectives-data-classes">18.1</a> |
| Recovery time objective | The longest acceptable time to restore service. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-recovery-objectives-data-classes">18.1</a> |
| Recovery vault | An isolated store of immutable backup copies, with separate identities and keys. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-immutable-backups-and-ransomware">18.3</a> |
| Replication | Keeping copies of data on several nodes or sites. | <a href="../chapters/ch10-distributed-data-systems.md#sec-replication">10.1</a> |
| Row-level security | A rule that shows each user only some rows of a table. | <a href="../chapters/ch16-data-security-architecture.md#sec-row-column-attribute-security">16.2</a> |
| Saga | A sequence of local transactions with compensating steps instead of one distributed transaction. | <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-transactions-sagas">10.4</a> |
| Schema evolution | Changing a schema while existing data and consumers keep working. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-open-table-formats">13.2</a> |
| Search engine | A store that indexes text for relevance-ranked search. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-search-engines-inverted-indexes">8.2</a> |
| Semantic layer | Shared definitions of measures and dimensions used by every tool. | <a href="../chapters/ch11-data-warehouses.md#sec-semantic-layers">11.4</a> |
| Service-level indicator | A measured quantity, such as freshness, used to judge a service level. | <a href="../chapters/ch22-data-operations-observability.md#sec-service-levels-for-data">22.4</a> |
| Service-level objective | A target value for a service level indicator over a period. | <a href="../chapters/ch22-data-operations-observability.md#sec-service-levels-for-data">22.4</a> |
| Sharding | Partitioning data across separate database servers. | <a href="../chapters/ch10-distributed-data-systems.md#sec-partitioning-sharding">10.2</a> |
| Small files problem | Slow queries and high costs caused by too many small files. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-one-lakehouse-three-divisions">13.6</a> |
| Snapshot | A point-in-time state of a volume, table or file system. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-types-and-topologies">18.2</a> |
| Split brain | A state in which two parts of a cluster both act as leader and accept conflicting writes. | <a href="../chapters/ch10-distributed-data-systems.md#sec-consistency-models-consensus">10.3</a> |
| Strangler migration | Replacing a system piece by piece behind a stable interface. | <a href="../chapters/ch23-evolving-data-architectures.md#sec-database-migration">23.1</a> |
| Stream processing | Continuous computation over events as they arrive. | <a href="../chapters/ch14-data-integration-streaming.md#sec-stream-processing-architecture">14.4</a> |
| Time travel | Querying a table as it was at an earlier snapshot. | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-open-table-formats">13.2</a> |
| Time-series database | A store optimized for timestamped measurements. | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-databases">8.1</a> |
| Tokenization | Replacing a value with a token, with the original held in a vault. | <a href="../chapters/ch16-data-security-architecture.md#sec-masking-and-tokenization-services">16.3</a> |
| Tombstone | A marker that records a deletion until replicas and compaction have processed it. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-wide-column-stores">6.3</a> |
| Training-serving skew | A difference between features at training and at prediction time. | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-feature-stores">20.1</a> |
| Trusted execution environment | A hardware-protected area of a processor where code and data are shielded from the host. | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-in-use-confidential-computing">17.4</a> |
| Vector Databases | A store whose main function is to index and search vectors. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-kinds-of-vector-stores">9.3</a> |
| Vector index | An index that finds vectors close to a query vector. | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-index-algorithms">9.2</a> |
| Virtualization (data) | Querying data where it lives through a layer that hides its location. | <a href="../chapters/ch14-data-integration-streaming.md#sec-virtualization-and-federation">14.5</a> |
| Warm standby | A disaster recovery pattern with a scaled-down but running copy of the system in another site. | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-disaster-recovery-patterns">18.5</a> |
| Wide-column store | A store of rows with many, varying columns, grouped by partition key. | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-wide-column-stores">6.3</a> |
| Working set | The part of the data that is used often enough to need memory. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-inside-relational-engine">5.1</a> |
| Write-ahead log | A log of changes written before the data pages, used for recovery and replication. | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-inside-relational-engine">5.1</a> |
| Zero-ETL | Replication between operational and analytical stores managed by the provider. | <a href="../chapters/ch23-evolving-data-architectures.md#sec-emerging-directions">23.5</a> |



<!-- /library -->

<a id="sec_h_2"></a>

## H.2 Acronyms

<!-- library:glossary acronyms -->

<a id="tbl-h-2"></a>



Table H.2: Acronyms

| Acronym | Meaning | See |
|:---|:---|:---|
| ACID | Atomicity, consistency, isolation, durability | <a href="../chapters/ch03-choosing-data-stores.md#sec-access-patterns-first">3.1</a> |
| ANN | Approximate nearest neighbour | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vectors-and-similarity">9.1</a> |
| CDC | Change data capture | <a href="../chapters/ch14-data-integration-streaming.md#sec-change-data-capture">14.2</a> |
| DR | Disaster recovery | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-disaster-recovery-patterns">18.5</a> |
| ELT | Extract, load, transform | <a href="../chapters/ch14-data-integration-streaming.md#sec-batch-integration-and-elt">14.1</a> |
| ETL | Extract, transform, load | <a href="../chapters/ch14-data-integration-streaming.md#sec-batch-integration-and-elt">14.1</a> |
| GQL | Graph Query Language | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-property-graphs-rdf">7.1</a> |
| HDFS | Hadoop Distributed File System | <a href="../chapters/ch04-storage-architecture.md#sec-distributed-file-systems-hdfs">4.4</a> |
| HSM | Hardware security module | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| HTAP | Hybrid transactional and analytical processing | <a href="../chapters/ch01-data-architecture-foundations.md#sec-operational-analytical-ai-workloads">1.2</a> |
| IOPS | Input and output operations per second | <a href="../chapters/ch04-storage-architecture.md#sec-storage-performance">4.2</a> |
| KEK | Key-encryption key | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| KMS | Key management service | <a href="../chapters/ch17-encryption-key-management-data.md#sec-customer-managed-keys-hsms">17.3</a> |
| MCP | Model Context Protocol | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-access-for-agents">20.4</a> |
| MPP | Massively parallel processing | <a href="../chapters/ch11-data-warehouses.md#sec-columnar-mpp">11.2</a> |
| MVCC | Multi-version concurrency control | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-inside-relational-engine">5.1</a> |
| NoSQL | Non-relational databases, “not only SQL” | <a href="../chapters/ch03-choosing-data-stores.md#sec-families-of-databases">3.2</a> |
| OLAP | Online analytical processing | <a href="../chapters/ch01-data-architecture-foundations.md#sec-operational-analytical-ai-workloads">1.2</a> |
| OLTP | Online transaction processing | <a href="../chapters/ch01-data-architecture-foundations.md#sec-operational-analytical-ai-workloads">1.2</a> |
| PITR | Point-in-time restore | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-consistent-recovery-point-in-time">18.4</a> |
| RAG | Retrieval-augmented generation | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-indexers-over-object-and-file-storage">21.1</a> |
| RPO | Recovery point objective | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-recovery-objectives-data-classes">18.1</a> |
| RTO | Recovery time objective | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-recovery-objectives-data-classes">18.1</a> |
| SLI | Service level indicator | <a href="../chapters/ch22-data-operations-observability.md#sec-service-levels-for-data">22.4</a> |
| SLO | Service level objective | <a href="../chapters/ch22-data-operations-observability.md#sec-service-levels-for-data">22.4</a> |
| SQL/PGQ | Property graph queries in SQL | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-property-graphs-rdf">7.1</a> |
| TEE | Trusted execution environment | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-in-use-confidential-computing">17.4</a> |
| TLS | Transport Layer Security | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-in-transit-data-platforms">17.2</a> |
| TTL | Time to live | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-stores">6.1</a> |
| WAL | Write-ahead log | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-inside-relational-engine">5.1</a> |



<!-- /library -->

---

← [Appendix G — Standards and Specifications](appendix-g-standards-and-specifications.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
