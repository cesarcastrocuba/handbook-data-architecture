← [Document Control](document-control.md) · [Contents](../../README.md) · [The Data Architect Role](data-architect-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for designing where data lives, how it moves and how it survives. Every system keeps data, and the data usually outlives the system. Orders, prices, stock, customers, sensor readings and documents stay for years or decades, while the code around them is rewritten. The choices of store, platform and flow made in the first month decide what the data can do and what it costs. They also decide whether it can be recovered, for the rest of its life.

Those choices have never been more varied. A data architect now chooses among relational and distributed SQL engines, key-value, document, wide-column, graph, object, time-series, search, ledger and vector stores. Storage comes as blocks, files and objects in tiers. Analytics runs on warehouses, lakes, lakehouses and streams. Protection means access control, encryption and keys. Recovery means backups, immutable copies and disaster recovery across regions. And assistants now read the enterprise’s files, which turns storage into a source of answers. This book gives each of these decisions a method, a vocabulary and a worked example.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help data architects, solution architects and platform leads:

<div class="rc2-list-group">

1.  Model data and choose stores from access patterns, among all families of databases.
2.  Design storage, distributed data, warehouses, lakes, lakehouses and streaming.
3.  Design data security, encryption and key management for data platforms.
4.  Design backup, restore and disaster recovery that meet stated recovery objectives.
5.  Design data and retrieval architectures for machine learning and assistants.
6.  Operate, migrate and retire data stores and platforms.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Data modeling at conceptual, logical and physical levels. Every family of database, from relational to vector, and the method for choosing among them. Block, file and object storage, tiers and lifecycle rules, distributed file systems and Hadoop. Replication, partitioning, consistency and multi-region data. Warehouses, lakes, lakehouses, open table formats, integration and streaming, data mesh and data products. Data security, encryption, keys, backup, restore and disaster recovery. Performance, scale and cost. Data for AI, retrieval over enterprise storage, operation and the evolution of data estates.

**Out of scope.** Data policy, privacy governance, retention schedules and regulation, which the *Data Governance Handbook* covers. Pipeline code, tests, contracts and data products in code, which the *Data Engineering Handbook* covers. Security controls in depth, which the *Security Architecture Handbook* describes, with [Section 14.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-centric-controls) on data security and [Section 21.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery) on cyber recovery. The design of a whole AI system, which the *AI Systems Architecture Handbook* covers, with [Section 5.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-data-sources-ownership) on its data. Administration manuals for a particular database or product are also excluded, since they age faster than a book.

<a id="B_sec_data_architecture_and_t_77e669787b"></a>

## Data Architecture and the Four Trilogies

This handbook is the second book of the data trilogy. The architecture trilogy decides what an organization builds. The security trilogy protects it. The AI trilogy covers software that contains models or is written with them. The data trilogy follows the same descent from the enterprise through the solution to the code, for the data that all of them depend on.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the data trilogy

|  | Data governance | Data architecture (this book) | Data engineering |
|:---|:---|:---|:---|
| Question | Which rules apply to data, and who answers for it? | Which stores, platforms and flows meet those rules? | How are pipelines and data products built and run? |
| Time horizon | Years | Months to years | Days to months |
| Typical artifacts | Policies, classes, retention schedules, recovery objectives | Store decision records, flow views, recovery designs | Pipelines, tests, contracts, runbooks |
| Primary readers | Chief data officers, data owners, privacy and risk | Data and solution architects, platform leads | Data engineers, platform engineers |



The books meet at seams. From the *Data Governance Handbook* come the classes of data, the owners and the retention periods. Governance also sets the rules for obfuscation and encryption, and the recovery objectives per data set. This book turns them into stores, platforms, keys and backup topologies. The *Data Engineering Handbook* builds them in code and tests them. <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#sec_app_c">Appendix C</a> lists the seams.

The data trilogy also goes deeper than the earlier books. The *Solutions Architecture Handbook* gives data one chapter ([Section 9.1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_1)); the *Software Architecture Handbook* covers data inside one system ([Section 10.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-data-models)); the *Enterprise Architecture Handbook* covers the enterprise data landscape ([Section 10.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-model)). This book treats each of their topics in a chapter of its own and links back to them.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are data architects and solution architects who design data-heavy systems. Database, storage and platform engineers use the chapters on families, storage and operation. Analytics and machine learning platform leads use Parts III and V. Security, resilience and operations staff use Part IV.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Data architect | Models, stores, platforms, decisions | The role; Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>–<a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a> |
| Solution architect | Choosing stores for one system | Chapters <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a> and <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>–<a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> |
| Database engineer | Engines, indexes, scaling, migration | Chapters <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>, <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a> and <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> |
| Storage engineer | Kinds, tiers, performance, backup | Chapters <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> and <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| Analytics platform lead | Warehouse, lake, lakehouse, semantic layer | Chapters <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a>–<a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> |
| Machine learning platform lead | Features, vectors, retrieval | Chapters <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a>, <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> and <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |
| Security architect | Access, masking, encryption, keys | Chapters <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> and <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| Resilience and operations lead | Recovery, observability, incidents | Chapters <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> and <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> |
| Finance partner of the platform | Cost of storage and compute | Chapters <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> and <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a> |
| Technical lead of a product team | Data for one product, done right | Chapters <a href="../chapters/ch02-data-modeling.md#sec-data-modeling">2</a>, <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a> and <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> |



Readers should have worked with at least one database and know the basics of software delivery. No vendor, cloud provider or industry is assumed. Special terms are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Foundations | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>–<a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> | What does data architecture decide, and on which ground? |
| II — Database Families | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>–<a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> | Which kind of database for which job? |
| III — Analytics and Big Data | <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a>–<a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> | How is data integrated, stored and served for analysis at scale? |
| IV — Protection and Resilience | <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a>–<a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a> | How is data protected, recovered and kept affordable? |
| V — Data for AI and Operation | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a>–<a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> | How does data serve AI, stay healthy and evolve? |



- **The Data Architect Role** describes what the role decides and with whom.
- **Part I (Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>–<a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a>)** covers foundations, data modeling, the method for choosing stores and storage architecture.
- **Part II (Chapters <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>–<a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a>)** covers relational and distributed SQL databases; key-value, document and wide-column stores; graph, object and multi-model databases; time-series, search, ledger and in-memory stores; vector databases; and distributed data systems.
- **Part III (Chapters <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a>–<a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a>)** covers warehouses, lakes and Hadoop, lakehouses and open table formats, integration and streaming, and data mesh, fabric and data products.
- **Part IV (Chapters <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a>–<a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a>)** covers data security, encryption and keys, backup, restore and disaster recovery, and performance, scale and cost.
- **Part V (Chapters <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a>–<a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a>)** covers data for AI, retrieval over enterprise storage, data operations and the evolution of data architectures.
- **Conclusions** draw the principles together. **Appendices <a href="../appendices/appendix-a-worked-data-architecture-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a>** provide the worked cases with the canonical facts, artifact templates, reference models and a review checklist. **Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a>** provide patterns and anti-patterns, a decision catalog, the standards cited and the glossary. **References** list the sources.

Every chapter follows the same anatomy. It opens with when to use it and a key takeaway. Its sections are made of units that say what a concept is, what it is for, what it includes and why it is needed. Each section adds an example, a common pitfall and a decision table. A worked example with a failure, a review checklist, a chapter review and further reading close the chapter.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows follow the reading sequence of the handbook.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Explain what data architecture decides | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> |
| Model an order, a product or a customer | <a href="../chapters/ch02-data-modeling.md#sec-data-modeling">Chapter 2</a> |
| Choose a database for a new system | <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a> |
| Place data on the right storage and tier | <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a> |
| Make a slow relational database fast | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">Chapter 5</a> |
| Model data for a key-value or document store | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">Chapter 6</a> |
| Judge whether a graph is worth it | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">Chapter 7</a> |
| Store sensor data, search text or prove records | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">Chapter 8</a> |
| Choose where to keep vectors | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a> |
| Keep data correct across nodes and regions | <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> |
| Modernize a warehouse | <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">Chapter 11</a> |
| Leave Hadoop or recover a lake | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a> |
| Design a lakehouse on open tables | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> |
| Move data in batches, changes or events | <a href="../chapters/ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> |
| Organize data products and sharing | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> |
| Restrict who sees which columns and rows | <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">Chapter 16</a> |
| Design encryption and keys for a data platform | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a> |
| Recover from loss, mistakes or ransomware | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a> |
| Reduce the cost of storage and queries | <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> |
| Feed models and agents with data | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a> |
| Index the enterprise’s files for an assistant | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a> |
| Notice when data is late or wrong | <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">Chapter 22</a> |
| Migrate or retire an old database | <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">Chapter 23</a> |
| Review a store, a platform or a design | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Store, engine, platform and product.** A store keeps data for one system or a few. A platform is a shared set of stores and services for many teams. An engine is the software that stores and queries data. A product is how an engine is offered, as software, as a managed service or both.

**Figures.** Boxes are components, data sets or steps. Solid arrows show the main flow of data or control. Dashed arrows show a secondary path: in worked examples, the failure path; elsewhere, an occasional or optional flow named by its label. Dotted lines link parts that exchange no data, such as a witness that only votes. The blue box marks the subject of the figure or the chosen design. Figures are sized so that their text prints at 8 points or more.

**Terms.** In this book, a store is a data store: a database, an index or a storage location. The retailer’s sites are called stores in the scenario and shops where the two meanings could be confused.

**Numbers.** All figures of the reference scenario are illustrative. Performance figures depend on hardware, data and configuration and must be measured again in each case. Orders of magnitude, such as the latency of storage media, are given as orientation.

**Products.** The teaching text stays neutral and names categories, criteria and standards. Products appear only in tables captioned “Market examples of … (December 2026)”, alphabetically, with at least three vendors and open-source software where it exists. They are examples, not recommendations, and each is listed in the References. Licences and offers change, so the provider’s current documentation always decides.

**Cross-references.** References such as “<a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-document-databases">Section 6.2</a>” point within this handbook. References to books of the other trilogies name the book and link to the exact section in its published edition. References to the sibling data books name the book, the chapter and its title; they become keyed links ({DG:n}, {DA:n}, {DE:n}) once all three books are listed in the library.

**Sources.** Each chapter lists its further reading. The References bring all sources together.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All handbooks of the four trilogies use the same organization. It is a fictitious, mid-size omnichannel retailer, described in the *Enterprise Architecture Handbook*. For this book, the following assumptions matter:

- The retailer sells through about 180 own stores, 40 stores of an acquired chain and 62 franchise stores. It also sells through a web shop, a mobile app and a marketplace, in nine countries of Europe. It has about 7.2 million customer accounts and runs about 150 applications.
- Its data estate holds about 2.1 petabytes: the analytical platforms with their copies, staging areas and sandboxes 0.9, backups and the recovery vault 0.7, file shares and collaboration 0.3, databases 0.2. About 310 database instances run on nine families of engines. The storage bill was about 1.9 million euros a year before the review in <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a>.
- The platform direction, set by the chief data officer, is one cloud lakehouse and one reporting tool. The on-premises warehouse and a Hadoop cluster of the online division are retired in Part
  3.  
- Card data is tokenized at the payment provider. A cyber recovery vault, described in the *Security Architecture Handbook*, holds immutable copies of the most important data sets.
- A store knowledge assistant answers staff questions over about 38,000 procedure documents. The *AI Systems Architecture Handbook* describes the system around it; this book covers its stores and indexes.

Each chapter develops one step in this environment and shows at least one failure. The failures are not decoration. Most of the rules in this book were derived from one. <a href="../appendices/appendix-a-worked-data-architecture-cases.md#sec_app_a">Appendix A</a> assembles the examples into cases and lists the canonical facts.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Data Architect Role](data-architect-role.md) →
