← [15. Data Mesh, Fabric and Data Products](ch15-data-mesh-fabric-data-products.md) · [Contents](../../README.md) · [17. Encryption and Key Management for Data](ch17-encryption-key-management-data.md) →

<a id="sec-data-security-architecture"></a>

# 16. Data Security Architecture

Breaches aim at data, so most of them end in a data store. Attackers may enter through a phishing mail or a vulnerable server. What they want is a table of customers, a share of contracts or a backup of the payroll. Insiders reach the same data with legitimate accounts and too much access. Data security architecture decides how stores and platforms enforce who may see which data, in which form, and how every access leaves a trace. The *Security Architecture Handbook* covers data security from the enterprise’s point of view, from classification to tokenization ([Section 14.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-centric-controls)). This chapter goes into the data platforms themselves. It covers access control in databases and lakehouses, row, column and attribute security, and masking and tokenization services. It then covers auditing of data access and the security of analytics platforms. It closes with a retailer that reduced the number of people who could read full customer records from 410 to 38.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Many people and service accounts can read sensitive tables in full, and nobody can say why.
> - You must enforce data classes and purposes decided by governance in databases and the lakehouse.
> - Analysts need data with personal fields hidden, masked or tokenized.
> - Auditors ask who read a given customer’s data and when.
> - You are designing access control for a shared analytics platform or a data mesh.

> [!TIP]
>
> ### Key Takeaway
>
> Data security architecture enforces governance rules where the data is read: in the engine, the catalog and the serving layer. Grant by role and attribute, hide or transform sensitive columns by default, and log every access to restricted data. Every path around the control point, such as extracts, service accounts and direct file access, must be closed or controlled.

<a id="sec-access-control-in-data-systems"></a>

## 16.1 Access Control in Data Systems

Access control decides who may do what with which data. In data systems, it has more layers and more ways around it than in most applications. This section describes the layers, the models and the identities involved (<a href="#fig-16-1">Figure 16.1</a>).



<a id="fig-16-1"></a>

![Access to data passes several layers, and each can grant or bypass](../../assets/diagrams/rendered/ch16-access.png)

*Figure 16.1: Access to data passes several layers, and each can grant or bypass*



<a id="sec_16_1_1"></a>

### 16.1.1 Access Control for Data

**Definition.** Access control for data is the set of mechanisms that permit or deny operations on stored data by identity and context.

**Purpose.** It turns governance decisions about who may use which data into enforced rules.

**What it includes.** Operations include reading, writing, deleting, changing structures and granting rights to others. Objects range from whole databases to schemas, tables, columns, rows and files. Identities are people, groups, applications and service accounts. Context includes purpose, location, device and time. Enforcement happens in the database engine, in the catalog of a lakehouse, in the storage service and in the applications that serve data. Each layer must agree, or the weakest decides.

**Why it is needed.** Data is read in many more ways than applications are used. Reports, notebooks, extracts, interfaces and backups all reach the same tables. Access control designed only for the application leaves the other paths open.

<a id="sec_16_1_2"></a>

### 16.1.2 Layers of Enforcement

**Definition.** Layers of enforcement are the points in a data path where access decisions are made: storage, engine, catalog, serving layer and application.

**Purpose.** Knowing the layers shows where controls must sit and where they can be bypassed.

**What it includes.** Storage controls decide who may read files or volumes. Engine controls decide which tables, columns and rows a query may touch. Catalog controls coordinate rights across engines in a lakehouse, as <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> described. Serving layers, such as interfaces and caches, apply their own rules. Applications filter data for their users. The strongest design enforces in the engine or catalog and closes storage access for everyone but the engines.

<a id="tbl-16-1"></a>



Table 16.1: Layers of enforcement and their typical bypass

| Layer         | Controls                | Typical bypass                      |
|:--------------|:------------------------|:------------------------------------|
| Storage       | Buckets, files, volumes | Broad roles in notebooks            |
| Engine        | Tables, columns, rows   | Service accounts with full rights   |
| Catalog       | Tables across engines   | Engines without catalog integration |
| Serving layer | Interfaces, caches      | Cached results for all users        |
| Application   | Screens and functions   | Direct database access for support  |



**Why it is needed.** A control in one layer is undone by an open path in another. Audits regularly find restricted tables protected in the engine and readable as files. Every layer must be considered, even those that look like infrastructure.

<a id="sec_16_1_3"></a>

### 16.1.3 Role-Based Access Control

**Definition.** Role-based access control grants permissions to roles, and people or services receive roles according to their job.

**Purpose.** It makes rights manageable by grouping them by function instead of by person.

**What it includes.** Roles bundle rights, such as “sales analyst” or “order service”. Users are placed in roles through groups in the identity provider. Roles can inherit from other roles. Reviews check membership regularly. RBAC is simple and widely supported. It struggles when access depends on many attributes, such as country, brand and purpose. Each combination then needs its own role, and roles multiply.

