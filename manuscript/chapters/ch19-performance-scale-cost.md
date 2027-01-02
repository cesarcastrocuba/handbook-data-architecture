← [18. Backup, Restore and Disaster Recovery](ch18-backup-restore-disaster-recovery.md) · [Contents](../../README.md) · [20. Data Architecture for AI](ch20-data-architecture-for-ai.md) →

<a id="sec-performance-scale-cost"></a>

# 19. Performance, Scale and Cost

Data systems become slow and expensive in the same way: gradually, then suddenly. A table grows by a few percent a month until a query that took two seconds takes two minutes. A dashboard is opened by more people until the warehouse bill doubles. Cloud platforms made capacity easy to buy, and they made waste just as easy. Performance and cost are two views of the same design decisions: how much data is read, how often, by which engine and on which resources. This chapter covers capacity planning for data and the caches and replicas that scale reads. It then covers what drives query and storage cost, the elastic and serverless designs that follow demand, and the governance that keeps data platforms affordable. The *Solutions Architecture Handbook* covers capacity and performance engineering for systems in general ([Section 14.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_4)). This chapter applies them to data stores and analytical platforms. It closes with a retailer that cut its analytics compute bill by almost half in a year.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A database or analytical platform slows down as data or users grow, and the cause is unclear.
> - The cloud bill for data platforms rises faster than the business.
> - You must size a new data store or plan capacity for a peak such as Black Friday.
> - You consider caches, read replicas or serverless engines and need to know when each pays off.
> - Domains ask who pays for shared data platforms and how costs are attributed.

> [!TIP]
>
> ### Key Takeaway
>
> Performance and cost depend on how much data each query reads and how often it runs. Plan capacity from workloads and growth, scale reads with caches and replicas, and make every byte scanned visible to whoever triggered it. The cheapest query is the one whose answer is already computed.

<a id="sec-capacity-planning-for-data"></a>

## 19.1 Capacity Planning for Data

Capacity planning forecasts the resources that data stores need and adds them before users notice. This section describes the dimensions of capacity for data, how to forecast them and how to plan for peaks (<a href="#fig-19-1">Figure 19.1</a>).



<a id="fig-19-1"></a>

![Capacity planning turns workloads and growth into resources and headroom](../../assets/diagrams/rendered/ch19-capacity.png)

*Figure 19.1: Capacity planning turns workloads and growth into resources and headroom*



<a id="sec_19_1_1"></a>

### 19.1.1 Capacity Planning for Data

**Definition.** Capacity planning for data forecasts the storage, compute, memory, input and output and network that data stores need over time.

**Purpose.** It keeps stores within their limits as data and use grow, at a known cost.

**What it includes.** A plan starts from the workload: reads, writes, queries and their sizes. It adds growth of data, of users and of retention. It maps both onto resources of each store and engine, with headroom for peaks and failures. Limits of the store, such as maximum connections, partition size or storage per node, are recorded. The plan is reviewed with each major change and at least each quarter. Monitoring data calibrates it.

**Why it is needed.** Stores reach limits suddenly. A database at 70 % of its disk is fine; at 95 % it may stop accepting writes. Without a plan, the team learns about limits from incidents. With a plan, it orders capacity weeks ahead.

<a id="sec_19_1_2"></a>

### 19.1.2 Dimensions of Capacity

**Definition.** The dimensions of capacity are the separate resources that can limit a data store: storage space, input and output, compute, memory, connections and network.

**Purpose.** Naming them shows which one will run out first.

**What it includes.** Storage space grows with data and retention. Input and output operations per second, IOPS, and throughput limit transactional and scanning workloads. Compute limits complex queries and compression. Memory decides how much of the working set stays cached. Connections limit how many clients a database serves. Network limits replication and data movement. Each store has a different first bottleneck.

<a id="tbl-19-1"></a>



Table 19.1: Dimensions of capacity and their warning signs

| Dimension | Typical first bottleneck in | Warning sign |
|:---|:---|:---|
| Storage space | Logging, history tables, lakehouse raw zones | Growth trend reaches limit within months |
| IOPS and throughput | Transactional databases, scans on block storage | Rising latency at stable query counts |
| Compute | Analytical engines, encryption, compression | CPU saturation at peak |
| Memory | Caches, in-memory databases, joins | Falling cache hit rate, spills to disk |
| Connections | Relational databases behind many services | Connection errors at peak |
| Network | Replication, cross-region copies | Replication lag grows with load |



**Why it is needed.** Teams often add the wrong resource. They buy more CPU for a database that is waiting on disk, and nothing improves. Measuring each dimension finds the real bottleneck.

<a id="sec_19_1_3"></a>

### 19.1.3 Workload Models and Growth Forecasts

**Definition.** A workload model describes the operations a store serves, with their rates, sizes and mix; a growth forecast projects them over time.

**Purpose.** Together they turn business plans into resource needs.

**What it includes.** The model lists operations such as “place order”, “read basket” or “daily sales report”, with rates per second at average and peak. It links each to business drivers: orders, customers, stores, products. Growth comes from business forecasts, new channels and retention changes. Seasonality matters: retail peaks around promotions and holidays. Forecasts are expressed as ranges, not single numbers.

**Why it is needed.** Capacity tied to business drivers can be explained to finance and checked against plans. Capacity based on last year’s usage misses a new channel or a doubled retention period.

