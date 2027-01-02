← [12. Data Lakes and the Hadoop Ecosystem](ch12-data-lakes-and-the-hadoop-ecosystem.md) · [Contents](../../README.md) · [14. Data Integration and Streaming](ch14-data-integration-streaming.md) →

<a id="sec-lakehouse-open-table-formats"></a>

# 13. Lakehouse and Open Table Formats

The warehouse gave analysts correct tables and fast queries, but it kept data in a closed engine. The lake gave everyone cheap storage and open files, but it lost transactions, schemas and trust. For a decade, many enterprises ran both and copied data between them. The lakehouse joins the two ideas. It keeps data in open files on object storage and adds a table layer that gives those files transactions, versions and schemas. Several engines can then read and write the same tables. This chapter describes the architecture of a lakehouse and the open table formats that make it work. It covers the catalogs that hold the tables together, the engines that run on them and the choice between a lakehouse and a warehouse. It closes with a retailer that replaced three analytical platforms with one.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You run a warehouse and a lake side by side and copy data between them every night.
> - Several engines, such as SQL, Spark and streaming, must work on the same data without copies.
> - You must choose an open table format or a catalog, and the choice will shape the platform for years.
> - Analytical storage costs are rising and most of the data is rarely read.
> - You must decide whether a new analytical platform should be a lakehouse or a warehouse.

> [!TIP]
>
> ### Key Takeaway
>
> A lakehouse stores tables as open files on object storage and adds transactions, versions and schemas through a table format and a catalog. Its value is one copy of the data for many engines. Its cost is operational work that a warehouse hides: compaction, expiry and catalog governance.

<a id="sec-lakehouse-architecture"></a>

## 13.1 Lakehouse Architecture

A lakehouse is not a product but a layered design. This section names the layers, shows how data moves through them and explains what the design promises and what it does not (<a href="#fig-13-1">Figure 13.1</a>).



<a id="fig-13-1"></a>

![A lakehouse separates storage, table format, catalog and engines](../../assets/diagrams/rendered/ch13-layers.png)

*Figure 13.1: A lakehouse separates storage, table format, catalog and engines*



<a id="sec_13_1_1"></a>

### 13.1.1 Lakehouse

**Definition.** A lakehouse is an analytical data architecture that keeps tables as open files on object storage. A table format and a catalog add warehouse features.

**Purpose.** It aims to give one copy of analytical data the reliability of a warehouse and the openness and cost of a lake.

**What it includes.** Object storage holds the data files, usually in an open columnar file format. A table format adds metadata files that record which data files form the table at each moment. A catalog maps table names to their current metadata and controls who may change them. Engines read the catalog, then read the files directly. Transactions, time travel, schema evolution and fine-grained updates come from the table format, not from the storage. The *Solutions Architecture Handbook* introduces the lakehouse among data platform options ([Section 9.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_2)); this chapter goes into its design.

**Why it is needed.** Without a table layer, a lake is a folder of files. Two jobs that write at once can corrupt a table. A reader can see half of a load. Nobody can tell which files belonged to last month’s report. The lakehouse closes these gaps without moving data into a closed engine.

<a id="sec_13_1_2"></a>

### 13.1.2 Separation of Storage and Compute

**Definition.** Separation of storage and compute keeps data in a storage service that is independent of the engines that process it.

**Purpose.** It lets each scale and be paid for on its own, and lets several engines share data.

**What it includes.** Storage grows with the data and is paid per terabyte and per request. Compute grows with the work and is paid per hour or per query. Engines can be started for a job and stopped after it. A nightly batch, a dashboard and a training job can each use their own cluster on the same tables. The price of separation is network transfer: every query reads data across the network, so caching and file layout matter more than in a closed engine.

**Why it is needed.** Coupled storage and compute force an enterprise to buy compute for its largest data set even when few queries run. A warehouse that holds five years of history on expensive nodes pays for that history every hour. Separation turns idle history into cheap storage.

<a id="sec_13_1_3"></a>

### 13.1.3 The Medallion Layers

**Definition.** The medallion layers organize lakehouse tables in three steps of refinement: raw, cleaned and conformed, and ready for consumption.

**Purpose.** They make the state of each table visible from its place and separate the work of loading, cleaning and modeling.

**What it includes.** The first layer, often called bronze, holds data as received, with load time and source. The second, silver, holds cleaned, typed and deduplicated tables, conformed to shared keys. The third, gold, holds models for consumption: dimensional models, aggregates and data products. The names vary. Some platforms add a landing zone before the first layer or a sandbox beside it. <a href="ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a> described zones in a data lake; the medallion layers are their successor in a table-based platform.

<a id="tbl-13-1"></a>



Table 13.1: The medallion layers

| Layer | Content | Typical users | Change rules |
|:---|:---|:---|:---|
| Raw (bronze) | Data as received, with source and load time | Data engineers | Append only; kept for replay |
| Cleaned (silver) | Typed, deduplicated, conformed keys | Engineers, data scientists | Rebuilt from raw when rules change |
| Consumption (gold) | Dimensional models, aggregates, products | Analysts, reports, applications | Versioned contracts, announced changes |



**Why it is needed.** Without layers, a dashboard reads a table that a load is still cleaning, and a data scientist trains on raw duplicates. The layers make maturity visible and let each layer have its own owner and quality rules.

<a id="sec_13_1_4"></a>

### 13.1.4 Lakehouse Workloads