**Why it is needed.** Rights granted to individuals are never reviewed and never removed. Roles make reviews possible and joiners, movers and leavers manageable. They are the base on which finer controls build.

<a id="sec_16_1_4"></a>

### 16.1.4 Service Accounts and Workload Identities

**Definition.** A service account is an identity used by software; a workload identity is a short-lived identity bound to a running workload.

**Purpose.** They give pipelines and applications access without shared passwords and with traceable actions.

**What it includes.** Pipelines, reports and applications read data under service identities. Old designs used long-lived passwords or keys stored in configuration. Workload identities issued by the platform replace them with short-lived tokens tied to the workload. Each pipeline gets its own identity with the rights it needs. Queries run on behalf of a user should carry the user’s identity, not the service’s. The *Security Architecture Handbook* covers workload identity in general.

**Why it is needed.** Service accounts are often the most privileged identities in a data platform. One report account with read rights on every table turns every user of that report into a reader of every table. Section 16.6 shows how such a path was found.

<a id="sec_16_1_5"></a>

### 16.1.5 Least Privilege and Access Reviews

**Definition.** Least privilege grants each identity only the rights needed for its task; access reviews confirm periodically that granted rights are still needed.

**Purpose.** Together they keep rights small as people and systems change.

**What it includes.** New roles start with no rights and gain them on request with a reason. Temporary access expires automatically. Usage data shows rights that are never used and can be removed. Reviews are done by data owners, who know who should see their data. Reviews focus on restricted classes, where risk is highest. Requests and approvals are recorded as evidence.

<a id="tbl-16-2"></a>



