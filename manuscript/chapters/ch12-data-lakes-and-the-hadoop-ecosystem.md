← [11. Data Warehouses](ch11-data-warehouses.md) · [Contents](../../README.md) · [13. Lakehouse and Open Table Formats](ch13-lakehouse-open-table-formats.md) →

<a id="sec-data-lakes-hadoop"></a>

# 12. Data Lakes and the Hadoop Ecosystem

Around 2010, a new promise spread through enterprises: keep everything, in its raw form, on cheap disks, and decide later what it means. Hadoop made the promise affordable. Clusters of ordinary servers stored petabytes and processed them in parallel. The term “data lake” described the result. Some lakes became the foundation of analytics and machine learning. Many became swamps: vast, expensive, undocumented and full of personal data nobody could find. Today, Hadoop clusters are being retired, and lakes have moved to object storage under open table formats. Their lessons remain essential, because the same mistakes can be made on any platform. This chapter covers the idea of the lake, the Hadoop ecosystem, how lakes are organized, how they turn into swamps and how to leave Hadoop. It ends with the retailer draining its own swamp.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An enterprise runs a Hadoop cluster or a data lake and must decide its future.
> - Raw data from many sources must be kept for analysis or machine learning before its use is known.
> - A lake has grown to a size and cost that nobody can explain.
> - Personal data may be hidden in files nobody has catalogued.
> - Jobs written for Hadoop must move to a new platform.

> [!TIP]
>
> ### Key Takeaway
>
> A lake keeps raw data cheaply, but only metadata, ownership and lifecycle rules keep it useful. Organize it in zones, catalogue every data set and delete what nobody needs. Leave Hadoop by moving data to object storage and jobs to modern engines.

<a id="sec-data-lake-idea"></a>

## 12.1 The Data Lake Idea

The data lake started as a reaction to the rigid warehouse. This section explains its principles, its file formats and where it fits (<a href="#fig-12-1">Figure 12.1</a>).



<a id="fig-12-1"></a>

![A data lake stores raw files and applies structure when reading](../../assets/diagrams/rendered/ch12-lake.png)

*Figure 12.1: A data lake stores raw files and applies structure when reading*



<a id="sec_12_1_1"></a>

### 12.1.1 The Data Lake

**Definition.** A data lake is a store of raw and refined data in files, in their native or open formats. Many engines read it for analysis and processing.

**Purpose.** It keeps data whose use is not yet known, at low cost, for later analysis.

**What it includes.** James Dixon, then of Pentaho, coined the term in 2010, contrasting a lake of raw water with bottled water in a mart. Data arrives as files: database extracts, logs, events, documents, images. It is kept in full, often for years. Many engines read it: SQL engines, batch processing, machine learning. The lake does not require a model before loading. The *Solutions Architecture Handbook* introduces lakes among data platforms ([Section 9.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_2)).

**Why it is needed.** Warehouses kept only data that had a model and a use. Machine learning and exploration needed raw detail that warehouses had discarded. The lake kept it.

<a id="sec_12_1_2"></a>

### 12.1.2 Schema on Read

**Definition.** Schema on read applies structure to data when it is queried; schema on write enforces it when data is loaded.

**Purpose.** It lets data be loaded before its structure is agreed.

**What it includes.** Files are loaded as delivered. A table definition in a catalogue maps files to columns when a query runs. Different readers can apply different schemas to the same files. Loading is fast and never rejects data. The price is paid later: errors and inconsistencies surface at query time, in every query.

**Why it is needed.** Schema on read makes loading easy and use hard. A lake that applies it everywhere forces every analyst to clean the same data again. Refined zones with schemas on write recover the balance (<a href="#sec-zones-organization">Section 12.3</a>).

<a id="sec_12_1_3"></a>

### 12.1.3 File Formats for Lakes

**Definition.** File formats for lakes define how data is laid out in files: row formats such as CSV, JSON and Avro, and columnar formats such as Parquet and ORC.

**Purpose.** The format decides query speed, storage size and schema handling.

**What it includes.** CSV and JSON are readable and slow, with no types or with loose ones. Avro stores rows with a schema, suits streaming and evolves well. Parquet and ORC store columns with compression and statistics, and suit analytics. Parquet has become the common columnar format across engines. Open table formats add transactions and history over Parquet files (<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>).

<a id="tbl-12-1"></a>



Table 12.1: File formats for data lakes

| Format | Layout | Schema | Best for |
|:---|:---|:---|:---|
| CSV | Rows, text | None | Exchange with simple tools |
| JSON | Rows, nested text | Loose | Logs, events, documents |
| Avro | Rows, binary | Embedded, evolvable | Streaming, raw ingestion |
| Parquet | Columns, binary | Embedded, typed | Analytics across engines |
| ORC | Columns, binary | Embedded, typed | Analytics in Hive-based platforms |



**Why it is needed.** A lake of CSV files is cheap to fill and expensive to query: every query parses text and reads every column. Converting refined data to Parquet often cuts query cost by ten times or more.

<a id="sec_12_1_4"></a>

### 12.1.4 Metadata and the Catalogue

