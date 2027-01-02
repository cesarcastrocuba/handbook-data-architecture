← [The Data Architect Role](../front-matter/data-architect-role.md) · [Contents](../../README.md) · [2. Data Modeling](ch02-data-modeling.md) →

<a id="sec-data-architecture-foundations"></a>

# 1. Data Architecture Foundations

Every system keeps something. An order, a price, a reading from a fridge, a scanned delivery note. The code that handles these things is rewritten every few years. The data stays, often for decades, and it outlives the people who chose where to keep it. A poor choice of store costs little on the first day. It costs a great deal on the day the store must grow, recover, move or be audited. Data architecture is the discipline that makes these choices on purpose. This chapter defines what it decides and the four kinds of workload it serves. It then covers the qualities it trades, the views that document it and the decisions of a data architect. It closes with a retailer that tried to draw its data estate and found more than it expected.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You must choose a database, a storage service or an analytics platform, and the choice will be hard to undo.
> - Several teams keep copies of the same data, and nobody knows which one is right.
> - Recovery, cost or performance problems keep coming back to the same stores.
> - A new workload, such as an assistant over documents, needs data that already lives somewhere else.
> - You need to explain what a data architect does and how the role differs from governance and engineering.

> [!TIP]
>
> ### Key Takeaway
>
> Data architecture decides where data lives, how it moves and how it survives. Every decision trades correctness, speed, durability, protection and cost. The decisions are written down, because data lasts longer than the people who chose its place.

<a id="sec-what-data-architecture-decides"></a>

## 1.1 What Data Architecture Decides

Data architecture is often confused with data modeling, with database administration or with governance. This section draws its boundaries and names the objects it works on (<a href="#fig-1-1">Figure 1.1</a>).



<a id="fig-1-1"></a>

![Data architecture decides stores, platforms and flows between policy and code](../../assets/diagrams/rendered/ch01-scope.png)

*Figure 1.1: Data architecture decides stores, platforms and flows between policy and code*



<a id="sec_1_1_1"></a>

### 1.1.1 Data Architecture

**Definition.** Data architecture is the set of decisions about where data is stored and how it is structured. It also decides how data moves between systems and how it is protected and recovered.

**Purpose.** It turns the needs of systems and the rules of governance into stores, platforms and flows that can be built and operated.

**What it includes.** Decisions about models, from the concepts of the business to the physical tables. Decisions about stores: which family of database, which storage service, which engine. Decisions about platforms that many teams share, such as a warehouse, a lakehouse or a streaming platform. Decisions about flows: batch, change capture, events, queries across sources. Decisions about protection, recovery and cost. The *Solutions Architecture Handbook* gives data one chapter ([Chapter 9](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_ch_9)). This book gives each of these decisions a chapter of its own.

**Why it is needed.** Without explicit data architecture, each project chooses a store it knows. After ten years, the enterprise runs nine database engines, four copies of the customer and no plan for recovering any of them. Each choice was reasonable alone. Together they form an estate that nobody designed and everybody pays for.

<a id="sec_1_1_2"></a>

### 1.1.2 Data Stores and Data Platforms

**Definition.** A data store keeps data for one system or a small group of systems; a data platform is a shared set of stores, engines and services that many teams use.

**Purpose.** The distinction sets who decides and who operates.

**What it includes.** A store belongs to a system: the order database, the cache of the basket, the search index of the catalogue. Its owner is the team that owns the system. A platform serves many teams: the lakehouse, the event streaming platform, the backup service. Its owner is a platform team, and its users accept its rules. The same engine can be both. A relational engine can host one system’s tables or a shared reporting database.

<a id="tbl-1-1"></a>



Table 1.1: Data stores and data platforms compared

| Aspect | Data store | Data platform |
|:---|:---|:---|
| Users | One system or a few | Many teams |
| Owner | System team | Platform team |
| Change | When the system changes | By roadmap, with notice |
| Typical examples | Order database, basket cache | Lakehouse, streaming platform, backup service |
| Main risk | Local choices that do not fit together | One failure that stops many teams |



**Why it is needed.** Confusing the two leads to two errors. A team treats a shared platform as its own store and changes it without warning. Or a platform team imposes its rules on a store that only one system uses. Both errors cost months.

<a id="sec_1_1_3"></a>

### 1.1.3 Data Flows

**Definition.** A data flow is the movement of data from a source to a target, with its trigger, its frequency and its transformation.

**Purpose.** Flows decide freshness, coupling and where a fault spreads.

**What it includes.** Batch flows copy data at fixed times. Change data capture reads the log of a database and forwards each change. Events announce that something happened, and many consumers read them. Federated queries read data where it lives without copying it. Each flow has an owner, a contract and a direction. <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> describes the patterns. The decision here is that flows are designed objects, drawn and owned like stores.

