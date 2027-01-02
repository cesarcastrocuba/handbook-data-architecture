← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Data Architecture Foundations](../chapters/ch01-data-architecture-foundations.md) →

<a id="sec_the_data_architect_role"></a>

# The Data Architect Role

Data architects are often described by their drawings: boxes for stores, arrows for flows, a diagram on a wall. The drawings matter, but they are the least of the work. The work is deciding, with others, where data should live, how it should move and how it will come back after a failure. Then it is keeping those decisions true as systems, volumes, products and people change. The decisions last longer than most in technology, because data gravity makes them hard to undo. A database chosen today may still hold the enterprise’s orders in twenty years.

This section describes what the role decides, how it works with others and what it takes. It does not describe a job title. In small organizations, a solution architect, a database engineer or a platform lead carries the role. In large ones, several data architects share it by domain or by platform.

<a id="B_sec_responsibilities_and_ac_902c309bc8"></a>

## Responsibilities and Accountabilities

<div class="rc2-list-group">

1.  **Models.** Ensure that concepts, definitions and structures are agreed before stores are built, and stay consistent across operational, analytical and AI uses (<a href="../chapters/ch02-data-modeling.md#sec-data-modeling">Chapter 2</a>).
2.  **Stores.** Choose families and engines from access patterns and qualities, and keep the number of engines small (Chapters <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a> and <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>–9).
3.  **Platforms.** Design the shared platforms for storage, analytics and streaming, with owners and rules (Chapters <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> and <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a>–15).
4.  **Distribution.** Decide replication, partitioning, consistency and regional placement per data set (<a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a>).
5.  **Protection.** Design access control, masking, encryption and keys that implement the policies of governance (Chapters <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> and <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a>).
6.  **Recovery.** Design backup, restore and disaster recovery that meet the recovery objectives, and insist on tests (<a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a>).
7.  **Economy.** Make cost a stated quality, measured and traded like the others (Chapters <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> and <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a>).
8.  **Evolution.** Keep the estate inventory current, plan migrations and retire what is no longer needed (Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a> and <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a>).

</div>

The data architect is accountable for the reasons behind each store and platform decision, and for recording them. The system owner is accountable for running the store. The data owner, appointed by governance, is accountable for the data’s classes, retention and recovery objectives. None of these can be delegated to a tool, and none can be held by one person alone.

<a id="B_sec_what_the_role_decides_a_05f48af448"></a>

## What the Role Decides and What It Does Not

<a id="tbl-0-7"></a>



Table 0.7: What the data architect decides, and with whom

| Question | The data architect | Others |
|:---|:---|:---|
| How long must orders be kept? | Proposes how storage can enforce it | Governance decides the period |
| Which database holds orders? | Prepares and records the decision | System owner accepts cost and operation |
| Who may read e-mail addresses? | Designs column security and masking | Governance sets the rule; security reviews |
| How much data may be lost? | Designs replication and backup to meet it | Data owner sets the objective |
| Which product for the lakehouse? | Prepares the comparison and proof | Platform owner and budget holder decide |
| How is the pipeline coded and tested? | Reviews against the design | Data engineers build and run it |



<a id="B_sec_working_with_other_peop_269a2272f7"></a>

## Working with Other People

<a id="tbl-0-8"></a>



Table 0.8: Typical allocation of activities (R responsible, A accountable, C consulted, I informed)

| Activity | Data architect | System owner | Data owner | Platform team and data engineers |
|:---|:---|:---|:---|:---|
| Store decision record | A/R | C | C | C |
| Engine standard and approved list | R | I | I | A |
| Classes, retention, recovery objectives | C | I | A/R | I |
| Backup and recovery design | A/R | C | C | C |
| Restore tests | C | A | I | R |
| Access control and masking design | A/R | C | C | C |
| Pipelines and data products in code | C | I | I | A/R |



**Data owners** know what the data means and what it is worth. They rarely know what a store can or cannot do. The architect translates their rules into designs and tells them honestly what each rule costs.

**Platform teams** run the shared engines. They need a short list of engines, clear rules for use and early warning of new workloads. The architect protects them from a thirtieth engine.

**Data engineers**, described in the *Data Engineering Handbook*, build what the architect designs and return what the code reveals: volumes that were wrong, patterns nobody listed, failures nobody imagined. A design that ignores their feedback is soon fiction.

**Security and resilience teams** test the designs of Part IV against attacks and disasters. Their findings are the most valuable criticism the role receives.

<a id="B_sec_competencies_and_career_09f60b481d"></a>

## Competencies and Career Paths

- **Modeling.** Seeing the concepts behind the data and agreeing on their meaning with people who disagree.
- **Internals.** Knowing what an engine does with each write and each query: logs, pages, indexes, replicas.
- **Distributed systems.** Reasoning about copies, failures and order without wishful thinking.
- **Numbers.** Estimating sizes, rates, latencies, restore times and costs on one page.
- **Scepticism about products.** Reading a benchmark for what it does not say.
- **Writing.** Recording a decision so that someone in ten years understands it.
- **Patience.** Data decisions take time to prove right or wrong.

<a id="tbl-0-9"></a>



Table 0.9: Paths into the role

| Origin | Brings | Usually needs to develop |
|:---|:---|:---|
| Database administration | Internals, operation, recovery | Breadth across families, business language |
| Data engineering | Pipelines, platforms, volumes | Modeling, long-term trade-offs |
| Business intelligence | Modeling, metrics, users | Operational stores, distributed systems |
| Software architecture | Design, systems thinking | Storage, analytics platforms, recovery |
| Infrastructure and storage | Media, networks, backup | Data modeling, analytics |



<a id="B_sec_anti_patterns_manuscrip_1914818574"></a>

## Anti-Patterns

- **The diagram keeper.** Owns a beautiful picture of the data landscape, last updated two years ago.
- **The collector.** Adds a new engine for every workload, because each is the best at something.
- **The gatekeeper.** Approves every table and every query, and becomes the queue that teams route around.
- **The benchmark reader.** Chooses platforms by vendor charts and discovers the real workload in production.
- **The replicator.** Answers every question about recovery with “we have three replicas”.
- **The policy writer.** Decides retention and access rules alone, because the store can enforce them.

The role succeeds when the enterprise can answer three questions about any data set within an hour: where it is, who may see it and how it would be restored. The following chapters describe what that takes.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Data Architecture Foundations](../chapters/ch01-data-architecture-foundations.md) →
