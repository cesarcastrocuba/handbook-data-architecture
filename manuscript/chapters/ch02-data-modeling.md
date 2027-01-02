← [1. Data Architecture Foundations](ch01-data-architecture-foundations.md) · [Contents](../../README.md) · [3. Choosing Data Stores](ch03-choosing-data-stores.md) →

<a id="sec-data-modeling"></a>

# 2. Data Modeling

A model is a promise about what data means. An order has one customer. A price is valid from a date. A product belongs to one category. Every report, interface and query relies on such promises, usually without saying so. When the promise is wrong or unwritten, each team invents its own, and the numbers stop agreeing. Modeling is old, and its techniques are well known. What has changed is the number of places a model must serve: operational tables, analytical stars, integration layers, documents, keys and graphs. This chapter covers the three levels of a model, relational design and dimensional modeling. It then covers integration models such as Data Vault, and models for stores that are not relational. It closes with one order, modeled three times for three purposes.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A new system or platform needs a data model and the team argues about tables before concepts.
> - Reports from different teams disagree on simple measures such as sales or margin.
> - An analytical platform must integrate many sources whose models change often.
> - A team moves data into a document, key-value or graph store and asks how to model it.
> - You must review a model and need criteria beyond personal taste.

> [!TIP]
>
> ### Key Takeaway
>
> Model concepts first, structure second and storage last. Normalize where data is written, shape it for reading where it is read, and keep the meaning the same across all levels.

<a id="sec-conceptual-logical-physical"></a>

## 2.1 Conceptual, Logical and Physical Models

Models exist at three levels. Each answers a different question and has a different audience. This section describes the levels and how to move between them (<a href="#fig-2-1">Figure 2.1</a>).



<a id="fig-2-1"></a>

![Three levels of a model answer three questions](../../assets/diagrams/rendered/ch02-levels.png)

*Figure 2.1: Three levels of a model answer three questions*



<a id="sec_2_1_1"></a>

### 2.1.1 Conceptual Model

**Definition.** A conceptual model names the business concepts and the relationships between them, without attributes or technology.

**Purpose.** It creates a shared vocabulary between business and technical people.

**What it includes.** Concepts such as customer, order, product, store and supplier. Relationships with their cardinality in words: “a customer places zero or more orders”. Definitions in one or two sentences each. A diagram of perhaps 15 to 40 concepts for a domain. The *Enterprise Architecture Handbook* describes the enterprise information model, which is a conceptual model across domains ([Section 10.1 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-model)). At solution level, the conceptual model covers one domain or one system.

**Why it is needed.** Disagreements about data are usually disagreements about meaning. Is a returned order still an order? Is a loyalty member a customer if they never bought anything? A conceptual model settles these questions before they become columns.

<a id="sec_2_1_2"></a>

### 2.1.2 Logical Model

**Definition.** A logical model adds attributes, identifiers and rules to the concepts, independent of any database engine.

**Purpose.** It defines the structure that every implementation must respect.

**What it includes.** Entities with attributes and their types in business terms: amount in euros, date, text up to 200 characters. Identifiers that make each instance unique. Relationships with exact cardinality and optionality. Business rules such as “an order line has a quantity above zero”. In relational work, the logical model is normalized (<a href="#sec-relational-modeling-normalization">Section 2.2</a>). For other stores, it still describes the entities and rules, and the physical model then decides how they are grouped.

**Why it is needed.** Without a logical model, the physical model of the first system becomes the standard by accident. Its compromises, made for one engine, are copied into every interface and every report.

<a id="sec_2_1_3"></a>

### 2.1.3 Physical Model

**Definition.** A physical model describes how the logical model is implemented in a specific engine: tables, columns, types, indexes, partitions, documents or keys.

**Purpose.** It turns the structure into something that performs well and can be operated.

**What it includes.** Tables and columns with engine types. Primary and foreign keys, indexes and partitions. Denormalized columns added for speed. Document shapes, key patterns or graph labels for other families. Storage settings such as compression and tablespaces. The physical model is generated as code, usually as schema definitions in data definition language, DDL, kept in the repository.

<a id="tbl-2-1"></a>



