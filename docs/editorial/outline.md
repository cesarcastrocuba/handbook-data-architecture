# Outline — *Data Architecture Handbook*

| Field | Value |
| --- | --- |
| Status | **Proposed** — Gate 2 |
| Version | 0.1 |
| Date | 2026-12-26 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.2.0` |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway*. It ends with a *Worked Example*, a
*Chapter Review* (key takeaways and review questions) and *Further Reading*; the last two are not repeated
below. EA, SA and SW are the *Enterprise*, *Solutions* and *Software Architecture Handbooks*; SEC, SSD and
DIR the *Security Architecture*, *Secure Software Delivery* and *Detection and Incident Response Handbooks*;
AIG, AIS and AIE the three AI books; DG and DE the other two data books. A ⚠ marks a topic with a
counterpart in a published book: this book treats it in more depth and links to it.

Sources are gathered per chapter. Each one is opened and checked before a chapter cites it, and a source
that cannot be confirmed is dropped.

## Front matter

- **Document Control**
- **Introduction**: purpose, scope, the four trilogies, audience, how to use this handbook, conventions, reference scenario
- **The Data Architect Role**: responsibilities, work with other roles, competencies and career paths, anti-patterns

## Part I — Foundations

*What does data architecture decide, and on which ground?*

### Chapter 1 — Data Architecture Foundations ⚠ SA 9.1

1.1 What Data Architecture Decides · 1.2 Operational, Analytical, Real-Time and AI Workloads · 1.3 Quality Attributes
of Data Systems · 1.4 Views and Documentation · 1.5 The Data Architect's Decisions · 1.6 Worked Example —
Mapping the Retailer's Data Estate

### Chapter 2 — Data Modeling ⚠ SA 9.2, EA 10.1

2.1 Conceptual, Logical and Physical Models · 2.2 Relational Modeling and Normalization · 2.3 Dimensional
Modeling · 2.4 Data Vault and Other Integration Models · 2.5 Modeling for Documents, Keys and Graphs · 2.6
Worked Example — Three Models of an Order

### Chapter 3 — Choosing Data Stores ⚠ SW 10.1

3.1 Access Patterns First · 3.2 The Families of Databases · 3.3 Polyglot Persistence and Its Cost · 3.4
Managed, Self-Hosted and Serverless · 3.5 A Decision Method · 3.6 Worked Example — Choosing Stores for the
New Order Platform

### Chapter 4 — Storage Architecture ⚠ SA 9.2.2

4.1 Block, File and Object Storage · 4.2 Performance: Latency, Throughput and IOPS · 4.3 Storage Tiers and
Lifecycle Rules · 4.4 Distributed File Systems and HDFS · 4.5 Storage for Containers and Virtual Machines ·
4.6 Worked Example — Placing Two Petabytes

## Part II — Database Families

*Which kind of database for which job?*

### Chapter 5 — Relational and Distributed SQL Databases ⚠ SW 10.3

5.1 Inside a Relational Engine · 5.2 Indexes and Query Plans · 5.3 Scaling Relational Databases · 5.4
Distributed SQL and NewSQL · 5.5 Choosing a Relational Engine · 5.6 Worked Example — Scaling the Order
Database

### Chapter 6 — Key-Value, Document and Wide-Column Stores ⚠ SW 10.1

6.1 Key-Value Stores · 6.2 Document Databases · 6.3 Wide-Column Stores · 6.4 Modeling per Query · 6.5
Tunable Consistency · 6.6 Worked Example — A Shopping Basket in Three Stores

### Chapter 7 — Graph, Object and Multi-Model Databases ⚠ SA 9.2

7.1 Property Graphs and RDF · 7.2 Graph Queries and Use Cases · 7.3 Object-Oriented Databases · 7.4
Multi-Model Databases · 7.5 When a Graph Is Worth It · 7.6 Worked Example — Product Compatibility as a Graph

### Chapter 8 — Time-Series, Search, Ledger and In-Memory Stores ⚠ SW 10.6

8.1 Time-Series Databases · 8.2 Search Engines and Inverted Indexes · 8.3 Ledger and Immutable Databases ·
8.4 Spatial Data · 8.5 In-Memory Databases and Caches · 8.6 Worked Example — Sensor Data from Four Thousand
Fridges

### Chapter 9 — Vector Databases and Indexes ⚠ AIS 6.2

9.1 Vectors and Similarity · 9.2 Index Algorithms · 9.3 Dedicated, Integrated and Library Vector Stores ·
9.4 Hybrid Search and Filters · 9.5 Vector Indexes at Scale · 9.6 Worked Example — Choosing a Vector Store

### Chapter 10 — Distributed Data Systems ⚠ SA 9.4

10.1 Replication · 10.2 Partitioning and Sharding · 10.3 Consistency Models and Consensus · 10.4 Distributed
Transactions and Sagas · 10.5 Multi-Region Data · 10.6 Worked Example — Stock across Two Regions

## Part III — Analytics and Big Data

*How is data integrated, stored and served for analysis at scale?*

### Chapter 11 — Data Warehouses ⚠ EA 10.7

11.1 Warehouse Architecture · 11.2 Columnar Storage and Massively Parallel Processing · 11.3 Cloud
Warehouses · 11.4 Semantic Layers · 11.5 Workload Management · 11.6 Worked Example — Retiring the
On-Premises Warehouse

### Chapter 12 — Data Lakes and the Hadoop Ecosystem ⚠ SA 9.2.6

12.1 The Data Lake Idea · 12.2 The Hadoop Ecosystem · 12.3 Zones and Organization · 12.4 Lakes that Became
Swamps · 12.5 Leaving Hadoop · 12.6 Worked Example — Draining a Swamp

### Chapter 13 — Lakehouse and Open Table Formats ⚠ SA 9.2.6

13.1 Lakehouse Architecture · 13.2 Open Table Formats · 13.3 Catalogs for Open Tables · 13.4 Engines over
Open Data · 13.5 Lakehouse or Warehouse · 13.6 Worked Example — One Lakehouse for Three Divisions

### Chapter 14 — Data Integration and Streaming ⚠ SA 8, SW 14

14.1 Batch Integration and ELT · 14.2 Change Data Capture · 14.3 Event Streaming Platforms · 14.4 Stream
Processing Architecture · 14.5 Virtualization and Federation · 14.6 Worked Example — Stock Events in Sixty
Seconds

### Chapter 15 — Data Mesh, Fabric and Data Products ⚠ EA 10.3

15.1 Data Mesh Architecture · 15.2 Data Fabric · 15.3 Data Product Architecture · 15.4 The Self-Serve Data
Platform · 15.5 Sharing and Data Spaces · 15.6 Worked Example — The First Twelve Data Products

## Part IV — Protection and Resilience

*How is data protected, recovered and kept affordable?*

### Chapter 16 — Data Security Architecture ⚠ SEC 14

16.1 Access Control in Data Systems · 16.2 Row, Column and Attribute Security · 16.3 Masking and
Tokenization Services · 16.4 Auditing Data Access · 16.5 Securing the Analytics Platform · 16.6 Worked
Example — Locking Down Customer Columns

### Chapter 17 — Encryption and Key Management for Data ⚠ SEC 15

17.1 Encryption at Rest, Layer by Layer · 17.2 Encryption in Transit inside Data Platforms · 17.3
Customer-Managed Keys and Hardware Security Modules · 17.4 Encryption in Use and Confidential Computing ·
17.5 Crypto-Shredding and Key Rotation · 17.6 Worked Example — Keys for the Lakehouse

### Chapter 18 — Backup, Restore and Disaster Recovery ⚠ SEC 21

18.1 Recovery Objectives and Data Classes · 18.2 Backup Types and Topologies · 18.3 Immutable Backups and
Ransomware · 18.4 Consistent Recovery and Point-in-Time Restore · 18.5 Disaster Recovery Patterns · 18.6
Worked Example — Recovering from Encrypted Storage

### Chapter 19 — Performance, Scale and Cost ⚠ SA 16

19.1 Capacity Planning for Data · 19.2 Caching and Read Scaling · 19.3 Query and Storage Cost · 19.4 Elastic
and Serverless Data · 19.5 Cost Governance for Data Platforms · 19.6 Worked Example — Halving the Query Bill

## Part V — Data for AI and Operation

*How does data serve AI, stay healthy and evolve?*

### Chapter 20 — Data Architecture for AI ⚠ AIS 5

20.1 Feature Stores · 20.2 Training Data Architecture · 20.3 Embedding Pipelines · 20.4 Data Access for
Agents · 20.5 Evaluation and Feedback Data · 20.6 Worked Example — Data for Forecasting and Assistants

### Chapter 21 — Retrieval over Enterprise Storage ⚠ AIS 6

21.1 Indexers over Object and File Storage · 21.2 Managed AI Search Services · 21.3 Permission-Aware
Retrieval · 21.4 Freshness and Change Feeds · 21.5 Knowledge Graphs and Graph-Based Retrieval · 21.6 Worked
Example — Indexing the Procedures Library for an Assistant

### Chapter 22 — Data Operations and Observability ⚠ SA 12

22.1 Data Observability · 22.2 Database Monitoring · 22.3 Incidents in Data Systems · 22.4 Service Levels
for Data · 22.5 Runbooks and Ownership · 22.6 Worked Example — A Silent Late Feed

### Chapter 23 — Evolving Data Architectures ⚠ SA 18

23.1 Database Migration · 23.2 Modernizing from Mainframe and Hadoop · 23.3 Retiring Data Stores · 23.4 Debt
in Data Architecture · 23.5 Emerging Directions · 23.6 Worked Example — Leaving a Twenty-Year-Old Database

## Back matter and appendices

- Conclusions
- Appendix A — Worked Data Architecture Cases on the Reference Scenario, with the canonical facts
- Appendix B — Artifact Schemas: data store decision record, data model, storage placement, recovery design,
  retrieval design
- Appendix C — Reference Models and Viewpoints
- Appendix D — Data Architecture Review Checklist
- Appendix E — Pattern and Anti-Pattern Catalog
- Appendix F — Decision Catalog
- Appendix G — Standards, Frameworks and Regulations
- Appendix H — Glossary of Terms and Acronyms
- References