**Why it is needed.** In most estates, flows outnumber stores, often by two to five times. An undocumented nightly copy is the usual source of the “second truth”: a report that disagrees with the system, because it reads yesterday’s copy.

<a id="sec_1_1_4"></a>

### 1.1.4 The Life of a Data Set

**Definition.** The life of a data set runs from its creation through use, copying, archiving and deletion.

**Purpose.** Each stage needs a store that fits it, and the transitions need rules.

**What it includes.** Creation happens in an operational system. Use follows in the same system and, through copies, in others. Archiving moves rarely read data to cheaper storage. Deletion removes it when the retention period ends or a person asks for erasure. Backups hold further copies outside the normal life. The retention periods are decided in the *Data Governance Handbook*, [Chapter 16 (Retention Schedules and Legal Hold)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold). Data architecture makes them possible: it designs stores in which data can be found, moved and deleted on time.

**Why it is needed.** A store designed only for creation and use cannot delete. A customer asks for erasure, and the team finds the customer in 11 places, of which three cannot delete a single record. Deletion is a design requirement, not an afterthought.

<a id="sec_1_1_5"></a>

### 1.1.5 Boundaries with Governance and Engineering

**Definition.** The boundaries divide the work on data among three groups: those who set policy, those who design stores and platforms, and those who build them.

**Purpose.** They prevent gaps and duplicate decisions between three groups.

**What it includes.** Governance decides what must hold: classes, owners, retention, recovery objectives, rules for obfuscation and encryption. Architecture decides how it can hold: stores, platforms, flows, keys, backup topologies. Engineering builds and runs it: pipelines, code, tests, masking jobs, restore drills. The three books of this trilogy follow the same split. A recovery point objective of 15 minutes is a governance decision. The choice of log shipping to meet it is architecture. The script that tests it every month is engineering.

<a id="tbl-1-2"></a>



Table 1.2: What governance, architecture and engineering each decide

| Question | Governance decides | Architecture decides | Engineering builds |
|:---|:---|:---|:---|
| How long do we keep orders? | Retention of ten years | Tiered storage with lifecycle rules | Jobs that move and delete |
| Who may see e-mail addresses? | Class and rule | Column security, masking service | Masking functions, tests |
| How much data may we lose? | Recovery point objective | Replication and backup topology | Restore drills |
| Which customer record is right? | Owner and definition | Master data store and flows | Matching pipeline |



**Why it is needed.** When the boundary is unclear, the architect writes policy and the engineer chooses stores. The policy is then shaped by what the store can do, and the store by what one engineer knows.

**Example.** The retailer’s data office asked for a “data strategy”. The first draft mixed retention periods, a choice of warehouse and naming rules for tables in one document. Nobody could approve it, because no single person owned all three. The office split it in three parts with three owners. The part on stores and platforms became the start of the retailer’s data architecture.

> [!WARNING]
>
> ### Common Pitfall
>
> Data architecture as a diagram. A team draws a picture of boxes and arrows, calls it the data architecture and never changes it. The picture is right for a month. Data architecture is a set of decisions with reasons, kept current. The drawing is only one view of them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where data architecture decisions are made.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central data architecture team | Few teams, shared platforms dominate | Consistent; can become a queue |
> | Architects in each domain, with shared principles | Many domains with their own systems | Close to the work; needs a common review |
> | Platform team decides platforms, teams decide stores | Strong platform team, autonomous teams | Clear ownership; stores may drift apart |

<a id="sec-operational-analytical-ai-workloads"></a>

## 1.2 Operational, Analytical, Real-Time and AI Workloads

The same data is used in four ways. Each way puts different demands on stores. This section names the workloads and shows why one store rarely serves all of them well (<a href="#fig-1-2">Figure 1.2</a>).



<a id="fig-1-2"></a>

![Four workloads read the same data in different ways](../../assets/diagrams/rendered/ch01-workloads.png)

*Figure 1.2: Four workloads read the same data in different ways*



<a id="sec_1_2_1"></a>

### 1.2.1 Operational Workloads

**Definition.** An operational workload creates and changes business records through many short transactions.

**Purpose.** It keeps the business running, so it needs fast, correct and available stores.

**What it includes.** Placing an order, reserving stock, changing an address, recording a payment. Each transaction touches a few records. Thousands run at the same time. Correctness matters more than anything: two customers must not buy the last item. Response times are measured in milliseconds. Stores are usually relational or key-value, sometimes document or wide-column. The term online transaction processing, OLTP, describes the classic form.

**Why it is needed.** Operational stores carry the business. If the order database stops, sales stop. Every other use of the data must avoid harming this workload. A report that scans the order table at noon can slow down checkout.

<a id="sec_1_2_2"></a>