**Definition.** Lake metadata describes data sets: their location, schema, partitions, owner, classification and lineage; a catalogue stores and serves it.

**Purpose.** It turns a collection of files into a set of findable, usable data sets.

**What it includes.** Technical metadata: paths, formats, schemas, partitions, sizes. Business metadata: descriptions, owners, data classes. Operational metadata: when loaded, by which job, with which quality checks. The Hive metastore was the technical catalogue of Hadoop and is still used by many engines. Modern catalogues add governance and serve open table formats (<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>). The governance side of catalogues is in the *Data Governance Handbook*, [Chapter 5 (Inventory, Catalog and Metadata)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata).

**Why it is needed.** A lake without a catalogue is a disk full of folders. People find data by asking colleagues, copy it to be safe and never delete it. The catalogue is the lake’s index, and without it the lake decays.

<a id="sec_12_1_5"></a>

### 12.1.5 Lake and Warehouse

**Definition.** The lake and the warehouse are two approaches to analytical data: raw files read by many engines, and modeled tables served by one engine.

**Purpose.** The comparison shows why they were combined, first side by side and then in the lakehouse.

**What it includes.** Lakes are cheap, flexible and open to many engines, and weak in transactions, governance and performance for business intelligence. Warehouses are fast, governed and consistent, and more expensive and closed. Many enterprises ran both, copying refined data from the lake into the warehouse. The lakehouse combines the lake’s open storage with warehouse features (<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>).

<a id="tbl-12-2"></a>



Table 12.2: Data lake and data warehouse compared

| Aspect | Data lake | Data warehouse |
|:---|:---|:---|
| Data | Raw and refined, any format | Modeled, structured |
| Schema | On read | On write |
| Storage cost | Low, object or HDFS | Higher, managed |
| Engines | Many | Usually one |
| Strength | Flexibility, machine learning | Performance, governance, business intelligence |
| Typical weakness | Becomes a swamp | Rigid, slow to add sources |



**Why it is needed.** The debate between lake and warehouse produced the lakehouse. Knowing the strengths of each explains what the lakehouse keeps and what it must still provide.

**Example.** The retailer’s online division built its lake on Hadoop in the mid-2010s to analyse web clicks and train recommendation models. It loaded every click, search and product view as JSON, about 2 billion events a month. Data scientists valued the raw detail. Analysts gave up after a few weeks, because every query took 20 minutes and returned different counts depending on how JSON fields were parsed.

> [!WARNING]
>
> ### Common Pitfall
>
> Raw forever, refined never. A team loads everything raw and expects users to make sense of it. Each analyst writes their own parsing, gets a different answer and stops trusting the lake. Keep raw data, and also publish refined, typed and documented tables for common use.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the role of a lake beside a warehouse.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Lake for raw data, warehouse for modeled data | Strong existing warehouse, distinct users | Clear roles; two platforms and copies |
> | Lake as the single store, engines on top | Open formats and modern engines available | One copy; governance must be built in |
> | Warehouse only, no lake | Structured data, little raw or unstructured data | Simple; raw detail and machine learning data elsewhere |

<a id="sec-hadoop-ecosystem"></a>

## 12.2 The Hadoop Ecosystem

Hadoop was not one product but an ecosystem of projects around a file system and a processing model. This section describes its main parts and what replaced them (<a href="#fig-12-2">Figure 12.2</a>). HDFS, the distributed file system that stores each block three times across the nodes, is described in <a href="ch04-storage-architecture.md#sec-distributed-file-systems-hdfs">Section 4.4</a>.



<a id="fig-12-2"></a>

![The Hadoop ecosystem as layers, and what replaced each layer](../../assets/diagrams/rendered/ch12-hadoop.png)

*Figure 12.2: The Hadoop ecosystem as layers, and what replaced each layer*



<a id="sec_12_2_1"></a>

### 12.2.1 MapReduce

**Definition.** MapReduce is a programming model for processing large data sets in parallel. It maps input records to key-value pairs and reduces all values for each key.

**Purpose.** It made processing of very large data possible on clusters of ordinary servers.

**What it includes.** Jeffrey Dean and Sanjay Ghemawat described MapReduce at Google in 2004. A job reads input splits, runs a map function on each record, shuffles intermediate pairs by key and runs a reduce function per key. Failures are handled by rerunning tasks. Hadoop implemented the model in open source from 2006. Each job writes its results to disk, which makes chains of jobs slow.

**Why it is needed.** MapReduce showed that commodity clusters could process petabytes. Its disk-bound design was slow for interactive and iterative work, which led to its replacement by Spark and SQL engines. Many legacy jobs still use it.

<a id="sec_12_2_2"></a>

### 12.2.2 YARN and Cluster Resources

**Definition.** YARN, Yet Another Resource Negotiator, manages processors and memory across a Hadoop cluster and schedules applications on them.

**Purpose.** It lets several processing engines share one cluster.

**What it includes.** A resource manager allocates containers on nodes. Each application has a master that requests containers for its tasks. Queues divide capacity between teams. YARN allowed Spark, Hive, MapReduce and others to share HDFS data. On cloud platforms and container orchestration, YARN’s role is taken by other schedulers.

