← [23. Evolving Data Architectures](../chapters/ch23-evolving-data-architectures.md) · [Contents](../../README.md) · [Appendix A — Worked Data Architecture Cases on the Reference Scenario](../appendices/appendix-a-worked-data-architecture-cases.md) →

<a id="sec_conclusions"></a>

# Conclusions

Data outlives the systems that create it. An order written today will be read by a report, a model and an auditor long after the application that took it has been replaced. That is why data architecture is slow to change and expensive to get wrong. The twenty-three chapters of this book argue that most of its decisions can be made calmly, with a few questions asked in the right order. What does the data mean, how is it read and written, what must it promise, and how does it come back?

<a id="B_sec_cross_cutting_principle_5e3e8f9b1a"></a>

## Cross-Cutting Principles

<div class="rc2-list-group">

1.  **Start from access patterns, not from products.** The reads and writes, with their rates and latencies, choose the family. The product comes last (Chapters <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a> and <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a>).
2.  **One meaning, written once.** A measure or a relation with two meanings will produce two numbers. Owners define them, and every model uses the same definition (Chapters <a href="../chapters/ch02-data-modeling.md#sec-data-modeling">2</a>, <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a> and <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a>).
3.  **Every copy is a store.** Replicas, caches, extracts, indexes and backups need an owner, a class and an end date (Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a> and <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a>).
4.  **State the guarantees per data set.** Consistency, freshness and recovery are promises. Write them down and test them, because consumers assume them anyway (Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> and <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a>).
5.  **Time and order are part of the data.** Late, duplicated and out-of-order data is normal. Design for it, and join on record time where the past can be edited (Chapters <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a>, <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> and <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a>).
6.  **Scale in the cheapest order.** Better indexes, larger servers, replicas and partitions come before sharding and new engines (Chapters <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a> and <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a>).
7.  **Prefer open formats for data that will outlive its platform.** Open files and table formats keep data movable (Chapters <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a>, <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a> and <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a>).
8.  **Put the rules in the platform.** Row and column policies, tokens and key hierarchies work for every tool. Rules copied into each tool drift apart (Chapters <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> and <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a>).
9.  **A backup is only as good as its last restore.** Measure restores against the objective, with real keys and data shapes (Chapters <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> and <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a>).
10. **Permissions travel with the data.** Indexes, extracts and features carry their source’s access rules, or bypass them (Chapters 16 and 21).
11. **Monitor outcomes, not jobs.** A successful job can deliver no data. Watch arrival, volume and freshness where consumers feel them (Chapters 14 and 22).
12. **Retire with evidence.** Query logs miss rare events. Owners, calendars and dry runs find them before shutdown (Chapters 11, 12 and 23).

</div>

<a id="B_sec_how_the_chapters_fit_to_27460e5fd1"></a>

## How the Chapters Fit Together

- **Foundations (Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>–<a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a>).** They define what data architecture decides, how data is modeled and how stores are chosen. Storage is treated as a design subject of its own, with kinds, tiers and costs.
- **Database Families and Distribution (Chapters <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>–<a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a>).** Each family is explained from the inside: relational and distributed SQL, key-value, document and wide-column, graph and object, time-series, search, ledger and in-memory, and vector stores. <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> then covers what all distributed stores share: replication, partitioning, consistency and regions.
- **Analytical Platforms (Chapters <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a>–<a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a>).** Warehouses, lakes and Hadoop lead to the lakehouse and its open table formats. Integration and streaming feed it. Data mesh, fabric and data products organize who owns what.
- **Protection, Recovery and Cost (Chapters <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a>–<a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a>).** Access control, masking, encryption and keys protect the data. Backup, restore and disaster recovery bring it back. Performance and cost keep the estate affordable.
- **AI, Operations and Evolution (Chapters <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a>–<a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a>).** Data for models and agents, retrieval over enterprise storage, observability and migration close the book. The last chapter leads back to the first: an estate that is mapped can also be changed.

<a id="B_sec_the_reference_scenario__079e969d32"></a>

## The Reference Scenario as One Story

At the start, the retailer did not know its own estate. The map found 37 database instances that no one owned and 10 copies of customer data. An eleventh, which the map missed, was a file sent to a partner every night for three years. The map had looked at stores, not at flows.

