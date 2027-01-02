← [21. Retrieval over Enterprise Storage](ch21-retrieval-over-enterprise-storage.md) · [Contents](../../README.md) · [23. Evolving Data Architectures](ch23-evolving-data-architectures.md) →

<a id="sec-data-operations-observability"></a>

# 22. Data Operations and Observability

Data systems fail in two ways. Some fail loudly: a database stops, a pipeline crashes, a disk fills. Others fail silently: a feed arrives late, a join drops a tenth of the rows, a source changes a unit from euros to cents. Loud failures are found in minutes. Silent ones are found days later, by a manager who doubts a number or a customer who sees the wrong price. Operating data well means seeing both. This chapter describes data observability, which watches the data itself, and database monitoring, which watches the engines. It then covers incidents in data systems, service levels for data and the runbooks and ownership that make operation routine. The *Solutions Architecture Handbook* covers observability, service levels and incident response for systems in general ([Section 14.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_1), [Section 14.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3)). This chapter applies them to data. It closes with a retailer whose dashboards showed a sales drop that had not happened, because a feed was late and nobody had noticed.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Data problems are discovered by users and reports, not by monitoring.
> - Pipelines succeed while the data they produce is late, incomplete or wrong.
> - Database incidents recur, and the same people are woken each time.
> - Data products have contracts, but nobody measures whether they are kept.
> - Ownership of data incidents is unclear between platform, domain and source teams.

> [!TIP]
>
> ### Key Takeaway
>
> Watch the data, not only the jobs: freshness, volume, schema, distribution and lineage. Monitor engines for saturation and errors, set service levels for data products and practise incidents like any other critical service. Every alert needs an owner and a runbook.

<a id="sec-data-observability"></a>

## 22.1 Data Observability

Data observability measures the health of data as it flows through pipelines and stores. This section describes its signals, how monitors are set and how lineage turns alerts into diagnoses (<a href="#fig-22-1">Figure 22.1</a>).



<a id="fig-22-1"></a>

![Data observability watches four health signals and uses lineage, the fifth, to find causes](../../assets/diagrams/rendered/ch22-obs.png)

*Figure 22.1: Data observability watches four health signals and uses lineage, the fifth, to find causes*



<a id="sec_22_1_1"></a>

### 22.1.1 Data Observability

**Definition.** Data observability is the ability to understand the health of data in a platform from signals about the data itself.

**Purpose.** It detects silent failures that job monitoring misses and shows their cause and impact.

**What it includes.** Signals describe tables and streams: when they last changed, how many rows arrived, whether their structure changed and whether values look normal. Lineage connects these signals across pipelines, so that an anomaly downstream can be traced upstream. Observability platforms collect metadata from engines, catalogs and orchestrators and apply rules and learned baselines. Results appear in the catalog next to each data set. The *Data Engineering Handbook*, [Chapter 11 (Data Testing and Quality Engineering)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering) covers tests in pipelines; observability watches what tests do not cover.

**Why it is needed.** A pipeline can succeed while writing nothing, writing duplicates or writing yesterday’s data again. Job status says “green”. Only signals about the data say “wrong”.

<a id="sec_22_1_2"></a>

### 22.1.2 The Five Signals

**Definition.** The five signals of data observability are freshness, volume, schema, distribution and lineage. Four signals measure health: freshness, volume, schema and distribution. Lineage, the fifth, links them to causes and consumers.

**Purpose.** Together they cover most silent failures with a small set of measurements.

**What it includes.** Freshness measures the time since data last arrived or changed. Volume measures rows or bytes per load against expectations. Schema detects added, removed or changed columns and types. Distribution checks values: nulls, ranges, unique counts and shares of categories. Lineage records which data sets feed which. Each signal is cheap to compute from metadata or small queries. Signals are kept as history, so that a trend can be seen and a baseline learned. A table whose volume falls by one percent a week for three months shows a slow leak that no single check would flag.

<a id="tbl-22-1"></a>



Table 22.1: The five signals of data observability

| Signal | Detects | Example alert |
|:---|:---|:---|
| Freshness | Late or stopped feeds | Store sales not updated for 2 hours at opening time |
| Volume | Missing or duplicated loads | Orders today 40 % below the same weekday last month |
| Schema | Breaking changes from sources | Column “amount” changed from decimal to text |
| Distribution | Wrong values that pass type checks | Share of null postal codes rose from 1 % to 18 % |
| Lineage | Scope of impact | 34 reports and 2 products depend on the late table |



**Why it is needed.** Teams often start with one signal, usually row counts. Late data with normal volume, or full volume with nulls, slips through. The five together catch most failures with little effort.

<a id="sec_22_1_3"></a>

### 22.1.3 Monitors and Baselines

**Definition.** Monitors are rules or models that evaluate signals; baselines are the normal ranges against which signals are compared.

**Purpose.** They decide when a signal becomes an alert.

**What it includes.** Static rules suit known contracts: freshness under 15 minutes, completeness above 99.5 %. Learned baselines suit data with patterns: weekday and seasonal volumes, typical distributions. Baselines must know about holidays, promotions and store openings, or they alert on every peak. Monitors are set per data set by importance: all signals for critical data sets, freshness and volume for the rest.

