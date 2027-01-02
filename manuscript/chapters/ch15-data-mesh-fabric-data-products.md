← [14. Data Integration and Streaming](ch14-data-integration-streaming.md) · [Contents](../../README.md) · [16. Data Security Architecture](ch16-data-security-architecture.md) →

<a id="sec-data-mesh-fabric-data-products"></a>

# 15. Data Mesh, Fabric and Data Products

A central data team that serves the whole enterprise becomes a queue. Every new report waits for engineers who do not know the business, and every source change breaks pipelines they did not design. Two answers have spread in response. Data mesh moves ownership of analytical data to the business domains and gives them a shared platform. Data fabric connects existing data through metadata, automation and integration services. Both rely on the idea of the data product: data offered by an owner, with a contract, for others to use. This chapter describes the architecture behind these ideas. It covers mesh and fabric and the structure of a data product. It then covers the self-serve platform that makes products cheap to build, and sharing beyond the enterprise in data spaces. The chapter closes with a retailer that chose and built its first twelve data products.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A central data team has become a bottleneck for new data and changes.
> - Business domains want to own their analytical data but lack a platform to do it.
> - You must decide between data mesh, data fabric or a central platform, or combine them.
> - You must define what a data product is in your enterprise and what its contract holds.
> - Partners, suppliers or authorities ask to exchange data under agreed rules.

> [!TIP]
>
> ### Key Takeaway
>
> A data product is data offered by an accountable owner with a contract, discoverable and usable without asking. Mesh decentralizes ownership of products; fabric automates integration through metadata. Both fail without a self-serve platform and shared rules that make good products cheaper than bad copies.

<a id="sec-data-mesh-architecture"></a>

## 15.1 Data Mesh Architecture

Data mesh is first an organizational idea, but it has architectural consequences. This section describes its principles, the structures it creates and the conditions in which it works (<a href="#fig-15-1">Figure 15.1</a>).



<a id="fig-15-1"></a>

![Data mesh distributes data products to domains on a shared platform](../../assets/diagrams/rendered/ch15-mesh.png)

*Figure 15.1: Data mesh distributes data products to domains on a shared platform*



<a id="sec_15_1_1"></a>

### 15.1.1 Data Mesh

**Definition.** Data mesh is an approach in which business domains own and serve analytical data as products, on a shared platform, under federated governance.

**Purpose.** It aims to scale analytical data with the number of domains instead of the size of a central team.

**What it includes.** Four principles define it. Domain ownership places analytical data with the domain that knows it. Data as a product makes that data usable by others, with quality and documentation. A self-serve platform gives domains the tools to build products without deep platform skills. Federated computational governance sets shared rules and enforces them in the platform. The *Enterprise Architecture Handbook* introduces mesh as part of data strategy ([Section 10.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products)). This section describes its architecture.

**Why it is needed.** Central teams scale linearly with people and slowly with knowledge. A domain that owns its data fixes its own definitions and notices its own source changes. The mesh moves work to those who can do it best.

<a id="sec_15_1_2"></a>

### 15.1.2 Domain Ownership of Analytical Data

**Definition.** Domain ownership of analytical data assigns each analytical data set to a business domain that answers for its meaning, quality and availability.

**Purpose.** It ties data to the people who create and understand it.

**What it includes.** Source-aligned products describe facts of the domain, such as orders or goods movements. Aggregate products combine data from several sources for shared use, such as a customer view. Consumer-aligned products serve one use, such as a forecast input. Each needs an owner and a team that can build and run it. The domain owns the product; the platform team owns the tools. Ownership follows the data domains of the enterprise information model.

<a id="tbl-15-1"></a>



Table 15.1: Kinds of data products and their owners

| Product kind | Aligned with | Typical owner | Example |
|:---|:---|:---|:---|
| Source-aligned | One source domain | Domain that creates the data | Online orders, goods movements |
| Aggregate | Several domains | Domain with most knowledge, or a shared team | Customer view, product view |
| Consumer-aligned | One use case | Consuming domain | Forecast input, store performance |



**Why it is needed.** Without ownership, quality problems travel downstream until an analyst finds them. The analyst cannot fix the source and builds a correction in a report. Ownership puts the fix where the fault starts.

<a id="sec_15_1_3"></a>

### 15.1.3 Federated Computational Governance

**Definition.** Federated computational governance sets shared rules for data products through a group of domain and central representatives and enforces them automatically in the platform.

**Purpose.** It keeps products interoperable and compliant without central approval of each change.

**What it includes.** The governance group decides global rules: identifiers, classes, formats, contracts, retention and access policies. The *Data Governance Handbook*, [Chapter 4 (Policies, Standards and Controls)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls) describes these decisions. The platform turns rules into checks: a product without an owner or a classification cannot be published, and a column marked personal is masked by default. Domains decide everything that the global rules leave open.

**Why it is needed.** Decentralization without shared rules produces many products that cannot be joined. Identifiers differ, units differ and classes are missing. Rules enforced in the platform give the freedom of domains without the chaos.