The order platform was rebuilt with four stores, each chosen from access patterns. Each choice had a price. Replica lag hid new orders on Black Friday, and about 1,650 customers ordered twice. A basket written from two devices lost changes. A region isolated for 11 minutes led to 187 oversold orders.

Three analytical platforms became one lakehouse. The old warehouse and the Hadoop cluster were retired, with an annual VAT report and a partner’s weekly file nearly lost on the way. Streaming writers produced 1.8 million small files. Two data products disagreed on net sales by about 2 %, because one word had two meanings.

Protection was tested by events. An extract under a service account bypassed column security. A regional key was missing from the escrow inventory, found in a restore test. Ransomware encrypted file servers outside the vault’s scope, and the restore took 31 hours instead of the six estimated, within its three-day objective only by margin. Metadata, not bandwidth, set the pace.

AI brought new stores and old lessons. Superseded procedures stayed in the index. Promotion features leaked the future. A temporary group exposed draft HR procedures to an assistant. A feed arrived 26 hours late without one error. A procedure run only when a VAT rate changed, unseen in 13 months of logs, was found only in a dry run.

At the end of these stories, the estate is smaller, cheaper and better known. Storage costs less after tiering. The analytics bill fell by about 46 %. Thirty-eight people, not 410, see clear customer values. Tier 1 data comes back within its objectives, and the tests prove it each quarter.

> [!TIP]
>
> ### Key Takeaway
>
> Few of these failures were failures of an engine. A copy was missing from the map, or a guarantee was not written. A rare event fell outside the window, or a test used the wrong data shape. The remedies were almost always questions asked earlier, not products bought later.

<a href="../appendices/appendix-a-worked-data-architecture-cases.md#sec_app_a">Appendix A</a> assembles the cases with the canonical facts.

<a id="B_sec_putting_the_handbook_to_13525ed02b"></a>

## Putting the Handbook to Work

The following sequence is a practical beginning for a data architecture team. Each step takes between a day and a few weeks and has a benefit of its own.

1.  **Map the estate.** List stores, owners, classes, copies and flows, including files and extracts (<a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a>, <a href="../appendices/appendix-b-artifact-templates.md#sec_b_1">Appendix B.1</a>).
2.  **Write guarantees for the ten most used data sets.** Consistency, freshness and recovery, with an owner each (<a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a>, <a href="../appendices/appendix-b-artifact-templates.md#sec_b_5">Appendix B.5</a>).
3.  **Set recovery tiers and run one real restore per tier.** Time it, with keys and permissions (<a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a>, <a href="../appendices/appendix-b-artifact-templates.md#sec_b_12">Appendix B.12</a>).
4.  **Check keys and escrow.** Every key that protects a backup must be recoverable without production (<a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a>).
5.  **Find the copies of restricted data.** Put platform policies on the main ones and remove the rest (<a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">Chapter 16</a>).
6.  **Apply lifecycle rules by class.** Move cold data down and delete what has expired (<a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a>).
7.  **Publish an engine standard.** Approved engines, versions and upgrade dates; exceptions by decision record (<a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">Chapter 5</a>, <a href="../appendices/appendix-b-artifact-templates.md#sec_b_6">Appendix B.6</a>).
8.  **Monitor freshness and volume on critical feeds.** Alert on outcomes, not job status (Chapter 22).
9.  **Choose one store to retire.** Use logs, owners and calendars, and run a dry run of rare events (<a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">Chapter 23</a>, <a href="../appendices/appendix-b-artifact-templates.md#sec_b_14">Appendix B.14</a>).

<a id="B_sec_what_will_change_and_wh_b6253e56b8"></a>

## What Will Change and What Will Not

Products will change before the next edition. Vector search is moving into general databases. Open table formats and their catalogs are converging. Agents will read data through new interfaces, and post-quantum key exchange will reach the connections and key services of data platforms. The market tables of this book are dated for that reason.

The questions will not change. What does the data mean? How is it read? What does it promise? Who may see it? How does it come back, and when is it deleted? An architect who keeps asking them will judge the next product as well as the last.

The companion books continue the work. The *Data Governance Handbook* sets the policies that this book designs for. The *Data Engineering Handbook* builds and runs what is designed here.

---

← [23. Evolving Data Architectures](../chapters/ch23-evolving-data-architectures.md) · [Contents](../../README.md) · [Appendix A — Worked Data Architecture Cases on the Reference Scenario](../appendices/appendix-a-worked-data-architecture-cases.md) →
