← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Data Architecture Artifact Templates](appendix-b-artifact-templates.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Data Architecture Cases on the Reference Scenario

The chapters develop the data architecture of the reference retailer one concern at a time. This appendix assembles those steps into cases that cross chapters. A.1 describes the organization and its data estate. A.2 follows the new order platform, A.3 the analytical platform and A.4 the protection and recovery of data. A.5 follows data for AI, and A.6 operations and the retirement of old stores. A.7 brings the failures together, since they carry most of the lessons. <a href="#sec_a_8">A.8</a> lists the canonical facts, and A.9 is an index of cases by chapter.

All figures are illustrative. They describe a fictitious company and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the companion trilogies. It sells through about 180 own stores, 40 stores of an acquired chain and 62 franchise stores. It also sells through a web shop, a mobile app and a marketplace, in nine countries of Europe. It has about 7.2 million customer accounts and runs about 150 applications.

**The data estate.** The estate holds about 2.1 petabytes. About 310 database instances run on nine families of engines. The storage bill was about 1.9 million euros a year before the review in <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a>. Three divisions had built three analytical platforms: an on-premises warehouse, a Hadoop cluster of the online division and the cloud warehouse of the marketplace business.

<a id="tbl-a-1"></a>



Table A.1: Teams in the cases

| Team | Responsible for | Appears above all in |
|:---|:---|:---|
| Data architecture | Estate map, store choices, standards, decision records | Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>–<a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a> and <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> |
| Database engineering | Engines, indexes, scaling, migration | Chapters <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>–<a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a>, <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> and <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> |
| Storage and backup | Storage kinds, tiers, backup, recovery vault | Chapters <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> and <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| Data platform | Lakehouse, catalog, pipelines, self-serve services | Chapters <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a>–<a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> and <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a> |
| Security | Access, masking, keys, audit | Chapters <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> and <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| Machine learning platform | Features, embeddings, retrieval | Chapters <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a>, <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> and <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |
| Domain owners | Data products, definitions, guarantees | Chapters <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> and <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> |



**Governance and engineering.** The *Data Governance Handbook* sets the classes, owners, retention periods and recovery objectives that this book designs for. The *Data Engineering Handbook* builds the pipelines, tests and drills on the platforms designed here. Where a case uses a figure from those books, the figure is the same.

<a id="sec_a_2"></a>

## A.2 The New Order Platform

**Starting point.** The retailer received about 38,000 online orders a day, with peaks of about five times as many on Black Friday. The order database started at about 2 terabytes and peaked at about 3,100 transactions per second in its first year, reads included. <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> mapped the estate and found 37 database instances with no owner and 10 copies of customer data; an eleventh, a nightly file export to a partner, came to light later.

**Modeling.** <a href="../chapters/ch02-data-modeling.md#sec-data-modeling">Chapter 2</a> drew three models of an order: a relational model for the system of record, a star schema for analysis and a denormalized history table for the customer’s order history. Marketplace orders, added with a commission field, were counted at full sale value in the star and inflated marketplace revenue by 6 %. The lesson was that every model needs a stated meaning for each measure, owned by the business.

**Choosing stores.** <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a> chose four stores for the new platform from the access patterns: relational for orders, key-value for baskets, a search engine for order search and the catalogue and an event stream between them. On the first Black Friday, a bulk update of 2.1 million old orders filled the search engine’s change flow. Search lagged by 14 minutes.

**Scaling and distribution.** <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">Chapter 5</a> scaled the order database with a larger server, read replicas, pooling and partitions by month. Replicas lagged by up to 40 seconds at peak, and customers did not see their new orders. About 1,650 duplicate orders followed. For 60 seconds after an order, the customer’s history now reads from the primary. <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">Chapter 6</a> built the basket for about 1.2 million active baskets on the peak day, with expiry after 30 days. Concurrent writes from two devices lost updates until writes became atomic item operations with versions. <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> placed available stock in two cloud regions with about 3,000 updates per second at peak. An 11-minute isolation of one region led to 187 oversold orders when offline till sales arrived late.

**Integration.** <a href="../chapters/ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> fed stock events from about 220 stores into the lakehouse and the web shop. The end-to-end delay reached 41 seconds at the 95th percentile, against a target of 60 seconds. A stopped connector let the order database’s log grow until the disk reached 92 %.

**Outcome.** The platform met its peak-day objectives in its second year. Each of the four stores had an owner, a decision record, guarantees and a recovery tier.

<a id="sec_a_3"></a>

## A.3 One Analytical Platform

**Warehouse.** <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">Chapter 11</a> retired the on-premises warehouse of 48 terabytes in 14 months. Of about 1,900 reports, about 640 had been used in six months. An annual VAT report that had not run in the observation window was missed and rebuilt in haste.

**Hadoop.** <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a> drained the online division’s cluster of 370 terabytes. About 150 terabytes moved to the lakehouse, about 70 terabytes were archived and the rest was deleted. A data set fed by a partner’s weekly push and read through a gateway, whose service-account reads the usage analysis filtered out, was classified as unused; the freeze broke the pricing team’s weekly analysis.

**Lakehouse.** <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> merged three platforms into one lakehouse on object storage, with one open table format, one catalog and three kinds of engine. About 4,600 tables were reviewed, about 2,400 kept and migrated in about 11 months. A streaming table reached about 1.8 million small files, and its queries slowed twenty times until compaction ran on a schedule.

**Data products.** <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> designed the first twelve data products in four domains: Commerce, Merchandising, Supply Chain and Finance. Nine were live by year two. Two products used different definitions of net sales and disagreed by about 2 %.

**Cost.** <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> cut the analytics compute bill of about 1.1 million euros a year by about 46 % in a year. One dashboard that refreshed every minute had caused about 14 % of the bill.

<a id="sec_a_4"></a>

## A.4 Protecting and Recovering Data

**Storage.** <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">Chapter 4</a> placed two petabytes in tiers: 12 % hot, 30 % warm and 58 % cold or archive. Lifecycle rules saved about 420,000 euros a year. A restore from the archive created 14 terabytes of hot copies for a request that needed 200 gigabytes.

**Access.** <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">Chapter 16</a> put column and row security on a table of about 7.2 million accounts. Readers of clear customer values fell from about 410 people to 38. A scheduled extract under a service account bypassed the policies. Extracts now run as the person who requests them.

**Keys.** <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a> designed one key-encryption key per domain and class, customer-managed, with restricted classes in a key ring backed by hardware security modules. Crypto-shredding per customer was rejected, at 7.2 million keys, and used per data set and backup generation. A replica in the second region used a regional key missing from the escrow inventory. A restore test found it.

**Recovery.** <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a> set four recovery tiers. Tier 1 holds six data sets: orders, available stock, payments, customer data, product and price, and the payroll export, needed within the hour on pay-run days. Its recovery point is five minutes. Its recovery time is one hour after corruption and four hours after the loss of a region. Ransomware encrypted the acquired chain’s head-office file servers: about 9 terabytes in 4.2 million files, outside the vault’s scope. The plan estimated six hours of transfer; the restore took about 31 hours, because metadata operations, not bandwidth, set the pace.

<a id="sec_a_5"></a>

## A.5 Data for AI

**Vectors.** <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a> put about 410,000 passages from about 38,000 procedure documents into the search engine’s vector index, after a relational trial in <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">Chapter 7</a>. Superseded procedures stayed in the index and the assistant quoted an old one. <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a> built its extraction and permission sync: about 36,800 documents indexed. After a pilot incident, documents without a status were no longer indexed.

**Features and training.** <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a> built a feature store with offline and online parts for demand forecasting: about 240,000 variants in about 220 stores, about 53 million weekly series. Promotion features leaked future data because promotions were edited after the fact. Point-in-time joins on record time, the values as known before each forecast, fixed it.

**Retrieval.** <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a> indexed the procedures library from the collaboration suite and file shares, with a change feed and a freshness target of 15 minutes. Permissions came from the 14 shared drives every five minutes. A “temporary” group that gave all staff read access exposed 230 draft HR procedures to the assistant until it was removed.

<a id="sec_a_6"></a>

## A.6 Operations and Evolution

**Specialized stores.** <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">Chapter 7</a> built a compatibility graph of about 1.4 million edges. It kept the warehouse management system’s object database from about 2004 in place. A traversal that followed “replaces” edges recommended a charger that did not fit. <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">Chapter 8</a> stored about 11.5 million temperature readings a day from 4,000 cabinets, with raw data for 30 days and five-minute aggregates for two years. Late readings from a store gateway were treated as history, and an alarm did not fire.

**Observability.** <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">Chapter 22</a> investigated a feed from the 62 franchise shops that arrived 26 hours late without errors. Dashboards showed a 9 % drop in sales, and replenishment over-ordered for two days. Freshness and volume monitors now cover about 60 critical data sets.

**Retirement.** <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">Chapter 23</a> retired the merchandising system’s database, about 20 years old, with about 1,400 stored procedures. About 610 were unused, about 520 moved to services and about 270 into lakehouse transformations. The retirement took about 22 months. A VAT-rate procedure that had last run 26 months earlier, outside a 13-month window, was found in a dry run of a VAT change.

<a id="sec_a_7"></a>

## A.7 The Failures Together

Each worked example includes a failure. Read together, they show a few causes again and again.

<a id="tbl-a-2"></a>



Table A.2: The failures of the worked examples by group

| Group | Chapters | Common cause | Lesson |
|:---|:---|:---|:---|
| Copies nobody saw | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a>, <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> | Data left by a path outside the map | Map flows and jobs, not only stores |
| Time and order | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>, <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a>, <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a>, <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a>, <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> | Data arrived late or out of order, and the design assumed it would not | State and test the guarantees on time |
| Meaning | <a href="../chapters/ch02-data-modeling.md#sec-data-modeling">2</a>, <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a>, <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> | One word had two meanings | Owners define measures and relations once |
| Rare events | <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a>, <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> | A 6-month window missed a yearly report; a 13-month window missed an event-driven procedure | Ask owners and calendars, list rare events and dry-run them |
| Physical limits | <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a>, <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a>, <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a>, <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> | Small files, metadata or bulk updates, not bandwidth | Test with real shapes of data |
| Pipelines that stop quietly | <a href="../chapters/ch14-data-integration-streaming.md#sec-data-integration-streaming">14</a>, <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> | A component stopped without an alarm | Monitor outcomes, not job status |
| Keys and permissions | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a>, <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> | A key or a group outside the inventory | Inventories include regional and temporary items |
| Defaults taken as decisions | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a>, <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a> | Last-write behaviour under concurrency; refresh every minute | Review defaults as decisions |
| Stale content | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> | Old versions stayed searchable | Index status with the content |



<a id="sec_a_8"></a>

## A.8 Canonical Facts

<a id="tbl-a-3"></a>



Table A.3: Canonical facts of the reference scenario in this book

| Fact | Value | Chapters |
|:---|:---|:---|
| Stores | About 180 own, 40 of the acquired chain, 62 franchise | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch14-data-integration-streaming.md#sec-data-integration-streaming">14</a>, <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> |
| Customer accounts | About 7.2 million | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a>, <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| Data estate | About 2.1 petabytes; about 310 database instances on nine engine families | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> |
| Storage bill before review | About 1.9 million euros a year | <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> |
| Online orders | About 38,000 a day; peak about 190,000 | <a href="../chapters/ch02-data-modeling.md#sec-data-modeling">2</a>, <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a> |
| Order database | About 2 terabytes at start, 2.3 after a year; peaks of about 3,100 and then 4,650 transactions per second | <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a>, <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a>, <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| Catalogue | About 85,000 products; about 240,000 variants | <a href="../chapters/ch02-data-modeling.md#sec-data-modeling">2</a>, <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a>, <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a>, <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> |
| Unowned instances and customer copies | 37 instances; 10 copies mapped, 11 in fact | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a> |
| Storage tiers after review | 12 % hot, 30 % warm, 58 % cold or archive; about 420,000 euros a year saved | <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> |
| Active baskets on the peak day | About 1.2 million; expiry 30 days | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a> |
| Compatibility graph | About 1.4 million edges | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> |
| Sensor readings | About 11.5 million a day from 4,000 cabinets | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |
| Procedures library | About 38,000 documents; about 410,000 passages | <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a>, <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |
| Stock updates at peak | About 3,000 per second; 95th percentile delay 41 seconds | <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a>, <a href="../chapters/ch14-data-integration-streaming.md#sec-data-integration-streaming">14</a> |
| Old warehouse | 48 terabytes; about 1,900 reports, about 640 used; retired in 14 months | <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a> |
| Hadoop cluster | 370 terabytes: about 150 moved, about 70 archived, rest deleted | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a> |
| Lakehouse tables | About 4,600 reviewed; about 2,400 kept | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a> |
| Data products | Twelve designed; nine live by year two | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> |
| Readers of clear customer values | About 410 before; 38 after | <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> |
| Tier 1 recovery | Six data sets; recovery point 5 minutes; recovery time 1 hour by failover; 4 hours from backup | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| Backup retention | 35 days daily; monthly vault copies for a year | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a>, <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| Lakehouse | About 0.9 petabytes; about 30 key-encryption keys; about 2,400 table data keys | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a>, <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| AI systems in operation | 47 | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> |
| Ransomware restore | About 9 terabytes, 4.2 million files; about 31 hours against a 6-hour estimate; 3-day RTO met | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| Analytics compute bill | About 1.1 million euros a year; minus about 46 % | <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a> |
| Forecast series | About 53 million weekly series | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> |
| Retrieval freshness | 15 minutes; permissions from 14 shared drives | <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |
| Critical data sets with monitors | About 60 | <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> |
| Merchandising database | About 20 years old; about 1,400 stored procedures; retired in about 22 months | <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> |



<a id="sec_a_9"></a>

## A.9 Index of Cases by Chapter

<a id="tbl-a-4"></a>



Table A.4: Worked examples and failures by chapter

| Chapter | Worked example | Failure |
|:---|:---|:---|
| <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a> | Mapping the data estate | An export file missed by the map kept a customer’s data |
| <a href="../chapters/ch02-data-modeling.md#sec-data-modeling">2</a> | Three models of an order | Full sale value counted as marketplace revenue, 6 % too high |
| <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a> | Choosing stores for the new order platform | A bulk update delayed search by 14 minutes |
| <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> | Placing two petabytes | An archive restore created 14 TB of hot copies |
| <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a> | Scaling the order database | Replica lag hid new orders; about 1,650 duplicates |
| <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a> | A shopping basket in three stores | Concurrent writes lost basket updates |
| <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> | Product compatibility as a graph | A traversal recommended a charger that did not fit |
| <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> | Sensor data from four thousand fridges | Late readings did not raise an alarm |
| <a href="../chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> | Choosing a vector store | Superseded procedures stayed in the index |
| <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> | Stock across two regions | Offline till sales caused 187 oversold orders |
| <a href="../chapters/ch11-data-warehouses.md#sec-data-warehouses">11</a> | Retiring the on-premises warehouse | An annual VAT report was missed |
| <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a> | Draining a swamp | Gateway reads, filtered out as system traffic, hid a used data set |
| <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a> | One lakehouse for three divisions | 1.8 million small files slowed queries |
| <a href="../chapters/ch14-data-integration-streaming.md#sec-data-integration-streaming">14</a> | Stock events in sixty seconds | A stopped connector filled the database disk to 92 % |
| <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> | The first twelve data products | Two definitions of net sales differed by about 2 % |
| <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> | Locking down customer columns | A service-account extract bypassed column security |
| <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> | Keys for the lakehouse | A regional key was missing from the escrow inventory |
| <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> | Recovering from encrypted storage | A restore took 31 hours, not the 6 estimated; the RTO held |
| <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a> | Halving the query bill | A dashboard refreshing every minute cost 14 % of the bill |
| <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> | Data for forecasting and assistants | Promotion features leaked future data |
| <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> | Indexing the procedures library | A temporary group exposed draft HR procedures |
| <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> | A silent late feed | A feed arrived 26 hours late without errors |
| <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> | Leaving a twenty-year-old database | A VAT-rate procedure was found only in a dry run |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Data Architecture Artifact Templates](appendix-b-artifact-templates.md) →