<a id="sec_15_1_4"></a>

### 15.1.4 Interoperability between Domains

**Definition.** Interoperability between domains is the ability to combine data products from different domains correctly.

**Purpose.** It makes the mesh more than a set of separate silos.

**What it includes.** Shared identifiers for customers, products, locations and time let products be joined. Reference data, such as countries and currencies, comes from one source. Common types and units avoid silent conversion errors. Global definitions of shared measures, such as net sales, come from governance. Polysemes, concepts that mean different things in different domains, are named explicitly. The enterprise information model of the *Enterprise Architecture Handbook* is the starting point ([Section 10.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-model)).

**Why it is needed.** The first cross-domain report shows whether the mesh is interoperable. If its authors must map keys by hand, the mesh has produced silos with better names.

<a id="sec_15_1_5"></a>

### 15.1.5 Conditions for a Mesh

**Definition.** The conditions for a mesh are the organizational and technical prerequisites under which data mesh produces more value than cost.

**Purpose.** They help decide whether, where and when to adopt mesh.

**What it includes.** Domains must have engineering capacity and willingness to own data. A platform must exist or be funded. Leadership must support ownership with budgets and objectives. Data volume and variety should be large enough that a central team is the bottleneck. Many enterprises start with a few willing domains and keep a central team for the rest.

<a id="tbl-15-2"></a>



Table 15.2: Conditions for a data mesh

| Condition | Signs it holds | Signs it does not |
|:---|:---|:---|
| Domain capacity | Domains have engineers and product owners | Domains rely on IT for every change |
| Platform | Self-serve tools exist or are funded | Each product needs platform experts |
| Leadership | Objectives include data products | Data seen as an IT task |
| Scale | Central team is the bottleneck | Few sources, small team copes |



**Example.** The retailer’s chief data officer chose a partial mesh. Commerce, Merchandising, Supply Chain and Finance would own source-aligned products. A central team of the data office would build aggregate products until a domain could take them. The platform team would serve all.

**Why it is needed.** A mesh imposed on domains without capacity produces products without owners in practice. A partial mesh, extended as domains mature, avoids paying for ownership that does not happen.

> [!WARNING]
>
> ### Common Pitfall
>
> Mesh as a reorganization only. An enterprise renames its data team “data mesh”, assigns data sets to domains on paper and changes nothing else. Domains have no engineers, no platform and no budget. Nothing improves except the slides. Ownership needs capacity, tools and rules.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the degree of decentralization for analytical data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central data team and platform | Small enterprise, few domains, limited capacity | Consistent; becomes a queue as demand grows |
> | Partial mesh: willing domains own products | Mixed capacity across domains | Grows with maturity; two ways of working for a time |
> | Full mesh: all domains own products | Strong domains, mature platform | Scales; needs strong governance and platform |

<a id="sec-data-fabric"></a>

## 15.2 Data Fabric

Data fabric approaches the same problem from integration and metadata rather than from organization. This section describes its components and how it relates to mesh (<a href="#fig-15-2">Figure 15.2</a>).



<a id="fig-15-2"></a>

![Data fabric connects sources through active metadata and integration services](../../assets/diagrams/rendered/ch15-fabric.png)

*Figure 15.2: Data fabric connects sources through active metadata and integration services*



<a id="sec_15_2_1"></a>

### 15.2.1 Data Fabric

**Definition.** A data fabric is an architecture that connects data across sources and platforms through shared metadata, integration services and automation.

**Purpose.** It aims to make data findable and usable wherever it lives, with less manual integration.

**What it includes.** A fabric collects metadata from sources, pipelines and users. It uses this metadata to recommend and automate integration: which sources to join, which flows to build, which policies apply. Integration services include copy, change capture, virtualization and sharing. Governance policies are applied through the same metadata. The term is used by analysts and vendors in different ways, so the architect defines what it means locally.

**Why it is needed.** Enterprises with many platforms cannot move everything into one. A fabric accepts the variety and connects it. It is a pragmatic answer where consolidation is not possible.

<a id="sec_15_2_2"></a>

### 15.2.2 Active Metadata

**Definition.** Active metadata is metadata that is collected continuously and used by systems to act, not only by people to read.

**Purpose.** It turns the catalog from documentation into a control plane.

**What it includes.** Technical metadata describes schemas, tables and flows. Operational metadata describes runs, freshness and failures. Usage metadata describes who queries what and how often. Business metadata describes owners, terms and classes. Active use means that a pipeline stops when lineage shows a broken input. It also means that an access policy follows a class tag, and that a rarely used table is proposed for archive.

<a id="tbl-15-3"></a>



Table 15.3: Metadata kinds and their active use

| Metadata kind | Example | Active use |
|:---|:---|:---|
| Technical | Schema of the orders table | Detect breaking change before deployment |
| Operational | Last load of stock at 10:02 | Alert on freshness breach |
| Usage | 40 queries a day from Finance | Keep hot; prioritize quality checks |
| Business | Owner, class “personal” | Apply masking and retention automatically |