**Why it is needed.** Static thresholds set once alert too often in peaks and too rarely in quiet periods. Teams then ignore them. Baselines that follow patterns keep alerts meaningful.

<a id="sec_22_1_4"></a>

### 22.1.4 Lineage for Diagnosis and Impact

**Definition.** Lineage for diagnosis traces an anomaly to its upstream cause; lineage for impact lists the downstream assets and users affected.

**Purpose.** It turns an alert into a decision: what to fix and whom to tell.

**What it includes.** Table-level lineage shows which jobs and tables feed a data set. Column-level lineage shows which source columns feed a field. When a monitor fires, the platform shows upstream data sets with their own signals, so that the first anomaly in the chain stands out. It also lists downstream reports, products and models, with their owners. Open standards for lineage events, such as <span data-source="openlineage-specification">OpenLineage</span>, let engines and orchestrators report lineage in a common format.

**Why it is needed.** Without lineage, teams investigate from the symptom backwards, one table at a time. With lineage, the first anomalous table is visible at once, and consumers can be warned before they act on wrong data.

<a id="sec_22_1_5"></a>

### 22.1.5 Coverage and Prioritization

**Definition.** Coverage and prioritization decide which data sets receive which monitors.

**Purpose.** They focus effort where silent failures cost most.

**What it includes.** Critical data sets, such as the retailer’s 60 data sets marked critical for monitoring, get all five signals and alerts to owners. Data products get monitors that match their contracts. Other data sets get freshness and volume by default, with alerts going to a shared queue. Usage metadata, described in <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a>, helps: heavily used tables deserve more care. Coverage is reviewed as products and uses change.

<a id="tbl-22-2"></a>