**Definition.** Lakehouse workloads are the kinds of processing that run on lakehouse tables: batch transformation, interactive SQL, streaming, data science and AI.

**Purpose.** Naming them shows which engines the platform needs and where they conflict.

**What it includes.** Batch transformation rebuilds silver and gold tables, often each night or each hour. Interactive SQL serves analysts and reporting tools and needs low latency. Streaming writes small batches every few seconds or minutes. Data science reads large samples and writes features. AI workloads read documents and tables and produce embeddings, as <a href="ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a> describes. Each workload has its own pattern of reads and writes. Streaming writes create many small files; interactive SQL suffers from them.

**Why it is needed.** A lakehouse designed only for batch slows down when streaming arrives. A lakehouse designed only for SQL forces data scientists to copy data out. Naming the workloads early decides the file layout, the maintenance and the engines.

<a id="sec_13_1_5"></a>

### 13.1.5 What a Lakehouse Does Not Give

**Definition.** The limits of a lakehouse are the warehouse features it provides only partly or not at all.

**Purpose.** Knowing them prevents promises that the platform cannot keep.

**What it includes.** Concurrency is optimistic: two writers that change the same files conflict, and one must retry. Query latency depends on file layout and caching, and rarely reaches that of a tuned warehouse for small, frequent queries. Indexes are limited to statistics, partitions and optional secondary structures. Security is split: the catalog controls tables, but the files remain readable to anyone with storage access. Maintenance is the owner’s task: small files, old snapshots and orphan files grow until someone removes them.

**Why it is needed.** A platform sold as “a warehouse, only cheaper” disappoints when dashboards slow down and storage keeps growing. A platform sold with its limits gets the maintenance, the security design and the engine choices it needs.

**Example.** The retailer’s platform team wrote a one-page statement of what its lakehouse would and would not do. It promised one copy of tables, time travel for seven days and SQL latency under five seconds for the top dashboards. It did not promise sub-second queries for the web shop. Those stayed in an operational store, as <a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a> decided.

> [!WARNING]
>
> ### Common Pitfall
>
> The lakehouse as a lake with a new name. A team moves its files to object storage, calls the result a lakehouse and adds no table format, catalog or maintenance. Within a year it has a swamp again, as <a href="ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a> described. The table layer and its operation are the lakehouse; the storage alone is not.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to organize lakehouse tables.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Medallion layers with fixed names | One central platform team, many sources | Clear maturity; can become a rigid pipeline |
> | Layers per domain, shared naming rules | Domains own their data, as in <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> | Ownership close to data; needs shared standards |
> | Flat tables with tags for maturity | Small platform, few sources | Simple; maturity less visible |

<a id="sec-open-table-formats"></a>

## 13.2 Open Table Formats

An open table format is a specification for organizing data files and metadata so that engines can treat them as a table. This section describes how such formats work and what to compare when choosing one (<a href="#fig-13-2">Figure 13.2</a>).



<a id="fig-13-2"></a>

![A manifest-based open table format tracks snapshots through layers of metadata; log-based formats keep an ordered log of commits instead](../../assets/diagrams/rendered/ch13-tableformat.png)

*Figure 13.2: A manifest-based open table format tracks snapshots through layers of metadata; log-based formats keep an ordered log of commits instead*



<a id="sec_13_2_1"></a>

### 13.2.1 Open Table Format

**Definition.** An open table format is a published specification that defines how data files, metadata files and a commit protocol together represent a table.

**Purpose.** It lets several engines read and write the same table with transactions, without a shared server.

**What it includes.** Data files hold rows, usually in a columnar file format. Metadata files record the schema, the partition rules and the list of data files for each version of the table. A commit protocol decides how a writer publishes a new version atomically. Most formats use an atomic swap of a pointer, held by a catalog or by the storage. Readers always see one complete version. The specification is open, so engines from different vendors and projects can implement it.

**Why it is needed.** Before table formats, each engine had its own idea of a table on files. One engine listed directories; another kept a private database of partitions. Two engines could not safely write the same table. An open format turns the table into a shared contract.

<a id="sec_13_2_2"></a>

### 13.2.2 Snapshots, Time Travel and Rollback

**Definition.** A snapshot is a complete, immutable version of a table at the moment of a commit; time travel is reading a table as of an earlier snapshot.

**Purpose.** Snapshots give consistent reads, reproducible results and a way back from mistakes.

**What it includes.** Each commit creates a snapshot that lists the files of the table at that moment. Readers pin a snapshot and are not disturbed by later writes. Time travel queries name a snapshot or a timestamp. Rollback makes an earlier snapshot current again. Branches and tags, offered by some formats, give names to snapshots for audit or testing. Snapshots are kept until expiry removes them, together with files no longer referenced.

**Why it is needed.** Time travel answers questions that otherwise need a restore: “What did this table contain when the report ran?” A training set can be reproduced from its snapshot. Rollback undoes a faulty load in seconds. These features need expiry rules, because every snapshot keeps its files alive and costs storage.

<a id="sec_13_2_3"></a>

### 13.2.3 Row-Level Changes

**Definition.** Row-level changes are updates, deletes and merges of individual rows in a table stored as immutable files.

**Purpose.** They make the lakehouse fit for changing data, corrections and erasure.

**What it includes.** Files in object storage cannot be changed in place. Formats use two strategies. Copy-on-write rewrites every file that contains a changed row; reads stay fast, writes are heavy. Merge-on-read writes small delete files or deletion vectors that mark removed rows; writes are light, reads must apply the marks until compaction folds them in. Merges combine inserts, updates and deletes in one statement, which change data capture needs (<a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>).