**Why it is needed.** Passive catalogs decay because maintaining them is extra work. Active metadata is used daily, so errors are noticed and fixed. It keeps the catalog current as a side effect of operation.

<a id="sec_15_2_3"></a>

### 15.2.3 Knowledge Graphs of Metadata

**Definition.** A knowledge graph of metadata represents data assets, their relationships and their meanings as nodes and edges.

**Purpose.** It lets people and systems answer questions that span many assets, such as impact and lineage.

**What it includes.** Nodes are tables, columns, pipelines, reports, owners, terms and policies. Edges are lineage, ownership, usage and meaning. Queries follow edges: which reports use a column with personal data, which products depend on a source that will be retired. Graph stores, described in <a href="ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">Chapter 7</a>, suit this use. AI assistants for data discovery use the same graph to answer questions in natural language.

**Why it is needed.** Impact analysis without a graph means asking around. A source retirement then breaks reports that nobody listed. The graph answers in seconds and keeps the answer current.

<a id="sec_15_2_4"></a>

### 15.2.4 Mesh and Fabric Together

**Definition.** Mesh and fabric together combine domain ownership of products with metadata-driven integration and automation.

**Purpose.** It recognizes that the two answer different questions: who owns data, and how data is connected.

**What it includes.** Mesh decides ownership, accountability and product thinking. Fabric provides catalogs, lineage, policy automation and integration services. A mesh needs fabric-like capabilities in its self-serve platform. A fabric benefits from products with owners, because automation cannot decide meaning. In practice, many enterprises use fabric tools to build the platform of a mesh.

**Why it is needed.** Debates of “mesh or fabric” waste months. The useful questions are who owns each data set and which platform capabilities make products cheap.

<a id="sec_15_2_5"></a>

### 15.2.5 Limits of Automation

**Definition.** The limits of automation are the decisions that metadata-driven tools cannot make well and that need people.

**Purpose.** Knowing them avoids expecting a fabric to replace ownership and design.

**What it includes.** Tools can detect that two columns have similar names and values. They cannot decide whether “customer” in two systems means the same concept. They can suggest joins; they cannot guarantee that a measure is defined correctly. Automated classification misses context, such as a free-text field that sometimes holds health data. Recommendations need review by owners.

<a id="tbl-15-4"></a>



Table 15.4: Market examples of active metadata and fabric platforms (December 2026)

| Kind | Open source | Commercial or managed |
|:---|:---|:---|
| Active metadata and catalogs | <span data-product="datahub">DataHub</span>, <span data-product="openmetadata">OpenMetadata</span> | <span data-product="alation">Alation</span>, <span data-product="atlan">Atlan</span>, <span data-product="collibra">Collibra</span>, <span data-product="informatica-idmc">Informatica</span> Cloud Data Governance and Catalog, <span data-product="microsoft-purview">Microsoft Purview</span> |
| Integrated fabric platforms | — | <span data-product="google-cloud-knowledge-catalog">Google Cloud Knowledge Catalog</span> (formerly Dataplex Universal Catalog), <span data-product="ibm-cloud-pak-for-data">IBM Cloud Pak for Data</span>, <span data-product="microsoft-fabric">Microsoft Fabric</span>, <span data-product="qlik-talend-cloud">Talend Data Fabric</span> (Qlik) |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s catalog proposed 2,100 automatic links between columns in its first month. Owners reviewed a sample of 300 and accepted 61 %. The rest joined fields that only looked alike, such as two “status” columns with different codes.

**Why it is needed.** A fabric sold as self-driving integrates wrongly at scale. Automation with review is faster than manual work and safer than blind trust.

> [!WARNING]
>
> ### Common Pitfall
>
> The fabric as a product to buy. An enterprise buys a platform labelled “data fabric” and expects integration to happen by itself. Without owners, definitions and metadata quality, the platform has nothing to act on. A fabric is built from metadata that someone maintains.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the main integration approach for a varied estate.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Consolidate into one platform | Few platforms, migration is affordable | Simple to run; long migration |
> | Fabric over existing platforms | Many platforms that must stay | Less migration; metadata and tooling effort |
> | Mesh products on one platform, fabric for the rest | Mixed estate, some mature domains | Balanced; two models to govern |

<a id="sec-data-product-architecture"></a>

## 15.3 Data Product Architecture

A data product is the unit of value in both mesh and fabric. This section describes what it contains, how its contract is written and how it is versioned and served (<a href="#fig-15-3">Figure 15.3</a>).



<a id="fig-15-3"></a>

![A data product bundles data, code, contract and metadata behind ports](../../assets/diagrams/rendered/ch15-product.png)

*Figure 15.3: A data product bundles data, code, contract and metadata behind ports*



<a id="sec_15_3_1"></a>

### 15.3.1 Data Product

**Definition.** A data product is data offered by an accountable owner with its code, contract, metadata and policies, for others to discover and use.