Table 22.2: Market examples of data observability and quality testing (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| Data observability platforms | <span data-product="elementary">Elementary</span>, <span data-product="soda">Soda</span> Core | <span data-product="acceldata">Acceldata</span>, <span data-product="anomalo">Anomalo</span>, <span data-product="bigeye">Bigeye</span>, <span data-product="monte-carlo">Monte Carlo</span>, <span data-product="sifflet">Sifflet</span>, Soda Cloud |
| Data quality testing | <span data-product="dbt">dbt</span> tests, <span data-product="great-expectations">Great Expectations</span> | <span data-product="gx-cloud">GX Cloud</span> |
| Lineage standards and services | <span data-product="marquez">Marquez</span>, <span data-product="openlineage">OpenLineage</span> | Lineage in catalogs listed in <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** After the late feed of <a href="#sec-silent-late-feed">Section 22.6</a>, the retailer monitored freshness and volume per source on its 60 critical data sets. Available stock got full monitoring. In the first month, about 70 % of alerts came from a dozen tables with unstable sources. Their owners received the alerts directly, and the noise in the shared queue fell by half.

**Why it is needed.** Monitoring everything with every signal floods teams with alerts. Monitoring nothing leaves silent failures to users. Priorities put the strongest watch on what matters most.

> [!WARNING]
>
> ### Common Pitfall
>
> Green pipelines as proof. A team reports that all pipelines succeeded and assumes the data is right. One pipeline read an empty file and succeeded in seconds. Measure the data that pipelines produce, not only their exit codes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how data observability is introduced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Tests in pipelines only | Few pipelines, strong engineering | Catches known rules; misses unknown failures |
> | Freshness and volume everywhere, full signals on critical sets | Most platforms | Broad coverage at low cost; tuning needed |
> | Full observability platform on all data sets | Large platform, many critical products | Deep coverage; cost and alert volume |

<a id="sec-database-monitoring"></a>

## 22.2 Database Monitoring

Data observability watches the data; database monitoring watches the engines that hold it. This section describes what to measure in databases and data platforms and how to turn it into early warnings (<a href="#fig-22-2">Figure 22.2</a>).



<a id="fig-22-2"></a>

![Database monitoring watches saturation, errors, latency and replication](../../assets/diagrams/rendered/ch22-dbmon.png)

*Figure 22.2: Database monitoring watches saturation, errors, latency and replication*



<a id="sec_22_2_1"></a>

### 22.2.1 Database Monitoring

**Definition.** Database monitoring is the continuous measurement of the health, performance and capacity of database engines and data platforms.

**Purpose.** It warns before engines reach their limits and helps find the cause when they do.

**What it includes.** Metrics come from the engine, the operating system and the cloud service. They cover resource use, query performance, errors, replication and storage. Query-level insights show which statements consume time and resources. Logs record errors, slow queries and administrative events. Dashboards show each store with its owner and objectives. The *Solutions Architecture Handbook* describes telemetry signals for systems ([Section 14.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_1)).

**Why it is needed.** Databases degrade before they fail. Rising latency, growing lag and filling disks give hours or days of warning. Without monitoring, the warning goes unheard until users report errors.

<a id="sec_22_2_2"></a>

### 22.2.2 Saturation, Errors and Latency

**Definition.** Saturation, errors and latency are the core health signals of a database: how full its resources are, how often operations fail and how long they take.

**Purpose.** They are the earliest and most general indicators of trouble.

**What it includes.** Saturation covers CPU, memory, storage, input and output and connections, as <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> described. Errors include failed connections, deadlocks, timeouts and constraint violations. Latency is measured as percentiles, because averages hide the slow tail that users feel. Throughput, in transactions or queries per second, gives context. Alerts use trends, such as storage that will be full within seven days.

<a id="tbl-22-3"></a>



Table 22.3: Saturation, error and latency signals of stores

| Signal | Measure | Typical alert |
|:---|:---|:---|
| Storage | Used space and growth rate | Full within 7 days at current growth |
| Connections | Used versus maximum | Above 80 % for 10 minutes |
| Latency | 99th percentile per operation | Above objective for 15 minutes |
| Errors | Failed operations per minute | Above baseline by a factor of three |
| Lock waits | Time spent waiting for locks | Sudden rise during business hours |



**Why it is needed.** An alert on 95 % disk use arrives too late to add capacity calmly. A forecast of “full in seven days” gives a week. Trend alerts move work from nights to working hours.

<a id="sec_22_2_3"></a>

### 22.2.3 Replication and Log Health

**Definition.** Replication and log health measure how far replicas and log readers lag behind the primary and how much log the primary retains.

**Purpose.** Lag affects freshness of reads and recovery points; retained logs can fill the primary.

**What it includes.** Replica lag shows how stale reads on replicas are and how much data a failover may lose. Log readers for change data capture and backups hold logs until they confirm, as Chapter 14 showed. Monitoring covers lag per replica and reader, retained log size and archive success. Alerts fire when lag exceeds the recovery point objective or when retained logs grow without limit. Stream consumers are watched the same way. Consumer lag per partition, in messages and seconds, shows a product falling behind before its freshness objective is missed.

**Why it is needed.** A replica that lags by an hour turns a promised five-minute recovery point into an hour of loss. A stopped log reader can fill the primary’s disk overnight. Both stay invisible without explicit monitoring.

<a id="sec_22_2_4"></a>

### 22.2.4 Query Insights

**Definition.** Query insights identify the statements that consume the most time, resources or cost in a database or analytical engine.

**Purpose.** They point optimization at the queries that matter.

**What it includes.** Engines group statements by pattern and record executions, duration, rows and resources. Top lists by total time, by mean time and by cost show different problems. Plans of slow statements show missing indexes or bad joins. Changes in a statement’s plan, after statistics or version changes, often explain sudden slowdowns. <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">Chapter 5</a> described indexes and plans; <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> described cost-based lists.

**Why it is needed.** Most database load comes from a few statement patterns. Fixing the top five often frees more capacity than adding hardware.

<a id="sec_22_2_5"></a>

### 22.2.5 Monitoring Managed and Serverless Services

**Definition.** Monitoring managed and serverless services uses provider metrics, logs and quotas to watch data services whose infrastructure the customer does not run.

**Purpose.** Managed services remove operation of servers, not responsibility for health and limits.

**What it includes.** Providers expose metrics for throughput, latency, throttling and errors. Quotas and limits, such as request rates or partition throughput, cause throttling that looks like slowness. Maintenance windows and version upgrades are announced and must be tracked. Provider status pages report regional incidents. Metrics from providers feed the same dashboards and alerts as self-run stores.

<a id="tbl-22-4"></a>



Table 22.4: Market examples of database monitoring (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| Database monitoring | <span data-product="percona-monitoring-and-management">Percona Monitoring and Management</span>, <span data-product="pganalyze">pganalyze</span> collector, <span data-product="prometheus">Prometheus</span> exporters | <span data-product="datadog">Datadog</span> Database Monitoring, pganalyze, <span data-product="redgate-monitor">Redgate Monitor</span>, <span data-product="solarwinds-database-performance-analyzer">SolarWinds Database Performance Analyzer</span> |
| Cloud database insights | — | <span data-product="amazon-cloudwatch">Amazon CloudWatch</span> Database Insights, Google <span data-product="google-cloud-sql">Cloud SQL</span> Query Insights |
| Metrics, logs and dashboards | <span data-product="grafana">Grafana</span>, <span data-product="opentelemetry">OpenTelemetry</span>, Prometheus | Datadog, <span data-product="dynatrace">Dynatrace</span>, <span data-product="grafana-cloud">Grafana Cloud</span>, <span data-product="new-relic">New Relic</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s key-value store for baskets throttled requests for ten minutes during a promotion, although its average use was low. One partition was hot: a basket identifier pattern placed many new baskets on the same key range. Monitoring of throttled requests per partition was added, and the key design was changed.

**Why it is needed.** Teams assume managed services scale without limits and stop watching them. Throttling, quotas and hot partitions then appear as unexplained slowness in applications.

> [!WARNING]
>
> ### Common Pitfall
>
> Averages on dashboards. A team watches average query latency, which stays at 20 milliseconds while checkout times out for one user in a hundred. Averages hide the tail. Watch percentiles and errors.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where database metrics and alerts live.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each team uses its engine’s own tools | Few stores, separate teams | Deep detail; no shared view |
> | Central monitoring platform for all stores | Most estates | One view, shared alerts; integration effort |
> | Central platform plus specialist tools for critical engines | Large estate with critical databases | Breadth and depth; two tools to maintain |

<a id="sec-incidents-in-data-systems"></a>

## 22.3 Incidents in Data Systems

Data incidents differ from service outages. They may start long before they are noticed and spread through copies and decisions. This section describes how to detect, contain and resolve them (<a href="#fig-22-3">Figure 22.3</a>).



<a id="fig-22-3"></a>

![Response to a data incident: triage by lineage, contain and warn, then repair and learn](../../assets/diagrams/rendered/ch22-incident.png)

*Figure 22.3: Response to a data incident: triage by lineage, contain and warn, then repair and learn*



<a id="sec_22_3_1"></a>

### 22.3.1 Data Incident

**Definition.** A data incident is an event in which data is late, missing, wrong, exposed or lost in a way that affects its users.

**Purpose.** Treating such events as incidents brings the discipline of incident response to data.

**What it includes.** Kinds include late data, incomplete loads, wrong values, schema breaks, duplicates, deletions, corruption and exposure of restricted data. Severity depends on the data set’s importance and on what consumers did with the wrong data. A wrong price on the web shop is urgent. A wrong figure in a monthly report found before publication is not. Exposure of personal data follows the security incident process and may need notification, as the *Data Governance Handbook*, [Chapter 10 (Privacy Governance)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch10-privacy-governance.md#sec-privacy-governance) describes.

**Why it is needed.** Data problems handled as tickets wait in queues while consumers keep using wrong data. Declared incidents get owners, communication and a deadline. Many data problems deserve that treatment.

<a id="sec_22_3_2"></a>

### 22.3.2 Detection and Triage

**Definition.** Detection finds a data problem; triage decides its severity, scope and owner.

**Purpose.** Fast triage limits how long wrong data is used.

**What it includes.** Detection comes from monitors, failing tests, reconciliations or users. Triage asks: which data sets are affected, since when, which consumers depend on them and what decisions they may have taken. Lineage answers the scope question. Owners are taken from the catalog. Severity levels for data incidents follow the enterprise’s scale, with criteria such as customer impact and financial impact.

<a id="tbl-22-5"></a>



Table 22.5: Severity levels of data incidents

| Severity | Example | Response |
|:---|:---|:---|
| Critical | Wrong prices shown to customers, restricted data exposed | Immediate; incident lead, executives informed; privacy team notifies the supervisory authority within 72 hours where required |
| High | Available stock stale for an hour at opening | Within 30 minutes; owner and platform on call |
| Medium | Daily report late by half a day | Same working day; owner |
| Low | Rarely used table with a schema warning | Planned work; queue |



**Why it is needed.** Without triage rules, every alert seems equally urgent or equally ignorable. Severity tied to impact makes response proportional.

<a id="sec_22_3_3"></a>

### 22.3.3 Containment

**Definition.** Containment stops wrong data from spreading further and prevents decisions based on it.

**Purpose.** It limits damage while the cause is still being repaired.

**What it includes.** Pipelines can stop publication when checks fail, a pattern often called a circuit breaker. Affected tables can be marked as stale or suspect in the catalog and in reports. Consumers can be told to pause actions, such as automated replenishment. Table formats with time travel allow rolling back to the last good version, as <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> described. The *Data Engineering Handbook*, [Chapter 11 (Data Testing and Quality Engineering)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering) describes a circuit breaker that halts price publication when too many prices move.

**Why it is needed.** Repair takes hours; wrong data spreads in minutes. Containment buys time. A report marked “data delayed” is better than a report that looks normal and is wrong.

<a id="sec_22_3_4"></a>

### 22.3.4 Repair and Backfill

**Definition.** Repair fixes the cause of a data incident; backfill reprocesses data for the affected period so that results become correct.

**Purpose.** Together they restore correct data, not only a working pipeline.

**What it includes.** Repair may be in the source, the pipeline or the configuration. Backfill reruns pipelines for the affected period, in order of dependencies. Downstream aggregates, products and models must be recomputed too. Some effects cannot be backfilled: orders placed on wrong prices, messages sent to customers, models trained on bad data. They need business decisions.

**Why it is needed.** Fixing the pipeline without backfilling leaves a hole in history. Reports for the incident period stay wrong for years. A complete repair includes the data.

<a id="sec_22_3_5"></a>

### 22.3.5 Communication and Learning

**Definition.** Communication informs consumers of a data incident, its impact and its resolution; learning turns the incident into lasting improvements.

**Purpose.** Consumers can only correct their own decisions if they know; the platform only improves if lessons are kept.

**What it includes.** Notices go to owners of affected reports, products and models, found by lineage. They state the period, the data sets, the impact and what to do. After resolution, a blameless review records the timeline, causes, detection delay and actions. Actions often include new monitors, contract changes and runbook updates. The *Solutions Architecture Handbook* describes postmortems for systems ([Section 14.5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_5)).

**Example.** The retailer’s data incident notices use one template: affected data sets, period, impact in plain words, actions for consumers and next update time. Each notice goes to owners listed by lineage, not to a broad mailing list.

**Why it is needed.** Consumers who learn about an incident weeks later have already acted on wrong data. Reviews without actions repeat the incident. Communication and learning close both gaps.

> [!WARNING]
>
> ### Common Pitfall
>
> The quiet fix. An engineer finds a bug that doubled some sales figures for three days, fixes the pipeline and backfills quietly. Finance has already sent the weekly report to the board. Nobody corrects it. Every data incident with consumers needs a notice.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when a pipeline stops publishing on failed checks.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Publish always, alert on failures | Low-impact data, consumers tolerate errors | Data always fresh; wrong data may spread |
> | Stop publication on critical checks, keep last good version | Prices, stock, finance | No wrong data published; data may be stale |
> | Publish with a warning flag consumers must check | Many consumers with own judgement | Flexible; relies on consumers reading flags |

<a id="sec-service-levels-for-data"></a>

## 22.4 Service Levels for Data

Service levels turn expectations about data into measurable promises. This section applies service level indicators and objectives to data sets and products (<a href="#fig-22-4">Figure 22.4</a>).



<a id="fig-22-4"></a>

![Service levels for data measure freshness, completeness and correctness against objectives](../../assets/diagrams/rendered/ch22-slo.png)

*Figure 22.4: Service levels for data measure freshness, completeness and correctness against objectives*



<a id="sec_22_4_1"></a>

### 22.4.1 Service Level Indicators for Data

**Definition.** A service level indicator for data is a measured quantity that reflects what consumers care about, such as freshness or completeness.

**Purpose.** It makes the quality of a data set observable in numbers.

**What it includes.** Freshness measures the age of the newest data at a given time. Completeness measures the share of expected records present. Correctness measures the share of records passing validity rules or reconciliations. Availability measures whether consumers can query the data. Latency measures how fast queries or interfaces respond. Each indicator is computed regularly from monitors.

<a id="tbl-22-6"></a>



Table 22.6: Service level indicators for data

| Indicator | Measured as | Example for available stock |
|:---|:---|:---|
| Freshness | Age of data at measurement time | 95 % of minutes with data under 60 s old |
| Completeness | Expected records present | ≥ 99.5 % of active product-location pairs |
| Correctness | Records passing reconciliation | ≥ 99.9 % match the distribution centre and store stock counts each night |
| Availability | Successful queries | 99.9 % of interface calls succeed |
| Latency | Response time | 99 % of calls under 50 ms |



**Why it is needed.** “The data should be fresh” means different things to different people. An indicator with a definition ends the argument and starts the measurement.

<a id="sec_22_4_2"></a>

### 22.4.2 Service Level Objectives for Data

**Definition.** A service level objective for data is a target for an indicator over a period, such as a month.

**Purpose.** It states what good enough means and allows trade-offs between reliability and change.

**What it includes.** Objectives are set with consumers and owners, from the uses of the data. They are stricter for operational products than for monthly reports. The period, such as a rolling 28 days, smooths single events. Objectives appear in data contracts, as <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> described. The *Solutions Architecture Handbook* explains objectives and agreements for services ([Section 14.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_2)).

**Why it is needed.** Without objectives, every delay is a crisis or none is. With objectives, teams know when to stop new work and fix reliability.

<a id="sec_22_4_3"></a>

### 22.4.3 Error Budgets for Data

**Definition.** An error budget for data is the amount of failure an objective allows over its period.

**Purpose.** It balances reliability against change: while budget remains, teams change; when it is spent, they stabilize.

**What it includes.** An objective of 99.5 % completeness allows 0.5 % of missing records over the period. Incidents consume budget. A spent budget triggers actions agreed in advance, such as freezing changes to the product’s pipelines. Alerts follow the burn rate: a fast burn pages the owner, a slow burn opens a ticket (*Solutions Architecture Handbook*, [Section 14.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_2)). Budgets make reliability a shared decision between owners and consumers, not a reproach after each incident.

**Why it is needed.** Owners under pressure for new features let reliability slide until a major incident. Error budgets make the slide visible early and give a rule for when to act.

<a id="sec_22_4_4"></a>

### 22.4.4 Objectives Across Dependencies

**Definition.** Objectives across dependencies relate the objectives of a data product to those of its sources and platform.

**Purpose.** A product cannot be more reliable than its inputs without design effort.

**What it includes.** A product with a freshness objective of 60 seconds needs sources and a streaming platform with better objectives. Dependencies are listed with their own objectives. Where a source cannot meet the need, the product adds buffers, fallbacks or a weaker objective. Platform services, such as the lakehouse and the streaming platform, publish their own objectives to products.

**Why it is needed.** Products often promise more than their sources deliver. The gap shows up as missed objectives that the product owner cannot fix. Listing dependencies exposes the gap before the promise.

<a id="sec_22_4_5"></a>

### 22.4.5 Reporting Service Levels

**Definition.** Reporting service levels publishes indicators and objectives so that owners and consumers see them.

**Purpose.** Visible service levels build trust and drive improvement.

**What it includes.** Each product’s catalog page shows its current indicators, objectives and remaining budget. Monthly reports summarize objectives met and missed across domains. Missed objectives lead to reviews, not blame. Trends show whether reliability improves.

<a id="tbl-22-7"></a>



Table 22.7: Market examples of service level tracking (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| SLO definition and tracking | OpenSLO specification, <span data-product="pyrra">Pyrra</span>, <span data-product="sloth">Sloth</span> | <span data-product="datadog">Datadog</span> Service Level Objectives, <span data-product="dynatrace">Dynatrace</span>, Google Cloud Service Monitoring, <span data-product="nobl9">Nobl9</span> |
| Data contract and product monitoring | <span data-product="data-contract-cli">Data Contract CLI</span>, <span data-product="soda">Soda</span> Core | Data observability platforms listed in <a href="#sec-data-observability">Section 22.1</a> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s available stock product publishes freshness, completeness and correctness each day in the catalog. In its first year, it missed its freshness objective in two months, both times because of source outages. The reviews led to the connector and source alerts described in <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>.

**Why it is needed.** Service levels hidden in a team’s dashboard change nothing for consumers. Published service levels let consumers choose products and let owners show their reliability.

> [!WARNING]
>
> ### Common Pitfall
>
> Objectives without measurement. A data contract promises freshness of 15 minutes. Nobody measures it. When consumers complain, the owner cannot tell whether the objective was missed. An objective needs an indicator computed every day.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strict the service levels of a data product are.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Best effort, no objectives | Exploratory or rarely used data | No commitment; consumers cannot rely on it |
> | Objectives with reporting, no budget policy | Most data products | Visible reliability; action depends on goodwill |
> | Objectives with error budgets and agreed actions | Operational and critical products | Strong reliability; owners must accept change freezes |

<a id="sec-runbooks-and-ownership"></a>

## 22.5 Runbooks and Ownership

Operation works when every alert reaches someone who knows what to do. This section covers ownership of data operations, on-call, runbooks and the automation that reduces toil (<a href="#fig-22-5">Figure 22.5</a>).



<a id="fig-22-5"></a>

![Alerts reach owners on call, who follow runbooks and automate repeated steps](../../assets/diagrams/rendered/ch22-runbooks.png)

*Figure 22.5: Alerts reach owners on call, who follow runbooks and automate repeated steps*



<a id="sec_22_5_1"></a>

### 22.5.1 Ownership of Data Operations

**Definition.** Ownership of data operations assigns responsibility for the health of each store, pipeline and data product to a named team.

**Purpose.** It ensures that every alert and incident has someone who will act.

**What it includes.** Platform teams own shared services: the lakehouse, the streaming platform, the catalog and the database fleet. Domain teams own their pipelines and products. Source teams own their systems and the feeds they emit. The catalog records owners and on-call contacts. Shared responsibilities, such as a change data capture flow, name both parties, as <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> showed.

<a id="tbl-22-8"></a>



Table 22.8: Operational owners of data assets

| Asset                         | Operational owner      | Consulted             |
|:------------------------------|:-----------------------|:----------------------|
| Lakehouse platform            | Platform team          | Domain teams          |
| Database instance of a system | System team            | Database specialists  |
| Pipeline of a domain          | Domain data team       | Platform team         |
| Data product                  | Product owner and team | Consumers             |
| Change data capture flow      | Platform team operates | Source database owner |



**Why it is needed.** Unowned assets produce unanswered alerts. Shared assets with vague ownership produce alerts that each team assumes the other will handle. Named owners close both gaps.

<a id="sec_22_5_2"></a>

### 22.5.2 On-Call for Data

**Definition.** On-call for data is the rota of people who respond to data alerts outside working hours.

**Purpose.** It matches response capacity to the urgency of the data.

**What it includes.** Operational data, such as stock, prices and orders, needs on-call around the clock. Analytical data usually needs response during working hours only. On-call rotas cover platform teams and owners of critical products. Alert routing sends each alert to the right rota by severity and owner. Load on on-call staff is measured and kept sustainable.

**Why it is needed.** Analytical teams often have no on-call while their products feed operational decisions. A late feed at night then waits until morning, when replenishment has already run. On-call follows the use of the data, not the team’s label.

<a id="sec_22_5_3"></a>

### 22.5.3 Runbooks

**Definition.** A runbook is a documented procedure for diagnosing and handling a specific alert or incident.

**Purpose.** It lets any on-call engineer act quickly and consistently.

**What it includes.** A runbook states what the alert means, how to confirm it and its likely causes. It then gives steps to contain and repair, how to verify and when to escalate. It links dashboards, lineage views and commands. It is kept next to the alert definition and updated after each incident. Good runbooks are short and tested.

**Why it is needed.** At three in the morning, nobody remembers the right steps for a rare alert. A runbook replaces memory with instructions and lets less experienced staff handle more.

<a id="sec_22_5_4"></a>

### 22.5.4 Automation and Toil

**Definition.** Toil is repetitive manual operational work that scales with the size of the platform; automation removes it.

**Purpose.** Reducing toil frees operators for improvements and reduces errors.

**What it includes.** Common automation includes retries with backoff and automatic backfills after late arrivals. It also includes rollback of tables to the last good snapshot, scaling for known peaks and closing of resolved alerts. Automation follows runbooks that have proven themselves. Each automated action is logged and can be stopped. Measuring toil, such as hours per week of manual work, shows where to automate next.

**Why it is needed.** Platforms that grow while operations stay manual need ever more staff. Automation lets a platform team of fourteen run hundreds of pipelines and stores.

<a id="sec_22_5_5"></a>

### 22.5.5 Operational Reviews

**Definition.** Operational reviews are regular meetings in which owners look at incidents, alerts, service levels and toil to decide improvements.

**Purpose.** They turn operational data into priorities.

**What it includes.** A monthly review covers incidents and their actions, alerts that fired without action, missed objectives, toil hours and capacity trends. Noisy alerts are tuned or removed. Recurring incidents get engineering work. Results feed roadmaps of platform and domain teams. The review also looks at what went well: incidents caught early, runbooks that worked and automation that prevented pages. Recording successes keeps the review from becoming a list of failures that teams avoid attending.

<a id="tbl-22-9"></a>



Table 22.9: Market examples of incident and runbook tools (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| On-call and incident management | <span data-product="keep">Keep</span> (Elastic) | <span data-product="grafana-cloud">Grafana Cloud</span> IRM, <span data-product="incident-io">incident.io</span>, <span data-product="pagerduty">PagerDuty</span>, <span data-product="rootly">Rootly</span> |
| Runbook automation | <span data-product="rundeck">Rundeck</span> (community) | PagerDuty Runbook Automation, <span data-product="shoreline">Shoreline</span> (NVIDIA) |
| Workflow orchestration used for automated repair | <span data-product="apache-airflow">Apache Airflow</span>, <span data-product="dagster">Dagster</span> | Managed orchestrators listed in <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s platform team counted alerts that fired without anyone taking action. In the first review, they were about 40 % of all alerts. Half were removed and half tuned. On-call pages at night fell by about a third in two months.

**Why it is needed.** Alerts accumulate like stores and tables. Without reviews, on-call staff learn to ignore them, including the important ones.

> [!WARNING]
>
> ### Common Pitfall
>
> Alerts without owners. A platform team adds monitors to every table and sends all alerts to one shared channel. Within weeks, the channel has hundreds of messages a day, and nobody reads it. Route each alert to an owner with a runbook, or do not create it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who is on call for data products.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Platform team for everything | Small platform, few products | One rota; platform team lacks domain knowledge |
> | Domain teams for their products, platform for services | Data mesh with mature domains | Knowledge close to data; more rotas |
> | Follow-the-use: on call only where data feeds operations | Mixed criticality | Effort where needed; criteria must be clear |

<a id="sec-silent-late-feed"></a>

## 22.6 Worked Example — A Silent Late Feed

**Context and constraints.** The reference retailer’s point-of-sale data from its 62 franchise shops came through a separate integration from the franchisees’ till system. The franchise shops keep their own till and stock systems (<a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>). The feed arrived in hourly files in a landing zone, was loaded into the lakehouse and merged into the store sales tables. Sales dashboards, the net sales product and automated replenishment for those shops read these tables. Pipelines were monitored for job failures. The data itself was monitored only by row counts on the full sales table of all 220 stores and 62 franchise shops. Its alert band was 15 % around the weekday average.

**Alternatives considered.** After the incident described below, the team compared three ways to prevent a repeat.

<a id="tbl-22-10"></a>



Table 22.10: Options considered for preventing a silent late feed

| Option | Detection time | Effort | Verdict |
|:---|:---|:---|:---|
| More job monitoring on the integration | Only if jobs fail | Low | Rejected: the jobs did not fail |
| Freshness and volume per source and store group on critical data sets | Within an hour | Medium | Chosen |
| Full observability platform on all tables at once | Within an hour | High | Deferred to the second year |



**Decision.** Freshness and volume monitors were set per source and per store group on about 60 data sets critical for monitoring. That is more than the 40 data sets with recovery tiers, of which six are tier 1. Replenishment was changed to stop for a store group when its sales data was stale. Each monitor had an owner, a runbook and a severity.

**Outcome.** In the following year, the monitors caught four late feeds within an hour each. None reached replenishment.

<a id="tbl-22-11"></a>



Table 22.11: Late feed detection and its effects before and after

| Measure | Before | After |
|:---|:---|:---|
| Detection of the late feed | About 26 h, by a manager | Within 1 h, by a monitor |
| Critical data sets with freshness and volume monitors | 0 | About 60 |
| Replenishment runs on stale data | Not prevented | Stopped automatically |
| Late feeds reaching decisions in the next year | — | 0 of 4 |





<a id="fig-22-6"></a>

![A stopped feed froze 62 franchise shops for 26 hours while every job succeeded. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch22-worked.png)

*Figure 22.6: A stopped feed froze 62 franchise shops for 26 hours while every job succeeded. Dashed arrows: the failure path*



**Costs and measures.** The monitors took about three weeks to set up with two engineers, using the platform’s existing observability features. The hardest part was not the monitors but the baselines. Store groups open on different days around regional holidays, and the first version alerted on every one of them. A calendar of store opening days, maintained by the store operations team, now feeds the baselines. The runbooks took another week. The over-ordering of the incident cost about two days of excess deliveries of fresh goods to 62 shops, part of which was written off (<a href="#fig-22-6">Figure 22.6</a>).

**Failure scenario.** On a Tuesday afternoon, a regional manager asked a question. Why had total sales dropped by about 9 % since the previous day? The dashboard showed it clearly; the shops reported normal trade. The investigation found that the franchise till system’s export had stopped writing files after a certificate change on the franchise file transfer server. No file meant no load. The load job ran every hour, found no new files and finished successfully. The merge job merged nothing and finished successfully. Row counts on the full sales table looked normal: the 62 franchise shops are smaller and produce about 9 % of rows, inside the 15 % band. The data for 62 shops had been frozen for about 26 hours (<a href="#fig-22-7">Figure 22.7</a>).



<a id="fig-22-7"></a>

![Timeline of the silent late feed](../../assets/diagrams/rendered/ch22-late-timeline.png)

*Figure 22.7: Timeline of the silent late feed*



Replenishment for the 62 shops had run twice on the frozen data. It saw low sales and high stock and ordered less of some goods. For others, its correction rules over-ordered fresh goods for two days. The transfer was repaired within an hour of discovery, and the backlog of files loaded. Dashboards and the net sales product were recomputed, and a notice went to their owners. The review found that each component had worked as designed. What was missing was a measurement of the data’s age per source. It also noted that the 26 hours had been found by a person who knew the shops, not by a system.

> [!NOTE]
>
> ### Review Checklist — Data Operations and Observability
>
> - □ Freshness, volume, schema and distribution are monitored on critical data sets, per source where sources differ.
> - □ Monitors use baselines that know about weekdays, holidays and promotions.
> - □ Lineage shows upstream causes and downstream consumers of each alert.
> - □ Databases are monitored for saturation, errors, latency percentiles and replication lag, with trend alerts.
> - □ Data incidents have severity levels, containment steps and notices to consumers found by lineage.
> - □ Critical pipelines stop publication or downstream actions when checks fail.
> - □ Data products publish service level indicators and objectives in the catalog.
> - □ Every alert has an owner, a runbook and a severity; alerts without action are reviewed.
> - □ On-call follows the operational use of data, not the team’s label.

*Developed as a case:* [Twelve data products and a feed that went quiet](https://cesarcastrocuba.github.io/docforge-data-architecture/site/data-products/index.html).

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- Silent failures are the dangerous ones; watch the data, not only the jobs.
- Freshness, volume, schema, distribution and lineage catch most silent failures cheaply.
- Monitor databases for saturation, errors, latency percentiles and replication lag.
- Treat data problems with consumers as incidents: contain, repair, backfill and notify.
- Service levels for data turn expectations into measured promises with budgets.
- Every alert needs an owner and a runbook, or it becomes noise.
- Measure freshness per source, or one silent source hides inside the totals.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  Why can a pipeline succeed while its data is wrong, and which signals would show it (Section 22.1)?
2.  Which database signals give early warning of a failure, and why are percentiles preferred to averages (<a href="#sec-database-monitoring">Section 22.2</a>)?
3.  What does containment of a data incident include, and why does it come before repair (Section 22.3)?
4.  How does an error budget help balance reliability and change for a data product (<a href="#sec-service-levels-for-data">Section 22.4</a>)?
5.  Why did the late feed pass all existing monitoring, and which design changes caught later ones (<a href="#sec-silent-late-feed">Section 22.6</a>)?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- Moses, B., Gavish, L. and Vorwerck, M. *Data Quality Fundamentals*. O’Reilly Media, 2022.
- Jones, C., Wilkes, J., Murphy, N. and Smith, C. “Service Level Objectives.” In Beyer, B., Jones, C., Petoff, J. and Murphy, N. R. (eds.), *Site Reliability Engineering*. O’Reilly, 2016, Chapter
  4.  sre.google.
- Hidalgo, A. *Implementing Service Level Objectives*. O’Reilly, 2020.
- OpenLineage. *OpenLineage Specification*. LF AI and Data Foundation.
- OpenTelemetry Authors. *OpenTelemetry Specification*. Cloud Native Computing Foundation.
- Allspaw, J. “Blameless PostMortems and a Just Culture”. Code as Craft, Etsy, 2012.
- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.

<!-- /library -->

---

← [21. Retrieval over Enterprise Storage](ch21-retrieval-over-enterprise-storage.md) · [Contents](../../README.md) · [23. Evolving Data Architectures](ch23-evolving-data-architectures.md) →