### 1.2.2 Analytical Workloads

**Definition.** An analytical workload reads large amounts of data to answer questions, compute measures or train models.

**Purpose.** It turns records into decisions: sales by region, stock turnover, churn.

**What it includes.** Queries scan millions of rows and aggregate them. Few users run them, but each query is heavy. Data is mostly read, rarely changed, and often loaded in batches. Stores use columnar formats and parallel processing. Warehouses, lakes and lakehouses serve this workload. The term online analytical processing, OLAP, describes the classic form. Chapters <a href="ch11-data-warehouses.md#sec-data-warehouses">11</a> to 13 describe the platforms.

**Why it is needed.** An analytical query on an operational store competes with transactions. An operational design in an analytical store makes scans slow and expensive. The separation of the two, by copy or by engine, is one of the oldest decisions in data architecture.

<a id="sec_1_2_3"></a>

### 1.2.3 Real-Time and Hybrid Workloads

**Definition.** A real-time workload acts on data seconds after it is created; a hybrid workload runs transactions and analysis on the same data.

**Purpose.** Both answer questions that cannot wait for the nightly load.

**What it includes.** Available stock shown to customers, fraud checks during payment, alerts when a fridge warms. Stream processing computes results continuously. Hybrid transactional and analytical processing, HTAP, keeps a row store for transactions and a column store for analysis inside one engine. Operational analytics feeds dashboards from streams. The retailer’s first enterprise data product, available stock, has a freshness of 60 seconds from a store sale. It cannot be served from a nightly copy.

**Why it is needed.** Real-time demands are growing faster than any other. A design that only knows “operational” and “analytical” forces every fast question through the operational store or makes it wait a day.

<a id="sec_1_2_4"></a>

### 1.2.4 AI Workloads

**Definition.** An AI workload uses data to train, evaluate or run models, or to supply context to them at runtime.

**Purpose.** It adds new kinds of stores and new demands on old ones.

**What it includes.** Training sets that are snapshots of history, kept with a version. Features computed the same way for training and serving. Embeddings of documents and products, stored in vector indexes. Retrieval over enterprise files, with permissions. Feedback from users, kept for evaluation. The *AI Systems Architecture Handbook* covers the data of an AI system ([Section 5.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-data-sources-ownership)). This book covers the stores and platforms beneath it, in Chapters <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a>, <a href="ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> and <a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a>.

**Why it is needed.** AI workloads reuse data that was never meant for them. A file share becomes the source of an assistant. A slow archive becomes training data. The architect must know which stores will be read in new ways before the first index is built.

<a id="sec_1_2_5"></a>

### 1.2.5 Separating and Sharing Workloads

**Definition.** Workload separation places workloads with conflicting demands on different stores or engines; sharing places them on the same.

**Purpose.** The choice balances interference against copies.

**What it includes.** Separation by copy: replicas, warehouses, lakes. Separation by engine on shared storage: a lakehouse where several engines read the same files. Separation by resources inside one engine: workload management, resource groups. Sharing reduces copies and delay. Separation reduces interference and lets each store be tuned. The table summarizes typical demands.

<a id="tbl-1-3"></a>



Table 1.3: Typical demands of each workload

| Workload | Typical access | Latency | Freshness | Typical stores |
|:---|:---|:---|:---|:---|
| Operational | Many small reads and writes | Milliseconds | Immediate | Relational, key-value, document |
| Analytical | Large scans and aggregates | Seconds to minutes | Hours to minutes | Warehouse, lakehouse |
| Real-time | Continuous streams | Sub-second to seconds | Seconds | Streaming platform, time series |
| AI | Snapshots, features, similarity | Milliseconds to hours | Varies by use | Lakehouse, feature store, vector index |



**Why it is needed.** Every copy is a second place to protect, to delete from and to keep consistent. Every shared engine is a place where one workload can harm another. Neither is free. The choice is made per data set, not once for the enterprise.

**Example.** The retailer’s stock data serves all four workloads. Shops update stock on each sale. Buyers analyse stock turnover each week. The web shop shows available stock within 60 seconds. Forecasting models train on two years of stock history. One table in the order database had tried to serve the first three. It failed every Black Friday.

> [!WARNING]
>
> ### Common Pitfall
>
> One store for every workload. A team picks a powerful database and runs transactions, reports and searches on it. Under normal load it works. On the peak day, a buyer’s long report saturates disk and processor, and checkout times out. Separate workloads whose failure would harm each other.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to separate analytical from operational workloads for a data set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Read replica of the operational store | Few, light reports, same model | Simple; reports still see the operational model |
> | Copy to a warehouse or lakehouse | Many reports, history, joins across sources | Full analysis; delay and a second copy |
> | Hybrid engine | Fresh analysis on the same data is essential | No copy; tied to one engine and its limits |