**Purpose.** It makes shared data reliable enough to build on without asking its producer.

**What it includes.** A product has an owner and a team. It has a contract that states schema, meaning, freshness, quality and terms of use. It has metadata in the catalog and policies for access and retention. It has code that builds it and tests that check it. It is discoverable, addressable by a stable name and usable without manual help. Open standards for product descriptions exist, such as the <span data-source="bitol-odcs-odps">Open Data Product Standard</span>.

**Why it is needed.** Shared tables without these properties are used and then distrusted. Consumers copy them, fix them and create new versions of the truth. A product with a contract replaces those copies with one dependable source.

<a id="sec_15_3_2"></a>

### 15.3.2 Ports and Interfaces

**Definition.** Ports are the defined interfaces through which a data product receives inputs and offers outputs.

**Purpose.** They separate what consumers depend on from how the product is built.

**What it includes.** Input ports connect sources: change streams, files, other products. Output ports offer data in forms that consumers need: tables for analysis, streams for real-time use, interfaces for applications, files for partners. Each output port has its own contract and service level. Internal tables are not ports and may change without notice. A product with several output ports keeps them consistent from one internal model.

<a id="tbl-15-5"></a>



Table 15.5: Output ports of a data product

| Output port | Suits | Typical service level |
|:---|:---|:---|
| Table in the lakehouse | Analysis, reports, training | Freshness in minutes to hours |
| Event stream | Real-time consumers | Latency in seconds |
| Query interface | Applications, small lookups | Response in milliseconds |
| File export | Partners, legacy systems | Daily or on schedule |



**Why it is needed.** Consumers that read internal tables lock the product’s design. Every refactoring then breaks someone. Ports give the owner freedom to change the inside while keeping promises outside.

<a id="sec_15_3_3"></a>

### 15.3.3 Data Contracts

**Definition.** A data contract is an agreement between a product’s owner and its consumers on structure, meaning, quality, service levels and terms of use.

**Purpose.** It makes expectations explicit and testable, and makes changes negotiable.

**What it includes.** The schema states fields, types and keys. Semantics state meaning, units and allowed values. Quality rules state thresholds, such as completeness. Service levels state freshness and availability. Terms state allowed uses, classification and retention. Contracts are written in a machine-readable format, such as the <span data-source="bitol-odcs-odps">Open Data Contract Standard</span>, and checked in pipelines. The *Data Engineering Handbook*, [Chapter 12 (Data Contracts in Code)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code) describes how contracts are tested in code.

<a id="tbl-15-6"></a>



Table 15.6: Sections of a data contract

| Contract section | Example content | Checked by |
|:---|:---|:---|
| Schema | Order identifier, store, amount in euros, event time | Pipeline schema test |
| Semantics | “Amount” includes tax, excludes delivery fees | Review at change; glossary link |
| Quality | Completeness ≥ 99.5 % of orders per day | Quality rule each run |
| Service level | Updated within 15 minutes, available 99.5 % | Product observability |
| Terms | Internal use, class “personal”, kept two years | Policies as code |



A contract is versioned with the product. Each consumer registers against a version, so the owner knows who is affected by a change. The contract also names a support channel and the expected response time for incidents. Many teams start with a short contract that covers schema, freshness and owner, and add semantics and quality rules as consumers ask for them. A contract that nobody tests is a document, not a contract.

**Why it is needed.** Without contracts, consumers discover changes when their reports break. With contracts, the producer’s pipeline fails before a breaking change ships. The conversation then happens before the damage.

<a id="sec_15_3_4"></a>

### 15.3.4 Versioning and Lifecycle of Products

**Definition.** The lifecycle of a data product runs from proposal through development, release, evolution, deprecation and retirement; versioning marks incompatible changes.

**Purpose.** It lets products change without breaking consumers and lets them end without leaving orphans.

**What it includes.** Compatible changes, such as a new optional field, keep the version. Incompatible changes create a new major version that runs beside the old one for an agreed period. Deprecation is announced with a date, and consumers are listed from usage metadata. Retirement removes the product, its storage and its access, and records the decision. Products without consumers for a period are reviewed for retirement.

**Why it is needed.** Products that never end accumulate like databases without owners. Products that change without versions break trust. A lifecycle keeps the catalog small and reliable.

<a id="sec_15_3_5"></a>

### 15.3.5 Product Quality and Observability

**Definition.** Product observability is the continuous measurement of a data product against its contract: freshness, volume, schema, quality and usage.

**Purpose.** It shows owners and consumers whether the product keeps its promises.

**What it includes.** Each product publishes measurements: last update, row counts, quality rule results, schema version and number of consumers. Breaches alert the owner and appear in the catalog. Consumers can check a product’s state before using it. <a href="ch22-data-operations-observability.md#sec-data-operations-observability">Chapter 22</a> describes data observability across the platform. A score of trust, built from these measurements, helps consumers choose between products.

**Example.** The retailer’s catalog page for each product shows five figures: freshness, completeness, open incidents, consumers and contract version. Products that breach their contract for three days lose their “certified” mark until the owner fixes them.