<a id="tbl-13-2"></a>



Table 13.2: Copy-on-write and merge-on-read compared

| Strategy | Write cost | Read cost | Best for |
|:---|:---|:---|:---|
| Copy-on-write | High: rewrites whole files | Low | Few, large batch changes |
| Merge-on-read with delete files | Low | Higher until compaction | Frequent small changes, streaming |
| Deletion vectors (a form of merge-on-read) | Low | Slightly higher | Frequent deletes, erasure requests |



**Why it is needed.** Erasure requests make row-level deletes a legal need. A customer must be removed from every table, including tables of history. Without row-level changes, the team rewrites months of files by hand. With them, the delete is a statement, followed by compaction and expiry so that old files really disappear.

<a id="sec_13_2_4"></a>

### 13.2.4 Schema and Partition Evolution

**Definition.** Schema evolution changes the columns of a table without rewriting its data; partition evolution changes how a table is divided without rewriting old data.

**Purpose.** They let tables change with the business at low cost.

**What it includes.** Formats track columns by identifiers, not by names or positions. A column can be added, renamed, widened or dropped safely. Partition evolution keeps old files under the old scheme and writes new files under the new one; queries plan across both. Hidden partitioning derives partition values from columns, such as the day of a timestamp, so that queries need not name partition columns. Not all formats offer all of these. Rules for compatible changes still belong to contracts, as <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> describes.

**Why it is needed.** In older lakes, a renamed column broke readers, and a change of partitioning meant rewriting years of data. Teams avoided changes and kept wrong designs. Evolution turns these changes into routine work.

<a id="sec_13_2_5"></a>

### 13.2.5 Comparing Table Formats

**Definition.** Comparing table formats means assessing specifications and their implementations against the needs of the platform.

**Purpose.** It avoids choosing by fashion or by the preference of one engine.

**What it includes.** The main criteria are engine support for reads and writes, catalog support, row-level change strategies, partition evolution and streaming support. Governance of the project matters: who decides the specification and how open the process is. Interoperability layers can expose one format’s metadata in another format, so that engines that support only one can read the table. Such layers translate metadata, not data, and lag behind the newest features.

<a id="tbl-13-3"></a>



Table 13.3: Criteria for comparing table formats

| Criterion | Question to ask | Why it matters |
|:---|:---|:---|
| Engine support | Which engines read and write it, fully? | Prevents copies for unsupported engines |
| Catalog support | Which catalogs can commit to it? | Decides multi-engine writes |
| Row-level changes | Which strategies, and how mature? | Erasure, change capture, corrections |
| Governance | Who controls the specification? | Long-term openness |
| Interoperability | Can other formats read its metadata? | Exit and mixed estates |



<a id="tbl-13-4"></a>



Table 13.4: Market examples of open table and file formats (December 2026)

| Kind | Examples |
|:---|:---|
| Open table formats | <span data-product="apache-hudi">Apache Hudi</span>, <span data-product="apache-iceberg">Apache Iceberg</span>, <span data-product="apache-paimon">Apache Paimon</span>, <span data-product="delta-lake">Delta Lake</span> |
| Columnar file formats underneath | <span data-product="apache-orc">Apache ORC</span>, <span data-product="apache-parquet">Apache Parquet</span>, <span data-product="lance">Lance</span> |
| Metadata interoperability | <span data-product="apache-xtable">Apache XTable</span> (incubating), Delta Lake UniForm |



Examples, not recommendations; check the provider’s current documentation.

**Why it is needed.** The table format is the most durable decision in a lakehouse. Engines change every few years; the format of petabytes of files does not. A format with broad engine support keeps the platform open to engines that do not exist yet.

**Example.** The retailer compared formats against its three engine kinds. The decisive criterion was not speed but write support from all three, through one catalog. One format met it in full; a second met it through an interoperability layer that lagged by a release. The team chose the first and kept the second as a documented exit.

> [!WARNING]
>
> ### Common Pitfall
>
> Format chosen by benchmark. A team runs one query benchmark, picks the fastest format and discovers later that its streaming engine cannot write it. Benchmarks change with each release. Engine and catalog support decide whether the platform can stay with one copy of the data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the strategy for row-level changes in a table.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Copy-on-write | Daily batch loads, read-heavy tables | Fast reads; costly frequent updates |
> | Merge-on-read with scheduled compaction | Streaming or change capture into the table | Cheap writes; compaction must run |
> | Mixed: merge-on-read for hot partitions, rewrite later | Large tables with recent changes only | Balanced; more maintenance rules |

<a id="sec-catalogs-for-open-tables"></a>

## 13.3 Catalogs for Open Tables

The catalog is the point where a lakehouse becomes one platform rather than a pile of tables. This section describes what a catalog does for open tables and how to choose one (<a href="#fig-13-3">Figure 13.3</a>).



<a id="fig-13-3"></a>

![The catalog commits, names and protects tables for all engines](../../assets/diagrams/rendered/ch13-catalog.png)

*Figure 13.3: The catalog commits, names and protects tables for all engines*



<a id="sec_13_3_1"></a>

### 13.3.1 Table Catalog

**Definition.** A table catalog, also called a technical catalog, maps table names to their current metadata and coordinates commits from all writers.

