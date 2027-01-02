← [10. Distributed Data Systems](ch10-distributed-data-systems.md) · [Contents](../../README.md) · [12. Data Lakes and the Hadoop Ecosystem](ch12-data-lakes-and-the-hadoop-ecosystem.md) →

<a id="sec-data-warehouses"></a>

# 11. Data Warehouses

The data warehouse is the oldest analytical platform still in wide use. Its idea, from the late 1980s, has not changed: copy data from operational systems into one place, integrate it, keep its history and make it easy to query. What has changed is almost everything beneath the idea. Rows gave way to columns, single servers to clusters, and owned hardware to services that scale for an hour and stop. Many enterprises run a warehouse built twenty years ago beside a cloud platform built last year, and pay for both. This chapter covers warehouse architecture, columnar storage and parallel processing, cloud warehouses, semantic layers and workload management. It ends with the retailer retiring its on-premises warehouse after nineteen years.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise needs integrated, historical data for reporting and analysis across systems.
> - An on-premises warehouse reaches end of support, capacity or budget.
> - Reports disagree because each team computes measures in its own tool.
> - Analytical queries are slow or expensive, and nobody knows which workload causes it.
> - You must choose between a cloud warehouse and a lakehouse, or combine them.

> [!TIP]
>
> ### Key Takeaway
>
> A warehouse integrates data for analysis and keeps its history; columns and parallel processing make it fast. Define measures once in a semantic layer, separate workloads that harm each other and retire what nobody uses before migrating the rest.

<a id="sec-warehouse-architecture"></a>

## 11.1 Warehouse Architecture

A warehouse is more than a large database. This section describes its layers, the main architectural schools and how data reaches it (<a href="#fig-11-1">Figure 11.1</a>).



<a id="fig-11-1"></a>

![The layers of a data warehouse](../../assets/diagrams/rendered/ch11-dwh.png)

*Figure 11.1: The layers of a data warehouse*



<a id="sec_11_1_1"></a>

### 11.1.1 The Data Warehouse

**Definition.** A data warehouse is a subject-oriented, integrated, time-variant and non-volatile collection of data that supports decisions.

**Purpose.** It gives the enterprise one place where data from many systems can be compared over time.

**What it includes.** Bill Inmon’s definition from 1992 still describes the purpose. Subject-oriented: organized by customers, products and sales rather than by application. Integrated: codes and meanings made consistent. Time-variant: history kept. Non-volatile: data is loaded and read, not changed in place. The *Enterprise Architecture Handbook* places the warehouse in the enterprise’s data platform direction ([Section 10.7](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-platform-portfolio)).

**Why it is needed.** Operational systems keep the present and each speaks its own language. Questions such as “how did margin per category change over three years across all channels” need a place where history and meaning are integrated.

<a id="sec_11_1_2"></a>

### 11.1.2 Inmon and Kimball Architectures

**Definition.** The Inmon architecture builds a normalized enterprise warehouse first and derives data marts from it; the Kimball architecture builds conformed dimensional marts directly.

**Purpose.** The two schools frame the main choice in warehouse design.

**What it includes.** In the Inmon approach, a central team designs an integrated model in third normal form. Departmental marts are dimensional views of it. In the Kimball approach, marts are built process by process, joined by conformed dimensions in a bus architecture. Hybrid designs are common: an integration layer, sometimes a Data Vault, with dimensional marts on top. <a href="ch02-data-modeling.md#sec-data-modeling">Chapter 2</a> describes the modeling side (<a href="ch02-data-modeling.md#sec-data-vault-integration-models">Section 2.4</a>).

**Why it is needed.** Inmon gives strong integration at the cost of time. Kimball gives early value at the cost of integration limited to conformed dimensions. Knowing both lets a team choose consciously and explain its choice.

<a id="sec_11_1_3"></a>

### 11.1.3 Layers of a Warehouse

**Definition.** The layers of a warehouse separate raw copies, integrated data and data shaped for consumption.

**Purpose.** They let each layer change for its own reason and make problems traceable.

**What it includes.** Staging keeps source extracts as delivered, for a limited time. Integration cleans, conforms and historizes, using a normalized model, a vault or cleaned tables. Presentation offers stars, wide tables and the semantic layer. Each layer has rules: who writes it, how long data stays, who may read it. Lakehouses use the same idea with bronze, silver and gold names (Chapter 13).

**Why it is needed.** Warehouses without layers let reports read staging tables directly. When a source changes, reports break, and nobody knows which. Layers contain the change.

<a id="sec_11_1_4"></a>

### 11.1.4 ETL and ELT

**Definition.** Extract, transform, load, ETL, transforms data before loading it into the warehouse; extract, load, transform, ELT, loads raw data first and transforms it inside the warehouse.

**Purpose.** The choice decides where transformation runs and what is kept.

**What it includes.** ETL was the norm when warehouse capacity was expensive: a separate server transformed data, and only results were loaded. ELT became the norm with cloud warehouses and lakehouses: raw data is loaded cheaply, and transformations run as SQL in the warehouse. ELT keeps raw data for reprocessing and lets analysts see transformations as code. Transformation frameworks manage SQL models, dependencies and tests. The *Data Engineering Handbook*, Chapters <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a> (Ingestion) and 6 (Transformation and ELT) covers building the pipelines.

**Why it is needed.** ELT has made transformations transparent and versioned. It has also made it easy to run expensive transformations without thinking, which shows up on the bill (<a href="#sec-workload-management">Section 11.5</a> and <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a>).

<a id="sec_11_1_5"></a>

### 11.1.5 Operational Data Stores

**Definition.** An operational data store integrates current data from several systems for operational reporting, without the full history of a warehouse.

**Purpose.** It serves near-real-time operational questions that the warehouse answers too late.

**What it includes.** Data arrives by change data capture or frequent loads. The model is integrated but current. Typical uses: a customer service view across systems, today’s orders across channels. History is kept briefly or not at all. Streaming platforms and real-time analytical engines now serve many of these needs (<a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>).

**Why it is needed.** A warehouse loaded nightly cannot tell a store manager how many online orders await pickup now. An operational data store, or a real-time path, can. Mixing both purposes in one warehouse leads to loads every five minutes that disturb everything else.

<a id="sec_11_1_6"></a>

### 11.1.6 The Warehouse in Today’s Platforms

**Definition.** The warehouse in today’s platforms is one component among lakes, lakehouses, streaming and data products.

**Purpose.** It clarifies what remains the warehouse’s role.

**What it includes.** Cloud warehouses can read open table formats in object storage. Lakehouses offer warehouse-like SQL over open files. Data products may be served from warehouse tables. The warehouse’s distinctive role is integrated, governed, high-performance SQL for structured data and business intelligence. <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> compares lakehouse and warehouse.

**Why it is needed.** Debates about whether “the warehouse is dead” miss the point. Its functions remain. The question is where they run and in what format the data is kept.

**Example.** The retailer’s on-premises warehouse had been built in the Inmon style nineteen years earlier: a normalized core of 600 tables and 40 departmental marts. Each new source took a central team four to six months. Departments had built their own marts beside it in reporting tools, and finance, buying and marketing reported three different numbers for gross margin.

> [!WARNING]
>
> ### Common Pitfall
>
> Reports on staging. An analyst builds a popular report directly on staging tables because the integrated model lacks one column. A source upgrade renames columns, and the report breaks on the morning of the board meeting. Add the column to the integration layer quickly, and keep staging closed to reports.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the integration approach of a new warehouse.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Normalized enterprise core with marts | Stable sources, strong central team | Integrated; slow delivery |
> | Conformed dimensional marts (bus) | Clear processes, need for early value | Fast; integration only where dimensions conform |
> | Vault integration with marts on top | Many changing sources, audit needs | Resilient to change; more layers and automation |

<a id="sec-columnar-mpp"></a>

## 11.2 Columnar Storage and Massively Parallel Processing

Analytical queries read few columns of many rows. Warehouses store data by column and spread it across many processors. This section explains both (<a href="#fig-11-2">Figure 11.2</a>).



<a id="fig-11-2"></a>

![Columnar storage reads only the columns a query needs](../../assets/diagrams/rendered/ch11-columnar.png)

*Figure 11.2: Columnar storage reads only the columns a query needs*



<a id="sec_11_2_1"></a>

### 11.2.1 Columnar Storage

**Definition.** Columnar storage keeps the values of each column together, instead of keeping each row together.

**Purpose.** It lets analytical queries read only the columns they need and compress them well.

**What it includes.** A query summing sales by month reads two columns out of forty. Values of one column are similar, which compresses well. Column chunks carry statistics, such as minimum and maximum, that let the engine skip chunks that cannot match. Updates of single rows are expensive, so columnar stores favour batch loads and appends. C-Store, described by Mike Stonebraker and colleagues in 2005, shaped many column stores.

**Why it is needed.** Columnar storage often reads ten to a hundred times less data than row storage for analytical queries. That difference is why every modern warehouse and lakehouse format is columnar.

<a id="sec_11_2_2"></a>

### 11.2.2 Compression and Encoding

**Definition.** Compression and encoding reduce the size of column data, using methods suited to each column’s values.

**Purpose.** They cut storage and, more importantly, the data read per query.

**What it includes.** Dictionary encoding replaces repeated values with small codes. Run-length encoding stores a value and its count. Delta encoding stores differences between sorted values. Bit packing uses only the bits needed. General compression, such as Zstandard or LZ4, runs on top. Many engines process encoded data directly without decompressing it.

<a id="tbl-11-1"></a>



Table 11.1: Encodings of columnar engines

| Encoding | Works best for | Example |
|:---|:---|:---|
| Dictionary | Columns with few distinct values | Country, store, category |
| Run-length | Sorted columns with repeats | Date in a table sorted by date |
| Delta | Sorted numbers or timestamps | Order numbers, event times |
| Bit packing | Small integers | Quantity, status codes |



