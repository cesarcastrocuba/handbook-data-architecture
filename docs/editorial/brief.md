# Editorial brief — *Data Architecture Handbook*

| Field | Value |
| --- | --- |
| Status | **Proposed** — Gate 1 |
| Version | 0.1 |
| Date | 2026-12-26 |
| Repository | `handbook-data-architecture` |
| Catalog slug | `data-architecture-handbook` |
| Cross-book key | `DA` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

The owner asked on 2026-12-26 for a data trilogy in three levels, created its repositories and asked for a
first edition to be written and published. Merging the pull request that adds this brief and its outline
approves both (Gates 1 and 2). It approves no chapter text.

## 2. Purpose

This is the second book of a data trilogy that follows the architecture, security and AI trilogies. Its
subtitle is *Stores, Platforms and Resilience*. Chapter 9 of the *Solutions Architecture Handbook* gives
data one chapter: principles, modeling, stores and flows, trusted data and distributed data fundamentals.
That is enough to place data in one solution, not to choose among the many kinds of database, storage and
analytics platform, or to design for recovery. This book does: every family of database from relational to
vector, storage, warehouses, lakes and Hadoop, lakehouses, streaming, protection, backup and disaster
recovery, and data for AI.

The *Data Governance Handbook* (key `DG`) sets the policies, classes, retention and recovery objectives. The
*Data Engineering Handbook* (key `DE`) builds the pipelines and code. This book designs the stores,
platforms and flows between them.

The trilogy has one book per level: enterprise, solution and software. This one works at the solution level,
beside the *Solutions Architecture Handbook*. The level orders the trilogy; it is not part of the title.

## 3. Reader and reader promise

**Primary readers:**

- data architects and solution architects who design data-heavy systems;
- database, storage and platform engineers;
- analytics, data platform and machine learning platform leads;
- technical leads who choose databases and storage;
- security, resilience and operations staff who review data systems.

Readers know the basics of software delivery and have worked with a database. No vendor, cloud provider or
industry is assumed.

**After reading, the reader can:**

1. model data and choose stores from access patterns, among all families of databases;
2. design storage, distributed data, warehouses, lakes, lakehouses and streaming;
3. design data security, encryption and key management for data platforms;
4. design backup, restore and disaster recovery that meet recovery objectives;
5. design data and retrieval architectures for machine learning and assistants;
6. operate, migrate and retire data stores and platforms.

**Reader promise.** *This book teaches how to design the data stores and platforms of a system or an
enterprise so that data is fast, correct, protected, recoverable and affordable.*

## 4. Scope

**In scope:**

- Foundations: Data Architecture Foundations, Data Modeling, Choosing Data Stores, Storage Architecture;
- Database Families: Relational and Distributed SQL Databases, Key-Value, Document and Wide-Column Stores,
  Graph, Object and Multi-Model Databases, Time-Series, Search, Ledger and In-Memory Stores, Vector
  Databases and Indexes, Distributed Data Systems;
- Analytics and Big Data: Data Warehouses, Data Lakes and the Hadoop Ecosystem, Lakehouse and Open Table
  Formats, Data Integration and Streaming, Data Mesh, Fabric and Data Products;
- Protection and Resilience: Data Security Architecture, Encryption and Key Management for Data, Backup,
  Restore and Disaster Recovery, Performance, Scale and Cost;
- Data for AI and Operation: Data Architecture for AI, Retrieval over Enterprise Storage, Data Operations
  and Observability, Evolving Data Architectures.

**Out of scope** (linked where another book covers it):

- data policy, privacy governance, retention schedules and regulation — *Data Governance Handbook*;
- pipeline code, tests, contracts and data products in code — *Data Engineering Handbook*;
- security controls in depth — *Security Architecture Handbook*;
- the design of a whole AI system — *AI Systems Architecture Handbook*;
- administration manuals for a specific database or product.

## 5. Editorial stance

- **Vendor-neutral.** The teaching text names categories, criteria and standards. Products appear only in
  dated *Market examples* tables at the end of a unit: alphabetical, at least three vendors plus open source
  where it exists, no scores, prices or rankings, each name cited in the references.
- **Durable first.** Each chapter teaches the decision before the current technique, and dates every fact
  that will age: standards, regulation, products and study results.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision trade-off.
- **Deeper, not repeated.** A topic that a published book covers is treated here in more depth and linked.
- **Evidence over assertion.** No invented sources, measurements or validation claims.
- **Readable.** Sentences of 25 words at most and chapters of similar length.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices A–H and references. The full outline is in
[`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Foundations | 1–4 | What does data architecture decide, and on which ground? |
| II — Database Families | 5–10 | Which kind of database for which job? |
| III — Analytics and Big Data | 11–15 | How is data integrated, stored and served for analysis at scale? |
| IV — Protection and Resilience | 16–19 | How is data protected, recovered and kept affordable? |
| V — Data for AI and Operation | 20–23 | How does data serve AI, stay healthy and evolve? |

The first edition is planned to the level of the nine published books.

| Measure | Target for this book |
| --- | --- |
| Words | 170,000 or more |
| Words per chapter | 6,500 to 8,000 |
| Figures | 125 or more |
| Tables | 190 or more, at most five columns |
| Callouts | 300 or more |
| References | 160 or more |

Each chapter has five content sections of four to six units, a worked example, a chapter review and
further reading. Every unit follows *Definition · Purpose · What it includes · Why it is needed*. Every
section closes with an *Example* on the reference scenario, a *Common Pitfall* and a *Decision &
Trade-off*. Every section has at least one figure.

## 7. Reference scenario

The fictitious **mid-size omnichannel retailer** of the other trilogies, unnamed in the books: about 180
stores, 7,200 employees, 150 applications, 7.2 million customer accounts, a web shop, an app and a
marketplace. The data facts already published (EA 10, SEC 14 to 16 and 21, AIG 17, AIS 5 and 6) are
inherited. New facts are fixed in a canonical table in Appendix A.

## 8. Owner decisions

| Date | Decision | Evidence |
| --- | --- | --- |
| 2026-12-26 | A data trilogy in three levels, with storage, retention, recovery, encryption, obfuscation, every family of database, lakes and Hadoop, product tables and AI topics | Owner's message in the project thread |
| 2026-12-26 | Public repositories, created by the owner; write and publish a first edition | Owner's messages in the project thread |