**Purpose.** It gives the lakehouse one namespace and one source of truth for the current version of each table.

**What it includes.** The catalog holds namespaces, table names and a pointer to each table’s current metadata file. A writer commits by asking the catalog to swap the pointer from the version it read to the version it wrote. If another writer committed first, the swap fails and the writer retries. The catalog may also hold views, functions and models. Older lakes used a metastore inherited from the Hadoop ecosystem; open REST interfaces for catalogs now let engines from different vendors use the same catalog.

**Why it is needed.** Without one catalog, each engine keeps its own list of tables, and the lists drift. A table renamed in one engine still exists under its old name in another. Commits from two engines through two catalogs can overwrite each other.

<a id="sec_13_3_2"></a>

### 13.3.2 Catalog Protocols

**Definition.** A catalog protocol is the interface through which engines discover tables, read metadata and commit changes.

**Purpose.** It decides which engines can work with the catalog without custom code.

**What it includes.** Some protocols are tied to one table format; others serve several. An open REST protocol defines operations for namespaces, tables, commits and credentials. Engines that speak it can use any catalog that implements it. Proprietary protocols may offer more features but bind engines to one vendor. The catalog protocol is as important as the table format: an open format behind a closed catalog is only half open.

**Why it is needed.** Enterprises often discover that only one engine can write their open tables. Only that engine speaks the catalog’s protocol. The protocol, not the file format, then decides lock-in.

<a id="sec_13_3_3"></a>

### 13.3.3 Credential Vending and Access Control

**Definition.** Credential vending is the practice of a catalog issuing short-lived, narrowly scoped storage credentials to an engine for the tables it may access.

**Purpose.** It closes the gap between table permissions in the catalog and file permissions in storage.

**What it includes.** Without vending, each engine has a broad storage credential and can read every file, whatever the catalog allows. With vending, the engine asks the catalog for a table. The catalog checks the user’s rights and returns a credential valid for that table’s files for minutes. Row and column security still need an engine that enforces them, as <a href="ch16-data-security-architecture.md#sec-data-security-architecture">Chapter 16</a> describes. Direct storage access for people is then removed, except for break-glass roles.

<a id="tbl-13-5"></a>



Table 13.5: Access paths to lakehouse tables and what controls them

| Access path | What controls it | Risk |
|:---|:---|:---|
| Engine with broad storage role | Engine configuration only | Any engine user may read any file |
| Catalog grants plus broad storage role | Catalog, if all engines respect it | Bypass by direct file access |
| Catalog with credential vending | Catalog, per table and session | Depends on catalog availability |



**Why it is needed.** A table protected in the catalog but readable in storage is not protected. Audits regularly find analysts who read restricted files directly because their notebooks hold a broad role. Credential vending makes the catalog the real control point.

<a id="sec_13_3_4"></a>

### 13.3.4 Technical and Business Catalogs

**Definition.** A business catalog describes data for people: owners, definitions, classes, quality and lineage; a technical catalog serves engines.

**Purpose.** Separating the two roles clarifies what each must do well.

**What it includes.** The technical catalog must be fast, available and correct for commits. The business catalog must be searchable and rich in meaning. Some products combine both; many enterprises run one of each and synchronize metadata. The definitions and classes come from governance, as the *Data Governance Handbook*, [Chapter 6 (Classification and Sensitivity)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity) describes. Lineage comes from engines and pipelines, as the *Data Engineering Handbook*, [Chapter 14 (Metadata, Lineage and Catalog Engineering)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering) describes. The architect decides which catalog is authoritative for which field.

**Why it is needed.** When a business catalog is expected to coordinate commits, or a technical catalog to hold definitions, both are done poorly. A clear split avoids duplicate tags that disagree.

<a id="sec_13_3_5"></a>

### 13.3.5 Choosing and Operating a Catalog

**Definition.** Choosing a catalog means selecting the service that will hold the namespace and commits of the lakehouse; operating it means keeping it available, backed up and governed.

**Purpose.** The catalog becomes a critical dependency of every analytical workload.

**What it includes.** Criteria are protocol openness, format support, engine support, access control, credential vending, multi-region behavior and backup. The catalog’s own data is small but vital: losing it loses the pointers to every table’s current version. It needs backups, recovery tests and service levels like an operational database. Some catalogs are managed services of a cloud or a platform vendor; others are open source and self-hosted.

<a id="tbl-13-6"></a>



Table 13.6: Market examples of table catalogs (December 2026)

| Kind | Open source | Managed services |
|:---|:---|:---|
| Table catalogs | <span data-product="apache-gravitino">Apache Gravitino</span>, <span data-product="apache-polaris">Apache Polaris</span>, <span data-product="lakekeeper">Lakekeeper</span>, <span data-product="project-nessie">Project Nessie</span>, <span data-product="unity-catalog">Unity Catalog</span> (open source) | <span data-product="aws-glue">AWS Glue</span> Data Catalog, Databricks Unity Catalog, <span data-product="google-biglake">Google BigLake metastore</span>, <span data-product="snowflake">Snowflake</span> Open Catalog |
| Legacy metastore | <span data-product="apache-hive-metastore">Apache Hive Metastore</span> | Managed metastores of cloud data platforms |



Examples, not recommendations; check the provider’s current documentation.

**Why it is needed.** A lakehouse with an unavailable catalog cannot start a query. A lakehouse with a lost catalog must rebuild pointers from files, which takes days and may pick the wrong versions. The catalog deserves the care of the most critical database in the platform.