<a id="sec-quality-attributes-data-systems"></a>

## 1.3 Quality Attributes of Data Systems

Data systems are judged by a small set of qualities. They pull against each other. This section names them and shows how to state them so that they can be tested (<a href="#fig-1-3">Figure 1.3</a>).



<a id="fig-1-3"></a>

![The qualities of data systems pull against each other; each line names the tension](../../assets/diagrams/rendered/ch01-qualities.png)

*Figure 1.3: The qualities of data systems pull against each other; each line names the tension*



<a id="sec_1_3_1"></a>

### 1.3.1 Correctness and Consistency

**Definition.** Correctness means that stored data matches the facts and the rules; consistency means that all readers see data that satisfies the rules at a given moment.

**Purpose.** These qualities decide whether data can be trusted for money, stock and law.

**What it includes.** Constraints in the store: keys, foreign keys, checks. Transactions that apply several changes together or not at all. Isolation levels that decide what concurrent transactions see. Consistency models for replicated data, from strong to eventual (<a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a>). The *Software Architecture Handbook* explains transactions inside a system ([Section 10.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-transactions)). Data architecture decides where each level is needed. Stock reservations need strong consistency. A count of page views does not.

**Why it is needed.** Consistency costs speed and availability. Asking for strong consistency everywhere makes systems slow. Asking for none makes them wrong. A stated level per data set is the only way between.

<a id="sec_1_3_2"></a>

### 1.3.2 Latency and Throughput

**Definition.** Latency is the time one operation takes; throughput is the number of operations a store completes in a period.

**Purpose.** They decide whether users wait and whether peaks are absorbed.

**What it includes.** Latency is stated as a percentile, such as 99 % of reads under 20 milliseconds. Throughput is stated for the peak, such as 3,100 transactions per second at the order platform’s first-year peak. Both depend on the model, the indexes, the storage and the network. <a href="ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a> explains the storage side. <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> covers capacity planning.

**Why it is needed.** Averages hide the slow requests that users remember. A store with an average of 5 milliseconds can still make one checkout in a hundred wait two seconds. State percentiles and peaks, never averages alone.

<a id="sec_1_3_3"></a>

### 1.3.3 Durability and Recoverability

**Definition.** Durability means that committed data survives failures; recoverability means that data can be restored to a known state within agreed limits.

**Purpose.** They decide how much data can be lost and how long a recovery takes.

**What it includes.** Durability comes from write-ahead logs, replication and redundant storage. Recoverability comes from backups, snapshots, logs and tested procedures. Two objectives state the limits. The recovery point objective, RPO, is the maximum data loss measured in time. The recovery time objective, RTO, is the maximum time to restore service. The objectives are set per data set in the *Data Governance Handbook*, [Chapter 17 (Backup, Recovery and Continuity Policy)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy). <a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a> designs the means.

**Why it is needed.** Replication is not recovery. A deletion, a bad update or ransomware replicates within seconds. Only an independent copy, taken before the damage, can bring data back.

<a id="sec_1_3_4"></a>

### 1.3.4 Scalability and Elasticity

**Definition.** Scalability is the ability to handle growth by adding resources; elasticity is the ability to add and remove them quickly as load changes.

**Purpose.** They decide whether growth and peaks need a redesign or only a larger bill.

**What it includes.** Vertical scaling uses a larger machine. Horizontal scaling adds machines and divides data among them, which needs partitioning (<a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a>). Elastic services separate storage from compute and add compute for minutes. Some data grows steadily, like order history. Some load comes in peaks, like Black Friday. Each needs a different answer.

**Why it is needed.** A store that scales only vertically reaches a ceiling, often at the worst moment. A store that scales horizontally brings distributed problems with it. Knowing which growth is expected keeps both risks small.

<a id="sec_1_3_5"></a>

### 1.3.5 Security, Privacy and Cost

**Definition.** Security protects data against unauthorized access and change; privacy limits the use of personal data to lawful purposes; cost is what the store and its operation take in money and effort.

**Purpose.** These qualities are constraints on every other decision.

**What it includes.** Security: access control, encryption, auditing (Chapters <a href="ch16-data-security-architecture.md#sec-data-security-architecture">16</a> and <a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a>). Privacy: minimization, purpose, deletion, obfuscation, decided by governance and implemented in stores. Cost: storage, compute, licences, transfer, staff. Cost is a quality like the others. It is stated, measured and traded. The table shows how each quality is stated as a testable requirement.

<a id="tbl-1-4"></a>



Table 1.4: Qualities stated as testable requirements