**Why it is needed.** YARN made the cluster a shared platform. It also made capacity planning a negotiation between teams, which often ended in an oversized cluster.

<a id="sec_12_2_3"></a>

### 12.2.3 Hive and SQL on Hadoop

**Definition.** Hive translates SQL queries into jobs over files in HDFS, using a metastore of table definitions.

**Purpose.** It let analysts query the lake with SQL instead of writing programs.

**What it includes.** Facebook developed Hive and open-sourced it in 2008; the design was published in 2009. Tables map to folders, partitions to subfolders. Queries were first compiled to MapReduce, later to faster engines. The Hive metastore became the standard catalogue for many engines. Other SQL engines for Hadoop followed, such as Impala, Presto and its fork Trino, which ran queries interactively.

**Why it is needed.** Hive’s metastore outlived its query engine. Many lakes still depend on it, and migrations must carry its definitions to a new catalogue.

<a id="sec_12_2_4"></a>

### 12.2.4 HBase

**Definition.** HBase is a wide-column store on HDFS, modeled on Bigtable.

**Purpose.** It gave Hadoop random reads and writes by key, which HDFS files cannot do.

**What it includes.** Tables of rows by key, with column families. Regions split tables across region servers. Writes go to a log and memory, then to files in HDFS. It served lookups, counters and serving data for applications built on the lake. <a href="ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">Chapter 6</a> describes the wide-column model.

**Why it is needed.** HBase clusters often hold serving data for applications that would break if the cluster were switched off. Finding them is part of any plan to leave Hadoop.

<a id="sec_12_2_5"></a>

### 12.2.5 Spark

**Definition.** Apache Spark is a distributed processing engine that keeps intermediate data in memory and offers SQL, streaming, machine learning and graph libraries.

**Purpose.** It replaced MapReduce for most batch processing and became the common engine of lakes and lakehouses.

**What it includes.** Matei Zaharia and colleagues at Berkeley described resilient distributed datasets in 2012. Spark plans a whole job as a graph of stages and keeps data in memory between them. Interfaces in SQL, Python, Scala and Java; the R interface is deprecated since Spark 4.0. Dataframes with an optimizer. Structured streaming for continuous processing. Spark runs on YARN, on container platforms and as a managed service. The *Data Engineering Handbook*, [Chapter 7 (Distributed Processing with Spark and Hadoop)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop) covers writing and tuning Spark jobs.

**Why it is needed.** Spark made lakes usable for interactive analysis and machine learning. Its flexibility also makes it easy to write expensive jobs. It remains the dominant engine for large-scale data processing.

<a id="sec_12_2_6"></a>

### 12.2.6 The Ecosystem Today

**Definition.** The Hadoop ecosystem today is a set of projects in different states: some active, some in maintenance, many replaced by cloud services.

**Purpose.** Knowing their state helps plan what to keep and what to replace.

**What it includes.** HDFS and YARN are maintained but rarely chosen for new platforms. MapReduce is legacy. Hive continues, with its metastore widely used. Spark and Flink are active and run well outside Hadoop. Commercial Hadoop distributions consolidated into one main vendor. Cloud providers offer managed Spark and Hadoop services. Many enterprises now run Spark on object storage without HDFS.

<a id="tbl-12-3"></a>