**Example.** The retailer chose a catalog with an open REST protocol and credential vending. It runs in two regions, with metadata backed up every hour and a restore tested each quarter. People lost direct access to the lakehouse buckets on the day the catalog went live.

> [!WARNING]
>
> ### Common Pitfall
>
> The forgotten catalog. A team protects petabytes of files with replication and backups but runs the catalog on a single small database without backup. When that database fails, every table is still there, and none can be found. Back up the catalog first; it is the smallest and most critical part.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how engines access lakehouse storage.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each engine with its own broad storage role | Prototype, single team | Fast to start; no real table security |
> | Catalog grants, broad roles kept for engines | Transition period | Some control; bypass remains possible |
> | Catalog with credential vending, no direct access | Production with restricted data | Strong control; catalog availability critical |

<a id="sec-engines-over-open-data"></a>

## 13.4 Engines over Open Data

The promise of open tables is that many engines can use them. This section describes the main kinds of engine, how they share tables and what keeps shared tables healthy (<a href="#fig-13-4">Figure 13.4</a>).



<a id="fig-13-4"></a>

![Several engines share tables, and maintenance keeps them healthy](../../assets/diagrams/rendered/ch13-engines.png)

*Figure 13.4: Several engines share tables, and maintenance keeps them healthy*



<a id="sec_13_4_1"></a>

### 13.4.1 Engine Kinds

**Definition.** Engine kinds are the families of processing software that read or write lakehouse tables: distributed batch engines, interactive SQL engines, stream processors and embedded engines.

**Purpose.** Knowing them helps match each workload to an engine instead of forcing one engine onto all.

**What it includes.** Distributed batch engines process terabytes in parallel and suit transformations and data science. Interactive SQL engines answer queries in seconds and serve reports. Stream processors write small batches continuously. Embedded engines run inside a laptop or an application and read tables directly for small analyses. Cloud warehouses increasingly read and write open tables as well. The *Data Engineering Handbook*, [Chapter 10 (Building on Open Table Formats)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats) describes how pipelines use these engines in code.

<a id="tbl-13-7"></a>