Table 2.1: Market examples of data modeling tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Commercial modeling tools | <span data-product="er-studio">ER/Studio</span>, <span data-product="erwin-data-modeler">erwin Data Modeler</span>, <span data-product="sqldbm">SqlDBM</span> | Three levels, forward and reverse engineering, team repositories |
| Tools for non-relational stores | <span data-product="hackolade-studio">Hackolade Studio</span> | Document, key-value, graph and schema formats |
| Free or open-source tools | <span data-product="dbdiagram">DBML with dbdiagram</span>, <span data-product="oracle-sql-developer-data-modeler">Oracle SQL Developer Data Modeler</span> (free), <span data-product="pgmodeler">pgModeler</span> | Text or desktop models; fewer team features |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** The physical model decides performance and cost. Two physical models of the same logical model can differ by a factor of a hundred in query time. Keeping it separate from the logical model lets each be changed for its own reasons.

<a id="sec_2_1_4"></a>

### 2.1.4 Moving between Levels

**Definition.** Moving between levels means deriving the logical model from the conceptual one and the physical model from the logical one, and keeping the links.

**Purpose.** It keeps meaning intact as structure and storage change.

**What it includes.** Forward engineering generates logical and physical models from the level above. Reverse engineering reads an existing database and recovers a physical and then a logical model. Traceability keeps the link: each table points to its entity, each entity to its concept. Changes start at the highest level they touch. A new attribute starts in the logical model. A new index starts in the physical model.

**Why it is needed.** Teams often change the database directly. The logical model then becomes fiction, and the next system built from it is wrong. A change that starts at the right level keeps all three true.

<a id="sec_2_1_5"></a>

### 2.1.5 Canonical and Shared Models

**Definition.** A canonical model is one logical model used as the common format for exchanging data between systems.

**Purpose.** It reduces the number of translations between systems.

