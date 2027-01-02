← [13. Lakehouse and Open Table Formats](ch13-lakehouse-open-table-formats.md) · [Contents](../../README.md) · [15. Data Mesh, Fabric and Data Products](ch15-data-mesh-fabric-data-products.md) →

<a id="sec-data-integration-streaming"></a>

# 14. Data Integration and Streaming

Data rarely stays where it is created. Orders move from the web shop to the warehouse, stock levels from stores to the app, prices from the merchandising system to every channel. Each movement is a flow, and the flows of an enterprise outnumber its stores many times. For decades, most flows were nightly batch copies. Today many questions cannot wait for the night. Customers want to see real stock, fraud checks run during payment and dashboards are expected to be current. This chapter describes the architecture of data flows. It covers batch integration and its modern form, change data capture, event streaming platforms and stream processing. It ends with virtualization and federation, which query data without moving it. The chapter closes with a retailer that had to bring stock events from 220 stores to its channels within a minute.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You must move data between operational systems and analytical platforms and choose how.
> - A data set must be fresh within seconds or minutes, and nightly copies are too slow.
> - You plan to read changes from an operational database without changing its application.
> - You must choose or design an event streaming platform shared by many teams.
> - Teams ask to query several sources together without copying them.

> [!TIP]
>
> ### Key Takeaway
>
> Every data flow trades freshness, coupling and cost. Batch is simple and late; change data capture is fresh but tied to a database’s log; events decouple producers and consumers but need contracts. Choose per flow, and treat the streaming platform as a shared, critical service.

<a id="sec-batch-integration-and-elt"></a>

## 14.1 Batch Integration and ELT

Batch integration is the oldest and still the most common way to move data. This section describes its forms, the shift from transforming before loading to transforming after, and how to keep batch flows reliable (<a href="#fig-14-1">Figure 14.1</a>).



<a id="fig-14-1"></a>

![Batch flows extract, load and transform on a schedule](../../assets/diagrams/rendered/ch14-batch.png)

*Figure 14.1: Batch flows extract, load and transform on a schedule*



<a id="sec_14_1_1"></a>

### 14.1.1 Batch Integration

**Definition.** Batch integration moves sets of records from a source to a target at scheduled times or on demand.

**Purpose.** It moves large volumes simply and cheaply when the target can accept data that is hours old.