| Quality | Poor statement | Testable statement |
|:---|:---|:---|
| Consistency | “Data must be consistent” | Stock reservations are strongly consistent; reports may lag 15 minutes |
| Latency | “Fast” | 99 % of basket reads under 20 ms at 5,000 reads per second |
| Recoverability | “Backed up” | RPO 5 minutes, RTO 1 hour, restore tested monthly |
| Privacy | “<span data-source="eu-regulation-2016-679">GDPR</span> compliant” | Erasure of a customer completes in all stores within 30 days |
| Cost | “Cheap” | Storage bill cut by a third, to about 1.3 M EUR per year |



**Why it is needed.** Requirements without numbers cannot be tested, and untested requirements are only hopes. A testable statement also shows which qualities conflict before the store is built.

**Example.** The retailer’s architects listed qualities for the order database: strong consistency, 99 % of writes under 80 milliseconds, RPO of five minutes and erasure within 30 days. The last line surprised the team. The database had no way to find all rows of a customer across its 140 tables. The design of the new order platform started with that line.

> [!WARNING]
>
> ### Common Pitfall
>
> Durability mistaken for recoverability. A team runs three replicas across zones and calls its data safe. An engineer runs a delete without a filter. All three replicas apply it in 40 milliseconds. Replicas protect against hardware failure, not against mistakes or attacks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the consistency level for a data set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Strong consistency everywhere | Money, stock reservations, legal records | Correct; slower writes, less availability under partition |
> | Strong for writes, eventual for reads | Most transactional systems with reports | Fast reads; readers may see stale data briefly |
> | Eventual consistency | Counters, logs, recommendations | Fast and available; rules must tolerate temporary conflicts |

<a id="sec-views-and-documentation"></a>

## 1.4 Views and Documentation

Decisions that are not written down are forgotten, argued again or contradicted. This section describes the views that document a data architecture and how to keep them current (<a href="#fig-1-4">Figure 1.4</a>).



<a id="fig-1-4"></a>

![Four views document a data architecture, each with the date it was last checked; right: the inventory the scan corrected](../../assets/diagrams/rendered/ch01-views.png)

*Figure 1.4: Four views document a data architecture, each with the date it was last checked; right: the inventory the scan corrected*



<a id="sec_1_4_1"></a>

### 1.4.1 Data Estate Inventory

**Definition.** A data estate inventory lists every data store with its engine, version, owner, size, data classes and recovery objectives.

**Purpose.** It is the foundation for every other decision: nothing can be protected, migrated or deleted unless it is known.

**What it includes.** One row per store, not per server. Fields: name, engine and version, hosting, owner, business service, data classes, size and growth, recovery objectives, backup method, end of support. The inventory is generated from cloud accounts, configuration databases and monitoring where possible. It is completed by interviews. The table shows a minimal set of fields.

<a id="tbl-1-5"></a>



Table 1.5: Minimal fields of a data estate inventory

| Field | Example | Why it matters |
|:---|:---|:---|
| Owner | Order management team | Someone answers for the store |
| Engine and version | Relational engine, version 14 | Support ends; security patches |
| Data classes | Customer personal data, payment tokens | Protection and erasure |
| Recovery objectives | RPO 5 min, RTO 1 h | Backup design and tests |
| End of support | Two years from now | Migration planning |



**Why it is needed.** The first inventory always surprises. Stores appear that no one remembers, often with personal data and no backup. An estate cannot be governed, secured or modernized from memory.

<a id="sec_1_4_2"></a>

### 1.4.2 Data Flow Views

**Definition.** A data flow view shows sources, targets and the flows between them, with their kind, frequency and owner.

**Purpose.** It shows where data comes from, where copies live and where a fault will spread.

**What it includes.** Nodes for systems, stores and platforms. Edges for flows, labelled with the kind (batch, change capture, events, federated query) and the frequency. Colour or line style for data classes, so that personal data can be followed. Lineage tools generate parts of this view from pipelines and queries. The governance view of lineage is in the *Data Governance Handbook*, [Chapter 9 (Lineage, Provenance and Traceability)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance). The architecture view adds the technical path.

**Why it is needed.** An erasure request, an incident or a migration needs one question answered fast: where else is this data? Without a flow view, the answer takes weeks of interviews.

<a id="sec_1_4_3"></a>

### 1.4.3 Data Models as Artifacts

**Definition.** Data models as artifacts are conceptual, logical and physical models kept under version control and linked to the stores that implement them.

**Purpose.** They make the meaning and structure of data reviewable, like code.

**What it includes.** Conceptual models name the business concepts and their relations. Logical models add attributes, keys and rules, independent of the store. Physical models describe tables, documents or keys in a specific engine. <a href="ch02-data-modeling.md#sec-data-modeling">Chapter 2</a> explains each level. Models are kept as text or in a modeling tool that exports text. Schema changes are reviewed against them.