**Why it is needed.** A product that silently degrades is worse than no product, because consumers trust it. Observability keeps the trust earned.

> [!WARNING]
>
> ### Common Pitfall
>
> Every table a product. A domain labels all its tables as data products to meet a target. Consumers cannot tell which ones have owners and contracts. The label loses its meaning. A product is defined by its contract and owner, not by its name.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what qualifies as a data product.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Any published table with an owner | Early stage, encourage publication | Many products; uneven quality |
> | Owner, contract and observability required | Platform can enforce checks | Trustworthy products; slower start |
> | Certified tier on top of published data | Mixed maturity | Two tiers; consumers must understand them |

<a id="sec-self-serve-data-platform"></a>

## 15.4 The Self-Serve Data Platform

A mesh is only as good as the platform under it. This section describes what a self-serve data platform offers, how it enforces rules and how it is run as a product (<a href="#fig-15-4">Figure 15.4</a>).



<a id="fig-15-4"></a>

![The self-serve platform offers capabilities as products to domain teams](../../assets/diagrams/rendered/ch15-platform.png)

*Figure 15.4: The self-serve platform offers capabilities as products to domain teams*



<a id="sec_15_4_1"></a>

### 15.4.1 Self-Serve Data Platform

**Definition.** A self-serve data platform gives domain teams the capabilities to build, run and share data products without platform experts for each step.

**Purpose.** It lowers the cost of a good product so that domains can own data without becoming platform engineers.

**What it includes.** Capabilities include storage and compute, pipeline frameworks, orchestration, a catalog, quality checks, access control, observability and sharing. They are offered through templates, interfaces and documentation. The *Solutions Architecture Handbook* describes platforms as products in general ([Section 17.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_17_2)). A data platform applies the same ideas to data: users, value, roadmap and service levels.

**Why it is needed.** Without self-service, each domain needs its own platform specialists. Few domains can afford them, and those that can build incompatible stacks. A shared platform makes ownership affordable and consistent.

<a id="sec_15_4_2"></a>

### 15.4.2 Golden Paths for Data Products

**Definition.** A golden path is a supported, documented way to build a common kind of data product with the platform’s tools.

**Purpose.** It makes the right way the easy way.

**What it includes.** A template creates a product skeleton with storage, pipeline, contract, tests, catalog entry and access policies. Defaults apply global rules, such as encryption and classification. The path covers the most common cases, such as a source-aligned table from change data capture. Teams may leave the path when they need to, with support and review. Paths are maintained as products, with versions.

<a id="tbl-15-7"></a>



Table 15.7: Golden paths for data products

| Golden path | Creates | Built-in rules |
|:---|:---|:---|
| Source-aligned product from CDC | Stream, raw and cleaned tables, contract | Classification, masking defaults, retention |
| Aggregate product from other products | Pipeline, gold table, contract | Lineage, quality checks, owner required |
| Product with query interface | Table plus serving store and interface | Access policy, rate limits, service level |



**Why it is needed.** Without golden paths, every product starts from a blank page. Teams copy an old product with its mistakes. A path spreads good practice by default.

<a id="sec_15_4_3"></a>

### 15.4.3 Policies as Code

**Definition.** Policies as code express governance rules in a machine-readable form that the platform evaluates automatically.

**Purpose.** They make governance continuous and consistent instead of a review at the end.

**What it includes.** Rules cover classification, access, masking, retention, residency and contract requirements. They run at publication, at query time and on schedule. A product without an owner fails publication. A column tagged as personal data is masked for users without the right purpose. A table past its retention is flagged for deletion. The rules come from governance; the platform team implements them; domains see the results.

**Why it is needed.** Manual reviews do not scale to hundreds of products and thousands of changes. Rules in code apply to every change, every time, and leave evidence.

<a id="sec_15_4_4"></a>

### 15.4.4 Tenancy and Cost for Domains

**Definition.** Tenancy and cost for domains define how platform resources are separated between domains and how costs are attributed to them.

**Purpose.** They give domains autonomy and responsibility for what they use.

**What it includes.** Each domain gets workspaces, storage locations, compute pools and quotas. Costs are tagged per product and per domain. Reports show each domain its spending. Chargeback bills domains; showback only informs them. Shared capabilities are funded centrally. <a href="ch19-performance-scale-cost.md#sec-performance-scale-cost">Chapter 19</a> describes cost governance across the platform.

**Why it is needed.** When costs are invisible, domains build products that nobody uses and keep them running. When costs are visible, owners retire what has no consumers.

<a id="sec_15_4_5"></a>

### 15.4.5 Measuring the Platform

**Definition.** Measuring the platform means tracking whether it makes data products cheaper, faster and better.

**Purpose.** It shows whether the investment pays off and where to improve.

**What it includes.** Useful measures include the time to a first product for a new team and the number of products on golden paths. Others are the share of products meeting their contracts, platform availability and the satisfaction of domain teams. Adoption is a weak measure alone, because it can be mandated. Lead time for a change in a product shows whether the platform speeds work.