<a id="sec_19_1_4"></a>

### 19.1.4 Queueing, Pools and Tail Latency

**Definition.** Queueing describes how waiting time grows as a store’s utilization approaches its capacity.

**Purpose.** It explains why latency explodes long before a resource reaches 100 % and how to size connection pools.

**What it includes.** Little’s law states that requests in the system equal the arrival rate times the time each spends there. At 4,800 transactions per second and 5 milliseconds each, about 24 run at once on average. Waiting time rises steeply above about 70 to 80 % utilization, so the 99th percentile degrades first. A request that calls ten services or shards waits for the slowest, which amplifies tail latency. Pools should be close to the number of transactions that can run at once, not to the number of clients. Bursts, slow queries and several services sharing one database keep the total above the average.

**Why it is needed.** Averages hide the tail that customers feel. Planning at a utilization ceiling and sizing pools from Little’s law prevents most peak-day surprises. <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">Chapter 5</a> shows a pooler that cut 2,400 connections to 300 without losing throughput.

<a id="sec_19_1_5"></a>

### 19.1.5 Peaks and Headroom

**Definition.** Peak planning sizes stores for the highest expected load; headroom is the spare capacity kept above it for surprises and failures.

**Purpose.** Peaks are when failure costs most, and headroom decides whether the store survives them.

**What it includes.** Retail peaks, such as Black Friday, can bring five times the average load. Headroom covers forecast error, failure of a node or zone and the extra work of recovery. A common rule keeps peak utilization below 60 to 70 % for critical stores. Scaling for the peak may be planned days ahead, with load tests at the target. After the peak, capacity is reduced.

<a id="tbl-19-2"></a>



Table 19.2: Peak planning and headroom per store

| Store | Average load | Peak planned | Headroom kept |
|:---|:---|:---|:---|
| Order database | About 1,000 transactions/s, reads included | About 4,800 transactions/s | 40 % |
| Basket store | About 250,000 active baskets | About 1.2 M active baskets | 50 % |
| Stock stream | About 600 updates/s | About 3,000 updates/s | 40 % |
| Search index | About 300 queries/s | About 1,500 queries/s | 50 % |



**Why it is needed.** A store sized for the average fails at the peak, when every lost minute costs the most sales. A store sized for the peak all year wastes money. Planned scaling for known peaks gives both.

<a id="sec_19_1_6"></a>

### 19.1.6 Load Testing Data Stores

**Definition.** Load testing a data store measures its behaviour at the planned load and beyond, with realistic data and query mixes.

**Purpose.** It confirms the capacity model and finds limits before users do.