Table 13.7: Market examples of engines for open tables (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Distributed batch | <span data-product="apache-spark">Apache Spark</span> | <span data-product="amazon-emr">Amazon EMR</span>, <span data-product="databricks">Databricks</span>, <span data-product="google-cloud-dataproc">Google Cloud Managed Service for Apache Spark</span>, <span data-product="microsoft-fabric">Microsoft Fabric</span> |
| Interactive SQL | <span data-product="apache-doris">Apache Doris</span>, <span data-product="starrocks">StarRocks</span>, <span data-product="trino">Trino</span> | <span data-product="amazon-athena">Amazon Athena</span>, <span data-product="dremio">Dremio</span>, <span data-product="google-bigquery">Google BigQuery</span>, <span data-product="snowflake">Snowflake</span>, <span data-product="starburst">Starburst</span> |
| Streaming writers | <span data-product="apache-flink">Apache Flink</span>, Spark Structured Streaming | <span data-product="amazon-managed-service-for-apache-flink">Amazon Managed Service for Apache Flink</span>, <span data-product="confluent-cloud">Confluent Cloud</span> for Apache Flink |
| Embedded | <span data-product="apache-datafusion">Apache DataFusion</span>, <span data-product="duckdb">DuckDB</span> | <span data-product="motherduck">MotherDuck</span> |



Examples, not recommendations; check the provider’s current documentation.

**Why it is needed.** An enterprise with one engine on open tables has paid for openness without using it. An enterprise with ten engines has a support problem. The right number is usually two or three, chosen per workload.

<a id="sec_13_4_2"></a>

### 13.4.2 Concurrent Writers

**Definition.** Concurrent writers are two or more jobs or engines that commit to the same table in overlapping periods.

**Purpose.** Their design decides whether commits succeed or keep failing and retrying.

**What it includes.** Open tables use optimistic concurrency. Each writer reads a snapshot, writes new files and asks the catalog to commit. If another commit landed first, the writer checks whether the two changes conflict. Appends to different partitions rarely conflict. Two updates of the same files always do. Streaming writers commit often and can starve a batch job that needs minutes to finish. Designs separate writers by partition, schedule heavy rewrites outside streaming peaks or route all writes through one job.

**Why it is needed.** Conflicts appear only under load. A pipeline that worked in tests fails every night once streaming and compaction share the table. Writers are designed, like transactions in an operational database.

<a id="sec_13_4_3"></a>

### 13.4.3 Table Maintenance

**Definition.** Table maintenance is the set of recurring jobs that keep open tables fast and affordable: compaction, sorting, snapshot expiry and removal of orphan files.

**Purpose.** It replaces the housekeeping that a warehouse engine performs out of sight.

**What it includes.** Compaction merges small files into larger ones and folds delete files into data files. Sorting or clustering orders rows so that queries skip files. Snapshot expiry removes old versions and their unreferenced files after the retention period. Orphan file removal deletes files written by failed jobs. Manifest rewriting keeps metadata small. Each job has a schedule, an owner and a cost. Some catalogs and platforms run maintenance automatically; others leave it to the user.

<a id="tbl-13-8"></a>



Table 13.8: Table maintenance jobs

| Job | Problem it solves | Typical frequency | Owner |
|:---|:---|:---|:---|
| Compaction | Too many small files | Hourly to daily on streaming tables | Platform team |
| Sorting or clustering | Queries read too many files | Weekly or on change | Table owner with platform |
| Snapshot expiry | Storage grows with every version | Daily | Platform team, rules from governance |
| Orphan file removal | Files from failed writes | Weekly | Platform team |
| Manifest rewriting | Slow query planning | Weekly or on threshold | Platform team |



**Why it is needed.** Maintenance is invisible when it runs and painful when it does not. Snapshot expiry also has a legal side. Deleted personal data stays in old snapshots until they expire. Expiry rules must be shorter than the erasure deadline, as the *Data Governance Handbook*, [Chapter 10 (Privacy Governance)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch10-privacy-governance.md#sec-privacy-governance) requires.

<a id="sec_13_4_4"></a>

### 13.4.4 Performance on Open Tables

**Definition.** Performance on open tables is the speed of queries and writes as determined by file sizes, layout, statistics and caching.

**Purpose.** It decides whether the lakehouse can serve interactive users or only batch.

**What it includes.** Engines skip files using partition values and column statistics. Good layout puts rows that are queried together in the same files. Target file sizes, often between 128 megabytes and one gigabyte, balance parallelism against overhead. Caches on the compute nodes avoid repeated reads from object storage. Materialized aggregates serve the most frequent dashboard queries. <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> describes cost-aware tuning across the platform.

**Why it is needed.** A lakehouse that reads every file for every query is slow and expensive. Layout and statistics often bring speed-ups of ten to a hundred times, without new hardware.

<a id="sec_13_4_5"></a>

### 13.4.5 Interoperability in Practice

**Definition.** Interoperability in practice is the degree to which engines from different sources can read and write the same tables with full features.

**Purpose.** It tests the promise of openness against reality.

**What it includes.** Support differs by feature. One engine may read a format but not write it. Another may write but not support the newest delete files. Version mismatches create tables that older engines cannot read. Practical rules help. Pin format versions and test every engine against a reference set of tables. Upgrade engines before enabling new table features. Keep one engine as the reference writer for each table.

**Why it is needed.** Openness is a property of engines and versions, not of a file format alone. Without rules and tests, a table written by one engine can stop being readable by another overnight.

**Example.** The retailer kept a test suite of twelve reference tables with every feature it used. Each engine release ran against the suite before it reached production. In the first year, the suite stopped two upgrades that would have written tables the SQL engine could not read.

> [!WARNING]
>
> ### Common Pitfall
>
> Every engine writes everywhere. A platform lets each team write any table with any engine. Within months, tables carry features that half the engines cannot read, and conflicts break nightly jobs. Assign one reference writer per table, and let others read.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who runs table maintenance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Platform team, central schedules | Central platform, standard tables | Consistent; team must know every table’s use |
> | Table owners with platform tools | Domains own tables, as in data mesh | Fits use; some owners will neglect it |
> | Automatic maintenance by the platform service | Managed platform with that feature | Little effort; less control over cost and timing |

<a id="sec-lakehouse-or-warehouse"></a>

## 13.5 Lakehouse or Warehouse

The lakehouse did not make the warehouse obsolete. Warehouses adopted open tables, and lakehouses adopted warehouse features. This section compares the two and shows how to choose (<a href="#fig-13-5">Figure 13.5</a>).



<a id="fig-13-5"></a>

![The choice between lakehouse and warehouse depends on engines, skills and data](../../assets/diagrams/rendered/ch13-choice.png)

*Figure 13.5: The choice between lakehouse and warehouse depends on engines, skills and data*



<a id="sec_13_5_1"></a>

### 13.5.1 Converging Platforms

**Definition.** Converging platforms are warehouses that read and write open tables and lakehouses that offer warehouse features.

**Purpose.** Recognizing the convergence turns the choice from a war between camps into a question of fit.

**What it includes.** Cloud warehouses now read open table formats, and several write them. Lakehouse platforms offer SQL engines, caching, workload management and governance that once belonged to warehouses. The difference that remains is where the tables live and who owns the format. In a warehouse, tables usually live in the engine’s own storage. In a lakehouse, they live in the enterprise’s object storage in an open format.

**Why it is needed.** Enterprises still run selection processes that treat the two as opposites. They miss options in which one engine of each kind shares the same open tables.

<a id="sec_13_5_2"></a>

### 13.5.2 Criteria for the Choice

**Definition.** The criteria for the choice are the workloads, the need for several engines and the skills of the team. Volume, variety of data and the importance of exit complete them.

**Purpose.** They make the choice explicit and comparable.

**What it includes.** A warehouse fits when nearly all work is SQL, the team prefers a managed service and data is mostly structured. A lakehouse fits when several engines must share data, unstructured data matters, volumes are large or exit costs must stay low. Cost depends on the pattern of use more than on the label. A warehouse with open tables is a third option. It keeps data in an open format while the main engine is a warehouse.

<a id="tbl-13-9"></a>



Table 13.9: Criteria that point to a warehouse or a lakehouse

| Criterion | Points to a warehouse | Points to a lakehouse |
|:---|:---|:---|
| Workloads | SQL and reporting dominate | SQL plus Spark, streaming, AI |
| Engines | One engine is enough | Several engines must share tables |
| Team | Small, SQL skills, prefers managed | Platform skills, can run maintenance |
| Data | Structured, terabytes | Mixed, many terabytes to petabytes |
| Exit | Acceptable to stay with one vendor | Low exit cost required |



**Why it is needed.** Without criteria, the choice follows the loudest vendor or the last project. With criteria, it can be reviewed when workloads change.

<a id="sec_13_5_3"></a>

### 13.5.3 Hybrid Designs

**Definition.** Hybrid designs combine a warehouse and a lakehouse, or use a warehouse engine over open tables.

**Purpose.** They let enterprises keep strengths of both while avoiding two copies of everything.

**What it includes.** One pattern keeps raw and cleaned layers in open tables and serves gold models from a warehouse that reads them in place. Another keeps everything in open tables and adds a warehouse engine for heavy SQL users. A third keeps a legacy warehouse for finance reporting while new domains build on the lakehouse, with a planned end date. Each hybrid must say which tables are authoritative and which engine writes them.

**Why it is needed.** Hybrids without rules recreate the old problem: two platforms, nightly copies and two answers. Hybrids with one owner per table and one writer give choice without duplication.

<a id="sec_13_5_4"></a>

### 13.5.4 Migration Paths

**Definition.** Migration paths are the routes from existing warehouses and lakes to a lakehouse or a hybrid design.

**Purpose.** They let the enterprise move in steps without stopping reporting.

**What it includes.** Existing lake files can often be converted in place by writing table metadata over them. Warehouse tables are exported to open formats, then reports are moved in waves. Change data capture keeps old and new platforms in step during the move. <a href="ch11-data-warehouses.md#sec-data-warehouses">Chapter 11</a> described retiring a warehouse, and <a href="ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a> leaving Hadoop. <a href="ch23-evolving-data-architectures.md#sec-evolving-data-architectures">Chapter 23</a> describes migration of data stores in general.

**Why it is needed.** A migration planned as one switch weekend fails on the first report that nobody knew. A migration in waves, with both platforms in step, finds surprises one at a time.

<a id="sec_13_5_5"></a>

### 13.5.5 Exit and Lock-In

**Definition.** Exit is the ability to leave a platform with acceptable cost; lock-in is anything that raises that cost.

**Purpose.** Naming the sources of lock-in lets the architect reduce those that matter.

**What it includes.** Open files and an open table format reduce data lock-in. A proprietary catalog, proprietary security policies or engine-specific views raise it again. Pipelines written in one platform’s dialect, notebooks and scheduled jobs are often the larger cost of exit. The architect lists each source and records which are accepted. A small exit test helps: read one gold table with a second engine, from storage, without the main platform.

**Why it is needed.** Lock-in is rarely chosen; it accumulates through convenient features. A list kept with the decision record shows the real cost of exit before a contract renewal, not after it.

**Example.** The retailer’s exit test took one afternoon. A second SQL engine read three gold tables through the catalog and returned the same totals as the main engine. The test found one view written in a vendor dialect and one masking policy that the second engine ignored. Both went into the decision record as known lock-in.

> [!WARNING]
>
> ### Common Pitfall
>
> Open files, closed everything else. A team claims “no lock-in” because data sits in open files. Its catalog, security policies, views and pipelines all live in one vendor’s platform. Exit would still take a year. Count the whole platform, not only the files.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the shape of the analytical platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud warehouse with its own storage | SQL-only workloads, small team | Simple; higher exit cost, copies for other engines |
> | Lakehouse on open tables and an open catalog | Several engines, large and varied data | One copy, low exit cost; maintenance and skills needed |
> | Warehouse engine over open tables | SQL-heavy users, wish to keep data open | Familiar SQL; check write support and features |

<a id="sec-one-lakehouse-three-divisions"></a>

## 13.6 Worked Example — One Lakehouse for Three Divisions

**Context and constraints.** The reference retailer had three analytical platforms. The own stores used the on-premises warehouse that <a href="ch11-data-warehouses.md#sec-data-warehouses">Chapter 11</a> retired. The online division used the Hadoop cluster that <a href="ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a> drained. The marketplace business ran its own cloud warehouse. Each platform had its own copies of sales, products and customers. The direction approved by the chief data officer was one cloud lakehouse. The platform team of 14 had eleven months to move everything, while reporting continued. The retirement of the old warehouse (<a href="ch11-data-warehouses.md#sec-data-warehouses">Chapter 11</a>) started at the same time and ended three months later, after its read-only period. The old platforms held about 0.9 petabytes: Hadoop 370 terabytes, the two warehouses about 120 terabytes, and about 0.4 petabytes of extracts, staging areas and sandboxes. The migration would move about 0.3 petabytes: the used Hadoop data and both warehouses, with three copies of history merged into one. With new event streams for clicks, stock and sensors, the lakehouse would reach about 0.9 petabytes in two years.

**Alternatives considered.** The team compared three designs.

<a id="tbl-13-10"></a>



Table 13.10: Options considered for one lakehouse for three divisions

| Option | Strength | Weakness | Verdict |
|:---|:---|:---|:---|
| Extend the marketplace business’s cloud warehouse | Already running, familiar SQL | Second copy for Spark and streaming | Rejected |
| Lakehouse on open tables, one catalog | One copy for all engines, low exit cost | Maintenance and new skills | Chosen |
| Keep three platforms, federate queries | No migration | Three copies, slow joins | Rejected |



**Decision.** The team chose a lakehouse on object storage with one open table format and one catalog with an open REST protocol. Three engine kinds would share the tables: an interactive SQL engine, Spark for transformations and data science, and a streaming writer for available stock. The catalog vended credentials; nobody kept direct access to the buckets. Each table had one reference writer.

**Outcome.** About 4,600 tables were reviewed across the three platforms. About 2,400 were kept, merged or rebuilt; the others were duplicates or unused. All three divisions reported from the lakehouse after eleven months.

<a id="tbl-13-11"></a>



Table 13.11: The three divisions before and after the lakehouse

| Measure                         | Before         | After            |
|:--------------------------------|:---------------|:-----------------|
| Analytical platforms            | 3              | 1                |
| Copies of sales history         | 3              | 1                |
| Tables                          | About 4,600    | About 2,400      |
| Engines on shared tables        | 0              | 3 kinds          |
| Direct bucket access for people | About 90 roles | Break-glass only |





<a id="fig-13-6"></a>

![Three platforms became one lakehouse; the stock table slowed until maintenance ran. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch13-worked.png)

*Figure 13.6: Three platforms became one lakehouse; the stock table slowed until maintenance ran. Dashed arrows: the failure path*



**Costs and measures.** Migration took about 60 % of the platform team’s time for eleven months. Storage for analytical data fell, because three copies of history became one. The table maintenance jobs cost about 4 % of the lakehouse compute bill. The top 30 dashboards answered within five seconds, the target set in the platform statement (<a href="#fig-13-6">Figure 13.6</a>).

**Failure scenario.** Four months after go-live, the available stock dashboards slowed from three seconds to more than a minute. Nothing had changed in the queries. The SQL engine spent most of its time listing and opening files. The stock table had about 1.8 million files. The streaming writer committed every 30 seconds, and each commit added small files in every partition it touched. Compaction had been planned for the stock table, but the job had been configured for the batch tables only. Snapshot expiry had never run on the table either, so the metadata held months of snapshots.

The team scheduled compaction every hour for streaming tables and daily snapshot expiry with a seven-day retention. After the first runs, the table held about 9,000 files, and the dashboards returned in under three seconds. The platform added a monitor on the number of files and snapshots per table, with an alert at a threshold. Every new streaming table now gets maintenance at creation, not after the first complaint. The review noted one more finding: deleted customer rows had stayed in old snapshots for four months. The expiry rule now runs within the erasure deadline set by governance.

> [!NOTE]
>
> ### Review Checklist — Lakehouse and Open Table Formats
>
> - □ The lakehouse has a written statement of what it does and does not promise.
> - □ Tables are organized in layers or domains, with owners and change rules.
> - □ The table format was chosen for engine and catalog support, with a documented exit.
> - □ One catalog holds all tables, with an open protocol, backups and tested recovery.
> - □ Engines receive vended, short-lived credentials; people have no direct storage access.
> - □ Each table has one reference writer and a maintenance schedule.
> - □ Snapshot expiry is shorter than the erasure deadline set by governance.
> - □ Engine upgrades are tested against reference tables before production.
> - □ The choice between lakehouse and warehouse is recorded with criteria and accepted lock-in.

*Developed as a case:* [One lakehouse instead of three platforms](https://cesarcastrocuba.github.io/docforge-data-architecture/site/one-lakehouse/index.html).

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- A lakehouse keeps tables as open files and adds transactions and versions through a table format and a catalog.
- The table format is the most durable choice; choose it for engine and catalog support, not benchmarks.
- The catalog is the control point for names, commits and access, and needs the care of a critical database.
- Credential vending makes catalog permissions real by removing broad storage access.
- Maintenance is part of the design: compaction, snapshot expiry and orphan removal.
- Old snapshots keep deleted personal data until they expire.
- Warehouses and lakehouses are converging; choose by workloads, engines, skills and exit.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  Which warehouse features does a table format add to files on object storage, and which does it not give (<a href="#sec-lakehouse-architecture">Section 13.1</a>)?
2.  When would you choose merge-on-read rather than copy-on-write for a table (<a href="#sec-open-table-formats">Section 13.2</a>)?
3.  Why is a catalog without credential vending a weak control point (<a href="#sec-catalogs-for-open-tables">Section 13.3</a>)?
4.  How can concurrent writers starve a batch job, and how would you prevent it (<a href="#sec-engines-over-open-data">Section 13.4</a>)?
5.  What caused the slow stock dashboards in <a href="#sec-one-lakehouse-three-divisions">Section 13.6</a>, and which monitor would have warned earlier (<a href="#sec-one-lakehouse-three-divisions">Section 13.6</a>)?

<a id="sec_13_8"></a>

## 13.8 Further Reading

<!-- library:further-reading ch13 -->

- Armbrust, M., Ghodsi, A., Xin, R. and Zaharia, M. “Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics”. *CIDR*, 2021.
- Armbrust, M. et al. “Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores”. *Proceedings of the VLDB Endowment* 13(12), 2020.
- Shiran, T., Hughes, J. and Merced, A. *Apache Iceberg: The Definitive Guide*. O’Reilly, 2024.
- Lee, D., Wentling, T., Haines, S. and Babu, P. *Delta Lake: The Definitive Guide*. O’Reilly, 2024.
- Apache Iceberg. Table Spec and REST Catalog Specification. iceberg.apache.org.
- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 

<!-- /library -->

---

← [12. Data Lakes and the Hadoop Ecosystem](ch12-data-lakes-and-the-hadoop-ecosystem.md) · [Contents](../../README.md) · [14. Data Integration and Streaming](ch14-data-integration-streaming.md) →