<a id="tbl-15-8"></a>



Table 15.8: Market examples of data product platforms (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Unified data platforms | — | <span data-product="databricks">Databricks</span> Data Intelligence Platform, <span data-product="google-bigquery">Google Cloud BigQuery</span>, <span data-product="microsoft-fabric">Microsoft Fabric</span>, <span data-product="snowflake">Snowflake</span> AI Data Cloud |
| Developer portals for data products | <span data-product="backstage">Backstage</span> | Commercial data product marketplaces in catalog suites |
| Data product description standards | <span data-source="bitol-odcs-odps">Open Data Contract Standard</span>, Open Data Product Standard | — |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer measured the time from a domain’s request to its first product in production. It fell from about eleven weeks for the first product to about three weeks for the ninth, as golden paths matured.

**Why it is needed.** A platform measured by its features grows features. A platform measured by its users’ outcomes grows what helps them.

> [!WARNING]
>
> ### Common Pitfall
>
> A platform built before its users. A platform team spends a year building a complete data platform before any domain uses it. The first domain needs something the platform lacks and builds around it. Build the platform with its first products, path by path.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how domains pay for the data platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central funding, no cost visibility | Early adoption, few products | Easy start; waste grows unseen |
> | Showback per domain and product | Most enterprises | Visibility without friction; relies on goodwill |
> | Chargeback per domain and product | Mature platform, cost discipline needed | Strong incentives; administrative effort, disputes |

<a id="sec-sharing-and-data-spaces"></a>

## 15.5 Sharing and Data Spaces

Data products do not stop at the enterprise’s edge. Suppliers, partners, franchisees and authorities need data too. This section describes sharing architectures and data spaces, where rules travel with the data (<a href="#fig-15-5">Figure 15.5</a>).



<a id="fig-15-5"></a>

![In a data space, participants share data under agreed rules through connectors](../../assets/diagrams/rendered/ch15-spaces.png)

*Figure 15.5: In a data space, participants share data under agreed rules through connectors*



<a id="sec_15_5_1"></a>

### 15.5.1 Data Sharing Architectures

**Definition.** Data sharing architectures define how data is made available to parties outside the owning organization.

**Purpose.** They decide control, cost and risk of every external flow.

**What it includes.** Options range from file exports and interfaces to zero-copy shares of tables and clean rooms. A clean room lets two parties combine data for agreed analyses without seeing each other’s records. Each option differs in freshness, control, revocability and the partner’s technical needs. All external flows appear in the flow view, with contracts and legal agreements. The *Security Architecture Handbook* covers protection of shared data and clean rooms ([Section 14.5](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-securing-analytics)).

<a id="tbl-15-9"></a>



Table 15.9: Data sharing architectures compared

| Option | Control after sharing | Freshness | Partner needs |
|:---|:---|:---|:---|
| File export | None | Batch | Any |
| Interface | Per request | Current | Integration work |
| Zero-copy share | Revocable, logged | Current | Compatible platform or protocol |
| Clean room | Only agreed outputs | Per analysis | Same clean room service |



**Why it is needed.** External flows are where personal data and trade secrets leave. <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> told of a nightly export that ran for three years without a contract. A designed sharing architecture prevents such flows.

<a id="sec_15_5_2"></a>

### 15.5.2 Data Spaces

**Definition.** A data space is a federated environment in which independent organizations share data under common rules. Each organization keeps control of its own data.

**Purpose.** It enables data exchange between many parties without a central owner of all data.

**What it includes.** Participants run connectors that publish offers and enforce usage policies. A shared catalog lists offers. Identity services establish trust between participants. Usage policies travel with the data, such as “only for forecasting, delete after 90 days”. Reference models, such as that of the International Data Spaces Association, and open protocols define these roles. European initiatives promote common data spaces for sectors such as mobility, health and manufacturing.

**Why it is needed.** Bilateral agreements with every partner do not scale. A data space sets rules once, and each new participant accepts them. For a retailer with many suppliers, this can replace dozens of custom exchanges.

<a id="sec_15_5_3"></a>

### 15.5.3 Usage Control

**Definition.** Usage control enforces rules on how data may be used after access has been granted.

**Purpose.** It extends access control from “who may read” to “what may be done”.

**What it includes.** Policies express purpose, duration, location, onward sharing and deletion. Enforcement happens in connectors, in clean rooms or by contract with audit. Technical enforcement is strongest inside controlled environments. Once data reaches a partner’s own systems, enforcement relies on agreements and audits. Policies are written in machine-readable languages where possible.

**Why it is needed.** Partners who receive data for one purpose are tempted to use it for others. Usage control makes the agreed purpose explicit and, where possible, technical.

<a id="sec_15_5_4"></a>

### 15.5.4 Regulatory Drivers for Sharing

**Definition.** Regulatory drivers for sharing are laws that require, enable or limit the exchange of data between organizations.

**Purpose.** They make some sharing obligatory and set conditions for the rest.

**What it includes.** In the European Union, the <span data-source="eu-regulation-2023-2854">Data Act</span> gives users of connected products rights to access and share data those products generate. The <span data-source="eu-regulation-2022-868">Data Governance Act</span> sets rules for data intermediaries and reuse of public data. Privacy law limits sharing of personal data to lawful purposes. Sector rules, such as for payments, require open interfaces. The *Data Governance Handbook*, [Chapter 13 (Sovereignty, Transfers and Sharing)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing) covers the obligations; architecture provides the means.

**Why it is needed.** An enterprise that learns of a sharing obligation late builds a one-off export under pressure. An enterprise that already has a sharing architecture adds a new consumer with a contract.

<a id="sec_15_5_5"></a>

### 15.5.5 Choosing a Sharing Pattern

**Definition.** Choosing a sharing pattern means matching each external need with an option that fits control, freshness, partner capability and legal terms.

**Purpose.** It replaces ad hoc exports with deliberate designs.

**What it includes.** The architect starts from the purpose and the class of the data. Restricted personal data favours clean rooms or aggregated outputs. Commercial data with many partners favours a data space or shares. Partners with limited systems may still need files, with contracts and monitoring.

<a id="tbl-15-10"></a>



Table 15.10: Market examples of data sharing (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Table sharing | <span data-product="delta-sharing">Delta Sharing</span> (open protocol) | <span data-product="amazon-sagemaker-catalog">Amazon DataZone</span> and SageMaker Catalog sharing, <span data-product="google-bigquery">BigQuery</span> sharing, <span data-product="snowflake">Snowflake</span> Secure Data Sharing |
| Data clean rooms | — | <span data-product="aws-clean-rooms">AWS Clean Rooms</span>, Google Cloud BigQuery data clean rooms, Snowflake Data Clean Rooms |
| Data marketplaces | — | <span data-product="aws-data-exchange">AWS Data Exchange</span>, <span data-product="databricks">Databricks</span> Marketplace, Snowflake Marketplace |
| Data space connectors | <span data-product="eclipse-dataspace-components">Eclipse Dataspace Components</span> | Commercial connectors certified for data spaces |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer shares weekly sales and stock by product with about 120 suppliers. It replaced 31 supplier extract files with shares of an aggregate product that contains no customer data. Two promotion analyses with a large supplier run in a clean room, where only results by store and week leave.

**Why it is needed.** Without a rule, each partner request becomes a new export. With a rule, most requests map to an existing pattern, and only new purposes need design.

> [!WARNING]
>
> ### Common Pitfall
>
> Sharing raw data to save time. A team gives a partner access to a detailed table because building an aggregate takes weeks. The table includes customer identifiers the partner never needed. Share the minimum that serves the purpose, as governance requires.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to exchange data with many suppliers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Bilateral files or interfaces per supplier | Few suppliers, varied needs | Flexible; effort grows with each supplier |
> | Shares of one aggregate product | Suppliers use compatible platforms or protocols | One product, revocable; protocol dependency |
> | Join a sector data space | Many partners, shared rules exist | Scales; governance and connector effort |

<a id="sec-first-twelve-data-products"></a>

## 15.6 Worked Example — The First Twelve Data Products

**Context and constraints.** After the lakehouse went live, the reference retailer had one platform and about 2,400 tables. Analysts still asked the central team for new data and waited weeks. The chief data officer wanted products with owners, starting with the four domains: Commerce, Merchandising, Supply Chain and Finance. Available stock, owned by Supply Chain, already existed as the first product. The aim for the first year was a set of products that covered the most frequent questions. The central platform team of 14 would support; about 30 data engineers worked in domains.

**Alternatives considered.** The data office compared three ways to choose the first products.

<a id="tbl-15-11"></a>



Table 15.11: Options considered for choosing the first data products

| Option | Strength | Weakness | Verdict |
|:---|:---|:---|:---|
| Convert the most used tables into products | Fast, based on usage | Copies old designs and their faults | Rejected |
| Each domain proposes products freely | High ownership | Overlaps, gaps in shared data | Rejected |
| Products chosen from the top questions, owners by domain | Covers real needs, clear ownership | Needs a review of questions first | Chosen |



**Decision.** The office listed the 50 most frequent questions from report usage and request tickets. It grouped them into twelve products, including the existing stock product, and gave each new one to the domain that knew the data best. Each product used a golden path and an Open Data Contract Standard description. Global rules, such as identifiers and classes, came from governance.

**Outcome.** Twelve products were designed with owners and contracts in the first year. Nine were live by the end of the second year; three remained in pilot.

<a id="tbl-15-12"></a>



Table 15.12: The first twelve data products by domain

| Domain | Products | State at end of year two |
|:---|:---|:---|
| Commerce | Online orders, customer, loyalty members | Live, live, pilot |
| Merchandising | Product, price, promotions | Live, live, live |
| Supply Chain | Available stock, goods movements, supplier deliveries | Live, live, pilot |
| Finance | Net sales, gross margin, store costs | Live, live, pilot |





<a id="fig-15-6"></a>

![Twelve products chosen from the top questions; two kept their own net sales. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch15-worked.png)

*Figure 15.6: Twelve products chosen from the top questions; two kept their own net sales. Dashed arrows: the failure path*



**Costs and measures.** The products took about 40 % of the domain engineers’ time in the first year. Three of the four domains appointed a product owner for data, a role that had not existed before. Supply Chain needed the longest: its goods movements product needed a second export from the warehouse system’s change feed of <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>. That export carried movement types the stock flow had not needed. Time to a first product fell from about eleven weeks to about three. Requests to the central team for new data fell by about half. Each live product shows its freshness, completeness and consumers in the catalog (<a href="#fig-15-6">Figure 15.6</a>).

**Failure scenario.** In the second year, a finance reconciliation compared the gross margin product with the online orders product. They disagreed on net sales by about 2 % for online channels. Both products passed their quality checks. Commerce computed net sales after returns registered in the web shop. Finance computed it after returns booked in the ledger, which included returns brought to stores. Both were correct by their own definitions. Reports had used four definitions of net sales before the products; these were two of them. The *Data Engineering Handbook*, [Chapter 13 (Building Data Products)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch13-building-data-products.md#sec-building-data-products) recounts it.

The products had copied the disagreement instead of resolving it. Both computed net sales in their own pipelines, before the semantic layer, so its single definition never applied. The data governance office linked the glossary term for net sales to the semantic layer’s existing metric. It also asked for a separate measure, “web returns”, for the Commerce view. The contracts of both products now reference the glossary term. The platform added a rule: a product that publishes a measure named in the glossary must take it from the semantic layer’s metric. Otherwise it must pass a reconciliation test against that metric before publication. The review noted that mesh had made the conflict visible within months. In the old reports, it had lasted years.

> [!NOTE]
>
> ### Review Checklist — Data Mesh, Fabric and Data Products
>
> - □ The degree of decentralization was chosen from domain capacity, platform maturity and scale.
> - □ Every data product has an owner, a contract, output ports and catalog metadata.
> - □ Shared identifiers, reference data and measures come from governance.
> - □ Global rules are enforced as policies in the platform.
> - □ Golden paths exist for the most common kinds of product.
> - □ Products have versions, deprecation dates and retirement rules.
> - □ Product observability shows freshness, quality and consumers.
> - □ Costs are visible per domain and per product.
> - □ External sharing uses designed patterns with contracts; raw data is not shared by default.

*Developed as a case:* [Twelve data products and a feed that went quiet](https://cesarcastrocuba.github.io/docforge-data-architecture/site/data-products/index.html).

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- A data product is data with an owner, a contract and ports, usable without asking.
- Data mesh moves ownership of analytical data to domains on a self-serve platform under federated rules.
- Data fabric connects platforms through active metadata, but cannot decide meaning without owners.
- Contracts make expectations testable and move conflicts to the moment of change.
- Golden paths and policies as code make good products the easy option.
- Shared measures and identifiers must come from governance, or products repeat old disagreements.
- Sharing outside the enterprise uses patterns with control: shares, clean rooms and data spaces.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  Which conditions should hold before an enterprise adopts a full data mesh (<a href="#sec-data-mesh-architecture">Section 15.1</a>)?
2.  What can active metadata automate, and what can it not decide (<a href="#sec-data-fabric">Section 15.2</a>)?
3.  What does a data contract contain, and how is it enforced (<a href="#sec-data-product-architecture">Section 15.3</a>)?
4.  How does a golden path spread good practice across domains (<a href="#sec-self-serve-data-platform">Section 15.4</a>)?
5.  Why did two correct products disagree on net sales, and which rule prevents it now (Section 15.6)?

<a id="sec_15_8"></a>

## 15.8 Further Reading

<!-- library:further-reading ch15 -->

- Dehghani, Z. *Data Mesh: Delivering Data-Driven Value at Scale*. O’Reilly Media, 2022.
- Dehghani, Z. “How to Move Beyond a Monolithic Data Lake to a Distributed Data Mesh”. martinfowler.com, 2019.
- Bitol project, Linux Foundation AI and Data. Open Data Contract Standard and Open Data Product Standard. bitol.io.
- International Data Spaces Association. *IDS Reference Architecture Model (IDS-RAM)*, Release 2026-3. IDSA, October 2026.
- Regulation (EU) 2023/2854. *Data Act*. 2023.
- European Parliament and Council. *Regulation (EU) 2022/868 (Data Governance Act)*. Official Journal of the EU, 2022.
- Skelton, M. and Pais, M. *Team Topologies*. IT Revolution, 2019.

<!-- /library -->

---

← [14. Data Integration and Streaming](ch14-data-integration-streaming.md) · [Contents](../../README.md) · [16. Data Security Architecture](ch16-data-security-architecture.md) →