**What it includes.** A batch job extracts records, optionally transforms them and loads them into a target. It runs on a schedule, after an event such as the close of a business day, or on request. Inputs may be database queries, exported files or application interfaces. Outputs are tables in a warehouse or lakehouse, files for partners or loads into another application. The *Solutions Architecture Handbook* places batch among the integration styles ([Section 10.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch10-integration-architecture.md#sec_10_1)); this section covers its data side.

**Why it is needed.** Batch remains the right answer for much of the estate. Finance closes monthly, regulators ask for daily files and most reports are read once a day. Real-time flows cost more to run and to operate. Using them where batch suffices spends money and attention for no benefit.

<a id="sec_14_1_2"></a>

### 14.1.2 ETL and ELT

**Definition.** ETL extracts, transforms and then loads data; ELT extracts, loads raw data and then transforms it inside the target platform.

**Purpose.** The order decides where logic runs, where raw data is kept and who can change transformations.

**What it includes.** ETL transforms in a separate integration server before loading. It suited warehouses whose storage and compute were expensive. ELT loads raw data first and transforms with the platform’s own engines, usually in SQL models under version control. Raw data stays available for replay and new uses. ELT fits lakehouses and cloud warehouses with separate storage and compute. ETL still fits when data must be filtered or masked before it reaches the platform.

<a id="tbl-14-1"></a>



Table 14.1: ETL and ELT compared

| Aspect | ETL | ELT |
|:---|:---|:---|
| Where logic runs | Integration server | Target platform engines |
| Raw data kept | Often not | Yes, in a raw layer |
| Change of logic | Rerun extraction | Rebuild from raw |
| Typical tooling | Graphical integration tools | SQL models with version control |
| Fits when | Data must be reduced before loading | Platform can store and process raw data |



**Why it is needed.** The choice decides recovery from mistakes. With ELT, a wrong transformation is fixed and rebuilt from raw data. With ETL, the raw data may no longer exist, and the source must be read again, if it still holds the history.

<a id="sec_14_1_3"></a>

### 14.1.3 Full and Incremental Loads

**Definition.** A full load copies all records of a source each time; an incremental load copies only records created or changed since the last run.

**Purpose.** The choice balances simplicity against volume and load on the source.

**What it includes.** Full loads are simple and self-correcting: each run replaces the target. They become too slow and too heavy for large sources. Incremental loads use a watermark, such as a change timestamp or an increasing key. They miss deletes unless the source marks them, and they miss changes that do not update the timestamp. Periodic full reconciliation catches what incremental loads miss. Change data capture, in the next section, removes most of these weaknesses.

**Why it is needed.** A nightly full load of a 2-terabyte table reads the source for hours. An incremental load that misses deletes keeps customers who asked for erasure. Neither error shows in a successful job status.

<a id="sec_14_1_4"></a>

### 14.1.4 Orchestration and Dependencies

**Definition.** Orchestration schedules data jobs, runs them in the order of their dependencies and handles failures and retries.

**Purpose.** It turns hundreds of jobs into a reliable flow with visible state.

**What it includes.** An orchestrator holds a graph of jobs and their dependencies. It starts a job when its inputs are ready, retries failures and alerts owners. Time-based schedules are replaced, where possible, by data-aware triggers: a job runs when its input table has new data. Backfills rerun jobs for past periods. The *Data Engineering Handbook*, Chapters <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> (Orchestration and Workflows) and 11 (Data Testing and Quality Engineering) describes how pipelines are written and tested; the architecture decides how many orchestrators exist and who owns them.

<a id="tbl-14-2"></a>



Table 14.2: Market examples of ingestion, transformation and orchestration tools (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Ingestion connectors | <span data-product="airbyte">Airbyte</span> (connectors MIT, platform ELv2), <span data-product="dlt">dlt</span>, <span data-product="meltano">Meltano</span> | <span data-product="fivetran">Fivetran</span>, <span data-product="informatica-idmc">Informatica Intelligent Data Management Cloud</span> (Salesforce), <span data-product="matillion">Matillion</span>, <span data-product="qlik-talend-cloud">Qlik Talend Cloud</span> |
| Transformation in the platform | <span data-product="dbt">dbt Core</span>, <span data-product="sqlmesh">SQLMesh</span> | dbt platform (formerly dbt Cloud), <span data-product="google-cloud-dataform">Google Cloud Dataform</span> |
| Orchestration | <span data-product="apache-airflow">Apache Airflow</span>, <span data-product="dagster">Dagster</span>, <span data-product="prefect">Prefect</span> | <span data-product="amazon-mwaa">Amazon Managed Workflows for Apache Airflow</span>, <span data-product="astronomer">Astronomer</span>, <span data-product="azure-data-factory">Azure Data Factory</span>, <span data-product="google-cloud-composer">Google Cloud Composer</span> |



Examples, not recommendations; check the provider’s current documentation.

**Why it is needed.** Without orchestration, jobs run on fixed times and assume that their inputs are ready. When one input is late, downstream jobs run on old data and succeed. Dependencies made explicit stop the cascade at the first late input.

<a id="sec_14_1_5"></a>

### 14.1.5 Files and Partner Exchanges

**Definition.** File and partner exchanges move data as files between the enterprise and external parties or legacy systems.

**Purpose.** They remain the common format for suppliers, banks, authorities and systems that offer nothing else.

**What it includes.** Files arrive in landing zones on object storage or through managed file transfer. Each exchange has an agreed format, schedule, naming rule and acknowledgement. Arrivals are checked for completeness before loading: record counts, checksums and control totals. Outbound files are flows that leave the enterprise. They need an owner, a contract and a record in the flow view, as <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> showed.

**Example.** The retailer’s suppliers send about 900 price and product files a week. Each file now lands in a raw zone, is checked against a control total and is loaded only when complete. Before this rule, half-transferred files had twice loaded prices with missing rows.

**Why it is needed.** Files bypass most controls of databases and interfaces. A file with half its rows loads without error. A file sent to a partner leaves without an audit trail unless the flow is designed and recorded.

> [!WARNING]
>
> ### Common Pitfall
>
> Batch for everything, or streaming for everything. One team runs nightly copies even for stock and fraud. Another builds streaming pipelines for monthly finance reports. Both pay for a mismatch. Choose the flow per data set, from its required freshness.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide between ETL and ELT for a source.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | ELT: load raw, transform in the platform | Platform can hold raw data, logic changes often | Replay possible; raw data must be protected |
> | ETL: transform before loading | Data must be filtered or masked first | Less raw data in the platform; harder to rebuild |
> | ELT with masking at ingestion | Restricted columns, analytical needs on the rest | Raw kept without restricted values; masking rules must be right |

<a id="sec-change-data-capture"></a>

## 14.2 Change Data Capture

Change data capture reads the changes of a database as they happen and forwards them. This section describes how it works, what it costs the source and how to design flows around it (<a href="#fig-14-2">Figure 14.2</a>).



<a id="fig-14-2"></a>

![Change data capture reads the transaction log and forwards each change](../../assets/diagrams/rendered/ch14-cdc.png)

*Figure 14.2: Change data capture reads the transaction log and forwards each change*



<a id="sec_14_2_1"></a>

### 14.2.1 Change Data Capture

**Definition.** Change data capture, CDC, identifies changes made to data in a database and delivers them to other systems.

**Purpose.** It makes operational changes available within seconds, without changing the application or querying the tables.

**What it includes.** The preferred method reads the database’s transaction log, which already records every committed change. A connector reads the log, converts each change into an event and keeps its position. Older methods use triggers that write changes into tables, or queries that compare timestamps. Log-based capture sees deletes and every intermediate change and puts little load on the database. It depends on access to the log and on the log being retained long enough.

**Why it is needed.** Before CDC, freshness meant either frequent queries that loaded the source or changes to the application to publish events. CDC gives fresh data from systems that cannot be changed, such as packaged applications. Log-based capture also carries deletes, which lets erasures reach downstream copies (<a href="ch04-storage-architecture.md#sec-storage-tiers-lifecycle">Section 4.3</a>). The *Data Engineering Handbook*, [Chapter 5 (Ingestion)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch05-ingestion.md#sec-ingestion) builds the connectors.

<a id="sec_14_2_2"></a>

### 14.2.2 Snapshots and Streaming Changes

**Definition.** A CDC flow begins with a snapshot of the current tables. It continues with the stream of changes from the position where the snapshot ended.

**Purpose.** The two together give a target a complete and consistent copy.

**What it includes.** The snapshot reads existing rows, which for large tables takes hours. The connector must record the log position at the start, so that no change is lost between snapshot and stream. Incremental snapshot methods read tables in chunks while changes keep flowing. Re-snapshots are needed when a target is rebuilt or when a connector lost its position. Each re-snapshot loads the source again and must be planned.

**Why it is needed.** A CDC flow that starts without a consistent snapshot has gaps that no later change fills. A flow that loses its log position silently skips changes. Both produce targets that look complete and are not.

<a id="sec_14_2_3"></a>

### 14.2.3 Effects on the Source Database

**Definition.** The effects on the source are the load, storage and operational constraints that change data capture places on the database it reads.

**Purpose.** They decide whether the database owner can accept CDC and under which conditions.

**What it includes.** Log-based capture adds little query load but needs log retention. Some databases keep log segments until every reader has confirmed them. A stopped connector then makes the log grow until the disk fills. Others delete logs on schedule, and a slow connector loses its position. CDC also needs privileges, replication slots or settings that the database owner must grant. Schema changes in the source must be handled by the connector and announced to consumers.

<a id="tbl-14-3"></a>



Table 14.3: Risks of change data capture to the source database and their controls

| Risk | Cause | Control |
|:---|:---|:---|
| Disk fills on the source | Stopped reader holds log segments | Alert on log lag and size; maximum retention limit |
| Lost position | Logs deleted before the reader caught up | Retention longer than the longest outage; re-snapshot plan |
| Broken consumers | Source schema change | Schema registry, compatibility rules, announcement |
| Excess privilege | Connector account with broad rights | Dedicated account, read and replication rights only |



**Why it is needed.** CDC turns a database’s internal log into a public interface. If the database team does not know who reads it and what happens when a reader stops, CDC can harm the system it reads. <a href="#sec-stock-events-sixty-seconds">Section 14.6</a> shows how.

<a id="sec_14_2_4"></a>

### 14.2.4 Outbox and Application Events

**Definition.** The transactional outbox writes an event into a table in the same transaction as the business change; CDC or a relay then publishes it.

**Purpose.** It gives consumers designed events instead of raw table changes, with the same reliability.

**What it includes.** Raw table changes expose the internal schema of the application. Every column change can break consumers. With an outbox, the application writes an event that describes a business fact, such as “stock reserved”, in a stable format. A CDC connector reads only the outbox table and publishes its rows. The *Solutions Architecture Handbook* describes the outbox for integration ([Section 10.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch10-integration-architecture.md#sec_10_3)); for data flows, it is the preferred interface where the application can be changed.

**Why it is needed.** Consumers coupled to internal tables block every change of the source schema. An outbox separates the public contract from the private tables. It turns a technical copy into an interface.

<a id="sec_14_2_5"></a>

### 14.2.5 Designing CDC Flows

**Definition.** Designing a CDC flow means choosing source tables, capture method, delivery target, ordering, schema handling and recovery.

**Purpose.** It makes CDC a designed interface with an owner, not a side effect of a connector.

**What it includes.** Each flow names the source owner, the tables or outbox, the stream, the consumers and the contract. Ordering is kept per key, usually by partitioning streams by primary key. Deletes become explicit events or tombstones. Targets apply changes idempotently, so that a replay produces the same state. Monitoring covers lag from commit to delivery and log size at the source.

<a id="tbl-14-4"></a>



Table 14.4: Market examples of change data capture (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Log-based CDC connectors | <span data-product="debezium">Debezium</span>, <span data-product="flink-cdc">Flink CDC</span> | <span data-product="confluent-cloud">Confluent Cloud</span> connectors, <span data-product="oracle-goldengate">Oracle GoldenGate</span>, <span data-product="qlik-replicate">Qlik Replicate</span>, <span data-product="striim">Striim</span> |
| Cloud replication services | — | <span data-product="aws-database-migration-service">AWS Database Migration Service</span>, <span data-product="azure-data-factory">Azure Data Factory</span> change data capture, <span data-product="google-cloud-datastream">Google Cloud Datastream</span> |
| CDC within ingestion tools | <span data-product="airbyte">Airbyte</span> | <span data-product="fivetran">Fivetran</span> |



Examples, not recommendations; check the provider’s current documentation.

**Why it is needed.** An undesigned CDC flow often starts as a quick copy for one report. Soon five teams depend on it, nobody owns it and a schema change breaks all of them. Design gives it the contract that its users already assume.

**Example.** The retailer’s order database feeds the lakehouse, the search index and the customer service view through one CDC flow per table group. Each flow has the order team as source owner and the platform team as operator. Log size and lag are on the order team’s dashboard, because the risk lands on their database.

> [!WARNING]
>
> ### Common Pitfall
>
> CDC as a free lunch. A team adds a CDC connector to a production database without asking its owner. Months later, the connector stops during a holiday, the log grows and the database halts. CDC is an interface of the source; its owner must accept it, monitor it and know how to stop it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what a CDC flow publishes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Raw table changes | Packaged application, no control over code | Fast to start; consumers coupled to internal schema |
> | Outbox events | Application can be changed | Stable contract; work in the application |
> | Raw changes reshaped into events by a stream job | Many consumers, application cannot change | Stable contract; one more job to run |

<a id="sec-event-streaming-platforms"></a>

## 14.3 Event Streaming Platforms

An event streaming platform stores streams of events durably and lets many consumers read them at their own pace. This section describes its architecture and the decisions that make it a reliable shared service (<a href="#fig-14-3">Figure 14.3</a>).



<a id="fig-14-3"></a>

![An event streaming platform keeps partitioned logs that many consumers read](../../assets/diagrams/rendered/ch14-streaming.png)

*Figure 14.3: An event streaming platform keeps partitioned logs that many consumers read*



<a id="sec_14_3_1"></a>

### 14.3.1 Event Streaming Platform

**Definition.** An event streaming platform is a distributed system that stores ordered streams of events in partitioned, replicated logs and serves them to many consumers.

**Purpose.** It decouples producers from consumers in time and number and keeps a replayable history.

**What it includes.** Events are appended to topics. Each topic is split into partitions, and order is kept within a partition. Partitions are replicated across nodes and zones. Consumers read at their own pace and record their position. Many consumer groups can read the same topic independently. Retention keeps events for a period or, with compaction, keeps the latest event per key. The *Software Architecture Handbook* describes streams inside a system ([Section 14.4](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch14-messaging-events.md#sec-event-streams)); this section treats the platform shared by an enterprise.

**Why it is needed.** Point-to-point flows multiply: ten producers and ten consumers need up to a hundred connections. A streaming platform reduces this to twenty, and new consumers join without asking producers. Replay lets a new consumer start from history.

<a id="sec_14_3_2"></a>

### 14.3.2 Topics, Partitions and Keys

**Definition.** Topic design defines which events go into which topics, how topics are partitioned and which key decides the partition.

**Purpose.** It decides ordering, parallelism and the cost of later change.

**What it includes.** A topic usually holds one kind of event for one business entity, such as stock changes. The key, such as product and location, decides the partition and so the order. Events with the same key stay in order. The number of partitions limits the parallelism of consumers and is hard to change later without reordering. Hot keys, such as a product on promotion, can overload one partition. Topic names follow a convention with domain, entity and version.

<a id="tbl-14-5"></a>



Table 14.5: Decisions on topics, partitions and keys

| Decision | Typical choice | Consequence of a poor choice |
|:---|:---|:---|
| Topic scope | One entity and event kind | Mixed topics force consumers to filter |
| Key | Business identifier needing order | Wrong key breaks ordering guarantees |
| Partition count | Sized for peak consumer parallelism | Too few limit scale; too many cost overhead |
| Retention | Days for events, compaction for state | Too short prevents replay; too long costs storage |
| Naming | Domain, entity, version | Unclear ownership and duplicates |



**Why it is needed.** Topic design is the data model of the streaming platform. Like a table design, it is cheap to change on the first day and costly after many consumers depend on it.

<a id="sec_14_3_3"></a>

### 14.3.3 Retention, Compaction and Tiered Storage

**Definition.** Retention decides how long events are kept; compaction keeps only the latest event per key; tiered storage moves older segments to cheaper object storage.

**Purpose.** Together they decide whether the platform can replay history and what that costs.

**What it includes.** Short retention, such as seven days, suits notifications. Compacted topics act as a changelog of current state and let new consumers rebuild a table. Tiered storage keeps months of events at object storage prices while recent segments stay on fast disks. Long retention turns the platform into a store of record for events, which brings duties: erasure, access control and backup. Retention periods for personal data come from governance.

**Why it is needed.** A platform with seven days of retention cannot rebuild a lost lakehouse table from last month. A platform that keeps everything forever holds personal data longer than allowed. Retention is a design decision with legal and recovery consequences.

<a id="sec_14_3_4"></a>

### 14.3.4 Schemas and Contracts for Events

**Definition.** Event schemas define the structure of events; contracts add meaning, owners, quality expectations and rules for change.

**Purpose.** They let producers change without breaking consumers they do not know.

**What it includes.** A schema registry stores versions of each event schema and checks compatibility when a producer registers a new one. Rules such as backward compatibility let old consumers read new events. Contracts add semantics: what a field means, its units, its allowed values and the freshness promised. Breaking changes go to a new topic version, with a period in which both run. The *Software Architecture Handbook* covers schema evolution in depth ([Section 14.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch14-messaging-events.md#sec-event-schemas)).

**Why it is needed.** Without registered schemas, a renamed field reaches a dozen consumers at once. The failures appear as wrong numbers days later, not as errors. Contracts move the conflict to the moment of change, where it can be discussed.

<a id="sec_14_3_5"></a>

### 14.3.5 Operating a Shared Streaming Platform

**Definition.** Operating a shared streaming platform means running it as a product for many teams, with tenancy, quotas, security, service levels and recovery.

**Purpose.** The platform becomes a critical dependency once real-time data products rely on it.

**What it includes.** Tenancy separates teams by namespaces, access rules and quotas, so that one producer cannot exhaust the cluster. Access control grants rights per topic. Service levels cover availability and end-to-end latency. Multi-zone replication protects against node and zone loss; replication to a second region protects against regional loss, as <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> described. Upgrades, capacity and costs are planned like those of a database.

<a id="tbl-14-6"></a>



Table 14.6: Market examples of streaming platforms and schema registries (December 2026)

| Kind | Open source | Managed services |
|:---|:---|:---|
| Log-based streaming | <span data-product="apache-kafka">Apache Kafka</span>, <span data-product="apache-pulsar">Apache Pulsar</span> | <span data-product="amazon-kinesis">Amazon Kinesis Data Streams</span>, <span data-product="amazon-msk">Amazon MSK</span>, <span data-product="azure-event-hubs">Azure Event Hubs</span>, <span data-product="confluent-cloud">Confluent Cloud</span>, <span data-product="google-managed-kafka">Google Cloud Managed Service for Apache Kafka</span>, <span data-product="redpanda">Redpanda</span> Cloud |
| Schema registries | <span data-product="apicurio-registry">Apicurio Registry</span>, <span data-product="karapace">Karapace</span> | <span data-product="aws-glue">AWS Glue</span> Schema Registry, <span data-product="azure-schema-registry">Azure Schema Registry</span>, Confluent Cloud Schema Registry |



Examples, not recommendations; check the provider’s current documentation.

**Why it is needed.** A streaming platform run as a side project of one team becomes a single point of failure for many. Its operation needs the same care as the order database, because available stock and fraud checks depend on it.

**Example.** The retailer’s streaming platform runs in three zones in each of two regions, following the regional patterns of <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a>. It serves 46 teams through namespaces and quotas. The platform team publishes a monthly report of latency, capacity and the topics without an active owner.

> [!WARNING]
>
> ### Common Pitfall
>
> The streaming platform as a database. A team keeps all history in topics and queries them like tables. Consumers rebuild state for hours after each failure, and erasure requests cannot be honored. Use streams to move and process events, and tables to serve state.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to run the event streaming platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed service from a cloud or vendor | Small platform team, standard needs | Little operation; limits and costs set by provider |
> | Self-hosted open source on Kubernetes or VMs | Strong team, special needs, cost at scale | Control; operation and upgrades are yours |
> | Several clusters per domain | Strict isolation or regulatory separation | Isolation; more cost and cross-cluster flows |

<a id="sec-stream-processing-architecture"></a>

## 14.4 Stream Processing Architecture

Stream processing computes results from events as they arrive. This section describes its building blocks: time and windows, state, delivery guarantees, and the architectures that combine streaming and batch (<a href="#fig-14-4">Figure 14.4</a>).



<a id="fig-14-4"></a>

![Stream processing keeps state and computes results continuously](../../assets/diagrams/rendered/ch14-streamproc.png)

*Figure 14.4: Stream processing keeps state and computes results continuously*



<a id="sec_14_4_1"></a>

### 14.4.1 Stream Processing

**Definition.** Stream processing is the continuous computation of results from unbounded streams of events.

**Purpose.** It delivers results seconds after events occur, such as available stock, alerts or fraud scores.

**What it includes.** A stream job reads events, transforms, filters, joins and aggregates them, and writes results to tables, topics or alerts. It runs without end and keeps state between events: counts, windows, the latest value per key. It recovers from failure by restoring state from checkpoints and resuming input from the recorded position. Jobs can be written in general-purpose languages or in SQL dialects over streams.

**Why it is needed.** Some questions lose their value within minutes. A stock level shown an hour late sells items that are gone. Stream processing answers these questions without loading the operational systems with constant queries.

<a id="sec_14_4_2"></a>

### 14.4.2 Event Time, Windows and Late Data

**Definition.** Event time is when an event happened; processing time is when the job sees it; windows group events into periods for computation.

**Purpose.** Using event time gives correct results even when events arrive late or out of order.

**What it includes.** Store tills may send sales minutes late after a network outage. A job that uses processing time places those sales in the wrong period. Event-time processing uses timestamps in the events and watermarks that estimate how complete the input is. Windows may be fixed, sliding or based on sessions of activity. Late events beyond the watermark are dropped, sent to a side output or used to correct earlier results.

<a id="tbl-14-7"></a>



Table 14.7: Window kinds in stream processing

| Window kind | Groups events by | Example |
|:---|:---|:---|
| Tumbling | Fixed, non-overlapping periods | Sales per store per five minutes |
| Sliding | Fixed length, moving start | Card attempts in the last ten minutes |
| Session | Activity separated by gaps | Customer browsing session |
| Global with triggers | All events per key, emitted on rules | Current stock per product and location |



**Why it is needed.** A sales dashboard that drops late events shows a dip after each outage and a jump when the store reconnects. Analysts learn to distrust it. Event time and a rule for late data make the result stable.

<a id="sec_14_4_3"></a>

### 14.4.3 State and Exactly-Once Results

**Definition.** State is the data a stream job keeps between events; exactly-once results mean that each event affects the output once, even after failures and retries.

**Purpose.** They decide whether streaming results can be trusted for money and stock.

**What it includes.** State lives in local stores backed by checkpoints in durable storage. After a failure, the job restores the last checkpoint and replays input from the matching position. Exactly-once results need either transactional writes that commit output and position together or idempotent writes keyed so that a replay overwrites the same rows. Delivery to external systems that support neither is at least once, and consumers must deduplicate.

**Why it is needed.** A stock job that counts a sale twice after a restart shows less stock than exists, and sales are lost. A job that skips one oversells. For such data, the delivery guarantee is a business requirement.

<a id="sec_14_4_4"></a>

### 14.4.4 Lambda and Kappa Architectures

**Definition.** The lambda architecture runs a batch path and a streaming path side by side and merges their results; the kappa architecture uses one streaming path and replays the log for reprocessing.

**Purpose.** They answer how to combine fast results with complete and corrected ones.

**What it includes.** Lambda gives fast approximate results from the stream and complete results from nightly batch. It needs two implementations of the same logic, which drift apart. Kappa keeps one implementation and reprocesses by replaying the stream from the start into a new version. It needs long retention and engines that can replay fast. Lakehouse tables that accept streaming writes allow a third form: streams and batch jobs write the same tables, with one logic in a unified engine.

**Why it is needed.** Teams that build lambda architectures often find that the two paths give different numbers. The difference is then argued for months. One logic, whether streaming or unified, removes the second truth.

<a id="sec_14_4_5"></a>

### 14.4.5 Streaming into Tables and Serving

**Definition.** Streaming into tables writes stream results into lakehouse tables, operational databases or caches for serving.

**Purpose.** It connects stream processing with the stores that applications and analysts read.

**What it includes.** Results that applications need with low latency go to key-value stores or caches. Results for analysis go to lakehouse tables, with the small-file care described in Chapter 13. Materialized views in streaming databases keep query results current as events arrive. Each target has its own consistency, and readers must know whether they see the latest or a slightly older state.

<a id="tbl-14-8"></a>



Table 14.8: Market examples of stream processing and streaming databases (December 2026)

| Kind | Open source | Managed services |
|:---|:---|:---|
| Stream processing engines | <span data-product="apache-beam">Apache Beam</span>, <span data-product="apache-flink">Apache Flink</span>, <span data-product="apache-kafka-streams">Kafka Streams</span>, <span data-product="apache-spark">Spark Structured Streaming</span> | <span data-product="amazon-managed-service-for-apache-flink">Amazon Managed Service for Apache Flink</span>, <span data-product="azure-stream-analytics">Azure Stream Analytics</span>, <span data-product="confluent-cloud">Confluent Cloud</span> for Apache Flink, Google Cloud <span data-product="google-cloud-dataflow">Dataflow</span> |
| Streaming databases and incremental views | <span data-product="risingwave">RisingWave</span> | <span data-product="materialize">Materialize</span>, RisingWave Cloud |



Examples, not recommendations; check the provider’s current documentation.

**Why it is needed.** A stream job without a designed serving store pushes its results back into a topic. Every consumer then rebuilds the same state. One serving store per use keeps logic in one place.

**Example.** The retailer’s stock job writes current stock per product and location into two stores. A key-value store serves the channels, and a lakehouse table serves analysis. The key-value store serves the app within milliseconds. The lakehouse table is compacted every hour, after the lesson of <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Processing time for business facts. A team builds stock and sales dashboards on processing time because it is simpler. Every network outage at a store creates a false dip and spike. Business facts have event times; use them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to combine streaming and batch results.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Lambda: separate streaming and batch paths | Legacy batch exists, fast approximations suffice | Fast and complete; two logics drift apart |
> | Kappa: one streaming path, replay to reprocess | Long retention, replayable engines | One logic; replay must be planned |
> | Unified engine writing shared tables | Lakehouse accepts streaming writes | One logic and store; maintenance of tables needed |

<a id="sec-virtualization-and-federation"></a>

## 14.5 Virtualization and Federation

Not every question needs a copy. This section describes architectures that query data where it lives, when they help and where they fail (<a href="#fig-14-5">Figure 14.5</a>).



<a id="fig-14-5"></a>

![A federated engine queries several sources without copying them](../../assets/diagrams/rendered/ch14-federation.png)

*Figure 14.5: A federated engine queries several sources without copying them*



<a id="sec_14_5_1"></a>

### 14.5.1 Data Virtualization

**Definition.** Data virtualization presents data from several sources through one logical layer, with queries sent to the sources at run time.

**Purpose.** It gives users one view without building and running copies.

**What it includes.** A virtualization layer holds logical views over sources such as databases, lakehouse tables and application interfaces. Queries against a view are planned, split and pushed down to the sources where possible. Results are combined in the layer. Caches can hold frequent results. Security can be enforced centrally on the views. The layer does not store the data, so freshness equals that of the sources.

**Why it is needed.** Copies take time to build, cost storage and become stale. For questions that are asked rarely or that need the latest state, a query at run time is cheaper than a pipeline.

<a id="sec_14_5_2"></a>

### 14.5.2 Federated Query Engines

**Definition.** A federated query engine executes SQL across several data sources through connectors, joining their data in its own memory.

**Purpose.** It lets analysts combine sources with one language and one engine.

**What it includes.** Connectors translate queries for each source and pull data into the engine. Filters and aggregates are pushed down when the source supports them. Joins across sources happen in the engine and move data over the network. Federated engines are often the same engines that query lakehouse tables, as <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> described. Their performance depends on the slowest source and the volume moved.

<a id="tbl-14-9"></a>



Table 14.9: Market examples of federated query and data virtualization (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| Federated SQL engines | <span data-product="presto">Presto</span>, <span data-product="trino">Trino</span> | <span data-product="amazon-athena">Amazon Athena</span> federated query, <span data-product="dremio">Dremio</span>, <span data-product="google-bigquery">Google BigQuery</span> federated queries, <span data-product="starburst">Starburst</span> |
| Data virtualization platforms | — | <span data-product="denodo-platform">Denodo Platform</span>, <span data-product="ibm-data-virtualization">IBM Data Virtualization</span>, <span data-product="tibco-data-virtualization">TIBCO Data Virtualization</span> |



Examples, not recommendations; check the provider’s current documentation.

**Why it is needed.** Exploration often needs data that is not yet in the platform. A federated engine lets an analyst test a question before anyone builds a pipeline. If the question proves valuable, the data can be copied properly.

<a id="sec_14_5_3"></a>

### 14.5.3 Zero-Copy Sharing

**Definition.** Zero-copy sharing gives another team or organization read access to tables in place, without exporting them.

**Purpose.** It removes extract files and duplicate copies between platforms.

**What it includes.** Sharing protocols let a provider grant access to tables or views. The consumer queries them with its own engine and pays for its own compute. The provider can revoke access at any time. Open sharing protocols work across platforms; proprietary sharing works within one vendor’s platform. <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> describes sharing with partners and data spaces.

**Why it is needed.** Extract files sent to partners are copies that the enterprise no longer controls. Sharing in place keeps one copy, logs access and allows revocation.

<a id="sec_14_5_4"></a>

### 14.5.4 Limits of Querying in Place

**Definition.** The limits of querying in place are the conditions under which virtualization and federation perform poorly or harm sources.

**Purpose.** Knowing them keeps federation for the cases it suits.

**What it includes.** Every query reaches the sources. An analytical scan through a federated view lands on an operational database at noon, as <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> warned. Joins across large tables in different sources move gigabytes over the network. History is only as long as the source keeps it. Sources with rate limits, such as software as a service interfaces, throttle queries. Consistency across sources is not guaranteed: each source answers at a slightly different moment.

<a id="tbl-14-10"></a>



Table 14.10: When federation fits and when a copy fits

| Use | Federation fits | Copy fits |
|:---|:---|:---|
| Exploration of a new source | Yes | Not yet |
| Frequent heavy reports | No: loads sources | Yes |
| Latest operational state, low volume | Yes | Only with change capture |
| Long history | Only if sources keep it | Yes |
| Joins of large tables across sources | No: slow, costly | Yes |



**Why it is needed.** A federated layer used for everything becomes the slowest and most fragile component of the estate. Each source outage breaks every view that touches it.

<a id="sec_14_5_5"></a>

### 14.5.5 Choosing a Flow Style

**Definition.** Choosing a flow style means selecting, for each data set and use, between batch, change capture, events, federation and sharing.

**Purpose.** It makes freshness, coupling and cost explicit per flow, instead of following one habit.

**What it includes.** The required freshness is the first criterion: a day, an hour, a minute, a second. Then come the volume, the load the source can bear, the ability to change the source and the number of consumers. Each choice is recorded in the flow view of <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a>, with owner and contract.

<a id="tbl-14-11"></a>



Table 14.11: Choosing a flow style by need

| Need | Volume | Source can change | Suggested style |
|:---|:---|:---|:---|
| Daily reports | Any | Not needed | Batch, ELT |
| Minutes, many consumers | High | No | Change data capture into a stream |
| Seconds, business facts | Any | Yes | Outbox events into a stream |
| Rare questions, latest state | Low | Not needed | Federation |
| Partner access to tables | Any | Not needed | Zero-copy sharing |



**Example.** The retailer’s flow review classified 640 flows. About 70 % stayed batch. About 15 % moved to change data capture, mainly from the order and merchandising databases. About 10 % became events, including all stock and sales flows. The rest were federated views or shares with partners, which replaced 31 outbound extract files.

**Why it is needed.** An estate without a rule for flow styles ends up with each style used by habit. A short rule, applied per flow, keeps real-time flows for real-time needs.

> [!WARNING]
>
> ### Common Pitfall
>
> Federation as a shortcut to a platform. A team avoids building pipelines by putting a virtualization layer over every source. Within months, operational databases slow down at report time, and nobody can say why. Federation is for exploration and light use; heavy, repeated reads need copies.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a partner gets access to a data set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Scheduled extract file | Partner can only take files | Simple; uncontrolled copy, late data |
> | Zero-copy share of tables or views | Partner uses a compatible platform or protocol | One copy, revocable; protocol dependency |
> | Interface with queries per request | Partner needs small, current answers | Controlled and current; build and run an interface |

<a id="sec-stock-events-sixty-seconds"></a>

## 14.6 Worked Example — Stock Events in Sixty Seconds

**Context and constraints.** The reference retailer’s first enterprise data product was available stock, owned by Supply Chain. Its contract promised freshness of 60 seconds from a store sale and completeness of at least 99.5 % of active product-location pairs. Stock changed through sales at about 220 stores (180 own and 40 of the acquired chain; the 62 franchise shops keep their own stock systems), goods receipts, transfers, returns and online reservations. At peak, about 3,000 stock updates arrived per second. Sources were the store till systems, the warehouse management system, the order database and the merchandising system. The till software was packaged and could not be changed. The order database could be changed, but its team had a full roadmap.

**Alternatives considered.** The architects compared three designs.

<a id="tbl-14-12"></a>



Table 14.12: Options considered for stock events in sixty seconds

| Option | Freshness | Effect on sources | Verdict |
|:---|:---|:---|:---|
| Batch every 15 minutes from all sources | 15 to 30 min | Heavy repeated queries | Rejected: misses the contract |
| Federated view over all sources | Seconds | Constant load on tills and order database | Rejected: unsafe at peak |
| CDC and events into a stream, stock computed by a stream job | Seconds | Log reading only | Chosen |



**Decision.** Store sales and goods movements arrived as events from the store integration layer. The order database published confirmed orders through CDC on an outbox table, added in two weeks by the order team. The stream job computed on-hand stock and fed it to the reservation service of <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a>, the record of reservable quantity. That service converted reservations when orders were confirmed. The stream job only netted reservation events into the published view, so no order was subtracted twice. The warehouse system’s object database, inherited since about 2004, exported movements through its vendor’s change feed. A stream job kept current stock per product and location in event time. It wrote results to a key-value store for the channels and to a lakehouse table for analysis.

**Outcome.** Available stock went live for the web shop, the app, the marketplace, the store app, replenishment and customer service. The p95 latency from a store sale to the channels was 41 seconds after launch.

<a id="tbl-14-13"></a>



Table 14.13: Stock event measures against the contract

| Measure                         | Contract    | After launch                |
|:--------------------------------|:------------|:----------------------------|
| Freshness, p95                  | 60 s        | 41 s                        |
| Completeness of active pairs    | ≥ 99.5 %    | 99.7 %                      |
| Peak updates per second         | About 3,000 | 3,400 tested without errors |
| Consumers                       | —           | 6                           |
| Queries against tills for stock | —           | None                        |





<a id="fig-14-6"></a>

![Stock events reach the channels in 41 seconds; a stopped connector silently starved reservations. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch14-worked.png)

*Figure 14.6: Stock events reach the channels in 41 seconds; a stopped connector silently starved reservations. Dashed arrows: the failure path*



**Costs and measures.** The design took three months to build with five engineers from the platform team and two from Supply Chain. The streaming platform’s cost rose by about a fifth. Customer complaints about items shown as available but missing fell by about two thirds in the first quarter. The completeness check compares the stream job’s state with a nightly count from the warehouse system (<a href="#fig-14-6">Figure 14.6</a>).

**Failure scenario.** Seven weeks after launch, on a Sunday morning, the order database’s disk usage alarm fired at 92 %. Nobody had changed the database. The cause was the CDC connector for the outbox. A routine restart of the connector cluster on Saturday evening had failed for that one connector, and it stayed stopped. The database kept its transaction log for the stopped reader, as its settings required. The nightly price and stock batch rewrote millions of rows. In nine hours, the log had grown by several hundred gigabytes. The connector’s own monitoring showed “no errors”, because a stopped connector reports none. For nine hours, confirmed orders had not reached the reservation service. About 600 reservations passed their four-hour limit, expired and released stock that had been sold, and 45 orders had to be fulfilled from another location. The completeness check would have caught it only at night.

The database team set a maximum log size for replication readers, so that a stopped reader loses its slot before the database fills. The platform team added an alert on lag from commit to delivery per connector, at five minutes. It also added a freshness check on the stock product itself: if any source stays silent for ten minutes at opening hours, the owner is called. A re-snapshot procedure was written and tested, since a lost slot now requires one. The review recorded the lesson in the flow view: every CDC flow names the database owner as a party who must see its lag.

> [!NOTE]
>
> ### Review Checklist — Data Integration and Streaming
>
> - □ Each flow has a style chosen from its required freshness, with owner and contract.
> - □ Batch loads handle deletes and are reconciled periodically against sources.
> - □ Orchestration triggers jobs on data readiness, not only on time.
> - □ CDC flows are accepted by the database owner, with limits on log retention and alerts on lag.
> - □ Consumers read designed events or outbox tables where the source can change.
> - □ Topics have keys, partitions, retention and owners chosen on purpose.
> - □ Event schemas are registered with compatibility rules.
> - □ Stream jobs use event time and have a rule for late data.
> - □ Federation is limited to exploration and light queries; heavy reads use copies.

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- Choose the flow style per data set from its required freshness, volume and source.
- ELT keeps raw data, so mistakes can be fixed by rebuilding.
- Change data capture is an interface of the source database; its owner must accept and monitor it.
- Outbox events give consumers stable contracts instead of internal tables.
- The streaming platform is a shared critical service with tenancy, quotas and recovery.
- Event time, windows and a rule for late data make streaming results stable.
- Federation and sharing avoid copies, but heavy repeated reads need copies.
- Monitor the freshness of the result, not only the status of each job.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  When is ELT a better choice than ETL, and when not (<a href="#sec-batch-integration-and-elt">Section 14.1</a>)?
2.  What can happen to a source database when a log-based CDC reader stops (<a href="#sec-change-data-capture">Section 14.2</a>)?
3.  How do the key and the number of partitions of a topic affect ordering and scale (<a href="#sec-event-streaming-platforms">Section 14.3</a>)?
4.  Why does a sales dashboard built on processing time show false dips (<a href="#sec-stream-processing-architecture">Section 14.4</a>)?
5.  Which monitors would have caught the stopped connector in the stock example within minutes (<a href="#sec-stock-events-sixty-seconds">Section 14.6</a>)?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 
- Akidau, T., Chernyak, S. and Lax, R. *Streaming Systems*. O’Reilly, 2018.
- Akidau, T. et al. “The Dataflow Model: A Practical Approach to Balancing Correctness, Latency, and Cost in Massive-Scale, Unbounded, Out-of-Order Data Processing”. *Proceedings of the VLDB Endowment* 8(12), 2015.
- Kreps, J. “The Log: What every software engineer should know about real-time data’s unifying abstraction”. LinkedIn Engineering, 2013.
- Hohpe, G. and Woolf, B. *Enterprise Integration Patterns*. Addison-Wesley, 2003.
- Carbone, P. et al. “Apache Flink: Stream and Batch Processing in a Single Engine”. *Bulletin of the IEEE Computer Society Technical Committee on Data Engineering* 38(4), 2015.
- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.

<!-- /library -->

---

← [13. Lakehouse and Open Table Formats](ch13-lakehouse-open-table-formats.md) · [Contents](../../README.md) · [15. Data Mesh, Fabric and Data Products](ch15-data-mesh-fabric-data-products.md) →
