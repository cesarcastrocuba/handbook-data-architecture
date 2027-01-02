← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →

<a id="sec_app_g"></a>

# Appendix G — Standards and Specifications

This appendix lists the standards, specifications and laws that the chapters use, with what each one governs and where it appears. Versions are those current in December 2026. A standard is cited for what it defines; this book does not restate its text. The References give full citations.

**How to use it.** A requirement of the form “the store must comply with X” is incomplete until it names the version and the part. Ask which clause matters for the decision at hand. Most standards here define vocabulary and interfaces, not designs.

<a id="sec_g_1"></a>

## G.1 Query Languages and Data Models

<a id="tbl-g-1"></a>



Table G.1: Query languages and data models

| Standard | What it governs | Chapters |
|:---|:---|:---|
| <span data-source="iso-iec-9075">ISO/IEC 9075:2023</span> (SQL) | The SQL language, including JSON support | <a href="../chapters/ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">5</a> |
| ISO/IEC 9075-16:2023 (<span data-source="iso-iec-9075-16">SQL/PGQ</span>) | Property graph queries inside SQL | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> |
| ISO/IEC 39075:2024 (<span data-source="iso-iec-39075">GQL</span>) | A standalone language for property graphs | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> |
| W3C RDF 1.1, <span data-source="w3c-rdf-sparql-shacl">SPARQL 1.1</span>, SHACL | Graph data as triples, its query language and its shapes | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> |
| <span data-source="cattell-2000-object-data-standard">ODMG 3.0</span> | The object database standard, now historical | <a href="../chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">7</a> |
| <span data-source="ogc-simple-features">OGC Simple Feature Access</span> (ISO 19125) | Geometry types and spatial operations | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a> |
| <span data-source="json-schema-2020-json-schema-specification">JSON Schema</span>, draft 2020-12 | Validation of JSON documents | <a href="../chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">6</a> |
| <span data-source="rfc-9562">RFC 9562</span> | Universally unique identifiers, including time-ordered UUIDs | <a href="../chapters/ch02-data-modeling.md#sec-data-modeling">2</a> |



<a id="sec_g_2"></a>

## G.2 Formats, Tables and Interfaces

<a id="tbl-g-2"></a>



Table G.2: Formats, tables and interfaces

| Standard | What it governs | Chapters |
|:---|:---|:---|
| <span data-source="parquet-format-spec">Apache Parquet format</span> | Columnar file layout, encodings and statistics | <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a>, <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a>, <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a>, <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> |
| <span data-source="avro-spec">Apache Avro specification</span> | Row-oriented records with schemas | <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a> |
| <span data-source="iceberg-table-spec">Apache Iceberg table spec</span> and REST catalog | Table G.2, snapshots and catalog interface | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a> |
| <span data-source="delta-transaction-log-protocol">Delta Lake protocol</span> | Transaction log and table features | <a href="../chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">13</a> |
| <span data-source="bitol-odcs-odps">Open Data Contract Standard</span> (Bitol) | Contracts between producers and consumers | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> |
| <span data-source="openlineage-specification">OpenLineage</span> | Lineage events from jobs and engines | <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> |
| <span data-source="opentelemetry-specification">OpenTelemetry</span> | Traces, metrics and logs from systems | <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> |
| <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> | How agents discover and call tools and data | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> |
| <span data-source="siard">SIARD</span> (eCH-0165) | Archiving relational databases independent of an engine | <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> |
| <span data-source="focus-specification">FOCUS</span> (FinOps Foundation) | A common format for cloud cost and usage data | <a href="../chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost">19</a> |



<a id="sec_g_3"></a>

## G.3 Security, Cryptography and Storage

<a id="tbl-g-3"></a>



Table G.3: Security, cryptography and storage