**Why it is needed.** A model drawn once in a workshop drifts from the store within months. A model in the repository, checked against the store, stays useful and becomes the first place a new engineer looks.

<a id="sec_1_4_4"></a>

### 1.4.4 Store Decision Records

**Definition.** A store decision record documents why a data set is kept in a given store, which alternatives were considered and which consequences were accepted.

**Purpose.** It preserves the reasons, so that later teams can judge whether they still hold.

**What it includes.** Context: the workload, the access patterns, the quality requirements. Options considered, with their trade-offs. The decision and its consequences, including cost, skills and exit. It follows the form of an architecture decision record. The *Software Architecture Handbook* describes the form. Store decisions deserve their own records because they last longer than most.

**Why it is needed.** Ten years later, nobody remembers why the catalogue lives in a document database. Without a record, the next team either keeps a store that no longer fits or replaces one that still does.

<a id="sec_1_4_5"></a>

### 1.4.5 Keeping Views Current

**Definition.** Keeping views current means updating inventories, flows, models and records whenever stores or flows change.

**Purpose.** Outdated views are worse than none, because people trust them.

**What it includes.** Generate what can be generated: inventories from cloud accounts, lineage from pipelines, physical models from schemas. Make updates part of the change: a new store needs an inventory row and a decision record before it goes live. Review the views once a quarter. Mark each view with the date it was last checked.

**Why it is needed.** A data flow view from two years ago leads an incident team to the wrong copy. They restore it and lose a day’s orders. A date on every view would have warned them.

**Example.** The retailer’s platform team kept a spreadsheet of databases. It listed 190 instances. A scan of the cloud accounts and the data centre found 310. The missing 120 included a copy of the loyalty database on a developer’s test server, with 4.6 million members and no encryption.

> [!WARNING]
>
> ### Common Pitfall
>
> Documentation as a project. A team spends three months drawing a complete picture of all stores and flows. Then the project ends, and nobody updates it. Six months later it is wrong. Generate what you can, update the rest as part of every change and date every view.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the data estate inventory is maintained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual register reviewed each quarter | Small estate, few changes | Cheap to start; drifts quickly |
> | Generated from cloud accounts and monitoring | Mostly cloud or well-instrumented estate | Current; misses meaning such as owners and classes |
> | Generated plus mandatory fields at change time | Large, changing estate | Current and meaningful; needs pipeline and process work |

<a id="sec-data-architects-decisions"></a>

## 1.5 The Data Architect’s Decisions

The role of the data architect varies between enterprises. This section names the decisions that belong to it and how they are made and reviewed (<a href="#fig-1-5">Figure 1.5</a>).



<a id="fig-1-5"></a>

![The data architect decides with evidence and owners](../../assets/diagrams/rendered/ch01-decisions.png)

*Figure 1.5: The data architect decides with evidence and owners*



<a id="sec_1_5_1"></a>

### 1.5.1 The Catalogue of Decisions

**Definition.** The catalogue of decisions lists the kinds of decision that data architecture makes.

**Purpose.** It shows what is in scope, so that no decision is missed and none is taken twice.

**What it includes.** The table lists the main kinds with the chapters that cover them. Each kind has its own criteria, but the method of <a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a> applies to all. <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> collects the decision callouts of every chapter.

<a id="tbl-1-6"></a>



Table 1.6: The data architect’s decisions and the chapters that cover them

| Decision | Example question | Chapters |
|:---|:---|:---|
| Model | Normalized, dimensional or document? | <a href="ch02-data-modeling.md#sec-data-modeling">2</a> |
| Store | Which family and engine for this data set? | <a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a>, <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>–<a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> |
| Storage | Block, file or object; which tier? | <a href="ch04-storage-architecture.md#sec-storage-architecture">4</a> |
| Distribution | Replicate, partition, which consistency? | <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> |
| Analytics platform | Warehouse, lake or lakehouse? | <a href="ch11-data-warehouses.md#sec-data-warehouses">11</a>–<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a> |
| Flow | Batch, change capture or events? | <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">14</a> |
| Protection | Which access control, which keys? | <a href="ch16-data-security-architecture.md#sec-data-security-architecture">16</a>–<a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| Recovery | Which backup and disaster recovery pattern? | <a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| AI data | Which feature, vector and retrieval stores? | <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a>, <a href="ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a>–<a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |



**Why it is needed.** Some decisions fall between teams. The choice of backup method, for instance, is often left to whoever runs the server. A catalogue gives each kind a home.

<a id="sec_1_5_2"></a>

### 1.5.2 Reversibility

**Definition.** Reversibility is the effort and time needed to undo a data decision.

**Purpose.** It decides how much evidence a decision needs before it is taken.

**What it includes.** Easy to reverse: an index, a cache, a read replica. Moderate: a table format, a storage tier, a flow pattern. Hard: a database engine with stored procedures, a proprietary platform, a model that hundreds of reports depend on. Data gravity makes reversal harder over time. The more data and the more consumers a store has, the harder it becomes to move. A decision record states the expected cost of exit.

**Why it is needed.** Teams spend weeks on reversible choices and minutes on irreversible ones. The effort should be the other way round. A proof with real data is cheap compared with a migration in five years.

<a id="sec_1_5_3"></a>

### 1.5.3 Evidence for Data Decisions

**Definition.** Evidence for data decisions is measured information that supports or refutes an option: benchmarks, prototypes, cost estimates and references.

**Purpose.** It replaces preference and vendor claims with facts that fit the case.

**What it includes.** A prototype with a sample of real data and real queries. A load test at the expected peak. A cost model over three years, including staff and exit. A restore test. Public benchmarks, such as those of the Transaction Processing Performance Council, give orientation but rarely match one’s own workload. Evidence is dated, because engines change.

**Why it is needed.** Vendor benchmarks are run on the vendor’s chosen workload. An enterprise that chooses on them alone discovers its own workload in production. One week of prototype with real queries prevents most surprises.

<a id="sec_1_5_4"></a>

### 1.5.4 Working with Owners

**Definition.** Working with owners means that data decisions are made with the people who answer for the system, the platform and the data.

**Purpose.** It ensures that decisions are accepted and kept.

**What it includes.** The system owner accepts the cost and the operational burden of a store. The platform owner accepts a new use of a shared platform. The data owner, appointed by governance, confirms that classes, retention and recovery objectives are met. The architect prepares the decision, states the options and records the outcome. Decisions with wide impact go to an architecture board.

**Why it is needed.** A decision made by the architect alone is ignored by the team that must run it. A decision made by the team alone ignores the rest of the estate. Both owners and the architect must sign.

<a id="sec_1_5_5"></a>

### 1.5.5 Principles and Standards for Data

**Definition.** Principles and standards for data are short rules that guide data decisions across the enterprise, with the reasons and exceptions.

**Purpose.** They let teams decide alone in most cases and consistently.

