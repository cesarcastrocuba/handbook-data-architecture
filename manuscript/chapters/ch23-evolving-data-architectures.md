← [22. Data Operations and Observability](ch22-data-operations-observability.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-evolving-data-architectures"></a>

# 23. Evolving Data Architectures

Data architectures are never finished. Engines reach the end of their support, platforms are replaced, companies merge and divest, and new workloads arrive that the original design never imagined. The data stays through all of it. Applications are rewritten in a few years, while the records they create may be kept for decades and moved several times. Evolving a data architecture means moving data and the logic around it without losing either, and retiring what is no longer needed. This chapter covers database migration and the modernization of mainframe and Hadoop estates. It then covers the retirement of data stores and the debt that accumulates in data architectures. It ends with the directions likely to shape the next decade. The *Solutions Architecture Handbook* covers modernization and migration of systems in general ([Section 18.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_1)). This chapter focuses on data. It closes with a retailer that retired a twenty-year-old database with about 1,400 stored procedures and nearly missed one that ran once a year.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A database engine or platform reaches the end of its support or its contract.
> - You must move data between engines, clouds or data centres with limited downtime.
> - A mainframe, Hadoop cluster or old warehouse holds data and logic that must move.
> - Data stores keep running although nobody seems to use them.
> - You must plan the evolution of the data estate for the next several years.

> [!TIP]
>
> ### Key Takeaway
>
> Evolution of data architecture is a sequence of migrations and retirements, each planned around data, logic and consumers. Move in steps with both sides in step, and find hidden logic and rare jobs before cutover. Retire old stores completely, including their copies and backups. Keep a register of debt and a direction, not a final picture.

<a id="sec-database-migration"></a>

## 23.1 Database Migration

Moving data from one store to another is among the riskiest changes in an estate. This section describes kinds of migration, their strategies and how to keep both sides consistent during the move (<a href="#fig-23-1">Figure 23.1</a>).



<a id="fig-23-1"></a>

![A migration moves schema, data, logic and consumers in steps](../../assets/diagrams/rendered/ch23-migration.png)

*Figure 23.1: A migration moves schema, data, logic and consumers in steps*



<a id="sec_23_1_1"></a>

### 23.1.1 Database Migration

**Definition.** A database migration moves a database’s schema, data, logic and consumers from a source to a target store or platform.

**Purpose.** It lets enterprises change engines, platforms or locations while keeping their data and the systems that use it.

**What it includes.** A migration has four parts. The schema is translated to the target’s types and structures. The data is copied and kept in step until cutover. Logic inside the database, such as stored procedures, triggers and views, is converted or moved out. Consumers, such as applications, reports and pipelines, are switched to the target. Each part has its own risks and tools. The *Software Architecture Handbook* covers schema changes and data migrations inside a system ([Section 10.7](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-schema-evolution)).

**Why it is needed.** Migrations are often planned as copying data. The data is usually the easiest part. Logic hidden in the database and consumers nobody listed cause most failures.

<a id="sec_23_1_2"></a>

### 23.1.2 Kinds of Migration

**Definition.** Kinds of migration distinguish moves by how much changes: location, engine version, engine family or data model.

**Purpose.** The kind decides effort, risk and the tools that help.

**What it includes.** A rehost moves the same engine to another location, such as from a data centre to a cloud. An upgrade moves to a new version of the same engine. A homogeneous migration keeps the engine family and product, such as between editions or hosts. A heterogeneous migration changes the engine, such as one relational product to another. A model change moves to another data model, such as relational to document. A platform migration moves many stores at once, such as a warehouse to a lakehouse.

<a id="tbl-23-1"></a>



Table 23.1: Kinds of data migration

| Kind | What changes | Typical effort | Main risk |
|:---|:---|:---|:---|
| Rehost | Location | Low | Network, performance, licences |
| Version upgrade | Engine version | Low to medium | Changed behaviour, deprecated features |
| Homogeneous | Hosting or edition, same engine | Low to medium | Settings, extensions |
| Heterogeneous | Engine, same model | Medium to high | Dialects, procedures, types |
| Model change | Data model | High | Redesign of access, consistency |
| Platform | Many stores and pipelines | Very high | Coordination, hidden consumers |



**Why it is needed.** Treating a heterogeneous migration or a model change like a rehost underestimates it by a factor of ten. Naming the kind early sets the budget and the plan on realistic ground.

<a id="sec_23_1_3"></a>

### 23.1.3 Big Bang and Incremental Strategies

**Definition.** A big-bang migration moves everything at one cutover; an incremental migration moves data and consumers in steps while both stores run.

**Purpose.** The strategy decides risk, downtime and duration.

**What it includes.** Big bang is simple to reason about and suits small stores with an acceptable downtime window. Incremental migration keeps the source and target in step by change data capture, as <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> described. It moves consumers in waves and keeps the option to fall back. The strangler pattern applies to data: new functions use the target, old ones keep the source, until nothing uses the source. Incremental migration takes longer and needs synchronization, but each step is small.

**Why it is needed.** A big-bang cutover that fails on Sunday night must succeed or roll back by Monday morning. Incremental migration spreads the risk over many small steps, each reversible.

<a id="sec_23_1_4"></a>

### 23.1.4 Synchronization and Verification

**Definition.** Synchronization keeps source and target consistent during a migration; verification proves that they hold the same data.

**Purpose.** Together they make cutover a decision based on evidence.

**What it includes.** A bulk load copies existing data, and change data capture applies later changes to the target. Bidirectional synchronization, needed when both sides are written, is complex and best avoided. Verification compares row counts, checksums per partition and samples of records. Parallel runs execute the same reports or functions on both sides and compare results. Differences are explained before cutover, not after.

<a id="tbl-23-2"></a>



Table 23.2: Checks for synchronization and verification

| Check | Compares | Catches |
|:---|:---|:---|
| Row counts per table and partition | Volumes | Missing or duplicate loads |
| Checksums per partition | Content | Changed values, encoding errors |
| Sample record comparison | Individual records | Type conversions, truncation |
| Parallel report runs | Business results | Logic differences, rounding |
| Consumer smoke tests | Application behaviour | Broken queries, permissions |



**Why it is needed.** Migrations declared complete without verification carry hidden errors for years. A rounding difference in a converted procedure can misstate margins in every report until someone notices.

<a id="sec_23_1_5"></a>

### 23.1.5 Migrating Logic in the Database

**Definition.** Migrating logic in the database means converting or relocating stored procedures, triggers, functions and views that hold business rules.

**Purpose.** This logic is often the largest and least documented part of an old database.

**What it includes.** Old databases may hold hundreds or thousands of procedures. Some are unused. Some contain business rules found nowhere else. Options per procedure are retire, convert to the target dialect, move into application services or move into data pipelines. Usage logs and dependency analysis show which procedures run and what calls them. Conversion tools translate dialects, but rules still need review and tests.

<a id="tbl-23-3"></a>



Table 23.3: Market examples of migration and schema change tools (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Migration and replication services | <span data-product="debezium">Debezium</span>, <span data-product="ora2pg">Ora2Pg</span>, <span data-product="pgloader">pgloader</span> | <span data-product="aws-database-migration-service">AWS Database Migration Service</span> and Schema Conversion, <span data-product="azure-database-migration-service">Azure Database Migration Service</span>, <span data-product="google-cloud-database-migration-service">Google Cloud Database Migration Service</span> |
| Schema change management | <span data-product="flyway">Flyway</span> (community), <span data-product="sqitch">Sqitch</span> | Flyway Enterprise (Redgate), <span data-product="liquibase">Liquibase</span> (Functional Source License since 2025) |
| Code conversion assistance | — | AWS Schema Conversion with generative AI, Google Cloud Database Migration Service conversion workspace, <span data-product="sqlines">SQLines</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s order database moved between two relational engines in the first year of the new order platform. Change data capture kept the target in step for six weeks. Parallel runs of 40 daily reports showed two differences, both in rounding of tax amounts, fixed before cutover.

**Why it is needed.** Logic left behind breaks functions silently after cutover. Logic moved without review copies old mistakes into new places. An inventory of procedures, with a decision for each, prevents both.

> [!WARNING]
>
> ### Common Pitfall
>
> Lift and shift of the logic. A team converts 900 stored procedures automatically to the target dialect and declares the migration done. Two hundred of them were unused, and a dozen contained rules that should have moved to services years ago. Decide per procedure: retire, convert, move or rewrite.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the migration strategy for a critical database.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Big bang in a maintenance window | Small database, acceptable downtime, simple consumers | Short project; all risk at one moment |
> | Incremental with change data capture and waves of consumers | Critical database, many consumers | Reversible steps; longer and needs synchronization |
> | Strangler: new functions on target, old ones drained | Database tied to a system being rewritten | Gradual and aligned with application change; long coexistence |

<a id="sec-modernizing-mainframe-hadoop"></a>

## 23.2 Modernizing from Mainframe and Hadoop

Two kinds of estate need special approaches: mainframes, which hold core records of many enterprises, and Hadoop clusters, which held the big data of the last decade. This section covers both (<a href="#fig-23-2">Figure 23.2</a>).



<a id="fig-23-2"></a>

![Mainframe and Hadoop estates move by offloading, replicating and rebuilding](../../assets/diagrams/rendered/ch23-modern.png)

*Figure 23.2: Mainframe and Hadoop estates move by offloading, replicating and rebuilding*



<a id="sec_23_2_1"></a>

### 23.2.1 Mainframe Data

**Definition.** Mainframe data comprises the files, databases and records held on mainframe systems, often in formats and encodings specific to that platform.

**Purpose.** Many enterprises still hold core transactional records there, and modernization must reach them.

**What it includes.** Data lives in record-oriented files, hierarchical databases and relational databases on the mainframe. Record layouts are described in copybooks of the programming language. Encodings differ from those of other platforms, and packed decimal fields need conversion. Batch programs read and write files in long chains. Online transactions update records in real time. Each form needs its own extraction method.

**Why it is needed.** Mainframe data cannot be read like a table in a cloud warehouse. Without understanding layouts, encodings and batch chains, extracted data is garbled or incomplete.

<a id="sec_23_2_2"></a>

### 23.2.2 Mainframe Offload and Coexistence

**Definition.** Mainframe offload copies mainframe data to other platforms for reading, while transactions stay on the mainframe; coexistence runs both platforms during a long transition.

**Purpose.** It reduces mainframe load and opens data to new uses before core systems move.

**What it includes.** Change data capture tools for mainframe databases replicate changes to cloud databases or streams. Batch files are transferred and converted after each run. Read workloads, such as reporting, analytics and customer views, move to the copies. Write workloads move later, often function by function, as applications are rewritten. Coexistence may last years and needs clear rules about which platform is authoritative for which data.

<a id="tbl-23-4"></a>



Table 23.4: Phases of mainframe offload

| Phase | Data on mainframe | Data elsewhere | Authority |
|:---|:---|:---|:---|
| Offload | All, authoritative | Read copies | Mainframe |
| Partial migration | Remaining functions | Migrated functions, own records | Split by function |
| Drain | Little, read-only | Almost all | Target |
| Decommission | Archived | All | Target |



**Why it is needed.** Rewriting all mainframe applications at once has a poor record. Offload delivers value early, lowers costs and lets the core move at a pace the business can absorb.

<a id="sec_23_2_3"></a>

### 23.2.3 Leaving Hadoop

**Definition.** Leaving Hadoop means moving data and workloads from on-premises Hadoop clusters to lakehouses, cloud warehouses or other platforms.

**Purpose.** Many Hadoop clusters are expensive to run, short of skills and near the end of support.

**What it includes.** Data in HDFS moves to object storage, often with conversion to open table formats. Hive tables become lakehouse tables with a catalog, as <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> described. Spark jobs usually move with modest changes; MapReduce and older tools need rewriting. Security and governance rules from the cluster are re-implemented in the catalog. <a href="ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a> described the retailer’s cluster: about 370 terabytes of data, of which about 150 moved, about 70 were archived and the rest deleted.

**Why it is needed.** A cluster with triple replication, ageing hardware and few remaining experts costs more each year. Leaving it is an opportunity to drop data nobody reads, which in the retailer’s case was a large share.

<a id="sec_23_2_4"></a>

### 23.2.4 Data Format and Encoding Conversion

**Definition.** Data format and encoding conversion translates data from source representations, such as packed decimals or legacy character sets, into target formats.

**Purpose.** Errors in conversion corrupt data silently.

**What it includes.** Character sets differ between platforms and countries. Decimal formats, date conventions and null representations vary. Columnar formats on the target need explicit types. Conversion rules are tested with samples containing edge cases: accented names, negative amounts, empty dates. Checksums after conversion compare business values, not bytes.

**Why it is needed.** A wrong character set turns customer names into garbage. A wrong decimal rule shifts amounts by a factor of a hundred. These errors pass row counts and appear in letters and invoices.

<a id="sec_23_2_5"></a>

### 23.2.5 Skills and Knowledge Transfer

**Definition.** Skills and knowledge transfer captures what people know about legacy systems before they leave or the systems retire.

**Purpose.** Much of the knowledge about old data stores exists only in people’s heads.

**What it includes.** Long-serving staff know why a field holds two meanings, which batch job must run before which, and which records are special. Interviews, recorded walkthroughs and documented data dictionaries capture this. Pairing legacy experts with migration teams transfers knowledge during the work. Tools that analyze code and data help, but cannot replace the reasons behind them.

<a id="tbl-23-5"></a>



Table 23.5: Market examples of mainframe and Hadoop migration (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Mainframe data replication | — | <span data-product="ibm-data-replication">IBM Data Replication</span>, <span data-product="precisely-connect">Precisely Connect</span>, <span data-product="qlik-replicate">Qlik Replicate</span> |
| Mainframe modernization services | — | <span data-product="aws-mainframe-modernization">AWS Mainframe Modernization</span>, <span data-product="google-cloud-dual-run">Google Cloud Dual Run</span>, <span data-product="microsoft-azure">Microsoft Azure</span> mainframe migration partners |
| Hadoop migration | <span data-product="apache-distcp">Apache DistCp</span> | <span data-product="cirata-data-migrator">Cirata Data Migrator</span>, <span data-product="databricks">Databricks</span> migration tooling, <span data-product="google-cloud-dataproc">Google Cloud Managed Service for Apache Spark</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** Before draining Hadoop, the retailer recorded six walkthroughs with the two engineers who had built the online division’s cluster. One walkthrough explained why a clickstream table had two date columns: one in local time, one in the time zone of the old web servers. The migration kept only the first, after checking that no report used the second.

**Why it is needed.** When the last expert leaves, questions that took a minute to answer take weeks of investigation. Capturing knowledge early is the cheapest part of modernization.

> [!WARNING]
>
> ### Common Pitfall
>
> Modernization as a copy of the past. A team moves a Hadoop cluster to the cloud with the same tables, jobs and zones, including data nobody has read in years. The bill moves from hardware to cloud storage and grows. Modernize by deciding what to keep, archive and delete.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to modernize a mainframe data estate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rewrite and migrate all applications at once | Small estate, strong mandate | Clean end state; very high risk |
> | Offload data for reads, migrate functions over years | Large core estate | Early value, lower risk; long coexistence |
> | Rehost on emulation in the cloud | Hardware or contract pressure, little change wanted | Fast exit from hardware; logic and data stay as they are |

<a id="sec-retiring-data-stores"></a>

## 23.3 Retiring Data Stores

Stores are easy to create and hard to remove. This section covers how to find stores to retire, how to retire them completely and how to keep what must be kept (<a href="#fig-23-3">Figure 23.3</a>).



<a id="fig-23-3"></a>

![A store is retired when consumers, data, copies and access are all gone](../../assets/diagrams/rendered/ch23-retire.png)

*Figure 23.3: A store is retired when consumers, data, copies and access are all gone*



<a id="sec_23_3_1"></a>

### 23.3.1 Retirement of a Data Store

**Definition.** Retirement of a data store ends its use and removes its data, copies, access and infrastructure, keeping only what retention requires.

**Purpose.** It reduces cost, risk and complexity left by stores that no longer serve a purpose.

**What it includes.** Candidates include stores replaced by migrations, stores of decommissioned systems, stores without owners and stores without recent use. Retirement drains consumers, archives data that must be kept and deletes the rest. It also removes copies in other platforms, backups after their retention, credentials, network paths and monitoring. A retirement record documents what was done.

**Why it is needed.** Unretired stores accumulate. Each one costs licences, storage, patching and audit effort. Each one is a target for attackers and a place where personal data stays after it should be gone.

<a id="sec_23_3_2"></a>

### 23.3.2 Finding Candidates

**Definition.** Finding candidates for retirement means identifying stores whose use, ownership or value no longer justifies their cost.

**Purpose.** It turns a vague sense of sprawl into a list of decisions.

**What it includes.** Usage metadata shows connections, queries and reads over months. Ownership data from the inventory shows stores without owners. Cost data shows what each store costs. Lineage shows whether any consumer depends on a store. Stores with no reads for a long period, no owner or a duplicate of another store are candidates. <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> told how the retailer’s estate map found 37 database instances without owners.

<a id="tbl-23-6"></a>



Table 23.6: Signals of retirement candidates

| Signal | Suggests | Check before retiring |
|:---|:---|:---|
| No connections for 6 months | Unused | Yearly or rare jobs, disaster recovery role |
| No owner | Orphaned | Who created it, what it holds |
| Duplicate of another store | Redundant copy | Which copy consumers use |
| End of support | Must move or retire | Remaining functions and data |
| High cost, few users | Poor value | Alternatives for those users |



**Why it is needed.** Without a list, retirement depends on someone noticing. With a regular review, it becomes a routine part of running the estate.

<a id="sec_23_3_3"></a>

### 23.3.3 Draining Consumers

**Definition.** Draining consumers moves or ends every application, report, pipeline and person that reads or writes a store before it is switched off.

**Purpose.** It prevents breakage when the store disappears.

**What it includes.** Consumers are found from connection logs, lineage, credentials in use and network flows. Each is moved to another source or confirmed as no longer needed. A read-only period catches writers. A scream test, in which access is blocked for a short time with a rollback ready, finds consumers that logs missed. The block must last long enough to include rare jobs, which may need weeks or a business cycle.

**Why it is needed.** Consumers hide. Think of a spreadsheet that queries a database once a quarter, or a partner’s job that pulls a file at month end. Think of a report run only at year end. Each breaks when the store disappears, often at the worst moment.

<a id="sec_23_3_4"></a>

### 23.3.4 Archiving What Must Be Kept

**Definition.** Archiving keeps data from a retired store that retention, legal holds or reference value require, in a form that remains readable.

**Purpose.** It lets the store go while meeting obligations.

**What it includes.** Retention periods come from governance, as the *Data Governance Handbook*, [Chapter 16 (Retention Schedules and Legal Hold)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold) describes. Data is exported to open formats with documentation of structure and meaning. Archives are stored in a low-cost tier with access control, encryption and retention locks where required. Legal holds are respected. Retrieval is tested: an archive nobody can read is not an archive. Data with no retention need is deleted, not archived by default.

**Why it is needed.** Keeping a whole old system running to preserve its data costs licences and risk for years. A documented archive in open formats costs a fraction and remains readable after the system is gone.

<a id="sec_23_3_5"></a>

### 23.3.5 Complete Removal

**Definition.** Complete removal deletes all data, copies, backups, credentials, network paths and infrastructure of a retired store.

**Purpose.** Partial retirement leaves cost and risk behind.

**What it includes.** Removal includes replicas, snapshots, exports, test copies and copies in analytical platforms. Backups expire by retention or by destruction of their keys, as <a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a> described. Credentials and service accounts are revoked. Network rules and monitoring are removed. The inventory entry is closed with the retirement record. Deletion evidence is kept for audit.

<a id="tbl-23-7"></a>



Table 23.7: Market examples of archiving (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Archive storage tiers | — | <span data-product="amazon-s3">Amazon S3</span> Glacier storage classes, Azure Blob archive tier, Google <span data-product="google-cloud-storage">Cloud Storage</span> Archive |
| Application and data archiving platforms | — | <span data-product="archon-data-store">Archon Data Store</span> (Platform 3 Solutions), <span data-product="opentext-infoarchive">OpenText InfoArchive</span>, <span data-product="solix-enterprise-data-management-suite">Solix Enterprise Data Management Suite</span> |
| Open formats for archived tables | <span data-product="apache-parquet">Apache Parquet</span>, <span data-source="siard">SIARD</span> (Software Independent Archiving of Relational Databases) | — |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s retirement checklist has 14 items, from “consumers drained” to “backup keys scheduled for destruction”. In the second year, 23 database instances were retired with it. Three retirements stopped at the scream test, when unknown consumers appeared.

**Why it is needed.** A store switched off but not removed returns as a surprise: a backup that still holds personal data, a credential that still works, a bill that still arrives. Removal finishes the job.

> [!WARNING]
>
> ### Common Pitfall
>
> Switched off, not retired. A team stops a database server and marks it retired. Its snapshots, a replica in another region and a nightly export to a file share remain. Two years later, an audit finds customer data from the “retired” store in three places. Remove every copy, or the store is not retired.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens to the data of a retired store.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep the old system running read-only | Short remaining retention, complex data | Easy access; licences and risk continue |
> | Archive to open formats with documentation | Long retention, rare access | Low cost, readable; export and documentation effort |
> | Delete after confirming no retention need | No obligations, no value | Lowest cost and risk; irreversible |

<a id="sec-debt-in-data-architecture"></a>

## 23.4 Debt in Data Architecture

Every shortcut in data design leaves something to pay later. This section describes the forms of debt in data architecture, how to register and measure it and how to pay it down (<a href="#fig-23-4">Figure 23.4</a>).



<a id="fig-23-4"></a>

![Data architecture debt grows with shortcuts and is paid down by planned work](../../assets/diagrams/rendered/ch23-debt.png)

*Figure 23.4: Data architecture debt grows with shortcuts and is paid down by planned work*



<a id="sec_23_4_1"></a>

### 23.4.1 Data Architecture Debt

**Definition.** Data architecture debt is the future cost of expedient design choices that make data harder to change, protect or trust.

**Purpose.** Naming it makes hidden costs visible and comparable with new work.

**What it includes.** The metaphor of technical debt, introduced for code, applies to data with its own forms. Interest is paid in slower changes, incidents, audit effort and cost. Some debt is deliberate and reasonable, such as a temporary copy to meet a deadline. Most debt is accidental: nobody decided, but nobody cleaned up. The *Solutions Architecture Handbook* discusses architecture economics and technical debt for systems ([Section 18.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_2)).

**Why it is needed.** Data debt grows faster than code debt, because data is copied and kept. A copy made for one report in one year can feed twenty reports five years later. Without a name and a register, it is never paid.

<a id="sec_23_4_2"></a>

### 23.4.2 Forms of Data Debt

**Definition.** Forms of data debt are the recurring kinds of shortcuts that accumulate in data estates.

**Purpose.** Knowing them helps find debt before it causes incidents.

**What it includes.** Typical forms are listed in the table. They often combine: an unowned copy on an unsupported engine with personal data and no retention rule is four debts in one store.

<a id="tbl-23-8"></a>



Table 23.8: Forms of data debt

| Form | Example | Interest paid as |
|:---|:---|:---|
| Uncontrolled copies | Eleven copies of customer data | Inconsistency, erasure effort, breach risk |
| Missing ownership | Stores and tables without owners | Unanswered incidents, no retirement |
| Unsupported engines | Engine past end of support | Security risk, migration under pressure |
| Logic in the wrong place | Business rules in stored procedures and reports | Hidden behaviour, hard migrations |
| Missing metadata | Tables without classes or definitions | Wrong use, compliance gaps |
| Retention not enforced | Data kept beyond its period | Cost, legal risk |



**Why it is needed.** Debt that has a name can be counted and planned. Debt without one appears only in incidents, at the worst moment and the highest cost.

<a id="sec_23_4_3"></a>

### 23.4.3 Registering and Measuring Debt

**Definition.** A debt register lists items of data architecture debt with their cost, risk, owner and plan.

**Purpose.** It turns debt into something that can be prioritized against features.

**What it includes.** Each item records the store or flow, the form of debt and the estimated interest per year. It also records the risk and the effort to remove it. Measures can be simple: number of stores on unsupported engines, copies of restricted data, tables without owners, data beyond retention. Trends of these measures show whether debt grows or shrinks. The register is reviewed with the architecture board and domain owners.

**Why it is needed.** Arguments about debt without numbers are lost against features with numbers. A register with estimated interest lets debt compete fairly for budget.

<a id="sec_23_4_4"></a>

### 23.4.4 Paying Down Debt

**Definition.** Paying down debt is the planned work that removes items from the register, through migration, retirement, ownership or redesign.

**Purpose.** It keeps debt at a level the enterprise can carry.

**What it includes.** Strategies include a fixed share of capacity for debt in each team and debt work bundled with related changes. Campaigns can also target one form of debt across the estate. Paydown is prioritized by interest and risk, not by ease. Prevention matters as much: rules for new stores, owners and retention stop new debt. <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> described principles and approved engines that limit new variety.

**Why it is needed.** Debt paid only in crises is paid at the highest price. Steady paydown, even at a modest rate, keeps the estate changeable.

<a id="sec_23_4_5"></a>

### 23.4.5 Preventing New Debt

**Definition.** Preventing new debt applies rules and defaults that stop common shortcuts at the moment a store or flow is created.

**Purpose.** It is cheaper to avoid debt than to pay it down.

**What it includes.** New stores need an owner, a class and a retention rule before they are created, enforced by the platform. Golden paths, described in <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a>, create stores with these properties by default. Copies of restricted data need approval and an end date. Engines outside the approved list need an exception with a review date. Architecture reviews ask about exit and retirement at the start.

**Example.** The retailer’s platform refuses to create a lakehouse table or database instance without an owner, class and retention period. In the first year with this rule, the number of new tables without owners fell to zero. The register of older debt still held about 140 items.

**Why it is needed.** Rules at creation cost seconds. Cleaning up an unowned store years later costs days of investigation. Prevention is the highest-return form of debt management.

> [!WARNING]
>
> ### Common Pitfall
>
> The debt register as a museum. A team lists every debt it finds, with careful descriptions, and never removes one. The register grows each quarter and is ignored. A register is useful only with owners, priorities and a share of capacity to pay it down.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to fund the paydown of data debt.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Only in crises and migrations | Small estate, low debt | No planned cost; debt grows and spikes |
> | Fixed share of team capacity | Most enterprises | Steady paydown; competes with features |
> | Dedicated campaigns per form of debt | Large debt in one form, such as unsupported engines | Fast progress on that form; others wait |

<a id="sec-emerging-directions"></a>

## 23.5 Emerging Directions

Data architecture keeps changing. This section describes directions that are likely to shape the next years and how to prepare for them without betting the estate on any one (<a href="#fig-23-5">Figure 23.5</a>).



<a id="fig-23-5"></a>

![Several directions are reshaping data architecture](../../assets/diagrams/rendered/ch23-emerging.png)

*Figure 23.5: Several directions are reshaping data architecture*



<a id="sec_23_5_1"></a>

### 23.5.1 Open Tables Everywhere

**Definition.** Open tables everywhere is the trend toward storing analytical data in open table formats readable by many engines, including warehouses.

**Purpose.** It changes lock-in from storage to catalogs and engines and makes exit cheaper.

**What it includes.** Warehouses and lakehouse platforms increasingly read and write open table formats. Catalog interfaces are converging on open protocols. Small embedded engines read the same tables on a laptop. The architectural question moves from “which platform holds the data” to “which catalog governs it and which engines may use it”, as <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> described.

**Why it is needed.** Enterprises that adopt open tables keep options as engines change. Those that do not may face another large migration when their platform no longer fits.

<a id="sec_23_5_2"></a>

### 23.5.2 AI in Data Management

**Definition.** AI in data management uses models to assist with classification, documentation, quality rules, query writing, migration and operation.

**Purpose.** It can reduce the manual effort that has always limited governance and engineering.

**What it includes.** Models suggest classes for columns, write descriptions, propose quality rules and translate natural language into queries. They help convert stored procedures and dialects during migrations. They summarize incidents and suggest causes from lineage and logs. Outputs need review, because models make plausible mistakes. <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> noted the limits of automation for meaning.

**Why it is needed.** Catalogs stay incomplete because documenting is tedious. Models can draft what people then confirm, which changes the economics of metadata.

<a id="sec_23_5_3"></a>

### 23.5.3 Agents as Data Consumers

**Definition.** Agents as data consumers are AI agents that read and change data through tools on behalf of users or processes.

**Purpose.** They add a new kind of consumer with new patterns of access and risk.

**What it includes.** Agents generate queries and tool calls at machine speed. They need data products with clear contracts and descriptions, access that follows the user, limits and traces, as <a href="ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a> described. Their usage patterns differ from people and reports: many small, varied requests. Data platforms add interfaces, semantic layers and protocols designed for them.

**Why it is needed.** An estate designed for people and dashboards may be overwhelmed or exposed by agents. Planning for them early keeps access safe and costs predictable.

<a id="sec_23_5_4"></a>

### 23.5.4 Fewer Copies

**Definition.** Fewer copies is the direction toward integration patterns that avoid moving data: zero-ETL replication, sharing in place and engines that serve both transactions and analytics.

**Purpose.** It reduces delay, cost and the risks of multiple copies.

**What it includes.** Managed replication from operational databases into analytical platforms removes custom pipelines. Sharing protocols let consumers query data in place, as <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> described. Hybrid engines serve transactions and analytics on the same data, as <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> described. Each reduces copies but adds dependencies on a provider or engine. The principle remains: a copy needs a reason and an owner.

**Why it is needed.** Every copy is a place where data can be stale, wrong or exposed. Patterns that avoid copies address the root of many problems described in this book.

<a id="sec_23_5_5"></a>

### 23.5.5 Sovereignty and Long-Term Protection

**Definition.** Sovereignty concerns where data is stored and who can be compelled to access it; long-term protection must last for decades.

**Purpose.** They respond to geopolitical, legal and cryptographic changes that affect data kept for a long time.

**What it includes.** Laws and customers increasingly ask where data resides and which jurisdictions can reach it. Sovereign cloud offerings, external key management and regional platforms respond. Data kept for decades must remain protected as cryptography changes. Data sent today over connections with classical key exchange may be recorded and decrypted later by quantum computers. The *Security Architecture Handbook* describes post-quantum migration ([Section 15.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-post-quantum-migration)). Long-lived data in transit and keys wrapped with RSA are early candidates; symmetric encryption at rest is less exposed.

<a id="tbl-23-9"></a>



Table 23.9: Market examples of replication, hybrid engines and sovereign clouds (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Zero-ETL and managed replication | <span data-product="debezium">Debezium</span> | <span data-product="amazon-aurora">Amazon Aurora</span> zero-ETL integrations, <span data-product="google-cloud-datastream">Google Cloud Datastream</span> for BigQuery, <span data-product="microsoft-fabric">Microsoft Fabric</span> mirroring, <span data-product="snowflake">Snowflake</span> connectors for databases |
| Hybrid transactional and analytical engines | <span data-product="tidb">TiDB</span> | Google <span data-product="google-alloydb">AlloyDB for PostgreSQL</span>, <span data-product="oracle-database">Oracle Database</span> In-Memory, <span data-product="sap-hana">SAP HANA</span>, <span data-product="singlestore">SingleStore</span> |
| Sovereign cloud offerings | — | <span data-product="aws-european-sovereign-cloud">AWS European Sovereign Cloud</span>, <span data-product="google-cloud-sovereign-solutions">Google Cloud sovereign solutions</span>, <span data-product="microsoft-cloud-for-sovereignty">Microsoft Cloud for Sovereignty</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s architecture board keeps a one-page “direction” for data instead of a target picture. It names open tables and one catalog, fewer copies, agents through governed tools and post-quantum readiness for archives. It is reviewed every year against what the estate has learned.

**Why it is needed.** Directions change faster than estates. A target picture drawn once is outdated before it is reached. A direction reviewed each year guides decisions without pretending to know the end.

> [!WARNING]
>
> ### Common Pitfall
>
> Chasing every trend. A team rebuilds its platform for each new idea: first a lake, then a mesh, then a fabric, then an agent platform. Each rebuild leaves debt and tired teams. Adopt directions where they solve a stated problem, and keep the rest under observation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to plan the evolution of the data estate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed target architecture with a multi-year plan | Stable business, few external changes | Clear plan; outdated as conditions change |
> | Yearly direction with decisions per change | Most enterprises | Adaptive; needs discipline in each decision |
> | No central plan, decisions per project | Small estate, autonomous teams | Fast locally; estate drifts and debt grows |

<a id="sec-leaving-twenty-year-old-database"></a>

## 23.6 Worked Example — Leaving a Twenty-Year-Old Database

**Context and constraints.** The reference retailer’s merchandising system ran on a relational database about 20 years old. It held products, prices, promotions, assortments and supplier terms. It also held about 1,400 stored procedures, written over two decades by many teams. The engine version was close to the end of extended support, and its licence renewal was due in two years. New merchandising functions were being built as services, as part of the order platform. Reports, pipelines and partner extracts read the database directly.

**Alternatives considered.** The architects compared three plans.

<a id="tbl-23-10"></a>



Table 23.10: Options considered for leaving the twenty-year-old database

| Option | Risk | Duration | Verdict |
|:---|:---|:---|:---|
| Upgrade the engine and keep everything | Low now, high later | 6 months | Rejected: keeps procedures and direct readers |
| Convert all procedures to a new engine automatically | Medium | 12 months | Rejected: copies unused and misplaced logic |
| Classify each procedure, move logic to services or pipelines, drain consumers in waves | Medium, spread over steps | About 22 months | Chosen |



**Decision.** The team classified every procedure using 13 months of execution logs, the rule of <a href="ch11-data-warehouses.md#sec-data-warehouses">Chapter 11</a> for financial logic, with dependency analysis and interviews. Unused procedures were retired. Procedures with business rules for operations moved into merchandising services. Procedures that computed reports or aggregates moved into lakehouse transformations. Change data capture kept a new store and the lakehouse in step while consumers moved in waves.

**Outcome.** The database was retired after about 22 months. Its data was archived in open formats for the periods that retention required.

<a id="tbl-23-11"></a>



Table 23.11: Where the stored procedures went

| Procedures                    | Count       | Destination               |
|:------------------------------|:------------|:--------------------------|
| Unused in 13 months of logs   | About 610   | Retired after review      |
| Business rules for operations | About 520   | Merchandising services    |
| Reports and aggregates        | About 270   | Lakehouse transformations |
| Total                         | About 1,400 | Database retired          |





<a id="fig-23-6"></a>

![About 1,400 procedures were classified and moved; a procedure triggered by VAT changes was almost retired. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch23-worked.png)

*Figure 23.6: About 1,400 procedures were classified and moved; a procedure triggered by VAT changes was almost retired. Dashed arrows: the failure path*



**Costs and measures.** The project took about 22 months, with a core team of six and help from merchandising and finance. The licence and support of the old engine were saved, as was the effort of patching it. Reports that once read the database now read governed tables with owners. Twelve partner extracts were replaced by shares or interfaces, following the patterns of <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> (<a href="#fig-23-6">Figure 23.6</a>).

**Failure scenario.** Five weeks before the planned shutdown, the finance team ran a dry run of a VAT rate change on the new platform. One country had announced a new reduced rate for January, and the step had been added at the last review. The dry run failed. A procedure that recalculated shelf prices, open orders and supplier credit notes after a rate change existed nowhere in the new design. It ran only when a country changed a rate, and the last change had come 26 months earlier. The 13-month window covered every calendar cycle, but not an event that recurs every few years. Interviews had missed it, because its author had left eight years earlier and finance knew only that “the system does it”.

The team rebuilt the recalculation as a rule in the merchandising services, with finance as owner, and tested it against the last three rate changes. The shutdown moved by four weeks. The review extended the method of <a href="ch11-data-warehouses.md#sec-data-warehouses">Chapter 11</a>. Calendar windows find periodic logic; logic triggered by rare events needs a list of those events, such as rate changes, recalls and mergers, each with a dry run. The outcome table counts the recalculation among the 520 moved to services. Without the dry run, it would have been among the 610 retired.

> [!NOTE]
>
> ### Review Checklist — Evolving Data Architectures
>
> - □ Each migration names its kind, strategy, synchronization and verification method.
> - □ Logic inside databases has an inventory with a decision per procedure.
> - □ Parallel runs and checksums compare source and target before cutover.
> - □ Mainframe and Hadoop estates move by offloading and draining, with clear authority per phase.
> - □ Knowledge of legacy stores is captured before experts leave.
> - □ Retirement candidates are reviewed regularly from usage, ownership and cost.
> - □ Observation windows cover a full business cycle, and logic triggered by rare events is dry-run.
> - □ Retired stores are removed completely, including copies, backups, credentials and keys.
> - □ A debt register exists with owners, interest and a funded paydown, and new stores cannot be created without owner, class and retention.

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- Data architecture evolves through migrations and retirements, not a final design.
- Data is the easy part of a migration; logic in the database and hidden consumers are the hard parts.
- Incremental migration with change capture and verification spreads risk over reversible steps.
- Modernizing mainframe and Hadoop estates is a chance to drop data nobody reads.
- A store is retired only when its consumers, copies, backups, credentials and keys are gone.
- Rare jobs hide outside short observation windows; cover a full business cycle.
- Register data debt, fund its paydown and prevent new debt at creation.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  Why is a heterogeneous migration so much harder than a rehost (<a href="#sec-database-migration">Section 23.1</a>)?
2.  How does offload of mainframe data reduce the risk of modernization (<a href="#sec-modernizing-mainframe-hadoop">Section 23.2</a>)?
3.  What must be removed before a data store counts as retired (<a href="#sec-retiring-data-stores">Section 23.3</a>)?
4.  How can a debt register compete fairly with new features for budget (<a href="#sec-debt-in-data-architecture">Section 23.4</a>)?
5.  Why did the VAT-rate procedure escape a 13-month window, and which rule now prevents it (Section 23.6)?

<a id="sec_23_8"></a>

## 23.8 Further Reading

<!-- library:further-reading ch23 -->

- Ambler, S. and Sadalage, P. *Refactoring Databases: Evolutionary Database Design*. Addison-Wesley,
  2006. 
- Fowler, M. “Strangler Fig Application”. martinfowler.com, 2004, revised 2024.
- Fowler, M. and Sadalage, P. “Evolutionary Database Design”. martinfowler.com, 2016.
- Newman, S. *Monolith to Microservices*. O’Reilly Media, 2019.
- Cunningham, W. “The WyCash Portfolio Management System”. *OOPSLA ’92 Experience Report*, 1992.
- Stonebraker, M. and Pavlo, A. “What Goes Around Comes Around… And Around…”. *ACM SIGMOD Record*, 2024.
- Swiss Federal Archives. *SIARD: Software Independent Archiving of Relational Databases*, format specification. Also standardized as eCH-0165.

<!-- /library -->

---

← [22. Data Operations and Observability](ch22-data-operations-observability.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