**What it includes.** With ten systems and no canonical model, up to 90 translations may be needed. With one canonical model, each system needs one translation to it. The cost is a model that everyone must agree on and that changes slowly. A lighter form shares only the concepts that cross many boundaries, such as customer, product and store, and leaves the rest to domains. The *Solutions Architecture Handbook* compares the options for integration ([Section 8.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch08-architecture-frameworks-methods-and-standards.md#sec_8_3)).

**Why it is needed.** A full canonical model for everything becomes a bottleneck that no team can change. No shared model at all leads to dozens of slightly different customers. Most enterprises do best with a small shared core.

**Example.** The retailer’s ordering team started its new order platform with a conceptual model of 11 concepts on one page. Two meetings were spent on one question: does a marketplace sale create an order of the retailer or of the seller? The answer, “both, with different owners”, produced two concepts. The logical model that followed had 23 entities. The first physical model had 31 tables.

> [!WARNING]
>
> ### Common Pitfall
>
> Starting with tables. A team opens a database tool and creates tables in the first meeting. The structure is fixed before anyone agrees on meaning. Six months later, the column “status” holds 14 values, and three of them mean “cancelled”. Spend the first meeting on concepts and definitions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much of the model is shared across systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full canonical model | Few systems, stable domain | One format; slow to change, central bottleneck |
> | Shared core of key concepts | Most enterprises | Agreement where it matters; domains keep freedom |
> | No shared model, mappings per interface | Very independent systems | Fast locally; many translations and drift |

<a id="sec-relational-modeling-normalization"></a>

## 2.2 Relational Modeling and Normalization

The relational model has been the default for operational data for fifty years. This section covers its core ideas and the discipline of normalization (<a href="#fig-2-2">Figure 2.2</a>).



<a id="fig-2-2"></a>

![Normalization removes redundancy where data is written](../../assets/diagrams/rendered/ch02-normalize.png)

*Figure 2.2: Normalization removes redundancy where data is written*



<a id="sec_2_2_1"></a>

### 2.2.1 Entities, Keys and Relationships

**Definition.** In the relational model, data is held in relations, or tables, of rows; each row is identified by a key, and relationships are expressed by keys that refer to other rows.

**Purpose.** It gives data a structure that any query can combine, without fixed access paths.

**What it includes.** Edgar F. Codd described the model in 1970. Tables have columns with types. A primary key identifies each row. A foreign key in one table refers to the primary key of another. Relationships of one to many are expressed by a foreign key on the “many” side. Many-to-many relationships need a table of their own, such as order line between order and product. Structured Query Language, SQL, standardized as <span data-source="iso-iec-9075">ISO/IEC 9075</span>, expresses queries over any combination.

**Why it is needed.** The strength of the relational model is that queries do not need to be known in advance. A question nobody planned can be answered by a join. Most other families give up this freedom for speed or scale.

<a id="sec_2_2_2"></a>

### 2.2.2 Normal Forms

**Definition.** Normal forms are rules that remove redundancy from relational tables so that each fact is stored once.

**Purpose.** They prevent anomalies: contradictory copies after an update, lost facts after a delete, and impossible inserts.

**What it includes.** First normal form: each column holds one value, with no repeating groups. Second normal form: every non-key column depends on the whole key. Third normal form: no non-key column depends on another non-key column. Boyce-Codd normal form tightens the third for tables with overlapping keys. Fourth and fifth normal forms handle multi-valued and join dependencies, which are rare in practice. Operational models usually aim for third normal form.

<a id="tbl-2-2"></a>



Table 2.2: Normal forms and the anomalies they prevent

| Form | Rule in short | Anomaly it prevents | Example of violation |
|:---|:---|:---|:---|
| First | One value per cell | Searching inside lists | “Phone numbers” column with three numbers |
| Second | Depends on the whole key | Updating a fact in many rows | Product name in an order line table keyed by order and product |
| Third | Depends only on the key | Contradictory derived facts | Category name stored beside the category key on a product |
| Boyce-Codd | Every determinant is a key | Rare update anomalies | Overlapping candidate keys in schedules |



**Why it is needed.** A customer’s address stored in five tables will be changed in four of them. The fifth then sends a parcel to the old address. Normalization is the simplest defence against such errors in data that changes.

<a id="sec_2_2_3"></a>

### 2.2.3 Denormalization

**Definition.** Denormalization deliberately stores a fact more than once to make reading faster.

**Purpose.** It trades write complexity and storage for fewer joins at read time.

**What it includes.** Copies of a name or price in a table that is read often. Precomputed totals, such as the value of an order stored with the order. Materialized views that keep a joined result up to date. The rule is to denormalize after measurement, not by habit. Each copy needs a way to stay correct: a trigger, a transaction or a rebuild. Some copies are not redundancy at all. The price on an order line is the price at the time of sale, a fact of its own.

**Why it is needed.** A fully normalized model can need ten joins for one screen. Selective denormalization removes the slowest joins. Unmeasured denormalization brings back the anomalies normalization removed.

<a id="sec_2_2_4"></a>

### 2.2.4 Natural and Surrogate Keys

**Definition.** A natural key is an identifier taken from the business, such as a product code; a surrogate key is an identifier generated by the system without business meaning.

**Purpose.** The choice decides how stable identifiers are when the business changes.

**What it includes.** Natural keys are meaningful and avoid lookups. They change more often than expected: a supplier renumbers products, a country changes its tax numbers. Surrogate keys never change, but need a unique constraint on the natural key to prevent duplicates. Universally unique identifiers can be generated anywhere without coordination. Version 7, defined in <span data-source="rfc-9562">RFC 9562</span>, orders them by time and keeps indexes compact.

**Why it is needed.** The retailer’s acquired chain used the same product codes for different products. Every system that had used the product code as key needed a migration. Surrogate keys with a unique constraint on the natural key would have made the merger a matter of mapping.

<a id="sec_2_2_5"></a>

### 2.2.5 Time in the Model

**Definition.** Time in the model is the representation of when facts were true in the business and when they were recorded in the system.

**Purpose.** It allows history, corrections and audits without losing information.

**What it includes.** Valid time records when a fact was true in the business, such as a price valid from 1 March. Transaction time records when the system knew it. A bitemporal model keeps both and can answer “what did we believe on 10 March about the price on 1 March?”. SQL:2011 added system-versioned and application-time tables to the standard. Simpler designs keep a history table or an append-only log.

**Why it is needed.** Prices, addresses and contracts change. A model that overwrites them cannot explain an old invoice. Regulators and auditors ask exactly that kind of question.

**Example.** The retailer’s price table held one price per product and overwrote it at each change. An auditor asked why a customer had paid 49.99 euros for a jacket marked 39.99 in a store. Nobody could answer, because the history was gone. The new model keeps valid time and transaction time for prices. The same question now takes one query.

> [!WARNING]
>
> ### Common Pitfall
>
> Normalization as a goal in itself. A team normalizes an analytical model to fifth normal form. Every report needs 15 joins, and analysts build their own flat copies in spreadsheets. Normalize where data is written. Shape it for reading where it is read.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the key strategy for a new operational model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Natural keys | Stable codes owned by the enterprise | Readable, fewer joins; costly if codes change |
> | Surrogate keys with unique natural key | Most entities | Stable; one more column and lookup |
> | Time-ordered unique identifiers | Distributed creation, many writers | No coordination; larger keys, less readable |

<a id="sec-dimensional-modeling"></a>

## 2.3 Dimensional Modeling

Analytical questions have a common shape: a measure, cut by several dimensions. Dimensional modeling designs tables for that shape. This section covers its main elements (<a href="#fig-2-3">Figure 2.3</a>).



<a id="fig-2-3"></a>

![A star schema puts measures in the centre and context around them](../../assets/diagrams/rendered/ch02-star.png)

*Figure 2.3: A star schema puts measures in the centre and context around them*



<a id="sec_2_3_1"></a>

### 2.3.1 Facts and Dimensions

**Definition.** A fact table records measurable events; a dimension table describes the context of those events.

**Purpose.** The split matches how people ask analytical questions: how much, by what.

**What it includes.** Facts hold numeric measures, such as quantity, amount and margin, and keys to dimensions. Dimensions hold descriptive attributes, such as product name, category, brand, store region and calendar month. Facts are long and narrow. Dimensions are short and wide. Ralph Kimball popularized the approach in the 1990s. It remains the most common shape in warehouses and lakehouses.

**Why it is needed.** Business users understand a star at first sight. Query engines optimize it well. A model that reflects the questions people ask is used. A model that reflects the source systems is copied into spreadsheets.

<a id="sec_2_3_2"></a>

### 2.3.2 Star and Snowflake Schemas

**Definition.** A star schema joins a fact table directly to flat dimension tables; a snowflake schema normalizes the dimensions into further tables.

**Purpose.** The choice balances simplicity of querying against redundancy in dimensions.

**What it includes.** In a star, the product dimension holds category and brand as columns, repeated for each product. In a snowflake, category and brand become tables of their own. Stars are easier to query and usually faster in columnar engines, which compress repeated values well. Snowflakes save little space and add joins. Most designs use stars, with an occasional snowflake for a large, shared hierarchy.

**Why it is needed.** Normalizing dimensions out of habit adds joins that every report pays for. Columnar storage has removed the main reason for snowflakes, which was storage cost.

<a id="sec_2_3_3"></a>

### 2.3.3 Grain

**Definition.** The grain of a fact table states exactly what one row represents.

**Purpose.** It prevents double counting and mixed levels of detail.

**What it includes.** Examples: “one row per order line per day”, “one row per product per store per day for stock”, “one row per payment”. The grain is stated before choosing dimensions or measures. The finest practical grain is usually best, because coarser views can be derived from it but not the reverse. Facts of different grain go into different tables. Three kinds of fact tables are common: transaction facts, periodic snapshots and accumulating snapshots for processes with milestones.

**Why it is needed.** A table that mixes order headers and order lines counts the delivery charge once per line. Total revenue is then wrong by exactly the amount nobody notices. A stated grain makes such errors visible in review.

<a id="sec_2_3_4"></a>

### 2.3.4 Slowly Changing Dimensions

**Definition.** A slowly changing dimension is a dimension whose attributes change over time and whose history must be handled by a stated rule.

**Purpose.** It decides whether facts are reported with the context at the time of the event or with the current context.

**What it includes.** Type 1 overwrites the attribute, and history is lost. Type 2 adds a new row with validity dates, and each fact points to the version valid at its time. Type 3 keeps the previous value in an extra column. Other types combine these. A store moving from one region to another is a typical case. Under type 1, last year’s sales move to the new region. Under type 2, they stay with the old one.

<a id="tbl-2-3"></a>



Table 2.3: Types of slowly changing dimensions

| Type | Mechanism | History | Typical use |
|:---|:---|:---|:---|
| 1 | Overwrite | None | Corrections of errors |
| 2 | New row with validity dates | Full | Region, category, segment |
| 3 | Previous value in a column | One step | Recent reorganizations |
| Mixed | Type 2 with current value column | Full and current | Reports in both views |



**Why it is needed.** Business users ask both questions: “how did the region perform under its old stores?” and “how do today’s regions compare year on year?”. A dimension with the wrong type answers only one of them.

<a id="sec_2_3_5"></a>

### 2.3.5 Conformed Dimensions and the Bus Matrix

**Definition.** A conformed dimension has the same meaning and keys in every fact table that uses it; the bus matrix maps processes to the dimensions they share.

**Purpose.** Conformed dimensions let measures from different processes be compared.

**What it includes.** Date, product, store and customer used by sales, stock, returns and deliveries. The bus matrix is a table with business processes as rows and dimensions as columns. It shows which dimensions must be conformed first. Each data mart built on it can be combined with the others. The approach lets a warehouse grow process by process.

**Why it is needed.** Without conformed dimensions, sales use one product hierarchy and stock another. Stock cover in days cannot be computed, because the two sides do not join. The bus matrix makes this risk visible on one page.

**Example.** The retailer’s buyers wanted sales and stock in one report. Sales were modeled by order line and day, stock by product, location and day. The product dimension had been built twice, with categories that differed in 3 % of products. Conforming the product dimension took six weeks. After that, stock cover could be reported for all 240,000 variants.

> [!WARNING]
>
> ### Common Pitfall
>
> Mixed grain. A team adds order-level discounts to a fact table of order lines. Each line now carries the full discount, and total discounts are multiplied by the average number of lines. State the grain in the table’s description and reject columns that do not fit it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle history in a dimension.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Type 1, overwrite | History is irrelevant or the change is a correction | Simple; old reports change silently |
> | Type 2, new row per change | History matters for analysis | Correct history; larger dimension, more complex loads |
> | Type 2 plus current columns | Users need both views | Both answers; most complex to load |

<a id="sec-data-vault-integration-models"></a>

## 2.4 Data Vault and Other Integration Models

Analytical platforms integrate many sources that change often. Integration models are designed to absorb that change. This section compares the main approaches (<a href="#fig-2-4">Figure 2.4</a>).



<a id="fig-2-4"></a>

![Data Vault separates keys, relationships and descriptive history](../../assets/diagrams/rendered/ch02-vault.png)

*Figure 2.4: Data Vault separates keys, relationships and descriptive history*



<a id="sec_2_4_1"></a>

### 2.4.1 The Normalized Enterprise Warehouse

**Definition.** The normalized enterprise warehouse integrates sources into one model in third normal form, from which data marts are derived.

**Purpose.** It provides one integrated, detailed view of the enterprise’s data.

**What it includes.** Bill Inmon described the approach as the corporate information factory. Sources are loaded into a normalized central model. Dimensional data marts are built from it for each department. The central model is stable and detailed. It needs a large modeling effort before the first report, and changes to sources must be absorbed by the central team.

**Why it is needed.** The approach gives strong integration and one version of the truth. Its cost is time. Many enterprises started it and delivered the first mart after two years, by which time the business had changed.

<a id="sec_2_4_2"></a>

### 2.4.2 Data Vault

**Definition.** Data Vault is an integration model that separates business keys into hubs, relationships into links and descriptive attributes with their history into satellites.

**Purpose.** It absorbs new sources and changing structures without redesigning existing tables.

**What it includes.** Dan Linstedt developed the method. Hubs hold unique business keys, such as customer number. Links hold relationships between hubs, such as customer placed order. Satellites hold attributes with load dates, one satellite per source or rate of change. Data Vault 2.0 adds hash keys, which allow parallel loading, and rules for automation. Loads are insert-only, which keeps full history and supports audits. Reports are not run on the vault itself. They are run on stars or views built from it.

**Why it is needed.** When sources change often, a normalized warehouse must be redesigned each time. A vault adds a satellite. The price is more tables and a further layer before users can query.

<a id="sec_2_4_3"></a>

### 2.4.3 Anchor Modeling and Other Approaches

**Definition.** Anchor modeling and similar approaches decompose data further, often to one attribute per table, to absorb change without altering existing structures.

**Purpose.** They push the idea of non-destructive change to its limit.

**What it includes.** Anchor modeling uses anchors for entities, attributes in tables of their own, ties for relationships and knots for shared values. Every change is an addition. The approach suits highly volatile models with strict audit needs. It produces many tables and needs generated views for any use. It is rare in practice, but its ideas influence other designs.

**Why it is needed.** Knowing the extreme helps to place the others. Few teams need anchor modeling. Many benefit from its rule that new information should add structures rather than change old ones.

<a id="sec_2_4_4"></a>

### 2.4.4 Wide Tables and One Big Table

**Definition.** A wide table, sometimes called one big table, joins facts and dimensions in advance into one denormalized table for analysis.

**Purpose.** It gives the fastest and simplest queries for a fixed set of questions.

**What it includes.** Each row holds the measures and all the descriptive attributes needed. Columnar engines compress the repeated values well. Wide tables are often built as the last layer on top of stars or vaults. They are popular for dashboards and for machine learning features. Their weakness is change: a new attribute means rebuilding the table, and conformed meaning can be lost.

**Why it is needed.** Wide tables are easy to love and hard to govern. Each team builds its own, and three tables called “sales” give three totals. Built from a conformed model, they are a useful last step.

<a id="sec_2_4_5"></a>

### 2.4.5 Layered Analytical Models

**Definition.** A layered analytical model organizes data into stages from raw copies through integrated models to consumption models.

**Purpose.** It separates concerns so that each layer can change for its own reason.

**What it includes.** A raw layer keeps source data unchanged. An integration layer cleans and joins it, as a normalized model, a vault or cleaned tables. A consumption layer offers stars, wide tables or data products. Lakehouse designs call these layers bronze, silver and gold, a naming popularized by one platform vendor. The table compares the integration options.

<a id="tbl-2-4"></a>



Table 2.4: Approaches to integrating analytical models

| Approach | Strength | Weakness | Fits when |
|:---|:---|:---|:---|
| Normalized enterprise warehouse | Strong integration, detailed | Slow to build and change | Stable sources, central team |
| Dimensional bus | Fast value, business-friendly | Integration limited to conformed dimensions | Clear processes, incremental delivery |
| Data Vault | Absorbs change, full history, auditable | Many tables, needs automation | Many changing sources, audit needs |
| Wide tables on cleaned data | Simple and fast | Weak governance of meaning | Small scope, few consumers |



**Why it is needed.** Without layers, every change in a source breaks reports directly. With too many layers, a simple change takes weeks. Three layers with clear rules are enough for most platforms.

**Example.** The retailer’s lakehouse integrates about 200 sources, among them three point-of-sale systems: one for own stores, one for franchises and the retired one of the acquired chain, kept for its history. The team chose a vault for the integration layer of sales and customers, where sources change often. It chose cleaned tables for stable sources such as the calendar. Stars and wide tables serve users. A fourth point-of-sale system, added in the second year, needed four new satellites and no change to existing tables.

> [!WARNING]
>
> ### Common Pitfall
>
> The vault as a reporting layer. A team builds a Data Vault and gives analysts access to it directly. Each report needs dozens of joins across hubs, links and satellites, and analysts give up. A vault integrates; stars and views serve.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the integration model of an analytical platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Dimensional bus directly on sources | Few, stable sources | Fast delivery; source changes ripple to reports |
> | Data Vault with stars on top | Many changing sources, audit needs | Resilient to change; more layers and automation needed |
> | Cleaned tables with wide tables on top | Small team, limited scope | Simple; meaning drifts as scope grows |

<a id="sec-modeling-documents-keys-graphs"></a>

## 2.5 Modeling for Documents, Keys and Graphs

Non-relational stores do not remove the need for a model. They move it. This section shows how logical models become documents, keys and graphs (<a href="#fig-2-5">Figure 2.5</a>).



<a id="fig-2-5"></a>

![Non-relational models start from access patterns](../../assets/diagrams/rendered/ch02-aggregates.png)

*Figure 2.5: Non-relational models start from access patterns*



<a id="sec_2_5_1"></a>

### 2.5.1 Aggregates

**Definition.** An aggregate is a cluster of related data that is read and written as one unit.

**Purpose.** It is the unit of storage, consistency and distribution in many non-relational stores.

**What it includes.** An order with its lines, delivery address and payment status is a natural aggregate. A customer with all their orders is not, because orders grow without limit. The term comes from domain-driven design, where an aggregate is the boundary of a transaction. Martin Fowler and Pramod Sadalage used it to explain non-relational databases. The *Software Architecture Handbook* describes aggregates inside a system ([Section 10.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-data-models)).

**Why it is needed.** An aggregate that is too large makes every write heavy and every conflict likely. One that is too small brings back joins that the store cannot do. Choosing aggregates is the core of non-relational modeling.

<a id="sec_2_5_2"></a>

### 2.5.2 Document Modeling

**Definition.** Document modeling decides which data is embedded inside a document and which is referenced from other documents.

**Purpose.** It shapes the data so that the common reads need one document.

**What it includes.** Embed data that is read together and owned by the parent: order lines inside the order. Reference data that is shared, large or changes independently: the product in an order line is a reference, with a copy of its name and price at the time of sale. Watch the size limits of the engine and the growth of arrays. Schema validation in the store or the application keeps documents consistent.

<a id="tbl-2-5"></a>



Table 2.5: When to embed and when to reference in a document model

| Question                      | Embed when    | Reference when     |
|:------------------------------|:--------------|:-------------------|
| Is it read with the parent?   | Almost always | Rarely             |
| Is it owned by the parent?    | Yes           | Shared with others |
| How large can it grow?        | Bounded       | Unbounded          |
| Does it change independently? | No            | Yes, often         |



**Why it is needed.** Documents designed like relational rows need many reads per screen. Documents that embed everything grow until they hit size limits. The table is a starting point. The access patterns decide.

<a id="sec_2_5_3"></a>

### 2.5.3 Key Design

**Definition.** Key design chooses the structure of keys in key-value and wide-column stores so that reads are direct and load is spread.

**Purpose.** In these stores, the key is the only access path, so the key is the query.

**What it includes.** A partition key decides where an item lives and must spread load evenly. A sort key orders items inside a partition and allows ranges. Composite keys combine both, such as “customer#123” with “order#2026-03-01#987”. Single-table design places several entity types in one table with overloaded keys, so that related items can be read together. Hot keys, such as a popular product on Black Friday, need special handling.

**Why it is needed.** A poor partition key sends all traffic to one node. Adding nodes then changes nothing. Key design must be done with the expected peaks in hand.

<a id="sec_2_5_4"></a>

### 2.5.4 Graph Modeling

**Definition.** Graph modeling represents entities as nodes and relationships as edges, both with properties.

**Purpose.** It fits data where the connections carry most of the meaning.

**What it includes.** Nodes have labels, such as product, store or customer. Edges have types and directions, such as “is compatible with” or “replaces”. Both carry properties. Modeling questions include: is this a property or a node of its own? Is this relationship an edge or a node with its own edges? A rule of thumb: make it a node if it has relationships of its own. <a href="ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">Chapter 7</a> covers graph databases.

**Why it is needed.** Relational models can hold graphs, but queries over many hops become slow and hard to write. A graph model makes paths a first-class concept.

<a id="sec_2_5_5"></a>

### 2.5.5 Schema Evolution

**Definition.** Schema evolution is the controlled change of a model and its stored data over time, without breaking readers and writers.

**Purpose.** It lets models follow the business without downtime or data loss.

**What it includes.** Additive changes, such as a new optional attribute, are safe. Renames and type changes need a sequence: add the new field, write both, migrate readers, stop writing the old one, remove it. Document and key-value stores accept any shape, which moves the burden to the code that reads. Schema registries enforce compatibility rules for events. The *Software Architecture Handbook* describes migrations inside a system ([Section 10.7](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-schema-evolution)).

**Why it is needed.** A store without a schema still has one. It lives in the code that reads it, in as many versions as there are readers. Without a rule for evolution, old documents break new code months after a change.

**Example.** The retailer’s catalogue team modeled products as documents with variants embedded. One fashion supplier had products with 900 variants in sizes and colours. Their documents grew past two megabytes, and every stock update rewrote the whole document. The team split variants into documents of their own, referenced from the product. Writes became 40 times smaller.

> [!WARNING]
>
> ### Common Pitfall
>
> Schemaless means modelless. A team chooses a document database “so we do not need a model”. After a year, the same field appears under four names, and dates are stored in three formats. Model the aggregates, validate the documents and write down the rules for change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to model a one-to-many relationship in a document store.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Embed the children | Children bounded, read with the parent | One read; large documents if the bound fails |
> | Reference the children | Children unbounded or shared | Small documents; several reads per screen |
> | Embed a summary, reference the rest | Lists show a few children, details on demand | Fast lists; summary must be kept in step |

<a id="sec-three-models-of-an-order"></a>

## 2.6 Worked Example — Three Models of an Order

**Context and constraints.** The retailer’s new order platform must take about 38,000 online orders a day, five times as many on Black Friday. The same orders feed the analytical platform and the customer service screens. Three teams needed models: ordering for transactions, analytics for reporting, and service for a fast view of a customer’s recent orders. The data architect had to make sure the three models told the same story.

**Alternatives considered.** The teams discussed whether one model could serve all three uses.

<a id="tbl-2-6"></a>



Table 2.6: Options considered for modeling an order

| Option | Advantage | Disadvantage |
|:---|:---|:---|
| One normalized model for all | One truth, no copies | Slow reports, slow service screens |
| Three independent models | Each team optimal | Three meanings of “order” |
| One logical model, three physical models | Shared meaning, fit for each use | Translations to maintain |



**Decision.** One logical model, three physical models. The logical model of the order domain had 23 entities. Its definitions, such as “an order is placed when payment is authorized”, applied to all three physical models.

**Outcome.** Each physical model was designed for its workload.

<a id="tbl-2-7"></a>



Table 2.7: The three physical models of an order

| Use | Physical model | Shape | Main reads |
|:---|:---|:---|:---|
| Transactions | Relational, third normal form | 31 tables | Place, change, cancel one order |
| Reporting | Star with order line fact | 1 fact, 7 dimensions | Sales by day, product, store, channel |
| Service view | Denormalized history table in the relational engine | 1 table, read from replicas | Last 20 orders of a customer |





<a id="fig-2-6"></a>

![One logical model, three physical models, and the definition that was missing. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch02-three-models.png)

*Figure 2.6: One logical model, three physical models, and the definition that was missing. Dashed arrows: the failure path*



**Costs and measures.** The logical model took five weeks with representatives of ordering, finance, service and the marketplace. The physical models took two to three weeks each. The service view returned a customer’s last 20 orders in 8 milliseconds at the 99th percentile. The star reproduced finance’s monthly revenue to the cent in the first test (<a href="#fig-2-6">Figure 2.6</a>).

**Failure scenario.** In the third month, finance reported that marketplace revenue in the star was 6 % higher than in the accounts. The ordering team had added marketplace orders, with a commission field, to the relational model. The star’s load counted the full sale value of those orders as revenue. Finance counted only the commission as the retailer’s revenue. The logical model had defined “order” carefully but not “revenue” for marketplace orders.

The architect added three definitions to the logical model: gross merchandise value, the retailer’s revenue and commission. The star received separate measures for each. The rule that every new column starts in the logical model was put into the review checklist of all three teams. The correction took four days. The board report of the previous month had to be reissued.

> [!NOTE]
>
> ### Review Checklist — Data Modeling
>
> - □ A conceptual model with definitions exists before tables are designed.
> - □ Each physical model traces back to a logical model with shared definitions.
> - □ Operational models are normalized; denormalization is measured and maintained.
> - □ Keys are stable when business codes change.
> - □ Time is modeled where history or corrections matter.
> - □ Every fact table states its grain.
> - □ Dimensions state how they handle change.
> - □ Integration models absorb new sources without redesigning existing tables.
> - □ Document, key and graph models start from access patterns and aggregates.
> - □ Measures such as revenue are defined in the logical model, not only in reports.

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- Model concepts first, attributes second and storage last.
- Normalize where data is written; shape it for reading where it is read.
- Every fact table needs a stated grain, and every dimension a rule for change.
- Integration models such as Data Vault absorb changing sources; stars serve users.
- Non-relational models start from access patterns and aggregates.
- A store without a schema keeps its schema in the code that reads it.
- One logical model can feed several physical models, if definitions are shared.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  Why should a change to an attribute start in the logical model rather than in the database (<a href="#sec-conceptual-logical-physical">Section 2.1</a>)?
2.  Which anomaly does third normal form prevent when a product row stores its category name beside the category key (<a href="#sec-relational-modeling-normalization">Section 2.2</a>)?
3.  How does a type 2 slowly changing dimension affect last year’s sales when a store changes region (<a href="#sec-dimensional-modeling">Section 2.3</a>)?
4.  Why are reports not run directly on a Data Vault (<a href="#sec-data-vault-integration-models">Section 2.4</a>)?
5.  Which definition was missing in the logical model of the order, and how was it found (Section 2.6)?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- Codd, E. F. “A Relational Model of Data for Large Shared Data Banks”. *Communications of the ACM*,
  1970. 
- Date, C. J. *An Introduction to Database Systems*, 8th ed. Addison-Wesley, 2003.
- Kimball, R. and Ross, M. *The Data Warehouse Toolkit*, 3rd ed. Wiley, 2013.
- Inmon, W. H. *Building the Data Warehouse*, 4th ed. Wiley, 2005.
- Linstedt, D. and Olschimke, M. *Building a Scalable Data Warehouse with Data Vault 2.0*. Morgan Kaufmann, 2015.
- Rönnbäck, L. et al. “Anchor Modeling: Agile Information Modeling in Evolving Data Environments”. *Data & Knowledge Engineering*, 2010.
- Sadalage, P. J. and Fowler, M. *NoSQL Distilled*. Addison-Wesley, 2012.
- Snodgrass, R. T. *Developing Time-Oriented Database Applications in SQL*. Morgan Kaufmann, 1999.
- Davis, K. et al. RFC 9562, “Universally Unique IDentifiers (UUIDs)”. IETF, 2024.
- ISO/IEC 9075. *Information technology — Database languages — SQL*. System-versioned temporal tables were introduced in SQL:2011; the current edition is SQL:2023.

<!-- /library -->

---

← [1. Data Architecture Foundations](ch01-data-architecture-foundations.md) · [Contents](../../README.md) · [3. Choosing Data Stores](ch03-choosing-data-stores.md) →