**What it includes.** Four examples follow. “One system of record per business entity”. “Analytical copies are read-only”. “Every store has an owner, a recovery objective and a tested restore”. “Personal data is encrypted with keys the enterprise controls”. A short list of approved engines per family, with a process for exceptions. The *Enterprise Architecture Handbook* describes how principles are set at enterprise level ([Section 6.2](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch06-enterprise-principles-policies-and-standards.md#sec-writing-principles)).

**Why it is needed.** Without principles, each decision restarts from zero. With too many, nobody reads them. Ten principles and an approved list per family cover most decisions.

**Example.** The retailer’s data architecture group wrote nine principles and an approved list of 14 engines in nine families. A team that wanted a fifteenth engine had to write a store decision record. In the first year, three teams did. Two were approved. The third team found that an approved engine fitted after all.

> [!WARNING]
>
> ### Common Pitfall
>
> The approved list as a wall. An approved list without an exception process forces teams to bend their workload to the list. They store graphs in tables and time series in documents. Keep the list short and the exception process fast.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strictly the approved list of engines is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Advisory list | Few teams, high trust | Freedom; estate grows varied |
> | List with fast exception process | Most enterprises | Few engines, room for real needs |
> | Mandatory list, exceptions by board only | Regulated, small platform team | Fewer engines; workloads may be forced into poor fits |

<a id="sec-mapping-retailer-data-estate"></a>

## 1.6 Worked Example — Mapping the Retailer’s Data Estate

**Context and constraints.** The reference retailer has about 180 own stores and 40 from an acquired chain. It also has 62 franchise stores, a web shop, an app and a marketplace. It runs about 150 applications. The chief data officer had approved a direction: one cloud lakehouse and one reporting tool. Before migrating anything, the new data architecture group wanted a map of what existed. The map was to be ready in eight weeks, with two architects and help from each domain.

**Alternatives considered.** The group compared three ways to build the map.

<a id="tbl-1-7"></a>



Table 1.7: Options considered for mapping the retailer’s data estate

| Approach | Effort | Strength | Weakness |
|:---|:---|:---|:---|
| Interviews with each team | High | Meaning, owners, history | Misses forgotten stores |
| Scan of accounts and networks | Low | Finds every running instance | No owners or meaning |
| Scan first, then targeted interviews | Medium | Complete and meaningful | Needs access to all accounts |



**Decision.** Scan first, then interviews. The platform team ran discovery across cloud accounts, the data centre and the backup catalogue. Each instance found became a row. Each row without an owner became a question for the domains of Commerce, Merchandising, Supply Chain and Finance.

**Outcome.** The map listed about 310 database instances on nine engine families and about 2.1 petabytes of logical data, before replication.

<a id="tbl-1-8"></a>



Table 1.8: The retailer’s data estate by area

| Area | Size | Main finding |
|:---|:---|:---|
| Analytical platforms and their copies: two warehouses, a Hadoop cluster, staging and sandboxes | 0.9 PB | Three platforms, each with its own copies |
| Backups and recovery vault | 0.7 PB | Copies of stores that no longer exist |
| File shares and collaboration | 0.3 PB | 12 million files, personal data in about 8 % |
| Databases | 0.2 PB | 310 instances, 37 without an owner |
| Customer data | — | 10 copies in the mapped stores; an eleventh, a file export, was missed |





<a id="fig-1-6"></a>

![Eight weeks, two architects: what the map found and the flow it missed. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch01-estate-map.png)

*Figure 1.6: Eight weeks, two architects: what the map found and the flow it missed. Dashed arrows: the failure path*



**Costs and measures.** The scan took two days to set up and ran in one night. The interviews took 31 working days across the domains. The 37 instances without an owner were given to domains within a month. Nine were switched off after a month without connections. Their data went to the archive tier (<a href="#fig-1-6">Figure 1.6</a>).

**Failure scenario.** Six weeks after the map was published, an erasure request arrived from a customer who had moved abroad. The privacy team used the map to find the customer’s data. They deleted it from the 10 places on the map. An eleventh copy was a nightly export to a partner of the acquired chain. It was not a database. It was a file, pushed to the partner’s server by a scheduled job, and the map had only scanned stores. The customer’s data had left every night for three years.

The flow view had been planned for the second phase. It was moved forward. The group scanned schedulers, integration tools and outbound file transfers. They found 640 flows, of which 54 left the enterprise. Seven had no contract. The export of the acquired chain was stopped the same day, and a data processing agreement was signed with the partner. The partner was asked to erase the customer’s records and to confirm it in writing. The privacy team logged the partner as a recipient for later erasures. The map now has two layers, stores and flows. No store and no flow may run without a row.

> [!NOTE]
>
> ### Review Checklist — Data Architecture Foundations
>
> - □ Every data store has an owner, an engine, a version and data classes.
> - □ Each data set has stated consistency, latency, recovery and cost requirements.
> - □ Operational, analytical, real-time and AI workloads are separated where they would harm each other.
> - □ Flows are documented with kind, frequency, owner and direction, including flows that leave the enterprise.
> - □ Recovery is planned with independent copies, not only replicas.
> - □ Store decisions have records with options, consequences and cost of exit.
> - □ Views carry the date they were last checked.
> - □ Principles and an approved list of engines exist, with a fast exception process.
> - □ Deletion of a data subject is possible in every store that holds personal data.

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Data architecture decides where data lives, how it moves and how it survives.
- Stores belong to systems; platforms serve many teams and need their own owners.
- Operational, analytical, real-time and AI workloads place different demands on stores.
- Every quality is stated with numbers: consistency, latency, recovery, privacy and cost.
- Replication protects against hardware failure, not against mistakes or attacks.
- Flows deserve the same documentation as stores, because copies spread through them.
- Reversibility decides how much evidence a decision needs.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  Which decisions belong to governance, architecture and engineering in the example of a recovery point objective (<a href="#sec-what-data-architecture-decides">Section 1.1</a>)?
2.  Why does a real-time workload such as available stock not fit a nightly copy (<a href="#sec-operational-analytical-ai-workloads">Section 1.2</a>)?
3.  How would you state the recoverability of the order database as a testable requirement (Section 1.3)?
4.  Which fields of the inventory would have warned about the loyalty copy on a test server (Section 1.4)?
5.  What did the map miss, and which view would have found it (<a href="#sec-mapping-retailer-data-estate">Section 1.6</a>)?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 
- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*, 2nd ed., revised. Technics Publications, 2024.
- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.
- Stonebraker, M. and Pavlo, A. “What Goes Around Comes Around… And Around…”. *ACM SIGMOD Record*, 2024.
- Bass, L., Clements, P. and Kazman, R. *Software Architecture in Practice*, 4th ed. Addison-Wesley,
  2021. 
- Codd, E. F. “A Relational Model of Data for Large Shared Data Banks”. *Communications of the ACM*,
  1970. 
- Gray, J. and Reuter, A. *Transaction Processing: Concepts and Techniques*. Morgan Kaufmann, 1992.
- Transaction Processing Performance Council. TPC Benchmarks. tpc.org.

<!-- /library -->

---

← [The Data Architect Role](../front-matter/data-architect-role.md) · [Contents](../../README.md) · [2. Data Modeling](ch02-data-modeling.md) →