| Standard | What it governs | Chapters |
|:---|:---|:---|
| <span data-source="iso-iec-27040">ISO/IEC 27040:2024</span> | Security of storage, including sanitization | <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a> |
| <span data-source="nist-ir-8547">NIST IR 8547</span> (initial public draft) | Transition to post-quantum cryptography standards: deprecation after 2030, disallowance after 2035 | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| <span data-source="nist-sp-800-88r2">NIST SP 800-88</span> Rev. 2 | Media sanitization | <a href="../chapters/ch04-storage-architecture.md#sec-storage-architecture">4</a>, <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| <span data-source="nist-sp-800-57p1">NIST SP 800-57 Part 1</span> Rev. 5 | Key management: key types, lifetimes and states | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| <span data-source="nist-sp-800-162">NIST SP 800-162</span> | Attribute-based access control | <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> |
| <span data-source="nist-sp-800-188">NIST SP 800-188</span> and ISO/IEC 20889:2018 | De-identification of data sets and its terms | <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> |
| <span data-source="fips-140-3">FIPS 140-3</span> | Security requirements for cryptographic modules | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| <span data-source="fips-203">FIPS 203</span> | Module-lattice key encapsulation, a post-quantum standard | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a>, <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> |
| <span data-source="fips-204">FIPS 204</span> and <span data-source="fips-205">FIPS 205</span> | Post-quantum digital signatures | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| OASIS <span data-source="kmip-2-1">KMIP</span> 2.1 | Interface between clients and key managers | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| <span data-source="rfc-8446">RFC 8446</span> (TLS 1.3) | Encryption in transit | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> |
| <span data-source="pci-dss-4-0-1">PCI DSS</span> v4.0.1 | Protection of payment card data | <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a> |



<a id="sec_g_4"></a>

## G.4 Resilience and Continuity

<a id="tbl-g-4"></a>



Table G.4: Resilience and continuity

| Standard | What it governs | Chapters |
|:---|:---|:---|
| <span data-source="iso-22301">ISO 22301:2019</span> | Business continuity management systems | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| <span data-source="nist-sp-800-34r1">NIST SP 800-34 Rev. 1</span> | Contingency planning, including recovery objectives | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| <span data-source="nist-ir-8374r1">NIST IR 8374 Rev. 1</span> | Ransomware risk management (CSF 2.0 profile) | <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |



<a id="sec_g_5"></a>

## G.5 European Laws

<a id="tbl-g-5"></a>



Table G.5: European laws

| Law | What it governs | Chapters |
|:---|:---|:---|
| <span data-source="eu-regulation-2016-679">Regulation (EU) 2016/679</span> (GDPR) | Personal data: lawful use, rights, transfers; security of processing, Article 32(1)(a) encryption and (c) timely restore | <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a>, <a href="../chapters/ch16-data-security-architecture.md#sec-data-security-architecture">16</a>, <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a>, <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a>, <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a>, <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> |
| <span data-source="eu-directive-2022-2555">Directive (EU) 2022/2555</span> (NIS2), Article 21(2)(c) and (h) | Backup management and disaster recovery; cryptography and encryption policy, for essential and important entities | <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a>, <a href="../chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a> |
| <span data-source="eu-regulation-2023-2854">Regulation (EU) 2023/2854</span> (Data Act) | Access to data and switching between data processing services | <a href="../chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores">3</a>, <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a>, <a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> |
| <span data-source="eu-regulation-2022-868">Regulation (EU) 2022/868</span> (Data Governance Act) | Data intermediaries and data altruism | <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">15</a> |
| <span data-source="eu-regulation-2024-1689">Regulation (EU) 2024/1689</span> (AI Act), Article 10, as amended by <span data-source="eu-regulation-2026-1744">Regulation (EU) 2026/1744</span> (Digital Omnibus on AI, OJ L, 24 July 2026) | Data and data governance for high-risk AI systems | <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> |



The *Data Governance Handbook* interprets these laws for policies. This book uses them only where they shape a store, a key or a recovery design. Legal advice decides.

---

← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →
