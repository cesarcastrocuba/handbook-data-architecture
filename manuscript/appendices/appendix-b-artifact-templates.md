← [Appendix A — Worked Data Architecture Cases on the Reference Scenario](appendix-a-worked-data-architecture-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Data Architecture Artifact Templates

These templates turn the decisions of the chapters into records that can be reviewed, versioned and found again. Each is short on purpose: one to three pages. Keep them in the repository of the system or platform they describe, next to the code, so that they change with it. Fields marked as required are the minimum for a review (<a href="appendix-d-review-checklist.md#sec_app_d">Appendix D</a>).

<a id="tbl-b-1"></a>



Table B.1: Artifacts of data architecture

| Artifact | Purpose | Main chapters |
|:---|:---|:---|
| Data estate inventory row | One store, its owner, classes and recovery | 1, 22 |
| Access pattern catalogue | Workload stated as testable patterns | 3, 6 |
| Store decision record | Why this store, which options, what exit | 3, 5–9 |
| Data flow record | One flow with kind, contract and owner | 1, 14 |
| Data set guarantees | Consistency, freshness, recovery per data set | 1, 10, 18 |
| Engine standard | Supported engines, versions and extensions | 3, 5 |
| Storage placement and lifecycle rule | Kind, tier and movement by age and access | 4 |
| Partitioning and replication design | Keys, replicas, consistency, regions | 6, 10 |
| Metric definition | One measure, defined once | 11, 15 |
| Data product specification | Product, owner, contract and service levels | 15 |
| Key hierarchy design | Keys, holders, rotation, escrow | 17 |
| Recovery design and restore test | How data comes back, and proof that it does | 18 |
| Vector index record | Model, index, recall and rebuild | 9, 21 |
| Migration and retirement plan | How a store moves or ends | 12, 23 |



<a id="sec_b_1"></a>

## B.1 Data Estate Inventory Row

<a id="tbl-b-2"></a>



Table B.2: Template for a data estate inventory row

| Field | Content |
|:---|:---|
| Store name and identifier | Unique name, as in monitoring and backups |
| Owner (required) | Team and named person who answer for it |
| Business service | The service it supports and its importance |
| Engine, version, hosting | Family, engine, major version; self-hosted, managed or serverless |
| Data classes (required) | Classes from governance, such as personal or confidential |
| Size and growth | Current size, growth per year, retention rule |
| Recovery objectives (required) | RPO and RTO set by the data owner |
| Backup method and last restore test | Method, copy location, date and result of last test |
| Flows in and out | Links to data flow records, including flows that leave the enterprise |
| End of support | Date when engine or hardware support ends |
| Last checked | Date the row was last verified |



<a id="sec_b_2"></a>

## B.2 Access Pattern Catalogue

<a id="tbl-b-3"></a>



Table B.3: Template for an access pattern catalogue entry

| Field | Content |
|:---|:---|
| Pattern name | Short verb phrase, such as “read basket by customer” |
| Query shape | Lookup, range, join, search, similarity, traversal, scan |
| Key or filter | What locates the data |
| Data returned | Fields and typical size |
| Frequency | Normal and peak rate, with the date of the peak |
| Latency target | Percentile and limit, such as 99 % under 20 ms |
| Consistency needed | Linearizable, session, bounded staleness or eventual |
| Concurrent writers | Who else writes the same items, and the merge rule |
| Growth and retention | Expected volume over the store’s life |



<a id="sec_b_3"></a>

## B.3 Store Decision Record

<a id="tbl-b-4"></a>



Table B.4: Template for a store decision record

| Field | Content |
|:---|:---|
| Title and date | “Store for baskets”, decision date and status |
| Context | Workload, access patterns (link), quality requirements, policies |
| Candidate families and engines | Families ruled in and out, with reasons |
| Criteria and weights | Constraints and scored criteria agreed in advance |
| Evidence | Proof results: latency percentiles, recall, restore time, cost |
| Decision | Chosen store and configuration |
| Consequences | Costs, skills, operations, risks accepted |
| Exit | How data would leave, how long it would take, what would be lost |
| Review trigger | Volume, pattern, licence or support change that reopens it |
| Approvals | System owner, platform owner, data owner, architect |



<a id="sec_b_4"></a>

## B.4 Data Flow Record

<a id="tbl-b-5"></a>



Table B.5: Template for a data flow record

| Field | Content |
|:---|:---|
| Source and target | Systems or stores at each end |
| Kind | Batch, change data capture, events, federated query, file transfer |
| Trigger and frequency | Schedule, change, event; expected delay |
| Contract | Schema, semantics, quality checks, compatibility rule |
| Data classes | Classes carried, and whether data leaves the enterprise |
| Owner | Team that answers for the flow |
| Monitoring | Freshness, volume and failure alerts, including silence |
| Agreement | Data processing agreement where a third party receives data |



<a id="sec_b_5"></a>

## B.5 Data Set Guarantees

<a id="tbl-b-6"></a>



Table B.6: Template for data set guarantees

| Field | Content |
|:---|:---|
| Data set | Name and owner |
| Write guarantee | Atomicity and isolation, such as serializable reservations |
| Read guarantees per path | For each read path: linearizable, session or bounded staleness, with bound |
| Behaviour during partition | Which side stops, which continues |
| Freshness | Maximum delay from source event to availability |
| Recovery objectives | RPO and RTO, and the copy that meets them |
| Erasure | How a data subject is erased, and within what time |
| Evidence | Monitors and tests that prove each guarantee |



<a id="sec_b_6"></a>

## B.6 Engine Standard

<a id="tbl-b-7"></a>



Table B.7: Template for an engine standard

| Field | Content |
|:---|:---|
| Family | Relational, key-value, document, search and vector, time-series, others |
| Supported engines | One or two per family, with hosting default |
| Supported versions | Major versions, upgrade deadline after end of community support |
| Allowed extensions | List with owners and upgrade notes |
| Standard configuration | Backup, monitoring, encryption, network, hardening guide |
| Licence | Licence of each engine and date last checked |
| Exception route | Decision record and review body for engines outside the list |



<a id="sec_b_7"></a>

## B.7 Storage Placement and Lifecycle Rule

<a id="tbl-b-8"></a>



Table B.8: Template for a storage placement and lifecycle rule

| Field | Content |
|:---|:---|
| Data set or prefix | What the rule applies to |
| Kind of storage | Block, file or object, with reason |
| Performance class | Latency, IOPS and throughput required |
| Tier transitions | Hot to warm to cold to archive, by age or access, with evidence from logs |
| Retention and deletion | Period from governance; legal hold handling |
| Retrieval expectations | Expected archive reads, partitioning so that a request reads only what it needs |
| Protection | Versioning, object lock mode and period, replication |



<a id="sec_b_8"></a>

## B.8 Partitioning and Replication Design

<a id="tbl-b-9"></a>



Table B.9: Template for a partitioning and replication design

| Field | Content |
|:---|:---|
| Partition key | Attribute, cardinality, expected hot keys and remedy |
| Partition size bound | Time bucket or limit |
| Secondary indexes | Local or global, with lag accepted |
| Replication | Mode (synchronous, asynchronous, consensus), number and placement of replicas |
| Failover | Automatic or manual, fencing, last test date |
| Regions | Pattern (active-passive, home regions, multi-writer), residency limits |
| Conflict rule | Last writer wins, version check, merge or single writer |



<a id="sec_b_9"></a>

## B.9 Metric Definition

<a id="tbl-b-10"></a>



Table B.10: Template for a metric definition

| Field           | Content                                                  |
|:----------------|:---------------------------------------------------------|
| Name            | Business name, such as net sales                         |
| Definition      | Formula in words, inclusions and exclusions              |
| Grain and time  | Level of detail and the date that counts                 |
| Source          | Data set and columns, through the semantic layer         |
| Owner           | Business owner who approves changes                      |
| Test            | Reconciliation with a trusted figure, such as the ledger |
| Related metrics | Metrics with similar names and how they differ           |



<a id="sec_b_10"></a>

## B.10 Data Product Specification

<a id="tbl-b-11"></a>



Table B.11: Template for a data product specification

| Field                 | Content                                           |
|:----------------------|:--------------------------------------------------|
| Product and owner     | Name, domain, product owner                       |
| Purpose and consumers | Questions it answers, known consumers             |
| Interfaces            | Tables, views, events or interfaces, with schemas |
| Service levels        | Freshness, completeness, availability             |
| Quality checks        | Checks that run before publication                |
| Classes and access    | Data classes, access rules, sharing agreements    |
| Change policy         | Versioning and notice for breaking changes        |



<a id="sec_b_11"></a>

## B.11 Key Hierarchy Design

<a id="tbl-b-12"></a>



Table B.12: Template for a key hierarchy design

| Field | Content |
|:---|:---|
| Scope | Platform, domain or data set covered |
| Key levels | Root, key encryption keys, data keys; where each lives |
| Holder | Provider-managed, customer-managed, hardware module, external |
| Access | Who may use, administer and destroy each key |
| Rotation | Period and procedure per level |
| Escrow and recovery | How keys are generated and imported (or replicated) so that originals are escrowed; where, including regional keys; test date |
| Crypto-shredding | Which keys are destroyed to erase which data |



<a id="sec_b_12"></a>

## B.12 Recovery Design and Restore Test

<a id="tbl-b-13"></a>



Table B.13: Template for a recovery design and restore test record

| Field | Content |
|:---|:---|
| Data set and tier | Name, recovery tier, RPO, RTO |
| Copies | Replicas, snapshots, backups, immutable copies; locations and accounts |
| Consistency | How copies of related stores are restored to a consistent point |
| Restore procedure | Steps, people, dependencies such as keys and identity |
| Throughput and metadata limits | Measured rates, including files per second |
| Last test | Date, scope, measured RPO and RTO, issues found |
| Next test | Date and scenario |



<a id="sec_b_13"></a>

## B.13 Vector Index Record

<a id="tbl-b-14"></a>



Table B.14: Template for a vector index record

| Field | Content |
|:---|:---|
| Collection and owner | Name, purpose, owning team |
| Embedding model | Name, version, dimensions, distance measure, preprocessing |
| Index | Algorithm, parameters, quantization, rescoring |
| Recall target and last measure | Recall at k against exact search; date |
| Filters | Permission, status and business filters, and how they are applied |
| Sources and rebuild | Source locations, pipeline, measured rebuild time and cost |
| Deletion | How deleted or superseded content leaves the index, and how fast |



<a id="sec_b_14"></a>

## B.14 Migration and Retirement Plan

<a id="tbl-b-15"></a>



Table B.15: Template for a migration and retirement plan

| Field | Content |
|:---|:---|
| Store or platform | What moves or ends, and why |
| Inventory | Data sets, jobs, readers, all access paths and their logs |
| Usage window | At least a full business cycle; 13 months for financial or regulatory data |
| Target | Where each data set and job goes |
| Verification | Parallel running, counts, checksums, output comparison |
| Notice | Owning departments informed, objection period |
| Archive | What is kept, in which readable format, for how long |
| Decommissioning | Read-only period, access removal, media sanitization record |



<a id="sec_b_15"></a>

## B.15 A Completed Example

The record below is the basket store decision of <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-basket-in-three-stores">Section 6.6</a>, shortened.

<a id="tbl-b-16"></a>



Table B.16: Completed store decision record for baskets

| Field | Content |
|:---|:---|
| Title and date | Store for baskets; approved in the first year of the order platform |
| Context | 1.2 M active baskets at peak; read and write by key; expiry 30 days; no lost items |
| Candidates | Key-value with persistence; document database; wide-column store |
| Criteria | Fit 30 %, latency 30 %, operations 15 %, cost 15 %, recovery 5 %, exit 5 % |
| Evidence | Read 2 ms and write 3 ms at the 99th percentile; memory 54 % at peak |
| Decision | Key-value store, persistence every second, no eviction, two zones; changes as events |
| Consequences | At most one second of changes lost on crash; analytics from events |
| Exit | Baskets are temporary; a new store can start empty after a cut-over date |
| Review trigger | Concurrent writers per basket, or more than 5 M active baskets |
| Later change | Item-level atomic operations and version checks after the reappearing items |

---

← [Appendix A — Worked Data Architecture Cases on the Reference Scenario](appendix-a-worked-data-architecture-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