**What it includes.** Tests use production-like data volumes, because performance depends on data size and distribution. Query mixes come from production logs. Tests go beyond the peak to find the breaking point and how the store fails. Results include latency percentiles, throughput, resource use and error rates. The *Solutions Architecture Handbook* covers performance testing in general ([Section 16.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch16-testing-and-quality-verification.md#sec_16_3)).

**Example.** Before its second Black Friday on the new order platform, the retailer load-tested the order database. The test ran at 6,000 transactions per second, a quarter above the planned peak. Latency stayed within target, but connections ran out at about 5,500 transactions per second. The connection pooler of <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">Chapter 5</a> was sized from this test, three weeks before the peak.

**Why it is needed.** A test with a small data set flatters every design. Indexes fit in memory, and queries return instantly. The first production peak then becomes the real test.

> [!WARNING]
>
> ### Common Pitfall
>
> Capacity by average. A team sizes its database for the average daily load and adds autoscaling for “the rest”. The database cannot scale its storage performance in minutes, and the peak arrives in seconds. Size for the peak with headroom, and use elasticity only where the store can react in time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to prepare a critical data store for a known peak.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Size permanently for the peak | Peaks are frequent or unpredictable | Safe; pays for idle capacity |
> | Scale up before the peak, down after | Peaks are known in advance | Efficient; needs planning and tests |
> | Rely on automatic scaling | Store scales fast and was tested at peak | Little effort; risk if scaling lags |

<a id="sec-caching-and-read-scaling"></a>

## 19.2 Caching and Read Scaling

Most data is read far more often than it is written. This section describes how caches, replicas and precomputed results serve reads without loading the primary store (<a href="#fig-19-2">Figure 19.2</a>).



<a id="fig-19-2"></a>

![Reads are served from caches, replicas and precomputed results](../../assets/diagrams/rendered/ch19-caching.png)

*Figure 19.2: Reads are served from caches, replicas and precomputed results*



<a id="sec_19_2_1"></a>

### 19.2.1 Caching for Data Stores

**Definition.** A cache keeps copies of frequently read data in fast storage closer to the reader.

**Purpose.** It reduces latency and load on the primary store.

**What it includes.** Caches sit in the application, in a shared cache service or in the database itself. They hold query results, objects or computed values. Cache-aside loads entries on a miss; write-through updates the cache on every write. Entries expire after a time to live or are invalidated when data changes. The *Software Architecture Handbook* covers caching patterns and invalidation in depth ([Section 10.6](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-caching)).

**Why it is needed.** A product page read a million times a day should not reach the database a million times. A cache answers in microseconds and lets the database serve the writes and the misses.

<a id="sec_19_2_2"></a>

### 19.2.2 Read Replicas

**Definition.** A read replica is a copy of a database that receives changes from the primary and serves read queries.

**Purpose.** It scales reads and isolates read-heavy workloads from transactions.

**What it includes.** Replicas receive changes asynchronously, so reads may be slightly stale. Applications route reads that tolerate staleness to replicas and keep reads that need the latest state on the primary. Reports and exports use dedicated replicas, so that they do not compete with checkout. Replicas in other regions serve local readers and support disaster recovery, as <a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a> described. In engines where replicas hold their own copy, each costs as much as the primary in storage, and often in compute.

**Why it is needed.** Reports on the primary slow down transactions. Replicas move that load away. They add cost and the need to handle stale reads in the application.

<a id="sec_19_2_3"></a>

### 19.2.3 Precomputed Results

**Definition.** Precomputed results are aggregates, materialized views and summary tables computed in advance from detailed data.

**Purpose.** They answer frequent questions by reading a small result instead of scanning large tables.

**What it includes.** Materialized views store the result of a query and refresh it on a schedule or incrementally. Aggregate tables hold sums by day, store and product. Semantic layers route queries to the smallest table that can answer them. Freshness of the result is part of its contract. Refresh cost is paid once, instead of with every query.

<a id="tbl-19-3"></a>



Table 19.3: Techniques for precomputed results

| Technique | Read cost | Refresh cost | Freshness |
|:---|:---|:---|:---|
| Query on detailed table | High | None | Current |
| Materialized view, full refresh | Low | High, periodic | As of last refresh |
| Materialized view, incremental | Low | Low, continuous | Near current |
| Aggregate table built by pipeline | Low | Medium, scheduled | As of last run |
| Result cache in engine | Very low on hit | None | Until data changes |



**Why it is needed.** The top dashboards of an enterprise often run the same heavy queries hundreds of times a day. Precomputing their results is the largest single saving in many analytical platforms. <a href="#sec-halving-the-query-bill">Section 19.6</a> shows one.

<a id="sec_19_2_4"></a>

### 19.2.4 Cache Consistency and Failure

**Definition.** Cache consistency is the agreement between cached and stored data; cache failure is the loss of a cache and the load that follows.

**Purpose.** Both decide whether a cache helps or becomes a risk.

**What it includes.** Stale entries show old prices or stock. Invalidation on change, short time to live or versioned keys limit staleness. When a cache fails or is flushed, all reads hit the primary at once, which can overload it. Warming the cache, limiting concurrent misses for the same key and keeping the primary sized for partial cache loss reduce this risk. Hot keys, such as a product on promotion, can overload one cache node.

**Why it is needed.** A cache that the primary cannot survive without is no longer an optimization. It is a critical store and needs the redundancy and recovery of one.

<a id="sec_19_2_5"></a>

### 19.2.5 Choosing a Read-Scaling Technique

**Definition.** Choosing a read-scaling technique matches each read workload with a cache, replica, precomputed result or engine.

**Purpose.** It applies each technique where it fits, instead of one everywhere.

**What it includes.** Small, hot, key-based reads fit caches. Many queries that need the full model fit replicas. Frequent heavy aggregates fit precomputed results. Search and similarity queries fit dedicated engines, as Chapters <a href="ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> and <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> described. The choice depends on freshness, query shape and cost of staleness.

<a id="tbl-19-4"></a>



Table 19.4: Market examples of read scaling (December 2026)

| Kind | Open source | Managed services |
|:---|:---|:---|
| Key-value caches | <span data-product="memcached">Memcached</span>, <span data-product="redis">Redis</span> Open Source (AGPL option), <span data-product="valkey">Valkey</span> | <span data-product="amazon-elasticache">Amazon ElastiCache</span>, <span data-product="azure-managed-redis">Azure Managed Redis</span>, <span data-product="google-cloud-memorystore">Google Cloud Memorystore</span>, Redis Cloud |
| Database proxies and connection pools | <span data-product="pgbouncer">PgBouncer</span>, <span data-product="proxysql">ProxySQL</span> | <span data-product="amazon-rds">Amazon RDS</span> Proxy, <span data-product="azure-database-for-postgresql">Azure Database for PostgreSQL</span> built-in PgBouncer |
| Engine result caches and materialized views | <span data-product="clickhouse">ClickHouse</span>, <span data-product="starrocks">StarRocks</span> | <span data-product="google-bigquery">Google BigQuery</span> BI Engine, <span data-product="snowflake">Snowflake</span> result cache and materialized views |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s catalogue pages read prices and availability from a cache with a time to live of 30 seconds. Price changes invalidate entries directly. On the peak day, about 97 % of reads were cache hits, and the price database saw about a thirtieth of the read traffic.

**Why it is needed.** A replica added where a cache would do costs a full database. A cache added where queries vary costs memory for entries never reused. Matching technique to read shape avoids both.

> [!WARNING]
>
> ### Common Pitfall
>
> Cache as a fix for a slow query. A team caches the result of a query that takes 40 seconds because an index is missing. The cache expires during the peak, hundreds of requests run the slow query at once and the database falls over. Fix the query first; cache what is already efficient.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to serve heavy, repeated dashboard queries.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Run them on detailed tables each time | Few users, small tables | Current data; cost grows with use |
> | Read replica or separate compute for reports | Many users, queries vary | Isolation; full copy cost |
> | Precomputed aggregates with freshness in the contract | Same queries repeated often | Low cost per read; refresh pipeline to run |

<a id="sec-query-and-storage-cost"></a>

## 19.3 Query and Storage Cost

In cloud data platforms, every query and every stored byte has a price. This section describes what drives these costs and the design choices that reduce them (<a href="#fig-19-3">Figure 19.3</a>).



<a id="fig-19-3"></a>

![Data platform cost comes from storage, compute, transfer and requests](../../assets/diagrams/rendered/ch19-cost.png)

*Figure 19.3: Data platform cost comes from storage, compute, transfer and requests*



<a id="sec_19_3_1"></a>

### 19.3.1 Cost Drivers of Data Platforms

**Definition.** The cost drivers of data platforms are the measurable quantities that determine the bill: stored volume, compute time or bytes scanned, data transfer and requests.

**Purpose.** Knowing them links every design choice to its cost.

**What it includes.** Storage cost depends on volume, tier and duration, including copies, snapshots and backups. Compute cost depends either on engine hours or on bytes scanned per query, depending on the pricing model. Transfer costs arise between regions, between clouds and out to the internet. Request costs arise from many small operations, such as reading millions of small files. Licences and support add fixed costs.

<a id="tbl-19-5"></a>



Table 19.5: Cost drivers of data platforms

| Driver | Unit | Typical waste |
|:---|:---|:---|
| Storage | Terabyte-months per tier | Old snapshots, duplicate copies, hot tier for cold data |
| Compute, capacity-based | Engine or cluster hours | Idle clusters, oversized warehouses |
| Compute, usage-based | Bytes scanned | Full scans, missing partitions, repeated queries |
| Transfer | Gigabytes between regions or out | Cross-region joins, repeated exports |
| Requests | Operations | Small files, frequent listing |



**Why it is needed.** Teams that see only the total bill cannot act on it. A table of drivers per store shows whether the money goes to scans, idle clusters or forgotten copies.

<a id="sec_19_3_2"></a>

### 19.3.2 Bytes Scanned and Data Layout

**Definition.** Bytes scanned is the amount of data an engine reads to answer a query; data layout is how data is organized to reduce it.

**Purpose.** In columnar engines, bytes scanned drive both speed and cost.

**What it includes.** Columnar formats read only the columns a query names. Partitions and clustering let engines skip files outside the filter. Statistics on files and row groups allow further skipping. Compression reduces bytes read. Queries that select all columns or filter on unpartitioned columns read everything. <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> described layout for open tables; the same rules apply to warehouses.

**Why it is needed.** A query that reads one month from a table partitioned by day reads a twelfth of a year. The same query on an unpartitioned table reads the whole year and costs twelve times more. Layout is often the cheapest optimization.

<a id="sec_19_3_3"></a>

### 19.3.3 Storage Tiers and Copies

**Definition.** Storage cost management places data in tiers that match its use and removes copies that serve no purpose.

**Purpose.** It reduces the part of the bill that grows silently with time.

**What it includes.** Lifecycle rules move rarely read data to cheaper tiers, as <a href="ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a> described, where the retailer saved about 420,000 euros a year. Snapshot and time travel retention is aligned with real needs. Duplicate copies of the same data in several platforms are retired. Backups follow retention set by governance, as <a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a> described. Compression and file compaction reduce volume and requests.

**Why it is needed.** Storage grows every day and rarely shrinks by itself. A petabyte kept for a year in the wrong tier costs as much as a project. Tiers and deletion keep growth tied to value.

<a id="sec_19_3_4"></a>

### 19.3.4 Transfer and Placement

**Definition.** Transfer cost is the price of moving data between zones, regions, clouds and the internet; placement decides where data and compute sit to reduce it.

**Purpose.** It avoids designs whose network bill exceeds their compute bill.

**What it includes.** Compute should run in the region of its data. Cross-region replication is planned for its cost as well as for recovery. Exports to partners and to other clouds are counted. Joins across regions, or federated queries to remote sources, move data with each run. Caching remote data near its readers can be cheaper than reading it repeatedly.

**Why it is needed.** A dashboard in one region that queries a lakehouse in another pays for transfer on every refresh. These costs appear in a separate line of the bill and are often found months later.

<a id="sec_19_3_5"></a>

### 19.3.5 Query Optimization Practices

**Definition.** Query optimization practices are the routines by which teams find and fix expensive queries.

**Purpose.** They turn cost data into concrete changes.

**What it includes.** Engines record query history with bytes scanned, duration and user. A weekly list of the most expensive queries goes to their owners. Typical fixes are filters on partition columns, selecting only needed columns, precomputing aggregates and stopping unused scheduled queries. Guardrails, such as limits on bytes scanned per query, stop accidents. Optimization is continuous because queries and data change.

<a id="tbl-19-6"></a>



Table 19.6: Market examples of query cost and optimization tools (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| Native cost and query insights | — | <span data-product="amazon-redshift">Amazon Redshift</span> query monitoring, <span data-product="databricks">Databricks</span> system tables, <span data-product="google-bigquery">Google BigQuery</span> INFORMATION_SCHEMA jobs, <span data-product="snowflake">Snowflake</span> account usage |
| Cloud cost management | <span data-product="opencost">OpenCost</span> | <span data-product="apptio-cloudability">IBM Cloudability</span> (IBM), <span data-product="cloudzero">CloudZero</span>, <span data-product="finout">Finout</span>, <span data-product="vantage">Vantage</span> |
| Data platform cost observability | — | <span data-product="capital-one-slingshot">Capital One Slingshot</span>, <span data-product="select-dev">Select.dev</span>, <span data-product="unravel-data">Unravel Data</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s platform team publishes the 20 most expensive queries of the week each Monday. In the first month, owners fixed 14. Three were scheduled reports that nobody had opened in six months; they were stopped.

**Why it is needed.** Cost reports without owners change nothing. A list of named queries with named owners creates action within days.

> [!WARNING]
>
> ### Common Pitfall
>
> Optimizing storage while compute burns. A team spends months moving data to cheaper tiers and saves a few percent of the bill. Meanwhile, one dashboard scans terabytes every minute. Look at the drivers first, then optimize the largest.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the compute pricing model for an analytical engine.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Usage-based: pay per bytes scanned | Irregular use, many small users | No idle cost; costs grow with careless queries |
> | Capacity-based: pay for engine hours | Steady load, predictable use | Predictable bill; idle capacity costs |
> | Committed capacity for base load, usage for peaks | Mixed load with clear base | Lower unit cost; commitment must match use |

<a id="sec-elastic-and-serverless-data"></a>

## 19.4 Elastic and Serverless Data

Cloud platforms let data stores grow and shrink with demand. This section describes elastic and serverless designs for data, where they help and where they surprise (<a href="#fig-19-4">Figure 19.4</a>).



<a id="fig-19-4"></a>

![Elastic data services scale compute with demand, within limits](../../assets/diagrams/rendered/ch19-elastic.png)

*Figure 19.4: Elastic data services scale compute with demand, within limits*



<a id="sec_19_4_1"></a>

### 19.4.1 Elasticity for Data

**Definition.** Elasticity for data is the ability of a data service to add and remove resources automatically as load changes.

**Purpose.** It aligns cost with demand and absorbs variable load without manual action.

**What it includes.** Compute elasticity adds nodes or larger engines under load and removes them when idle. Storage elasticity grows volumes or relies on object storage that scales without limits. Separation of storage and compute, described in <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>, makes compute elasticity easy for analytical engines. Transactional databases scale less easily, because their state lives on nodes. Each service has limits on how fast and how far it scales.

**Why it is needed.** Analytical demand is uneven: heavy in the morning and at month end, light at night. A fixed cluster sized for the morning idles most of the day. Elasticity pays only for the work done.

<a id="sec_19_4_2"></a>

### 19.4.2 Auto-Suspend and Auto-Scaling

**Definition.** Auto-suspend stops compute after a period without queries; auto-scaling adds or removes compute based on load.

**Purpose.** Together they remove idle cost and handle bursts.

**What it includes.** Analytical warehouses and clusters can suspend after minutes of inactivity and resume on the next query, with a short delay. Auto-scaling adds clusters for concurrent queries or larger nodes for heavy ones. Limits cap the maximum scale to protect the budget. Settings are chosen per workload: interactive users tolerate a few seconds of resume, while streaming jobs run continuously.

<a id="tbl-19-7"></a>



Table 19.7: Auto-suspend and auto-scaling settings

| Setting | Saves | Risk | Typical value |
|:---|:---|:---|:---|
| Auto-suspend after idle | Idle hours | Resume delay for first query | 1 to 10 minutes |
| Scale-out for concurrency | Queueing at peak | Runaway cost without a cap | Cap at planned peak |
| Scale-up for heavy queries | Long runtimes | Large engines left running | Per job, then back down |
| Budget cap per engine | Overspend | Queries refused at cap | Monthly budget per domain |



**Why it is needed.** Clusters that run all night for a nightly job of one hour cost 23 hours of waste. Auto-suspend removes them without anyone remembering to switch off.

<a id="sec_19_4_3"></a>

### 19.4.3 Serverless Databases

**Definition.** A serverless database is a managed database whose capacity scales automatically and is billed by use, without servers chosen by the customer.

**Purpose.** It suits variable or unpredictable workloads and small teams.

**What it includes.** Serverless relational, key-value and document databases scale capacity up and down and can scale to zero when idle. Billing follows requests, compute time and storage. Limits include cold starts, maximum capacity, connection handling and cost at sustained high load. For steady heavy workloads, provisioned capacity is often cheaper. Serverless analytics engines bill per query and suit occasional users.

<a id="tbl-19-8"></a>



Table 19.8: Market examples of serverless databases (December 2026)

| Kind | Open source | Managed services |
|:---|:---|:---|
| Serverless relational | <span data-product="neon">Neon</span> (open source core) | <span data-product="amazon-aurora">Amazon Aurora</span> Serverless, <span data-product="azure-sql-database">Azure SQL Database</span> serverless, Neon |
| Serverless key-value and document | — | <span data-product="amazon-dynamodb">Amazon DynamoDB</span> on-demand, <span data-product="azure-cosmos-db">Azure Cosmos DB</span> serverless, <span data-product="google-cloud-firestore">Google Cloud Firestore</span> |
| Serverless analytics | <span data-product="duckdb">DuckDB</span> with object storage | <span data-product="amazon-athena">Amazon Athena</span>, <span data-product="amazon-redshift">Amazon Redshift</span> Serverless, <span data-product="google-bigquery">Google BigQuery</span> on-demand, <span data-product="snowflake">Snowflake</span> (automatic suspend and resume) |



Examples, not recommendations; check the provider’s current documentation.

**Why it is needed.** A development database used two hours a day costs little when it scales to zero. The same database at constant high load may cost several times its provisioned equivalent. The usage pattern decides.

<a id="sec_19_4_4"></a>

### 19.4.4 Limits and Surprises of Elasticity

**Definition.** The limits of elasticity are the conditions under which automatic scaling is too slow, too expensive or impossible.

**Purpose.** Knowing them prevents designs that rely on elasticity where it fails.

**What it includes.** Scaling takes time: seconds for some engines, minutes for others, longer for databases that must move data. Sudden peaks can outrun it. Some resources, such as storage performance or connections, scale separately or not at all. Runaway queries can scale a usage-billed engine to a large bill overnight. Licences may be priced per core and make scale-out expensive.

**Why it is needed.** Elasticity is promoted as limitless. Each service has quotas, scaling rates and pricing that make it finite. Tests at peak and budget caps reveal the limits safely.

<a id="sec_19_4_5"></a>

### 19.4.5 Workload Isolation in Elastic Platforms

**Definition.** Workload isolation gives different workloads their own compute, so that one cannot slow or bill another.

**Purpose.** It keeps critical workloads fast and costs attributable.

**What it includes.** Separate engines or warehouses for ingestion, transformation, interactive analysis and data science share storage but not compute. Each has its own scaling, suspend settings and budget. Resource groups inside one engine offer softer isolation. Costs per engine map naturally to domains and products. Isolation adds some idle cost per engine, which suspend settings limit.

**Example.** The retailer runs separate compute for nightly transformations, interactive analysis, data science and the available stock product. A data scientist’s training job once scaled its engine to the cap. Dashboards were unaffected, and the cost appeared on the data science budget, not the platform’s.

**Why it is needed.** On a shared engine, a heavy job slows every dashboard and its cost disappears in the total. Isolation protects users and makes costs honest.

> [!WARNING]
>
> ### Common Pitfall
>
> Serverless for steady load. A team moves a database with constant heavy traffic to a serverless offering to avoid sizing. The monthly bill triples. Serverless pays for variable demand; steady demand is cheaper on provisioned or committed capacity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to provide compute for analytical workloads.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One shared engine for all | Small platform, few users | Simple; contention and unclear costs |
> | Separate engines per workload kind | Varied workloads, cost attribution needed | Isolation and clear costs; more engines to manage |
> | Separate engines per domain and workload | Data mesh with chargeback | Full autonomy; idle overhead per engine |

<a id="sec-cost-governance-data-platforms"></a>

## 19.5 Cost Governance for Data Platforms

Cost is a shared responsibility between platform teams, domains and finance. This section describes how to attribute, budget and steer the cost of data platforms (<a href="#fig-19-5">Figure 19.5</a>).



<a id="fig-19-5"></a>

![Cost governance links usage, owners and budgets in a loop](../../assets/diagrams/rendered/ch19-finops.png)

*Figure 19.5: Cost governance links usage, owners and budgets in a loop*



<a id="sec_19_5_1"></a>

### 19.5.1 Cost Governance for Data

**Definition.** Cost governance for data is the practice of attributing, planning and steering the cost of data platforms with the teams that cause it.

**Purpose.** It keeps data spending tied to value as use grows.

**What it includes.** The FinOps discipline provides a framework: inform, optimize and operate. For data, it means costs visible per domain, product and query; budgets and forecasts per owner; and regular reviews that lead to action. Responsibility is shared. Platform teams provide efficient defaults and tools. Domains decide what to keep and what to compute. Finance provides budgets and commitments. The *Solutions Architecture Handbook* covers platform economics and funding models ([Section 17.10](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_17_10)).

**Why it is needed.** Data platforms grow by the decisions of many teams, each small. Without governance, the bill reflects nobody’s decision. With it, every large cost has an owner who can justify or reduce it.

<a id="sec_19_5_2"></a>

### 19.5.2 Tagging and Attribution

**Definition.** Tagging and attribution assign every resource and query cost to an owner, a domain and a product.

**Purpose.** They make cost visible to those who can change it.

**What it includes.** Resources carry tags for owner, domain, product and environment. Queries carry labels from the tool or pipeline that runs them. Shared costs, such as the catalog or the streaming platform, are allocated by a rule, such as share of usage. Untagged resources are reported and, after a grace period, stopped. A common cost data format, such as the FinOps Open Cost and Usage Specification, makes data from several providers comparable.

<a id="tbl-19-9"></a>



Table 19.9: Attribution of data platform costs

| Cost | Attributed to | Method |
|:---|:---|:---|
| Domain storage and engines | Domain and product | Tags on resources |
| Interactive queries | User’s domain | Query labels and user mapping |
| Shared catalog and streaming | All domains | Allocation by usage share |
| Platform team tools | Central budget | Not allocated |
| Untagged resources | Platform team until fixed | Weekly report, stop after grace |



**Why it is needed.** When costs land in one central account, domains treat the platform as free. Attribution changes behaviour more than any optimization tool.

<a id="sec_19_5_3"></a>

### 19.5.3 Budgets, Forecasts and Alerts

**Definition.** Budgets set expected spending per owner and period; forecasts project spending from trends; alerts warn when either is exceeded.

**Purpose.** They catch overruns early instead of at month end.

**What it includes.** Each domain and major product has a monthly budget. Forecasts from usage trends show whether the budget will hold. Alerts trigger on anomalies, such as a daily cost twice the usual, and on forecast breaches. Anomaly detection catches runaway queries within hours. Budget caps on engines stop spending at a hard limit where interruption is acceptable.

**Why it is needed.** A runaway query can cost thousands of euros in a night. A monthly report finds it weeks later. Daily anomaly alerts find it the next morning.

<a id="sec_19_5_4"></a>

### 19.5.4 Unit Economics for Data

**Definition.** Unit economics for data express platform cost per unit of value or use, such as cost per order or per data product.

**Purpose.** They show whether cost grows faster than value and make comparisons fair.

**What it includes.** Total cost rises with business growth, which is not a problem by itself. Cost per order processed, per active user of reports or per consumer of a data product shows efficiency. Trends in unit cost reveal waste or improvement. Unit costs also help decide: a data product that costs 200,000 euros a year and serves three reports needs a different review than one that serves fifty.

**Why it is needed.** A rising bill alarms finance even when the business grows faster. A falling unit cost shows that the platform is becoming more efficient. Units turn arguments about totals into arguments about value.

<a id="sec_19_5_5"></a>

### 19.5.5 Commitments and Sourcing

**Definition.** Commitments are agreements to pay for a level of usage in exchange for lower prices; sourcing decides which platforms and contracts provide data services.

**Purpose.** They lower unit costs for predictable use and shape long-term spending.

**What it includes.** Committed capacity or spend agreements reduce prices for base load. They suit steady workloads and need forecasts to avoid paying for unused commitments. Licences for engines, catalogs and tools add fixed costs that grow with users or cores. Sourcing decisions weigh price against exit cost, as <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> discussed. Reviews before renewal use the cost data gathered all year.

<a id="tbl-19-10"></a>



Table 19.10: Market examples of cost data and allocation tools (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Cost data standard | FinOps Open Cost and Usage Specification (<span data-source="focus-specification">FOCUS</span>) | Cost exports in FOCUS format from major clouds |
| Cloud provider cost tools | — | <span data-product="aws-cost-explorer">AWS Cost Explorer</span>, <span data-product="azure-cost-management">Azure Cost Management</span>, <span data-product="google-cloud-billing">Google Cloud Billing reports</span> |
| Kubernetes cost allocation | <span data-product="opencost">OpenCost</span> | <span data-product="kubecost">Kubecost</span> (IBM) |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer committed to a base level of analytics compute for one year after six months of measurement. The commitment covered about 60 % of average use, with the rest billed on demand. It lowered the unit price for that base by about a fifth.

**Why it is needed.** Commitments made without data lock the enterprise into paying for capacity it does not use. Commitments made after measurement capture savings without that risk.

> [!WARNING]
>
> ### Common Pitfall
>
> Cost reports as blame. A platform team sends domains monthly reports of their costs with red figures and no context. Domains argue about allocation instead of reducing waste. Pair cost data with recommendations, unit costs and a forum to act.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how domains are made responsible for data platform costs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central budget, reports for information | Early platform, few domains | Easy adoption; little incentive to save |
> | Showback with budgets and anomaly alerts | Most enterprises | Visibility and action; relies on cooperation |
> | Chargeback to domain budgets | Mature mesh, strong cost pressure | Strong incentives; disputes about allocation |

<a id="sec-halving-the-query-bill"></a>

## 19.6 Worked Example — Halving the Query Bill

**Context and constraints.** A year after the lakehouse went live, the reference retailer’s analytics compute bill had reached about 1.1 million euros a year. It was the second largest line of the data platform budget of about 4.2 million euros. SQL dashboards were billed by bytes scanned; transformation and data science ran on engines billed by the hour. The chief data officer asked for a large reduction within a year without slowing the top dashboards or delaying data products. The platform team had query history, cost tags on most resources and one engineer to spare for the work.

**Alternatives considered.** The team compared three approaches.

<a id="tbl-19-11"></a>



Table 19.11: Options considered for halving the query bill

| Option | Expected saving | Effort | Verdict |
|:---|:---|:---|:---|
| Negotiate a lower price only | 10 to 20 % | Low | Kept as a final step |
| Limit users and queries by quota | Uncertain | Low | Rejected: blocks real work |
| Find and fix the largest drivers, then commit for the base | 30 to 50 % | Medium | Chosen |



**Decision.** The team started from the query history and ranked costs by driver. It then applied five measures in order of expected saving: stop waste, fix layout, precompute top dashboards, set suspend and isolation, and commit for the base load. Each measure had an owner and a measured result.

**Outcome.** After twelve months, the analytics compute bill was about 46 % lower, at about 590,000 euros a year. The top 30 dashboards stayed within their five-second target.

<a id="tbl-19-12"></a>



Table 19.12: Sources of the query bill saving

| Measure | Main action | Share of saving |
|:---|:---|:---|
| Stop waste | One dashboard refreshing every minute, unused scheduled reports | About 40 % |
| Layout | Partitioning and clustering of the 40 largest tables | About 20 % |
| Precompute | Aggregates for the top dashboards, result caching | About 17 % |
| Suspend and isolation | Auto-suspend, idle limits, separate engines | About 13 % |
| Commitment | One-year commitment for the base load | About 10 % |





<a id="fig-19-6"></a>

![Five measures cut the analytics compute bill by about 46 %, led by one forgotten dashboard. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch19-worked.png)

*Figure 19.6: Five measures cut the analytics compute bill by about 46 %, led by one forgotten dashboard. Dashed arrows: the failure path*



**Costs and measures.** The work took about one engineer for the year, plus a few days from each domain to review its queries. The aggregates added about 2 % to storage. Cost tags and idle limits, described from the engineering side in the *Data Engineering Handbook*, [Chapter 19 (DataOps: Delivery, Observability and Cost)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost), contributed part of the suspend and isolation saving. Unit cost per active report user fell by about half (<a href="#fig-19-6">Figure 19.6</a>).

**Failure scenario.** The largest single item was found in the first week, and it had run for five months. A regional sales dashboard was set to refresh every minute during opening hours. Each refresh ran eight queries over the full sales table of about 9 terabytes. Column pruning cut each scan to about 15 gigabytes, but the dashboard filtered by a computed date column that defeated partition pruning. Over a day, that was about 90 terabytes scanned. Nobody looked at the dashboard more than a few times a day. It accounted for about 14 % of the whole analytics bill. The engine’s usage-based pricing had turned a convenience setting into a six-figure cost.

The dashboard was changed to refresh every 15 minutes from an hourly aggregate, and its filter used the partition column. Its cost fell by more than 99 %. The platform added three guardrails. A limit on bytes scanned per query for interactive engines stops accidental full scans. Refresh intervals under 15 minutes need a reason in the catalog. An anomaly alert fires when a single query pattern exceeds 2 % of daily cost. The review recorded the lesson that the largest costs are rarely the hardest to remove; they are the ones nobody looks at.

> [!NOTE]
>
> ### Review Checklist — Performance, Scale and Cost
>
> - □ Capacity plans exist for critical stores, with workload models, growth forecasts and limits.
> - □ Stores are sized for known peaks with headroom, and load tests confirmed it.
> - □ Reads are scaled with caches, replicas or precomputed results matched to their shape.
> - □ Large tables are partitioned and clustered for their common filters.
> - □ Storage tiers, snapshot retention and copies are reviewed against use.
> - □ Engines suspend when idle and have budget caps; workloads run on isolated compute.
> - □ Every resource and query cost is attributed to an owner, domain and product.
> - □ Budgets, forecasts and anomaly alerts exist per domain.
> - □ Commitments are made only after measurement and cover the base load.

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- Performance and cost are driven by how much data is read and how often.
- Plan capacity from workloads, growth and peaks; size critical stores with headroom.
- Caches, replicas and precomputed results scale reads; match each to the read shape.
- Data layout is often the cheapest and largest optimization for analytical queries.
- Elasticity removes idle cost, within limits that tests and caps must reveal.
- Attribute every cost to an owner; visibility changes behaviour more than tools.
- The largest costs are often the ones nobody looks at.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  Which dimension of capacity is usually the first bottleneck for a transactional database, and how would you see it (<a href="#sec-capacity-planning-for-data">Section 19.1</a>)?
2.  When does a precomputed aggregate serve better than a read replica (<a href="#sec-caching-and-read-scaling">Section 19.2</a>)?
3.  Why can a missing partition filter multiply the cost of a query (<a href="#sec-query-and-storage-cost">Section 19.3</a>)?
4.  When is a serverless database more expensive than a provisioned one (<a href="#sec-elastic-and-serverless-data">Section 19.4</a>)?
5.  What made one dashboard 14 % of the bill, and which guardrails prevent it now (<a href="#sec-halving-the-query-bill">Section 19.6</a>)?

<a id="sec_19_8"></a>

## 19.8 Further Reading

<!-- library:further-reading ch19 -->

- Storment, J.R. and Fuller, M. *Cloud FinOps*. O’Reilly Media, 2nd edition, 2023.
- FinOps Foundation. *FinOps Open Cost and Usage Specification (FOCUS)*. Consulted December 2026.
- Gregg, B. *Systems Performance: Enterprise and the Cloud*, 2nd ed. Addison-Wesley, 2020.
- Petrov, A. *Database Internals*. O’Reilly, 2019.
- Dageville, B. et al. “The Snowflake Elastic Data Warehouse”. *SIGMOD*, 2016.
- Melnik, S. et al. “Dremel: Interactive Analysis of Web-Scale Datasets”. *PVLDB*, 2010.
- Jones, C., Wilkes, J., Murphy, N. and Smith, C. “Service Level Objectives.” In Beyer, B., Jones, C., Petoff, J. and Murphy, N. R. (eds.), *Site Reliability Engineering*. O’Reilly, 2016, Chapter
  4.  sre.google.

<!-- /library -->

---

← [18. Backup, Restore and Disaster Recovery](ch18-backup-restore-disaster-recovery.md) · [Contents](../../README.md) · [20. Data Architecture for AI](ch20-data-architecture-for-ai.md) →