Table 16.2: Market examples of access control for data platforms (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| Policy engines for data platforms | <span data-product="apache-ranger">Apache Ranger</span>, <span data-product="open-policy-agent">Open Policy Agent</span> | <span data-product="immuta">Immuta</span>, <span data-product="privacera">Privacera</span>, <span data-product="sailpoint">SailPoint</span> Data Access Security |
| Platform-native access control | <span data-product="postgresql">PostgreSQL</span> roles and row security | <span data-product="aws-lake-formation">AWS Lake Formation</span>, <span data-product="unity-catalog">Databricks Unity Catalog</span>, <span data-product="google-bigquery">Google BigQuery</span> IAM and policy tags, <span data-product="snowflake">Snowflake</span> access control |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s first access review of the lakehouse covered about 2,400 tables. Owners removed about a third of all grants on restricted tables, most of them unused for more than six months. The review took three weeks; the next took four days, with usage data ready.

**Why it is needed.** Rights accumulate. People change jobs and keep their old access. Projects end and their service accounts stay. Without reviews, the number of readers of sensitive data only grows.

> [!WARNING]
>
> ### Common Pitfall
>
> Security by obscurity in the platform. A team keeps sensitive tables in a schema with a hidden name and assumes nobody will find them. Catalogs, search and lineage tools list every table. Protection comes from rights and policies, not from names.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where data access is enforced in a lakehouse.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In each engine separately | Few engines, one team | Simple; rules drift between engines |
> | In the catalog, with credential vending | Several engines on shared tables | One control point; catalog becomes critical |
> | In an external policy engine integrated with engines | Many platforms and databases | Uniform policies; integration and latency to manage |

<a id="sec-row-column-attribute-security"></a>

## 16.2 Row, Column and Attribute Security

Table-level grants are too coarse for most sensitive data. This section describes finer controls: security on rows, on columns and by attributes of users and data (<a href="#fig-16-2">Figure 16.2</a>).



<a id="fig-16-2"></a>

![Fine-grained controls filter rows and transform columns per user](../../assets/diagrams/rendered/ch16-finegrained.png)

*Figure 16.2: Fine-grained controls filter rows and transform columns per user*



<a id="sec_16_2_1"></a>

### 16.2.1 Row-Level Security

**Definition.** Row-level security filters the rows a query returns according to rules evaluated for each user or session.

**Purpose.** It lets one table serve many users who may each see only part of it.

**What it includes.** A policy attaches a filter to a table, such as “country equals the user’s country”. The engine adds the filter to every query, whatever the user writes. Filters can use group membership, attributes from the identity provider or mapping tables. Policies must cover every access path: views, materialized results, exports and caches. Performance matters, because the filter runs on every query. Filters on partition columns, such as country, cost little. Filters that join a large mapping table on every query can double response times, so mapping tables are kept small and cached.

**Why it is needed.** Without row security, an enterprise builds one table copy per country or brand and keeps them in step. Copies multiply and drift. Row security keeps one table and many views of it.

<a id="sec_16_2_2"></a>

### 16.2.2 Column-Level Security

**Definition.** Column-level security controls whether a user may read a column, and in which form: clear, masked or not at all.

**Purpose.** It protects sensitive fields while leaving the rest of a table usable.

**What it includes.** Policies attach to columns directly or through tags, such as “personal data” or “restricted”. Users without rights receive an error, a null value or a masked value, depending on the policy. Tag-based policies scale better: a new column tagged as personal is protected without a new rule. Tags come from classification, which governance owns and tools assist, as the *Data Governance Handbook*, <a href="ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">Chapter 6</a> (Classification and Sensitivity) describes.

<a id="tbl-16-3"></a>



Table 16.3: Results of column-level policies

| Policy result | User sees | Fits when |
|:---|:---|:---|
| Deny | Error on query | Queries must fail loudly rather than run on partial data |
| Null | Empty value | Users must not learn that the column holds data |
| Masked | Partial or transformed value | Users need format or partial value |
| Tokenized | Consistent substitute | Users need joins without the real value |
| Clear | Real value | User has a stated purpose and right |



**Why it is needed.** Most analytical questions need few sensitive columns. A sales analysis needs postal code areas, not e-mail addresses. Column security lets analysts use the table without seeing what they do not need.

<a id="sec_16_2_3"></a>

### 16.2.3 Attribute-Based Access Control

**Definition.** Attribute-based access control decides access by evaluating attributes of the user, the data, the action and the context against policies.

**Purpose.** It handles combinations of conditions that would need countless roles.

**What it includes.** User attributes include department, country, clearance and training. Data attributes include class, owner, country and purpose. Context attributes include time, device and location. A policy might say: “users with purpose ‘fraud investigation’ may read clear card tokens for their country during an open case”. ABAC policies are fewer and more expressive than role combinations. They need reliable attributes, which depend on the identity provider and the catalog.

**Why it is needed.** Take an enterprise with nine countries, four brands and five purposes. Roles alone would need 180 combinations; ABAC expresses the same in a few policies. Roles that nobody understands are not reviewed. ABAC keeps policies readable.

<a id="sec_16_2_4"></a>

### 16.2.4 Purpose-Based Access

**Definition.** Purpose-based access grants data only for a declared purpose, such as fraud investigation, and limits its use to it.

**Purpose.** It implements purpose limitation from privacy law in the data platform.

**What it includes.** Users or projects declare a purpose from a list governance maintains, such as “marketing analysis” or “fraud investigation”. Each purpose maps to allowed data classes and forms. Access is granted for the purpose, often for a limited time. Queries carry the purpose, and logs record it. The *Security Architecture Handbook* describes purpose-based access for analysts ([Section 14.5](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-securing-analytics)).

**Why it is needed.** Privacy law requires that personal data be used only for the purposes for which it was collected, or for compatible ones. Without a technical link, purposes stay on paper. With purpose-based access, the platform can show which data was used for which purpose.

<a id="sec_16_2_5"></a>

### 16.2.5 Views, Copies and Derived Data

**Definition.** Derived data comprises views, materialized results, extracts, caches and models built from protected data.

**Purpose.** Controlling it keeps protection from being lost when data is transformed.

**What it includes.** A view over a protected table can expose columns if it runs with its owner’s rights. A materialized aggregate may hold values that reveal individuals when groups are small. An extract leaves the platform’s controls entirely. Machine learning models and embeddings can memorize personal data, as <a href="ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a> describes. Rules include: views run with the caller’s rights, tags propagate through lineage and extracts run under the requester’s identity.

**Example.** The retailer’s catalog propagates the tag “personal” from a source column to every column derived from it, using column-level lineage. A new aggregate of customer spend by postal code was tagged automatically. A minimum group size of ten was added before it was published.

**Why it is needed.** Protection that stops at the first transformation protects little. Most leaks in analytics platforms come from derived data that lost its tags. Propagation and caller rights keep the rules attached.

> [!WARNING]
>
> ### Common Pitfall
>
> Row security on the table, not on the path. A team secures the customer table with row filters. A reporting tool caches query results under a technical account and serves them to all users. Every user now sees every country. Check every layer that holds results, not only the source.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the access model for a large analytical platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Roles only | Few dimensions of access, small platform | Simple; roles multiply as needs grow |
> | Roles plus tag-based column policies | Classes drive most rules | Scales with classification; tags must be right |
> | Attribute-based and purpose-based policies | Many countries, brands and purposes | Expressive; needs reliable attributes and tooling |

<a id="sec-masking-and-tokenization-services"></a>

## 16.3 Masking and Tokenization Services

Often users need data that looks real but is not, or that can be joined without revealing the original. This section describes masking and tokenization as platform services, and how they differ (<a href="#fig-16-3">Figure 16.3</a>).



<a id="fig-16-3"></a>

![Masking hides values; tokenization replaces them with reversible substitutes](../../assets/diagrams/rendered/ch16-masking.png)

*Figure 16.3: Masking hides values; tokenization replaces them with reversible substitutes*



<a id="sec_16_3_1"></a>

### 16.3.1 Data Masking

**Definition.** Data masking replaces sensitive values with altered values so that the original cannot be read, while keeping useful properties.

**Purpose.** It lets people and systems use data without exposure of the sensitive parts.

**What it includes.** Static masking changes data at rest, usually when copying to test or analysis environments. Dynamic masking changes values at query time, according to the user’s rights, and leaves stored data intact. Techniques include redaction, partial masking, substitution with realistic values, shuffling within a column, generalization and noise. The *Security Architecture Handbook* lists these techniques ([Section 14.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-centric-controls)). The architecture decides where masking runs and who maintains the rules.

<a id="tbl-16-4"></a>



Table 16.4: Kinds of data masking

| Kind | Where it runs | Stored data | Typical use |
|:---|:---|:---|:---|
| Static masking | During copy | Changed | Test and training environments |
| Dynamic masking | At query time | Unchanged | Analysts with partial rights |
| Generalization | During transformation | Changed | Published aggregates, research |
| Synthetic data | Generated separately | No real records | Development, demos |



**Why it is needed.** Developers and testers often receive copies of production data with real customers. Each copy is a breach waiting for a misconfigured server. Masking keeps the shape of the data and removes the people.

<a id="sec_16_3_2"></a>

### 16.3.2 Tokenization

**Definition.** Tokenization replaces a sensitive value with a token that has no exploitable meaning and can be mapped back only by an authorized service.

**Purpose.** It removes sensitive values from most systems while keeping the ability to join and, where allowed, to recover them.

**What it includes.** Vault-based tokenization stores pairs of values and tokens in a protected database. Vaultless tokenization derives tokens with keyed algorithms, such as format-preserving encryption, without storing pairs. Deterministic tokens give the same token for the same value, which allows joins across tables. Tokens can keep the format of the original, such as length or check digits, so that systems accept them. The *Security Architecture Handbook* covers tokenization and scope reduction in depth ([Section 14.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-tokenization-scope)).

**Why it is needed.** Card numbers are the classic case. The retailer’s card data is tokenized at the payment provider, so no card numbers reach the data platform. The same pattern removes national identifiers, account numbers and e-mail addresses from analytical systems.

<a id="sec_16_3_3"></a>

### 16.3.3 Pseudonymization and Anonymization

**Definition.** Pseudonymization replaces identifiers so that data cannot be linked to a person without extra information; anonymization makes re-identification impossible by reasonable means.

**Purpose.** The distinction decides whether privacy law still applies to the data.

**What it includes.** Pseudonymized data remains personal data for whoever holds or can reasonably obtain the extra information. The Court of Justice of the EU held in 2025 that it may not be personal data for a recipient who cannot reasonably re-identify people. It reduces risk and supports purposes such as analysis. Anonymized data falls outside the regulation, but true anonymization is hard. Combinations of postal code, birth date and gender identify many people. Techniques for anonymization include aggregation with minimum group sizes, generalization and differential privacy. The European Data Protection Board adopted guidelines on pseudonymization for public consultation in 2025.

**Why it is needed.** Teams call data “anonymized” after removing names and e-mail addresses. A few quasi-identifiers often suffice to find the person again. Treating such data as anonymous leads to sharing that the law forbids.

<a id="sec_16_3_4"></a>

### 16.3.4 Masking and Tokenization as Platform Services

**Definition.** Masking and tokenization services are shared capabilities that apply transformation rules consistently across stores, pipelines and engines.

**Purpose.** They avoid each team writing its own masking functions with its own errors.

**What it includes.** A central service holds rules per data class, such as “e-mail: deterministic token; birth date: year only”. Pipelines call it during ingestion. Engines apply dynamic masking with the same rules. Detokenization is a separate, tightly controlled function with logging and approval. The service publishes its rules in the catalog, so that consumers know which form each class takes. Rule changes are versioned, because a changed tokenization rule breaks every join on old tokens. Keys for vaultless tokens live in a key management service, as <a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a> describes. The service is critical: if it fails, ingestion stops; if its keys leak, all tokens can be reversed.

**Why it is needed.** Different masking functions in different pipelines produce tokens that do not match. Joins fail, and teams ask for clear values to repair them. One service gives consistent results and one place to audit. The *Data Governance Handbook*, [Chapter 11 (De-identification and Obfuscation)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification) decides which technique each class needs; the *Data Engineering Handbook*, [Chapter 16 (Privacy Engineering in Pipelines)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines) calls the service from pipelines.

<a id="sec_16_3_5"></a>

### 16.3.5 Detokenization Control

**Definition.** Detokenization control limits who may recover original values from tokens, for which purposes and with which evidence.

**Purpose.** It keeps tokenization from becoming a formality that any user can undo.

**What it includes.** Only named services and roles may call detokenization. Each call states a purpose and is logged with the requester, the token and the result count. Bulk detokenization needs approval. Alerts fire on unusual volumes. Customer service may see one customer’s e-mail on request; a marketing extract of all e-mails goes through a separate approval. Reviews check that callers still need the right.

<a id="tbl-16-5"></a>



Table 16.5: Market examples of tokenization, masking and synthetic data (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| Tokenization and vaults | None widely used | <span data-product="protegrity">Protegrity</span>, <span data-product="skyflow">Skyflow</span>, <span data-product="thales-ciphertrust">Thales CipherTrust Tokenization</span>, <span data-product="very-good-security">Very Good Security</span> |
| Discovery, masking and de-identification | <span data-product="microsoft-presidio">Microsoft Presidio</span> | <span data-product="aws-glue">AWS Glue</span> sensitive data detection, <span data-product="perforce-delphix">Delphix</span> (Perforce), Google Cloud <span data-product="google-sensitive-data-protection">Sensitive Data Protection</span>, <span data-product="informatica-idmc">Informatica</span> Persistent Data Masking, <span data-product="k2view">K2view</span> |
| Synthetic data | <span data-product="synthcity">Synthcity</span> | <span data-product="gretel">Gretel</span> (NVIDIA), <span data-product="mostly-ai">MOSTLY AI</span>, <span data-product="sas-data-maker">SAS Data Maker</span>, <span data-product="synthetic-data-vault">Synthetic Data Vault</span> (source-available) |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s tokenization service handles e-mail addresses, phone numbers and loyalty identifiers. About 40 calls a day detokenize single values for customer service. One bulk request a month detokenizes e-mails for consented newsletters, approved by the privacy office.

**Why it is needed.** A token that any analyst can reverse protects no one. Control and logging of detokenization keep the protection real and show auditors that it is.

> [!WARNING]
>
> ### Common Pitfall
>
> Masking in test only. A team masks data for test environments and leaves analysts with clear values in production copies, because “they are internal”. In analytics platforms, much misuse of personal data comes from internal users with too much access. Mask by default wherever full values are not needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how analysts receive personal identifiers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Clear values with access controls | Few analysts, strong purpose controls | Full utility; high exposure |
> | Deterministic tokens, detokenization on request | Joins needed, values rarely needed | Joins work; tokenization service critical |
> | Aggregates and generalized data only | Analysis of groups, not individuals | Lowest risk; no individual analysis |

<a id="sec-auditing-data-access"></a>

## 16.4 Auditing Data Access

Controls prevent most misuse; audit shows what happened when controls failed or were abused. This section describes what to log, where to keep it and how to use it (<a href="#fig-16-4">Figure 16.4</a>).



<a id="fig-16-4"></a>

![Access logs flow into a protected store for detection and answers](../../assets/diagrams/rendered/ch16-audit.png)

*Figure 16.4: Access logs flow into a protected store for detection and answers*



<a id="sec_16_4_1"></a>

### 16.4.1 Data Access Auditing

**Definition.** Data access auditing records who accessed which data, when, how and for which purpose, and keeps the records for review.

**Purpose.** It provides evidence for compliance, detection of misuse and investigation of incidents.

**What it includes.** Records include the identity, the query or operation and the objects touched. They also include the number of rows, the time, the client and the declared purpose. Sources are engine query logs, catalog events, storage access logs, tokenization logs and administrative actions. Records are sent to a central store that the audited administrators cannot change. Retention follows legal and security requirements set by governance.

**Why it is needed.** When a customer asks who read their data, or a regulator asks after a breach, the answer must come from records. Without them, the enterprise can neither prove that misuse did not happen nor find out who did it.

<a id="sec_16_4_2"></a>

### 16.4.2 What to Log

**Definition.** Deciding what to log means choosing events and fields that answer the questions of audit, detection and investigation at an acceptable cost.

**Purpose.** It avoids both blind spots and floods of unusable records.

**What it includes.** All access to restricted classes is logged with full detail. Administrative actions, such as grants and policy changes, are always logged. Access to internal data may be sampled or summarized. Query texts can contain personal data and need protection themselves. Results are not logged, but row counts are. The table lists the minimum.

<a id="tbl-16-6"></a>



Table 16.6: Minimum fields of data access logs

| Event | Minimum fields | Why |
|:---|:---|:---|
| Read of restricted data | Identity, objects, rows, time, purpose | Answer “who saw this” |
| Grant or policy change | Actor, object, before and after | Detect privilege abuse |
| Detokenization | Caller, purpose, count | Control of reversal |
| Export or extract | Identity, destination, rows | Track data leaving the platform |
| Failed access | Identity, object, reason | Detect probing |



**Why it is needed.** Logging everything in full detail is expensive and still misses context, such as purpose. Logging too little leaves gaps exactly where incidents happen. A deliberate list balances both.

<a id="sec_16_4_3"></a>

### 16.4.3 Protecting the Logs

**Definition.** Protecting the logs means keeping access records complete, unchangeable and readable only by authorized reviewers.

**Purpose.** Logs that an attacker or administrator can change are not evidence.

**What it includes.** Logs go to a separate account or store with write-once retention. Administrators of the audited systems cannot delete or alter them. Access to logs is itself logged. Query texts with personal data are masked or encrypted. Retention keeps logs as long as required and no longer, because logs are personal data too.

**Why it is needed.** Attackers delete logs to hide their tracks. Administrators who misuse access may try the same. Separation and immutability keep the record intact.

<a id="sec_16_4_4"></a>

### 16.4.4 Detecting Misuse

**Definition.** Detecting misuse means analyzing access records to find reads that deviate from normal patterns or rules.

**Purpose.** It catches insiders and compromised accounts that controls let through.

**What it includes.** Rules flag known risks: bulk reads of restricted tables, access outside working hours, detokenization spikes, exports to new destinations. Baselines per user and role flag unusual volumes. Alerts go to the security operations team with context from the catalog, such as the class and owner. The *Detection and Incident Response Handbook* describes detection engineering in general.

**Why it is needed.** Controls cannot tell a legitimate bulk query from theft by a valid account. Patterns can. Many data breaches by insiders ran for months before anyone looked at the records.

<a id="sec_16_4_5"></a>

### 16.4.5 Answering Data Subject and Audit Requests

**Definition.** Answering requests means using access records and lineage to respond to data subjects, auditors and investigators.

**Purpose.** It turns logs from storage cost into answers with legal value.

**What it includes.** A data subject may ask which data is held and, in some cases, who received it. Auditors ask for evidence that controls worked during a period. Investigators ask what an account did. Answers need logs joined with lineage and the catalog. Prepared queries and reports reduce the time to answer from weeks to hours.

<a id="tbl-16-7"></a>



Table 16.7: Market examples of database auditing and monitoring (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| Database audit extensions and logs | <span data-product="mariadb">MariaDB</span> Audit Plugin, <span data-product="percona-audit-log-plugin">Percona Audit Log Plugin</span>, <span data-product="pgaudit">pgAudit</span> | Native audit services of cloud databases and warehouses |
| Database activity monitoring | — | <span data-product="ibm-guardium-data-protection">IBM Guardium Data Protection</span>, <span data-product="imperva-data-security-fabric">Imperva Data Security Fabric</span> (Thales), <span data-product="oracle-audit-vault-and-database-firewall">Oracle Audit Vault and Database Firewall</span> |
| Data security posture management | — | <span data-product="cyera">Cyera</span>, <span data-product="microsoft-purview">Microsoft Purview</span> Data Security Posture Management, <span data-product="varonis">Varonis</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer prepared three standard audit reports: readers of a customer’s record, all grants on restricted tables in a quarter and all exports by destination. The quarterly report to the privacy office, once three days of work, now takes an hour.

**Why it is needed.** Logs that nobody can query are a cost without value. Prepared answers make audits routine and investigations fast.

> [!WARNING]
>
> ### Common Pitfall
>
> Logs without purpose. A platform logs every query but never records why the data was read. Auditors see that an analyst read 50,000 customer records and cannot tell whether it was a campaign analysis or theft. Record the purpose with access to restricted data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how access to restricted data is monitored.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Native logs reviewed on request | Small estate, low risk | Cheap; misuse found late or never |
> | Central log store with rule-based alerts | Most enterprises | Detection of known patterns; tuning needed |
> | Activity monitoring with behavior baselines | Many restricted stores, insider risk | Better detection; cost and false positives |

<a id="sec-securing-the-analytics-platform"></a>

## 16.5 Securing the Analytics Platform

Analytics platforms concentrate data from many sources and serve many users. This section describes the security architecture of such a platform: its zones, its network, its notebooks and its non-production copies (<a href="#fig-16-5">Figure 16.5</a>).



<a id="fig-16-5"></a>

![The analytics platform separates zones, networks and identities](../../assets/diagrams/rendered/ch16-platformsec.png)

*Figure 16.5: The analytics platform separates zones, networks and identities*



<a id="sec_16_5_1"></a>

### 16.5.1 Zones and Sensitivity

**Definition.** Zones group data in the platform by state and sensitivity, with access rules per zone.

**Purpose.** They limit who can reach raw and restricted data while keeping curated data widely usable.

**What it includes.** The raw zone holds data as received, often with clear sensitive values; only ingestion and a few engineers access it. Curated zones hold cleaned data with masking and policies applied. A restricted zone holds data that needs special purpose, such as health or payroll. Sandboxes hold work in progress with expiry. Each zone has its own storage location, keys and policies. The medallion layers of <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a> map onto these zones.

<a id="tbl-16-8"></a>



Table 16.8: Security zones by sensitivity

| Zone | Content | Access | Protection |
|:---|:---|:---|:---|
| Raw | Data as received | Ingestion services, few engineers | Strongest; short retention where possible |
| Curated | Cleaned, masked by default | Analysts by role and purpose | Column and row policies |
| Restricted | Special classes | Named roles with purpose | Separate keys, full audit |
| Sandbox | Work in progress | Project members | Expiry, no restricted data |



**Why it is needed.** A platform with one zone gives every analyst the same access as ingestion. Raw data with clear values is then one query away from anyone. Zones put distance between people and the most sensitive data.

<a id="sec_16_5_2"></a>

### 16.5.2 Network Isolation

**Definition.** Network isolation restricts the network paths through which data stores and platforms can be reached.

**Purpose.** It reduces the attack surface and blocks data exfiltration to unknown destinations.

**What it includes.** Data stores accept connections only from private networks, not from the internet. Private endpoints connect engines to storage without public paths. Outbound traffic from compute clusters goes through controlled egress, with allowed destinations. Service perimeters around cloud data services block copies to accounts outside the organization. Administration happens through controlled access points.

**Why it is needed.** Many data breaches started with a store left open to the internet. Others ended with data copied to an attacker’s storage account. Isolation closes both doors, independent of credentials.

<a id="sec_16_5_3"></a>

### 16.5.3 Notebooks and Interactive Work

**Definition.** Notebooks and interactive tools are environments where users run code and queries on platform data.

**Purpose.** Securing them matters because they combine broad data access with arbitrary code.

**What it includes.** Notebooks should run under the user’s identity, not a shared cluster identity. Clusters should not hold broad storage credentials. Libraries come from approved repositories. Results and outputs stored in notebooks can contain personal data and must follow the same rules. Downloads of results to laptops are limited by size and class. Secrets come from a vault, not from notebook cells.

**Why it is needed.** A shared cluster with a broad role lets every notebook user read every file. Secrets pasted into cells end up in version control. Notebooks are where most data platform controls are quietly bypassed.

<a id="sec_16_5_4"></a>

### 16.5.4 Non-Production Data

**Definition.** Non-production data is data used in development, test and training environments.

**Purpose.** Its protection matters because these environments have weaker controls and more people.

**What it includes.** Production personal data should not reach non-production environments in clear form. Options are masked copies, subsets with masking, and synthetic data. Copies follow the same classification and retention. Refreshes are automated, so that nobody copies production by hand under pressure. The *Security Architecture Handbook* covers test data in more detail ([Section 14.5](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-securing-analytics)).

**Why it is needed.** Test environments are often the first place attackers find personal data, because nobody watches them. A masked copy removes the reward.

<a id="sec_16_5_5"></a>

### 16.5.5 Security of the Platform Itself

**Definition.** Platform security covers the administration, configuration and supply chain of the analytics platform.

**Purpose.** Administrators and misconfigurations can expose all data at once.

**What it includes.** Administrative roles are few, separated and protected with strong authentication. Configuration is defined as code and checked against baselines. Posture tools scan for public buckets, broad grants and unencrypted stores. Upgrades follow a schedule. Third-party connectors and libraries are reviewed before use. Break-glass access for emergencies exists, is time-limited and alerts the security team when used. Each use is reviewed afterwards, so that emergency access does not become a habit.

**Example.** The retailer’s platform posture scan runs each night. In its first week, it found two storage buckets with public read rights, created for a supplier test and never closed. Neither held personal data. The rule “no public buckets in data accounts” is now enforced at creation.

**Why it is needed.** A single misconfigured bucket can undo every fine-grained policy. Posture checks catch what policies cannot see.

> [!WARNING]
>
> ### Common Pitfall
>
> The platform account as a master key. A team gives its main platform service account owner rights on every data store “to avoid permission issues”. The account’s key leaks through a pipeline log. The attacker reads everything. Give each workload its own minimal identity, and never log secrets.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how analysts reach platform data from notebooks.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared clusters with a broad role | Prototype, no restricted data | Fast; no per-user control |
> | Clusters with user identity passed to the catalog | Production analytics with restricted data | Per-user control; needs supported engines |
> | Separate environment for restricted analysis | Special classes, few users | Strong isolation; extra cost and friction |

<a id="sec-locking-down-customer-columns"></a>

## 16.6 Worked Example — Locking Down Customer Columns

**Context and constraints.** The reference retailer’s customer table in the lakehouse held about 7.2 million accounts, including the 4.6 million loyalty members. It carried names, e-mail addresses, phone numbers, postal addresses, birth dates and loyalty identifiers. An access review found that about 410 people could read the table in full. They included analysts, data scientists, support engineers and members of three reporting teams. The privacy office asked for a design within three months that kept analytics working and limited clear values to those who needed them.

**Alternatives considered.** The architects compared three designs.

<a id="tbl-16-9"></a>



Table 16.9: Options considered for locking down customer columns

| Option | Analytics | Exposure | Verdict |
|:---|:---|:---|:---|
| Separate masked copy for analysts | Works, but a second table to maintain | Raw table still widely readable | Rejected |
| Column policies by tag, tokens for identifiers | Joins work with tokens | Clear values only with purpose | Chosen |
| Aggregates only for analysts | Individual analysis impossible | Lowest | Rejected: blocks churn and fraud work |



**Decision.** Columns were tagged by class in the catalog. E-mail, phone and loyalty identifiers became deterministic tokens for all users without a stated purpose. Names and street addresses were hidden; postal codes were generalized to the first three characters. Birth dates showed only the year. Row policies limited each country’s analysts to their country. Clear values required one of three purposes: customer service, fraud investigation or consented marketing.

**Outcome.** After the change, 38 people could see clear values, each with a purpose and an expiry. All other users kept their analyses, using tokens for joins.

<a id="tbl-16-10"></a>



Table 16.10: Use of customer data before and after the change

| Measure | Before | After |
|:---|:---|:---|
| People reading full customer records | About 410 | 38 |
| Purposes for clear values | None recorded | 3 |
| Analyses broken by the change | — | 14, all fixed in two weeks |
| Detokenization calls per day | — | About 40 |
| Time to answer “who read this customer” | Days | Minutes |





<a id="fig-16-6"></a>

![Column policies cut clear access from about 410 people to 38; a service account kept it. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch16-worked.png)

*Figure 16.6: Column policies cut clear access from about 410 people to 38; a service account kept it. Dashed arrows: the failure path*



**Costs and measures.** The design and tagging took six weeks with two architects and the privacy office. The tokenization service already existed for loyalty identifiers. Fourteen analyses broke because they used e-mail addresses as join keys; they switched to tokens in two weeks. The monthly access review of restricted columns now takes about an hour (<a href="#fig-16-6">Figure 16.6</a>).

**Failure scenario.** Two months after go-live, the privacy office ran its “who read this customer” report for a complaint. It found a monthly extract of all customer e-mails sent to a marketing agency. Nobody on the list of 38 had requested it. The extract ran as a scheduled job under a reporting service account. That account had been granted clear access years earlier, and the new column policies exempted service accounts by design. The extract had run every month since before the change.

The team found eight scheduled jobs that ran under service accounts with clear access. Six were needed and were given purposes and owners. Two were stopped, including the agency extract, which had no current contract. The rule changed: extracts and scheduled reports now run under the identity of the person who requests them, and their policies apply. Service accounts lost clear access, except for the tokenization service and the customer service application. The review recorded the lesson: a policy that exempts machines leaves the widest path open.

> [!NOTE]
>
> ### Review Checklist — Data Security Architecture
>
> - □ Access is enforced in the engine or catalog, and storage access is closed for people.
> - □ Roles are reviewed by data owners, with usage data, at least every quarter.
> - □ Columns carry class tags, and tag-based policies mask or tokenize by default.
> - □ Row policies limit data by country, brand or other attributes where needed.
> - □ Clear values of personal data require a declared purpose and expire.
> - □ Masking and tokenization run as shared services with consistent rules.
> - □ Detokenization is restricted, logged and alerted on volume.
> - □ Access to restricted data is logged with purpose in an immutable store.
> - □ Extracts and scheduled jobs run under the requester’s identity, not a shared service account.

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- Enforce data access where data is read: in the engine and the catalog, with storage closed.
- Roles are the base; tags, attributes and purposes express finer rules without countless roles.
- Mask or tokenize sensitive columns by default, and grant clear values for stated purposes.
- Pseudonymized data stays personal data for those who can re-identify it; true anonymization is hard.
- Masking and tokenization belong in shared services, with controlled detokenization.
- Log access to restricted data with its purpose, in a store administrators cannot change.
- Service accounts, extracts, caches and notebooks are the usual bypasses; close them.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  Why can a control in the engine be undone by access in the storage layer (<a href="#sec-access-control-in-data-systems">Section 16.1</a>)?
2.  When does attribute-based access control become better than roles alone (<a href="#sec-row-column-attribute-security">Section 16.2</a>)?
3.  How do masking and tokenization differ, and when does each fit (<a href="#sec-masking-and-tokenization-services">Section 16.3</a>)?
4.  Which fields should a log of access to restricted data contain (<a href="#sec-auditing-data-access">Section 16.4</a>)?
5.  What allowed the agency extract to continue after the new policies, and what rule closed it (<a href="#sec-locking-down-customer-columns">Section 16.6</a>)?

<a id="sec_16_8"></a>

## 16.8 Further Reading

<!-- library:further-reading ch16 -->

- Hu, V. C., Ferraiolo, D., Kuhn, R., Schnitzer, A., Sandlin, K., Miller, R. and Scarfone, K. *Guide to Attribute Based Access Control (ABAC) Definition and Considerations*. NIST Special Publication 800-162, 2014.
- Garfinkel, S. et al. *De-Identifying Government Datasets: Techniques and Governance*. NIST Special Publication 800-188, 2023.
- European Data Protection Board. *Guidelines 01/2025 on Pseudonymisation*. EDPB, 2025.
- Court of Justice of the European Union. Judgment of 4 September 2025, *EDPS v SRB*, C-413/23 P.
- ISO/IEC 20889:2018. *Privacy enhancing data de-identification terminology and classification of techniques*. ISO, 2018.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- Dwork, C. and Roth, A. *The Algorithmic Foundations of Differential Privacy*. Foundations and Trends in Theoretical Computer Science, 2014.
- Sweeney, L. “k-Anonymity: A Model for Protecting Privacy”. *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems*, 10(5), 2002.

<!-- /library -->

---

← [15. Data Mesh, Fabric and Data Products](ch15-data-mesh-fabric-data-products.md) · [Contents](../../README.md) · [17. Encryption and Key Management for Data](ch17-encryption-key-management-data.md) →