**Why it is needed.** A table of 10 billion sales lines can shrink from several terabytes to a few hundred gigabytes. Queries read less and finish sooner, and cloud bills that charge by data scanned fall accordingly.

<a id="sec_11_2_3"></a>

### 11.2.3 Vectorized Execution

**Definition.** Vectorized execution processes batches of column values in tight loops rather than one row at a time.

**Purpose.** It uses modern processors efficiently and multiplies query speed.

**What it includes.** Operators work on vectors of, say, a thousand values. Processor instructions apply one operation to several values at once. Fewer function calls and better cache use cut overhead. MonetDB/X100, described by Peter Boncz and colleagues in 2005, showed the approach. It is now standard in analytical engines, including embedded engines that run on a laptop.

**Why it is needed.** Vectorized engines can scan billions of rows per second on one server. Many analytical workloads that once needed clusters now run on single machines, which changes the economics of small and medium platforms.

<a id="sec_11_2_4"></a>

### 11.2.4 Massively Parallel Processing

**Definition.** Massively parallel processing, MPP, divides data across many nodes, each with its own processors and storage. The nodes work on parts of a query in parallel.

**Purpose.** It scales analytical queries to very large data by adding nodes.

**What it includes.** A coordinator plans the query and sends fragments to worker nodes. Each node scans its share, filters and aggregates locally. Partial results are exchanged, shuffled by key for joins and aggregations, and combined. Shuffles are the expensive step, because they move data across the network. MPP warehouses appeared in the 1980s and 1990s on special hardware and moved to commodity servers and clouds.

**Why it is needed.** A query that takes an hour on one node can take a minute on sixty. That holds only if data is spread evenly and shuffles are limited. MPP’s speed depends on distribution design as much as on node count.

<a id="sec_11_2_5"></a>

### 11.2.5 Distribution and Skew

**Definition.** Distribution decides how table rows are spread across nodes; skew is uneven distribution that leaves some nodes doing most of the work.

**Purpose.** Good distribution avoids shuffles and keeps all nodes busy.

**What it includes.** Hash distribution on a key spreads rows and co-locates rows with the same key, so joins on that key need no shuffle. Replicating small dimension tables to every node avoids shuffling them. Round-robin distribution spreads evenly but co-locates nothing. Skew arises when a distribution key has dominant values, such as a default customer for anonymous sales. Cloud warehouses with separated storage often manage distribution automatically.

**Why it is needed.** One node with three times its share makes every query wait for it. A distribution key chosen without looking at value frequencies can halve a cluster’s effective capacity.

<a id="sec_11_2_6"></a>

### 11.2.6 Pruning, Clustering and Sorting

**Definition.** Pruning skips data that cannot match a query; clustering and sorting arrange data so that pruning works.

**Purpose.** They reduce the data read without indexes.

**What it includes.** Each block or file keeps statistics on its columns, such as minimum and maximum, called zone maps. A filter on date skips blocks whose range excludes the date. Sorting or clustering data by commonly filtered columns makes ranges narrow and pruning effective. Partitioning by date gives the coarsest pruning. Some engines recluster automatically in the background, at a cost.

**Why it is needed.** A table clustered by date and store answers “sales of store 41 last week” by reading a handful of blocks. Unclustered, the same query reads the whole table. Clustering often matters more than adding compute.

**Example.** The retailer’s on-premises warehouse stored sales lines in rows on a single large server. A monthly margin report scanned 4 billion rows and took 70 minutes. On a columnar engine with data clustered by date, the same report read 3 % of the data and finished in 40 seconds.

> [!WARNING]
>
> ### Common Pitfall
>
> A skewed distribution key. A team distributes the sales fact by customer. Anonymous store sales all carry customer zero, which is 60 % of rows. One node holds most of the table, and every query waits for it. Check value frequencies before choosing a distribution key.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to speed up a slow analytical query.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cluster or sort by filtered columns | Filters on a few columns dominate | Less data read; reclustering cost |
> | Materialized aggregate | Same aggregation runs often | Very fast; must be kept fresh |
> | More compute | Data read is already minimal | Simple; cost grows with every run |

<a id="sec-cloud-warehouses"></a>

## 11.3 Cloud Warehouses

Cloud warehouses separate storage from compute and charge by use. This section explains the architecture, pricing and the questions to ask when choosing (<a href="#fig-11-3">Figure 11.3</a>).



<a id="fig-11-3"></a>

![Cloud warehouses separate shared storage from elastic compute](../../assets/diagrams/rendered/ch11-cloudwh.png)

*Figure 11.3: Cloud warehouses separate shared storage from elastic compute*



<a id="sec_11_3_1"></a>

### 11.3.1 Separation of Storage and Compute

**Definition.** Separation of storage and compute keeps data in shared, durable storage. Queries run on compute clusters that can be started, resized and stopped independently.

**Purpose.** It lets storage grow cheaply and compute follow demand.

**What it includes.** Data lives in columnar files in object storage, managed by the service. Compute clusters cache hot data locally. Several clusters read the same data without copies. Metadata and transaction services coordinate them. Snowflake described this design in 2016, and most cloud warehouses now follow it in some form.

**Why it is needed.** In coupled designs, more storage meant more compute, and a busy month meant buying hardware for the year. Separation lets a team pay for storage by the terabyte and compute by the hour.

<a id="sec_11_3_2"></a>

### 11.3.2 Elastic and Isolated Compute

**Definition.** Elastic and isolated compute lets each workload run on its own compute cluster, sized and scaled for it.

**Purpose.** It prevents workloads from harming each other and matches cost to demand.

**What it includes.** Separate clusters for loading, for business intelligence and for data science. Auto-scaling adds clusters when many users query at once. Auto-suspend stops clusters when idle. Sizes from small to very large, changed in seconds. Each cluster’s cost is visible, which supports charging teams for their use.

**Why it is needed.** A data scientist’s heavy query no longer slows the finance dashboard. The cost of each workload becomes visible, which changes behaviour more than any policy.

<a id="sec_11_3_3"></a>

### 11.3.3 Serverless Warehouses

**Definition.** Serverless warehouses allocate compute per query and charge for data scanned or compute used, without clusters to manage.

**Purpose.** They remove capacity management entirely for variable workloads.

**What it includes.** Each query receives compute from a shared pool. Billing by bytes scanned or by slot time. Reservations or capacity commitments make cost predictable for steady use. Limits per user or project prevent runaway costs. Partitioning and clustering matter even more, because each byte scanned is billed.

**Why it is needed.** Serverless pricing rewards good table design and punishes poor queries immediately. A query that scans a whole table to read one day costs a hundred times more than needed, every time it runs.

<a id="sec_11_3_4"></a>

### 11.3.4 Data Sharing

**Definition.** Data sharing gives other accounts or organizations live, read-only access to data without copying it.

**Purpose.** It replaces file exports with governed access to current data.

**What it includes.** The provider grants access to tables or views; the consumer queries them with its own compute. No copies, no transfer jobs, current data. Some services support sharing across clouds and with organizations that are not customers. Open protocols allow sharing beyond one vendor’s platform. Data sharing raises governance questions: what is shared, with whom, under which agreement (<a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a>).

**Why it is needed.** Nightly file exports to partners are slow, insecure and hard to revoke. Shared access is current and revocable. It also makes it easy to share too much, so every share needs an owner and an agreement.

<a id="sec_11_3_5"></a>

### 11.3.5 Pricing Models

**Definition.** Pricing models of cloud warehouses define how storage, compute and other services are charged.

**Purpose.** They decide which designs and behaviours are cheap or expensive.

**What it includes.** Storage by terabyte per month, compressed. Compute by cluster time, by credits or by data scanned. Commitments and reservations for discounts. Charges for services such as automatic reclustering, materialized view maintenance, data transfer and serverless features. The same workload can cost very differently under different models.

<a id="tbl-11-2"></a>



Table 11.2: Pricing models of cloud warehouses

| Model | Charged by | Rewards | Punishes |
|:---|:---|:---|:---|
| Cluster time | Hours of compute clusters | Suspending idle clusters | Clusters left running |
| Data scanned | Bytes read per query | Partitioning, clustering, column selection | Full scans, SELECT \* |
| Capacity commitment | Reserved compute | Steady workloads | Unused reservation |
| Per feature | Background services | Selective use | Features enabled by default |



**Why it is needed.** A warehouse migration that copies queries unchanged can double costs under a new pricing model. Teams must learn what their model rewards. <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> covers cost governance.

<a id="sec_11_3_6"></a>

### 11.3.6 Choosing a Cloud Warehouse

**Definition.** Choosing a cloud warehouse compares services on fit, openness, ecosystem, pricing and exit.

**Purpose.** It applies the decision method to one of the largest platform choices an enterprise makes.

**What it includes.** Fit to workloads, including concurrency and data size. Support for open table formats and reading data in the lake. Integration with the enterprise’s clouds, identity, tools and reporting. Governance features: access control, masking, lineage. Pricing model and cost predictability. Exit: export formats, open formats, proprietary SQL features.

<a id="tbl-11-3"></a>



Table 11.3: Market examples of data warehouses (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Cloud data warehouse services | <span data-product="amazon-redshift">Amazon Redshift</span>, <span data-product="google-bigquery">Google BigQuery</span>, <span data-product="snowflake">Snowflake</span> | Storage and compute separated; pricing models differ |
| Warehouses within unified data platforms | <span data-product="databricks">Databricks</span> SQL, <span data-product="microsoft-fabric">Microsoft Fabric</span> Data Warehouse, <span data-product="oracle-autonomous-database">Oracle Autonomous Data Warehouse</span> | Integrated with lakehouse, data science and reporting tools |
| Enterprise warehouse platforms | <span data-product="ibm-db2">IBM Db2</span> Warehouse, <span data-product="opentext-vertica">OpenText Vertica</span>, <span data-product="teradata-vantagecloud">Teradata VantageCloud</span> | Long-standing MPP; cloud and on-premises options |
| Open-source analytical engines | <span data-product="apache-doris">Apache Doris</span>, <span data-product="clickhouse">ClickHouse</span>, <span data-product="starrocks">StarRocks</span> | Self-hosted or managed; fast real-time analytics |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** A warehouse holds the enterprise’s history and its reports for a decade or more. Openness of formats and a credible exit matter as much as speed in the proof.

**Example.** The retailer’s architects compared two cloud warehouses and a lakehouse platform with warehouse SQL for the new analytics platform. All three met performance targets on 200 sample queries. The decision turned on two points: native support for the open table format chosen for the lakehouse, and the ability to isolate workloads per domain with visible costs. <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> describes the lakehouse that followed.

> [!WARNING]
>
> ### Common Pitfall
>
> Clusters that never sleep. A team migrates to a cloud warehouse and creates clusters for each department with auto-suspend disabled, “so dashboards are fast in the morning”. The first monthly bill is three times the estimate. Enable auto-suspend, size clusters to their workloads and watch cost per cluster from the first week.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the compute model for a cloud warehouse.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provisioned clusters per workload with auto-suspend | Predictable workloads, cost visibility per team | Control and isolation; sizing to manage |
> | Serverless per query | Spiky or unpredictable workloads | No capacity management; cost follows query quality |
> | Capacity commitment plus serverless overflow | Large steady base with peaks | Lower unit cost; commitment risk |

<a id="sec-semantic-layers"></a>

## 11.4 Semantic Layers

Reports disagree when each tool computes measures its own way. A semantic layer defines them once. This section covers semantic layers, metrics and their growing role for AI (<a href="#fig-11-4">Figure 11.4</a>).



<a id="fig-11-4"></a>

![A semantic layer defines measures once for every tool](../../assets/diagrams/rendered/ch11-semantic.png)

*Figure 11.4: A semantic layer defines measures once for every tool*



<a id="sec_11_4_1"></a>

### 11.4.1 The Semantic Layer

**Definition.** A semantic layer maps physical tables to business concepts, measures and dimensions, and serves them to tools in business terms.

**Purpose.** It ensures that “gross margin” means the same in every report.

**What it includes.** Definitions of measures with their formulas and aggregation rules. Dimensions and hierarchies. Join paths between tables. Security rules for rows and columns. Interfaces for reporting tools, spreadsheets, applications and query languages. Formerly part of each reporting tool, semantic layers are increasingly separate products or features of platforms, shared by many tools.

**Why it is needed.** Three teams with three definitions of margin produce three numbers. The board stops trusting all of them. A semantic layer turns definitions into code that every tool uses.

<a id="sec_11_4_2"></a>

### 11.4.2 Metrics Definitions

**Definition.** A metric definition specifies a measure precisely: its formula, filters, grain, time handling and owner.

**Purpose.** It makes measures reviewable, versioned and testable.

**What it includes.** An example: “Net sales is the sum of line amounts after discounts, by order date. It excludes returns within 30 days and marketplace sellers’ sales”. The owner, usually from the business, approves changes. Definitions live in version control. Tests compare metric results with trusted figures, such as the accounts. Governance owns the business definition; architecture places it in the semantic layer.

**Why it is needed.** Metrics without written definitions change silently when someone edits a report. A definition with an owner and a test changes only by decision.

<a id="sec_11_4_3"></a>

### 11.4.3 OLAP Cubes

**Definition.** An OLAP cube precomputes aggregates of measures across combinations of dimensions for very fast analysis.

**Purpose.** It gives instant answers to slicing and dicing, at the cost of preparation and size.

**What it includes.** Multidimensional cubes store aggregates in special structures. Tabular models keep compressed columns in memory. Cubes must be processed after each load. They grew large when many dimensions combined. Columnar warehouses fast enough to aggregate on the fly have replaced many cubes, but in-memory models in reporting tools remain common.

**Why it is needed.** Many enterprises still run cubes built a decade ago, with logic nobody remembers. Migrating them means recovering their definitions, which a semantic layer then holds.

<a id="sec_11_4_4"></a>

### 11.4.4 Headless and Universal Semantic Layers

**Definition.** A headless or universal semantic layer is independent of any reporting tool and serves definitions through standard interfaces.

**Purpose.** It lets many tools, including those not yet chosen, share one set of definitions.

**What it includes.** Definitions in code, served through SQL, programming interfaces and protocols for reporting tools. Caching and pre-aggregation for speed. Access control applied once. Some platforms include such layers natively; others are separate products. Open specifications for metric definitions are emerging, which may make definitions portable.

<a id="tbl-11-4"></a>



Table 11.4: Market examples of semantic layers (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Independent semantic layers | <span data-product="atscale">AtScale</span>, <span data-product="cube">Cube</span>, <span data-product="dbt">dbt</span> Semantic Layer | Tool-independent definitions and caching |
| Semantic models in reporting tools | <span data-product="looker">Looker</span> (LookML), <span data-product="microsoft-power-bi">Power BI</span> semantic models, <span data-product="tableau">Tableau</span> semantic layer | Strong within the tool; reuse outside varies |
| Platform-native metric definitions | <span data-product="databricks">Databricks</span> metric views, <span data-product="snowflake">Snowflake</span> semantic views | Defined in the data platform, shared by its tools |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** An enterprise usually has several reporting tools, spreadsheets and now assistants. A semantic layer tied to one tool leaves the others to define measures again.

<a id="sec_11_4_5"></a>

### 11.4.5 Semantic Layers for Assistants and Agents

**Definition.** Semantic layers for assistants and agents give language models governed definitions and query interfaces instead of raw tables.

**Purpose.** They make natural-language questions about data more accurate and keep security rules in force.

**What it includes.** An assistant asked “what was net sales in the north last month” translates the question into a query. Over raw tables, it must guess joins and formulas, and often guesses wrong. Over a semantic layer, it chooses among defined metrics and dimensions. Row and column security apply as for any user. Answers can cite the metric definition. <a href="ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a> covers data access for agents.

**Why it is needed.** Language models write plausible SQL that computes the wrong thing. A semantic layer narrows their choices to correct definitions. Without it, a conversational analytics feature spreads wrong numbers quickly and confidently.

<a id="sec_11_4_6"></a>

### 11.4.6 Ownership of Definitions

**Definition.** Ownership of definitions assigns each metric and dimension to a business owner who approves changes.

**Purpose.** It keeps the semantic layer trustworthy as it grows.

**What it includes.** Owners by domain: finance for revenue and margin, supply chain for stock measures. A change process: proposal, impact on reports, test, approval. Deprecation of old definitions with notice. A catalogue that shows definitions, owners and usage. The *Data Governance Handbook*, [Chapter 5 (Inventory, Catalog and Metadata)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata) covers the governance of business glossaries.

**Why it is needed.** A semantic layer that anyone may change becomes another place where definitions drift. Ownership makes it the place where they stop drifting.

**Example.** The retailer defined 140 metrics in a semantic layer during the warehouse migration. Gross margin had been computed three ways; finance’s definition became the only one, owned by the finance controller. Buying’s version, which ignored supplier rebates, became a separate metric called “front margin”. Reports in all tools used the same two definitions within six months.

> [!WARNING]
>
> ### Common Pitfall
>
> The semantic layer as an afterthought. A team migrates tables first and plans the semantic layer “later”. Each department rebuilds its measures in its reporting tool, and the old disagreements move to the new platform. Define the key metrics before reports are migrated.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where business measures are defined.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In each reporting tool | One tool, few users | Simple; definitions drift across tools |
> | In an independent semantic layer | Several tools, assistants, applications | One definition; one more component |
> | In the data platform’s native metrics | One platform dominates | Close to data; tied to that platform |

<a id="sec-workload-management"></a>

## 11.5 Workload Management

Warehouses serve many users with different needs at once. This section covers how to keep them from harming each other and how to keep costs under control (<a href="#fig-11-5">Figure 11.5</a>).



<a id="fig-11-5"></a>

![Workload management separates, limits and accelerates](../../assets/diagrams/rendered/ch11-wlm.png)

*Figure 11.5: Workload management separates, limits and accelerates*



<a id="sec_11_5_1"></a>

### 11.5.1 Concurrency and Queues

**Definition.** Concurrency is the number of queries running at once; queues hold queries that wait for resources.

**Purpose.** Managing them keeps short queries fast when long ones run.

**What it includes.** Each cluster has a limit on concurrent queries. Queues assign queries to slots by user, role or query type. Short query acceleration gives quick queries priority. Timeouts end queries that run too long. Without queues, a few heavy queries consume all resources and dashboards wait.

**Why it is needed.** A dashboard that takes two seconds at night takes two minutes at 09:00. Everyone opens it, and a transformation is running. Queues and priorities keep the morning usable.

<a id="sec_11_5_2"></a>

### 11.5.2 Resource Isolation

**Definition.** Resource isolation gives each workload its own compute or a guaranteed share of it.

**Purpose.** It prevents one workload from slowing another.

**What it includes.** Separate clusters per workload in cloud warehouses. Resource groups with memory and processor shares in single-cluster engines. Separate clusters for loading, so transformations never compete with reports. Isolation per domain or team supports cost allocation. Too much isolation wastes resources that sit idle.

**Why it is needed.** The rule of <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> applies inside the warehouse: workloads whose failure would harm each other are separated. Loading and reporting are the classic pair.

<a id="sec_11_5_3"></a>

### 11.5.3 Result Caching and Materialized Views

**Definition.** Result caching stores query results for reuse; materialized views store precomputed query results that are kept up to date.

**Purpose.** Both avoid recomputing the same answers.

**What it includes.** Result caches return identical queries instantly if underlying data has not changed. Materialized views store aggregates or joins and refresh incrementally or on schedule. Some engines rewrite queries automatically to use them. Their maintenance costs compute and storage, so they suit frequent, expensive queries.

**Why it is needed.** Many dashboard queries are identical. Caching them reduces load and cost at once. Materialized views for the most expensive recurring queries can cut a warehouse’s compute substantially, as <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> shows.

<a id="sec_11_5_4"></a>

### 11.5.4 Query Governance

**Definition.** Query governance sets rules and limits on how queries may use resources.

**Purpose.** It prevents runaway queries and costs.

**What it includes.** Limits on bytes scanned, run time or cost per query. Mandatory partition filters on large tables. Warnings for SELECT \* on wide tables. Review of the most expensive queries each week with their owners. Quotas per team or project. Alerts when spending deviates from the forecast.

**Why it is needed.** One poorly written query in a scheduled job can cost thousands of euros a month for years. Governance finds it in a week.

<a id="sec_11_5_5"></a>

### 11.5.5 Monitoring and Usage Data

**Definition.** Monitoring and usage data record which queries, users, tables and reports use the warehouse, and at what cost.

**Purpose.** They show what to optimize, what to retire and whom to charge.

**What it includes.** Query history with user, duration, data scanned and cost. Table and column access statistics. Report usage from reporting tools. Dashboards of cost by team, workload and table. Usage data also supports governance: who reads personal data, which tables are unused.

**Why it is needed.** Without usage data, nobody knows which of 1,900 reports still matter. With it, retirement and migration plans start from facts (<a href="#sec-retiring-on-premises-warehouse">Section 11.6</a>).

<a id="sec_11_5_6"></a>

### 11.5.6 Freshness and Load Scheduling

**Definition.** Freshness and load scheduling decide when data is loaded and transformed, and how current it is for users.

**Purpose.** They balance timeliness against cost and interference.

**What it includes.** Nightly batch loads for most data. Hourly or more frequent loads for operational reports. Streaming ingestion for near-real-time tables. Dependency-aware scheduling so that transformations run when their inputs are ready. Published freshness per table, so users know what they see. More frequent loads cost more compute and more contention.

**Why it is needed.** Teams ask for “real time” by default. When asked what decision changes with five-minute data rather than daily data, many settle for hourly. Freshness should be a stated requirement with a reason.

**Example.** The retailer’s new warehouse had separate compute for loading, for finance and buying dashboards, for analysts and for data science. Each auto-suspended after five minutes idle. A weekly review of the 20 most expensive queries found a marketing job. It scanned three years of web events every hour to compute today’s figures. Adding a date filter cut its cost by 97 %.

> [!WARNING]
>
> ### Common Pitfall
>
> Real time for everything. A team loads all tables every five minutes because the platform can. Transformations run continuously, contend with dashboards and cost more than the rest of the warehouse together. Most tables are read once a day. Set freshness per table from the decisions it supports.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to keep loads from slowing reports.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate compute for loading | Cloud warehouse with elastic clusters | Full isolation; cost of a second cluster |
> | Load windows outside business hours | Daily freshness is enough | No extra compute; data a day old |
> | Resource groups in one cluster | Fixed-capacity engine | Shared capacity; tuning needed |

<a id="sec-retiring-on-premises-warehouse"></a>

## 11.6 Worked Example — Retiring the On-Premises Warehouse

**Context and constraints.** The retailer’s on-premises warehouse was nineteen years old. It held about 48 terabytes and fed about 1,900 reports in two reporting tools. Its hardware support ended in 18 months, and its licence renewal was due. The platform direction, set by the chief data officer, was one cloud lakehouse and one reporting tool. The warehouse had to be retired within those 18 months without stopping finance’s monthly close.

**Alternatives considered.** The migration team compared three approaches.

<a id="tbl-11-5"></a>



Table 11.5: Options considered for retiring the on-premises warehouse

| Approach | Effort | Risk | Result |
|:---|:---|:---|:---|
| Lift and shift all reports and tables | High | Old problems move to the new platform | Fast cut-over, same mess |
| Rebuild everything from sources | Very high | Misses deadline | Clean but late |
| Retire unused, migrate used by priority, rebuild core models | Moderate | Needs usage data and owners | Smaller, cleaner platform on time |



**Decision.** Retire unused reports, migrate used ones by priority and rebuild the core models in the lakehouse with a semantic layer. Usage data from the two reporting tools and the warehouse’s query logs over six months decided what was used.

**Outcome.** The usage analysis and migration produced these results.

<a id="tbl-11-6"></a>



Table 11.6: The warehouse before and after the migration

| Item | Before | After |
|:---|:---|:---|
| Reports | About 1,900 | About 640 used in six months; 410 migrated, 230 merged |
| Tables in the warehouse core | About 600 | About 180 in the lakehouse’s integration and presentation layers |
| Metrics with one definition | Few | 140 in the semantic layer |
| Reporting tools | Two | One |
| Monthly close reports | 70 minutes on average | Under 2 minutes |





<a id="fig-11-6"></a>

![Retiring the warehouse by usage, and the annual report the usage window missed. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch11-retire.png)

*Figure 11.6: Retiring the warehouse by usage, and the annual report the usage window missed. Dashed arrows: the failure path*



**Costs and measures.** The migration took 14 months and a team of nine at its peak. The warehouse’s licence and hardware support, about 780,000 euros a year, ended. Running costs of the new platform for the same workloads were about 45 % lower in the first year. Part of that came from the work on cost in <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a>. Owners of retired reports were notified twice, with 60 days to object. Objections saved 23 reports (<a href="#fig-11-6">Figure 11.6</a>).

**Failure scenario.** Five weeks after the warehouse was switched off, the tax department asked for its annual VAT reconciliation for one country. The report was not in the new platform. It ran once a year, the last time eleven months earlier. The six-month usage window had not seen it, and its owner had left the company. The notification went to a mailbox nobody read. The source data was in the lakehouse. The report’s logic had lived in a stored procedure in the old warehouse, now gone with the server.

The team restored the warehouse’s last backup to a temporary server, extracted the procedure and rebuilt the report in four days. The deadline was met with one day to spare. The retirement method changed for the remaining migrations. Usage windows now cover at least 13 months for anything financial or regulatory. Notifications go to the owning department rather than to individuals. All retired logic is archived in exports readable without the old platform. The temporary server was deleted only after the next year-end close.

> [!NOTE]
>
> ### Review Checklist — Data Warehouses
>
> - □ The warehouse has layers with rules for who writes and reads each.
> - □ Reports read the presentation layer or semantic layer, never staging.
> - □ Columnar tables are clustered or sorted by commonly filtered columns.
> - □ Distribution keys are checked for skew before use.
> - □ Compute is isolated per workload, with auto-suspend and visible cost.
> - □ Key metrics are defined once in a semantic layer with owners and tests.
> - □ Assistants query data through the semantic layer, not raw tables.
> - □ Query governance limits runaway queries and reviews the most expensive ones weekly.
> - □ Freshness is set per table from the decisions it supports.
> - □ Retirement uses usage windows that cover yearly and regulatory cycles.

*Developed as a case:* [One lakehouse instead of three platforms](https://cesarcastrocuba.github.io/docforge-data-architecture/site/one-lakehouse/index.html).

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- A warehouse integrates data for analysis and keeps its history; that purpose outlives any technology.
- Columnar storage, compression and vectorized execution make analytical queries fast.
- Distribution, clustering and pruning matter as much as compute.
- Cloud warehouses separate storage and compute; their pricing rewards good design.
- A semantic layer defines measures once for every tool, including assistants.
- Isolate workloads, govern queries and set freshness from real needs.
- Retire by usage over a full business cycle before migrating the rest.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  What distinguishes the Inmon and Kimball architectures, and when would you combine them (Section 11.1)?
2.  Why does clustering a table often matter more than adding compute (<a href="#sec-columnar-mpp">Section 11.2</a>)?
3.  How does a data-scanned pricing model change the way tables should be designed (<a href="#sec-cloud-warehouses">Section 11.3</a>)?
4.  Why are semantic layers important for natural-language questions about data (<a href="#sec-semantic-layers">Section 11.4</a>)?
5.  Why was the VAT report missed, and what changed in the retirement method (<a href="#sec-retiring-on-premises-warehouse">Section 11.6</a>)?

<a id="sec_11_8"></a>

## 11.8 Further Reading

<!-- library:further-reading ch11 -->

- Inmon, W. H. *Building the Data Warehouse*, 4th ed. Wiley, 2005.
- Kimball, R. and Ross, M. *The Data Warehouse Toolkit*, 3rd ed. Wiley, 2013.
- Stonebraker, M. et al. “C-Store: A Column-oriented DBMS”. *VLDB*, 2005.
- Abadi, D. et al. “The Design and Implementation of Modern Column-Oriented Database Systems”. *Foundations and Trends in Databases*, 2013.
- Boncz, P., Zukowski, M. and Nes, N. “MonetDB/X100: Hyper-Pipelining Query Execution”. *CIDR*,
  2005. 
- Dageville, B. et al. “The Snowflake Elastic Data Warehouse”. *SIGMOD*, 2016.
- Melnik, S. et al. “Dremel: Interactive Analysis of Web-Scale Datasets”. *PVLDB*, 2010.
- Raasveldt, M. and Mühleisen, H. “DuckDB: an Embeddable Analytical Database”. *SIGMOD*, 2019.
- Gupta, A. et al. “Amazon Redshift and the Case for Simpler Data Warehouses”. *SIGMOD*, 2015.

<!-- /library -->

---

← [10. Distributed Data Systems](ch10-distributed-data-systems.md) · [Contents](../../README.md) · [12. Data Lakes and the Hadoop Ecosystem](ch12-data-lakes-and-the-hadoop-ecosystem.md) →