Table 12.3: Market examples of the Hadoop and Spark ecosystem (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source platforms and engines | <span data-product="apache-flink">Apache Flink</span>, <span data-product="apache-hadoop">Apache Hadoop</span>, <span data-product="apache-spark">Apache Spark</span> | Self-hosted; Spark and Flink run without Hadoop |
| Commercial Hadoop and lakehouse distributions | <span data-product="cloudera-data-platform">Cloudera Data Platform</span>, <span data-product="hpe-data-fabric">HPE Data Fabric</span> (formerly Ezmeral) | On-premises and cloud; support and governance tools |
| Managed Spark and Hadoop services | <span data-product="amazon-emr">Amazon EMR</span>, <span data-product="azure-hdinsight">Azure HDInsight</span>, <span data-product="google-cloud-dataproc">Google Cloud Managed Service for Apache Spark</span> | Clusters on demand, linked to object storage |
| Spark-based data platforms | <span data-product="databricks">Databricks</span>, <span data-product="microsoft-fabric">Microsoft Fabric</span> | Managed Spark with lakehouse and notebooks |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Enterprises often run Hadoop clusters on hardware approaching end of life, with skills leaving. The question is no longer whether to leave but how fast and in what order (<a href="#sec-leaving-hadoop">Section 12.5</a>).

**Example.** The retailer’s Hadoop cluster ran HDFS, YARN, Hive, Spark and a small HBase table that stored recommendations for the web shop. Nobody on the current team had installed the cluster. Its distribution was two major versions behind and would lose support within two years.

> [!WARNING]
>
> ### Common Pitfall
>
> Forgotten serving data. A team decommissions a Hadoop cluster after moving its analytical jobs. The next morning, the web shop shows no recommendations: an HBase table on the cluster served them. Inventory every reader of the cluster, not only its jobs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the processing engine for batch jobs moved from Hadoop.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | SQL engine on the lakehouse | Jobs are transformations expressible in SQL | Simplest, widest skills; some logic needs rewriting |
> | Spark on managed service | Complex logic, existing Spark code | Familiar; clusters and tuning to manage |
> | Keep MapReduce on a managed Hadoop service | Short remaining life, no time to rewrite | Least effort now; carries legacy forward |

<a id="sec-zones-organization"></a>

## 12.3 Zones and Organization

A lake needs structure to stay usable. This section describes zones, layouts, file sizes, catalogues and access control (<a href="#fig-12-3">Figure 12.3</a>).



<a id="fig-12-3"></a>

![Zones of a lake from raw to curated](../../assets/diagrams/rendered/ch12-zones.png)

*Figure 12.3: Zones of a lake from raw to curated*



<a id="sec_12_3_1"></a>

### 12.3.1 Zones

**Definition.** Zones divide a lake into areas with different rules for quality, access and retention.

**Purpose.** They separate raw data from data that people can trust.

**What it includes.** The raw zone holds data as delivered, never changed, with short or long retention by class. The cleaned zone holds typed, deduplicated and conformed data. The curated zone holds modeled data sets with owners, documentation and quality checks, ready for use. Sandboxes give analysts space for exploration, with automatic expiry. An archive zone holds cold data. Lakehouses call the first three bronze, silver and gold (<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>).

<a id="tbl-12-4"></a>



Table 12.4: Zones of a data lake

| Zone | Contents | Who writes | Who reads | Retention |
|:---|:---|:---|:---|:---|
| Raw | Data as delivered | Ingestion pipelines | Engineers | By class; often short |
| Cleaned | Typed, conformed | Platform pipelines | Engineers, data scientists | Medium |
| Curated | Modeled data sets with owners | Domain teams | Analysts, applications, models | By class |
| Sandbox | Experiments | Individuals | Their team | 30–90 days |
| Archive | Cold data | Lifecycle rules | On request | Legal retention |



**Why it is needed.** A lake without zones mixes experiments, raw files and trusted tables in one place. Users cannot tell which is which. Zones make trust visible in the path.

<a id="sec_12_3_2"></a>

### 12.3.2 Layout and Partitioning

**Definition.** Layout defines the folder and file structure of data sets; partitioning divides a data set into folders by values such as date.

**Purpose.** It makes data findable and lets engines read only the partitions a query needs.

**What it includes.** Paths by zone, domain, data set and partition, such as “curated/supply-chain/stock-daily/date=2026-03-01”. Partitions by date are the most common, sometimes with a second level such as country. Too many partitions create small files; too few make pruning useless. Open table formats manage partitions inside the table and can change them without rewriting paths (<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>).

**Why it is needed.** A data set partitioned by hour and country with 30 small files each produces millions of files a year. Listing alone becomes slow. Partition design balances pruning against file counts.

<a id="sec_12_3_3"></a>

### 12.3.3 File Sizes and Small Files

**Definition.** File size management keeps files large enough for efficient reading, typically between 128 megabytes and one gigabyte for columnar data.

**Purpose.** It avoids the small-files problem, which slows engines and raises costs.

**What it includes.** Streaming and frequent loads create many small files. Each file costs a request, a metadata entry and an open operation. Compaction jobs merge small files into large ones on a schedule. Open table formats include compaction procedures. Writers can buffer data to write fewer, larger files.

**Why it is needed.** A lake with 300 million small files spends more time listing and opening files than reading data. Compaction can cut query times by an order of magnitude.

<a id="sec_12_3_4"></a>

### 12.3.4 Access Control in Lakes

**Definition.** Access control in lakes decides who may read and write which data sets, folders, tables, columns and rows.

**Purpose.** It protects personal and confidential data in a store designed for openness.

**What it includes.** Storage-level permissions on buckets and folders: coarse and easy to bypass by copying. Table-level and column-level permissions enforced by a catalogue or a policy engine. Row filters and masking applied by engines. Hadoop used policy engines such as Apache Ranger. Modern catalogues enforce permissions for all engines that use them. <a href="ch16-data-security-architecture.md#sec-data-security-architecture">Chapter 16</a> covers data security in depth.

**Why it is needed.** Lakes were often opened to all data scientists “for exploration”. Personal data loaded raw was then readable by hundreds of people. Access control by data set and class is the first repair.

<a id="sec_12_3_5"></a>

### 12.3.5 Lifecycle in a Lake

**Definition.** Lifecycle in a lake moves data between zones and tiers and deletes it according to rules.

**Purpose.** It keeps the lake from growing without limit and enforces retention.

**What it includes.** Raw data retained by class: days for logs that were refined, years for data that cannot be reproduced. Sandbox data expires automatically. Old partitions move to cold tiers. Deletion requests for personal data must reach raw, cleaned and curated copies. Lifecycle rules in object storage implement much of this (<a href="ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a>). Retention periods come from governance.

**Why it is needed.** Lakes grow because deletion is nobody’s job. A lake with lifecycle rules stays at a size that matches its use.

<a id="sec_12_3_6"></a>

### 12.3.6 Ingestion Patterns for Lakes

**Definition.** Ingestion patterns define how data enters the lake: full extracts, incremental extracts, change data capture, streaming and file drops.

**Purpose.** They decide freshness, volume and how history is kept.

**What it includes.** Full extracts copy whole tables each time, simple and wasteful. Incremental extracts copy changed rows by timestamp or key. Change data capture streams each change from database logs (<a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>). Streaming ingests events continuously. File drops receive files from partners. Each pattern writes to the raw zone with metadata: source, time, job and checks.

**Why it is needed.** Full extracts of large tables every night fill the lake with near-identical copies. Incremental or change-based ingestion reduces volume and keeps history correctly.

**Example.** The retailer’s Hadoop lake had no zones. Raw JSON clicks, cleaned tables built by three different teams and personal sandboxes shared one folder tree. A path called “final” contained four versions of the customer table, named final, final2, final_new and final_use_this. Nobody knew which one the recommendation model read.

> [!WARNING]
>
> ### Common Pitfall
>
> Sandboxes that never expire. Analysts create copies of large tables in their sandboxes for an experiment. The experiments end; the copies stay, with personal data, for years. Give sandboxes a default expiry and require a reason to extend it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strictly the curated zone is governed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open to anyone who builds data sets | Small team, early stage | Fast; quality and duplication suffer |
> | Domain-owned data sets with documentation and checks | Most lakes | Trustworthy; needs owners in domains |
> | Central team curates everything | Few domains, central data team | Consistent; becomes a bottleneck |

<a id="sec-lakes-became-swamps"></a>

## 12.4 Lakes that Became Swamps

Many lakes decayed into swamps. This section describes the symptoms, the causes and how to recover (<a href="#fig-12-4">Figure 12.4</a>).



<a id="fig-12-4"></a>

![How a lake becomes a swamp, with the retailer’s example](../../assets/diagrams/rendered/ch12-swamp.png)

*Figure 12.4: How a lake becomes a swamp, with the retailer’s example*



<a id="sec_12_4_1"></a>

### 12.4.1 Symptoms of a Swamp

**Definition.** A data swamp is a lake whose data cannot be found, trusted or governed, so that its cost exceeds its use.

**Purpose.** Recognizing the symptoms early allows recovery before the lake is abandoned.

**What it includes.** Users cannot find data without asking colleagues. Several copies of the same data set disagree. Nobody knows who owns most folders. Storage grows steadily while usage does not. Personal data is found in unexpected places. Queries return results nobody trusts. New projects build their own lake beside the old one.

**Why it is needed.** A swamp costs storage, compute and risk every month. Its worst cost is lost trust: once analysts believe the lake is wrong, they stop using even its good data.

<a id="sec_12_4_2"></a>

### 12.4.2 Causes of Swamps

**Definition.** The causes of swamps are the missing practices that let a lake decay.

**Purpose.** Naming them shows what a healthy lake needs.

**What it includes.** Loading without ownership: data sets arrive, and nobody answers for them. Loading without metadata: no schema, description or classification. No deletion: nothing ever leaves. Copies instead of shared data sets. No quality checks. Access too broad for anyone to restrict later. Technical teams building the lake without business domains involved.

**Why it is needed.** Each cause is a decision that was cheaper at the time. Together they make the lake unusable. Preventing them costs far less than recovering from them.

<a id="sec_12_4_3"></a>

### 12.4.3 Personal Data in Swamps

**Definition.** Personal data in swamps is personal data stored without being known, classified or protected.

**Purpose.** It is the most serious risk of a swamp, because it breaks privacy law silently.

**What it includes.** Raw extracts of customer tables loaded “just in case”. Logs with e-mail addresses and IP addresses. Free-text fields with names and health remarks. Sandboxes with copies of all of these. Erasure requests cannot be fulfilled for data nobody knows about. Scanning tools that detect personal data patterns find most of it. The *Data Governance Handbook*, [Chapter 6 (Classification and Sensitivity)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity) covers classification and discovery.

**Why it is needed.** A regulator asks where a customer’s data is. The answer “somewhere in the lake” is not acceptable. Discovery and classification are the first step of any recovery.

<a id="sec_12_4_4"></a>

### 12.4.4 Duplicates and Lost Lineage

**Definition.** Duplicates are copies of the same data in several places; lost lineage means nobody knows where data came from or which copy is current.

**Purpose.** They make every result questionable.

**What it includes.** Teams copy data rather than share it, to be safe from changes. Copies diverge as each team cleans differently. Jobs read copies of copies. Lineage, recorded by pipelines and catalogues, shows the path from source to result. Without it, a question about a number cannot be answered.

**Why it is needed.** When finance and marketing get different customer counts from the lake, both are probably reading different copies. Lineage shows which, and which one to retire.

<a id="sec_12_4_5"></a>

### 12.4.5 Recovering from a Swamp

**Definition.** Recovering from a swamp restores ownership, metadata, quality and lifecycle to a lake, or replaces it.

**Purpose.** It recovers value and reduces cost and risk.

**What it includes.** Inventory with usage: which data sets are read, by whom, how often. Discovery of personal data. Assignment of owners for used data sets. Deletion or archive of unused data after notice. Publication of curated data sets in a catalogue. New rules for loading: no data set without owner, schema and class. Often combined with a move to a new platform, which provides the occasion.

<a id="tbl-12-5"></a>



Table 12.5: Steps to recover a data swamp

| Step | Question | Output |
|:---|:---|:---|
| Usage analysis | What is read, by whom? | List of used and unused data sets |
| Personal data discovery | Where is personal data? | Classified data sets, risk list |
| Ownership | Who answers for each used data set? | Owners in domains |
| Cleanup | What can be deleted or archived? | Smaller lake, lower cost |
| Rules for the future | What must every new data set have? | Loading checklist enforced by pipelines |



**Why it is needed.** Recovery that only cleans up will decay again. Recovery that adds rules for loading, enforced by the platform, lasts.

<a id="sec_12_4_6"></a>

### 12.4.6 Preventing the Next Swamp

**Definition.** Preventing the next swamp builds the practices that stop decay into the platform itself.

**Purpose.** It keeps a new platform healthy when the attention of a migration fades.

**What it includes.** Pipelines refuse to create data sets without owner, schema and classification. Catalogues show usage, so unused data sets are visible. Lifecycle rules delete expired data. Sandboxes expire. Quality checks run on curated data sets. A quarterly review removes data sets unused for a year. These rules apply equally to lakehouses.

**Why it is needed.** A lakehouse with no rules becomes a swamp with better file formats. The rules, not the platform, prevent decay.

**Example.** The retailer’s data office ran a personal data scan over the Hadoop lake. It found customer e-mail addresses in 340 folders, including web logs, raw extracts and 61 personal sandboxes. Eleven folders held copies of a full customer extract from 2018, with addresses of people who had since asked for erasure. They had been deleted everywhere except in the lake.

> [!WARNING]
>
> ### Common Pitfall
>
> Migrating the swamp. A team moves the entire Hadoop lake to object storage, unchanged, to meet a hardware deadline. The swamp now costs less per terabyte and is just as unusable. Analyse usage and personal data before moving; move only what is used.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle data sets nobody claims.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Delete after notice | No legal retention applies, usage is zero | Smaller, cheaper lake; small risk of loss |
> | Archive to cold storage after notice | Uncertain value or retention | Low cost; still a store to govern |
> | Keep until someone decides | Risk of deletion feels too high | No effort now; swamp persists |

<a id="sec-leaving-hadoop"></a>

## 12.5 Leaving Hadoop

Most Hadoop clusters will be retired in the next few years. This section describes how to plan and carry out the move (<a href="#fig-12-5">Figure 12.5</a>).



<a id="fig-12-5"></a>

![Leaving Hadoop in five steps; the retailer’s run cost fell from about 610,000 to 240,000 euros a year](../../assets/diagrams/rendered/ch12-leave.png)

*Figure 12.5: Leaving Hadoop in five steps; the retailer’s run cost fell from about 610,000 to 240,000 euros a year*



<a id="sec_12_5_1"></a>

### 12.5.1 Reasons to Leave

**Definition.** The reasons to leave Hadoop are the costs and risks of keeping it compared with modern platforms.

**Purpose.** They justify the effort and set priorities.

**What it includes.** Hardware reaching end of life. Distribution versions losing support. Coupled storage and compute that forces oversized clusters. Skills that are scarce and leaving. Security patching of many components. Poor fit for interactive analysis and governance. Object storage and managed engines that cost less for the same work.

**Why it is needed.** A Hadoop cluster’s cost is visible in hardware and licences, and hidden in skills and risk. The case for leaving usually rests on both.

<a id="sec_12_5_2"></a>

### 12.5.2 Inventory of the Cluster

**Definition.** The inventory of a cluster lists its data sets, jobs, schedules, users, readers and dependencies.

**Purpose.** It ensures that nothing breaks when the cluster stops.

**What it includes.** Data sets with size, last access and owner. Jobs with schedule, inputs, outputs and language. Interactive users and their tools. Applications that read from or write to the cluster, including HBase clients and file exports. Security configuration: Kerberos principals, policies. Access logs over at least a full business cycle show what is really used.

**Why it is needed.** Every Hadoop decommissioning that failed missed something in the inventory: a nightly export, a model that read a table, a partner who pulled files. A full cycle of logs finds most of them.

<a id="sec_12_5_3"></a>

### 12.5.3 Target Architecture

**Definition.** The target architecture defines where data and jobs go after Hadoop.

**Purpose.** It sets the direction for every migration decision.

**What it includes.** Data in object storage in an open table format, catalogued (<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>). Batch jobs as SQL transformations or Spark on a managed service. Streaming jobs on a streaming platform and stream processor (<a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>). HBase serving data in a managed key-value or wide-column store. Security by the catalogue and identity of the new platform. Scheduling by a modern orchestrator. Hive metastore definitions move to a catalogue that serves open table formats, such as one implementing the Iceberg REST catalog specification (<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>).

**Why it is needed.** Without a target, each team migrates to its preferred tool, and the enterprise ends with five platforms instead of one. The target is decided before the first job moves.

<a id="sec_12_5_4"></a>

### 12.5.4 Moving the Data

**Definition.** Moving the data copies used data sets from HDFS to object storage, converts and compacts them, and verifies the result.

**Purpose.** It transfers the lake’s value without its waste.

**What it includes.** Copy with parallel tools that read HDFS and write object storage. Convert text and row formats to Parquet or an open table format. Compact small files. Verify by row counts, checksums and sample queries. Move in order of dependency and value. Unused data goes to archive or deletion, after notice and checks for retention.

**Why it is needed.** Moving 370 terabytes over a link of 10 gigabits per second takes three to four days at full speed. Real transfers take weeks. Moving only what is used shortens the project and the bill.

<a id="sec_12_5_5"></a>

### 12.5.5 Moving the Jobs

**Definition.** Moving the jobs rewrites or adapts processing code for the target engines.

**Purpose.** It keeps the outputs that users depend on.

**What it includes.** Hive queries often run on new SQL engines with small changes. Spark jobs need configuration changes for object storage and the new scheduler. MapReduce jobs are rewritten, usually in SQL or Spark. Jobs that renamed folders as a commit step need open table formats. Each migrated job runs in parallel with the old one, and outputs are compared before switching.

**Why it is needed.** Comparing outputs is the only way to know a migrated job is right. Differences reveal undocumented logic in the old jobs, which is usually where the real business rules were hidden.

<a id="sec_12_5_6"></a>

### 12.5.6 Decommissioning

**Definition.** Decommissioning freezes the cluster, archives what must be kept, removes access and switches it off.

**Purpose.** It ends costs and risks cleanly.

**What it includes.** Freeze writes and announce the date. Keep the cluster read-only for a period, so forgotten readers surface. Archive data and code that must be retained, in formats readable without Hadoop. Remove credentials and network access. Wipe disks according to a media sanitization standard. Record the decommissioning in the inventory.

**Why it is needed.** Clusters that are “switched off later” keep running for years, with costs and unpatched software. A date, a read-only period and a sanitization record close the chapter.

**Example.** The retailer’s architects estimated that the Hadoop cluster cost about 610,000 euros a year in hardware, support, data centre space and two dedicated administrators. A managed lakehouse for the same used workloads was estimated at about 240,000 euros. The decision to leave took one meeting. Planning took four months.

> [!WARNING]
>
> ### Common Pitfall
>
> Big-bang cut-over. A team moves all jobs in one weekend and switches the cluster off on Monday. Twelve outputs differ, two are missing and the cluster is gone. Run old and new jobs in parallel, compare outputs and keep the cluster read-only until the comparison is clean.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the pace of leaving a Hadoop cluster.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fast lift to managed Hadoop, then modernize | Hardware deadline very close | Meets the deadline; two migrations |
> | Migrate data set by data set to the target | Time allows a planned migration | One migration; parallel running needed |
> | Keep the cluster for legacy, build new elsewhere | Remaining life short, few users | Less work now; two platforms for years |

<a id="sec-draining-swamp"></a>

## 12.6 Worked Example — Draining a Swamp

**Context and constraints.** The retailer’s online division ran a Hadoop cluster from the mid-2010s: 46 nodes, about 1.1 petabytes raw with triple replication, holding about 370 terabytes of data. About 40 % of the data had not been read in 18 months. The distribution would lose support in two years, and the hardware was near the end of its life. The platform direction was one cloud lakehouse. The data office had found customer data in 340 folders, some of it data that should have been erased.

**Alternatives considered.** The team compared three plans.

<a id="tbl-12-6"></a>



Table 12.6: Options considered for draining the swamp

| Plan | Effort | Cost after move | Risk |
|:---|:---|:---|:---|
| Move everything to object storage | Moderate | High storage, swamp preserved | Personal data moved unchanged |
| Move used data, archive uncertain, delete unused | Higher | Lowest | Wrong deletions if usage analysis misses readers |
| Keep the cluster for three more years | Low | Highest | Support ends; skills leave |



**Decision.** Move used data, archive uncertain data, delete unused data. Usage was measured over 13 months of access logs. Owners were sought for every data set that had been read. Every data set without an owner and without reads got 60 days’ notice before archive or deletion. Personal data found in raw folders and sandboxes was deleted, unless a legal retention applied.

**Outcome.** The 370 terabytes were divided as follows.

<a id="tbl-12-7"></a>



Table 12.7: How the 370 terabytes were divided

| Category | Volume | Action | Target |
|:---|:---|:---|:---|
| Used, with owner | About 150 TB | Converted to open tables, compacted | Lakehouse curated and cleaned zones |
| Uncertain value or legal retention | About 70 TB | Compressed, catalogued | Archive tier of object storage |
| Unused, no owner, no retention | About 150 TB | Deleted after notice | — |
| Personal data in raw folders and sandboxes | Part of the above | Deleted or moved to protected zones | — |
| Jobs | 412 scheduled jobs | 160 migrated (109 to SQL, 51 to Spark), 252 retired | SQL and Spark on the lakehouse |





<a id="fig-12-6"></a>

![Draining the swamp: 370 TB by use, and the reads the logs did not show. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch12-drain.png)

*Figure 12.6: Draining the swamp: 370 TB by use, and the reads the logs did not show. Dashed arrows: the failure path*



**Costs and measures.** The project took seven months for a team of six. The data transfer took five weeks over a dedicated link. Of 412 jobs, 252 had no readers of their outputs and were retired. The cluster was frozen read-only for six weeks, then switched off. Its disks were sanitized and certified. Annual cost for the moved workloads fell from about 610,000 to about 240,000 euros, as estimated. Erasure requests could now be fulfilled for all lake data (<a href="#fig-12-6">Figure 12.6</a>).

**Failure scenario.** One week into the read-only period, the pricing team reported that its weekly competitor price analysis had failed. The freeze had blocked a partner’s weekly file push, so no new files arrived. The data set had been classified as unused, with no reads in 13 months, and scheduled for archive. It had been read, but through an access path the usage analysis ignored. The partner’s system had pushed competitor price files into a folder every week. The pricing team’s spreadsheet macro read them over a network share mounted from the cluster’s gateway node. The reads were logged under the gateway’s service account, which the usage analysis had filtered out as system traffic. Weekly writes by the partner were not counted as activity either.

The data set was still on the read-only cluster. It was copied to object storage within a day, and the partner’s delivery was redirected there. The team searched for other reads through the gateway and found two more, both in finance. The inventory method was corrected: all access paths to a platform are listed first, including gateways, file services and exports, and each path must provide logs before usage is judged. The read-only period of six weeks turned out to be the most valuable part of the plan. The failure surfaced while the data could still be read, so nothing was lost.

> [!NOTE]
>
> ### Review Checklist — Data Lakes and the Hadoop Ecosystem
>
> - □ Raw, cleaned and curated zones have rules for writers, readers and retention.
> - □ Every data set in the lake has an owner, a schema and a classification in the catalogue.
> - □ Columnar formats are used for refined data; small files are compacted.
> - □ Access is controlled by data set and class, not by open folders.
> - □ Sandboxes expire by default.
> - □ Personal data in raw zones and sandboxes is discovered and protected or deleted.
> - □ Usage analysis covers at least a full business cycle and all access paths.
> - □ Migrated jobs run in parallel with old ones until outputs match.
> - □ Unused data is archived or deleted after notice, with retention checked.
> - □ Decommissioning includes a read-only period, archives and media sanitization.

*Developed as a case:* [One lakehouse instead of three platforms](https://cesarcastrocuba.github.io/docforge-data-architecture/site/one-lakehouse/index.html).

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- A lake keeps raw data cheaply; metadata, owners and lifecycle keep it useful.
- Schema on read moves the cost of structure to every reader; publish refined tables.
- Hadoop made big data affordable; Spark and object storage have replaced most of it.
- Zones make trust visible: raw, cleaned, curated, sandbox, archive.
- Swamps come from loading without owners, metadata or deletion.
- Leave Hadoop by moving used data to open tables and jobs to modern engines.
- Measure usage over a full cycle and across every access path before deleting.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  Why does schema on read make loading easy and use hard (<a href="#sec-data-lake-idea">Section 12.1</a>)?
2.  Which Hadoop component’s catalogue outlived its query engine, and why does that matter in migrations (<a href="#sec-hadoop-ecosystem">Section 12.2</a>)?
3.  How do zones help users know which data to trust (<a href="#sec-zones-organization">Section 12.3</a>)?
4.  Why must recovery from a swamp include rules for loading, not only cleanup (<a href="#sec-lakes-became-swamps">Section 12.4</a>)?
5.  Why did the usage analysis miss the competitor price files, and how was the method corrected (<a href="#sec-draining-swamp">Section 12.6</a>)?

<a id="sec_12_8"></a>

## 12.8 Further Reading

<!-- library:further-reading ch12 -->

- Dean, J. and Ghemawat, S. “MapReduce: Simplified Data Processing on Large Clusters”. *OSDI*, 2004.
- Shvachko, K. et al. “The Hadoop Distributed File System”. *IEEE MSST*, 2010.
- Vavilapalli, V. K. et al. “Apache Hadoop YARN: Yet Another Resource Negotiator”. *SoCC*, 2013.
- Thusoo, A. et al. “Hive: A Warehousing Solution over a Map-Reduce Framework”. *PVLDB*, 2009.
- Zaharia, M. et al. “Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing”. *NSDI*, 2012.
- White, T. *Hadoop: The Definitive Guide*, 4th ed. O’Reilly, 2015.
- Hai, R., Geisler, S. and Quix, C. “Constance: An Intelligent Data Lake System”. *SIGMOD*, 2016.
- Nargesian, F. et al. “Data Lake Management: Challenges and Opportunities”. *PVLDB*, 2019.
- Apache Software Foundation. Apache Parquet format specification. parquet.apache.org.
- Gorelik, A. *The Enterprise Big Data Lake*. O’Reilly, 2019.

<!-- /library -->

---

← [11. Data Warehouses](ch11-data-warehouses.md) · [Contents](../../README.md) · [13. Lakehouse and Open Table Formats](ch13-lakehouse-open-table-formats.md) →
