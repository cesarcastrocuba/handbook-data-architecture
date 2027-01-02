← [6. Key-Value, Document and Wide-Column Stores](ch06-key-value-document-and-wide-column-stores.md) · [Contents](../../README.md) · [8. Time-Series, Search, Ledger and In-Memory Stores](ch08-time-series-search-ledger-and-in-memory-stores.md) →

<a id="sec-graph-object-multi-model"></a>

# 7. Graph, Object and Multi-Model Databases

Some data is about things. Other data is about how things connect. A drill fits certain bits, the bits fit certain cases, and the case replaces an older model that a customer bought last year. A payment card was used at a terminal that a stolen card also used yesterday. Questions like these follow links, often many of them, and tables handle them reluctantly. Graph databases make links the centre of the model. Object databases, older and quieter, make the program’s objects the unit of storage. Multi-model engines try to offer several models at once. This chapter covers property graphs and RDF, graph queries and their uses, and object-oriented databases. It then covers multi-model databases and the signals that a graph is worth its cost. It ends with the retailer’s product compatibility, stored as a graph.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Questions follow relationships across several hops, such as paths, neighbours or rings.
> - A team proposes a graph database and you must judge whether the relationships justify it.
> - An inherited system stores its data in an object database and you must keep or replace it.
> - Several data models are needed and a multi-model engine is proposed instead of several stores.
> - A knowledge graph is planned to support search or an assistant.

> [!TIP]
>
> ### Key Takeaway
>
> Choose a graph when the questions are about connections across many hops. Keep it as a derived store unless the graph is the system of record. Remember that object and multi-model engines trade depth for breadth.

<a id="sec-property-graphs-rdf"></a>

## 7.1 Property Graphs and RDF

Graph data comes in two main models with different histories and strengths. This section describes both and the languages that query them (<a href="#fig-7-1">Figure 7.1</a>).



<a id="fig-7-1"></a>

![Property graphs and RDF describe connections differently](../../assets/diagrams/rendered/ch07-graphmodels.png)

*Figure 7.1: Property graphs and RDF describe connections differently*



<a id="sec_7_1_1"></a>

### 7.1.1 The Property Graph Model

**Definition.** A property graph consists of nodes and edges, each with a label or type and a set of key-value properties.

**Purpose.** It models connected data in a form close to how people draw it.

**What it includes.** Nodes represent things: product, customer, store. Edges represent relationships with a direction and a type: “fits”, “replaces”, “bought”. Both carry properties: a product’s name, an edge’s date or weight. Multiple edges can connect the same nodes. Indexes on properties find starting nodes, and traversals follow edges from there. Most graph databases in operational use follow this model.

**Why it is needed.** The model maps directly from a whiteboard drawing to the database. That makes graph projects easy to start and graph queries easy to read. It also tempts teams to put data into graphs that have few relationships worth following.

<a id="sec_7_1_2"></a>

### 7.1.2 The RDF Model

**Definition.** The Resource Description Framework, RDF, represents data as triples of subject, predicate and object, identified by global identifiers.

**Purpose.** It allows data from many sources to be combined under shared vocabularies.

**What it includes.** Each fact is a triple: “product 123 – has brand – brand 9”. Identifiers are internationalized resource identifiers, so the same thing can be named consistently across organizations. Vocabularies and ontologies define classes and properties, written in RDF Schema and OWL. <span data-source="w3c-rdf-sparql-shacl">SHACL</span> validates data against shapes. RDF is standardized by the World Wide Web Consortium. Stores for RDF are called triple stores.

**Why it is needed.** RDF shines when data comes from many owners and must be linked by meaning: product data from suppliers, public registries, scientific data. Its global identifiers and standards make integration possible without one central model.

<a id="sec_7_1_3"></a>

### 7.1.3 Ontologies and Shapes

**Definition.** An ontology defines the classes, properties and rules of a domain; a shape defines the structure that data must have.

**Purpose.** They give graph data a meaning that machines can check and reason over.

**What it includes.** An ontology in OWL can state that a power drill is a kind of tool. It can state that “replaces” is the inverse of “is replaced by”, and that a product has exactly one brand. Reasoners derive new facts from these rules. Shapes in <span data-source="w3c-rdf-sparql-shacl">SHACL</span> check that each product node has a brand and a category. Public vocabularies, such as schema.org and GS1’s web vocabulary, give common terms for products.

**Why it is needed.** A graph without a shared meaning becomes a tangle of edges named by whoever added them. Ontologies and shapes keep it consistent as more teams contribute.

<a id="sec_7_1_4"></a>

### 7.1.4 Graph Query Languages

**Definition.** Graph query languages express patterns of nodes and edges and the paths between them.

**Purpose.** They make traversals, which are awkward in SQL, short and readable.

**What it includes.** Cypher introduced the ASCII-art pattern style, such as a node in parentheses linked by an arrow to another. openCypher made it available to several engines. <span data-source="iso-iec-39075">GQL</span>, published as ISO/IEC 39075 in 2024, is the first international standard for property graph queries. <span data-source="iso-iec-9075-16">SQL/PGQ</span>, part 16 of SQL:2023, lets relational engines query tables as property graphs. Gremlin is a traversal language from Apache TinkerPop. SPARQL queries RDF.

<a id="tbl-7-1"></a>



Table 7.1: Graph query languages

| Language | Model | Status | Typical use |
|:---|:---|:---|:---|
| GQL | Property graph | ISO/IEC 39075:2024 | Standard for graph databases |
| Cypher and openCypher | Property graph | De facto, widely implemented | Most property graph engines |
| SQL/PGQ | Property graph over tables | ISO/IEC 9075-16:2023 | Graph queries in relational engines |
| Gremlin | Property graph | Apache TinkerPop | Traversals in many engines |
| SPARQL | RDF | W3C Recommendation | Triple stores, linked data |



**Why it is needed.** Until 2023, no international standard covered property-graph queries, and engines differed in dialect, which made graph decisions hard to reverse. Standards reduce that risk. Support for them varies, and must be checked per engine.

<a id="sec_7_1_5"></a>

### 7.1.5 Native and Non-Native Graph Storage

**Definition.** Native graph storage keeps nodes and their edges physically linked; non-native storage implements graphs over tables, documents or key-value stores.

**Purpose.** The storage decides how fast deep traversals run.

**What it includes.** Native engines store direct pointers from a node to its edges. Following an edge then costs the same however large the graph is. This is sometimes called index-free adjacency. Non-native engines look up edges through indexes, which costs a little more per hop. For shallow queries the difference is small. For traversals of many hops over large graphs it can be large. Several engines combine graph layers with distributed storage underneath.

**Why it is needed.** Vendors argue about native storage at length. What matters is the measured speed of the real queries on the real graph. A proof with the access patterns decides (<a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a>).

**Example.** The retailer’s catalogue team drew compatibility on a whiteboard: drills, bits, batteries, chargers and cases, with “fits” and “replaces” edges. The drawing became the first property graph model in an afternoon. Product data from suppliers came partly in a public product vocabulary, which mapped onto the same nodes.

> [!WARNING]
>
> ### Common Pitfall
>
> Edges without meaning. Several teams add edges to a shared graph with names such as “related”, “linked” and “assoc”. After a year, nobody knows what a path means. Define edge types with definitions and direction, and validate them with shapes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which graph model to use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Property graph | Operational queries inside one enterprise | Intuitive, fast traversals; integration across owners is manual |
> | RDF with ontologies | Data from many owners, shared vocabularies | Integration and reasoning; steeper learning, fewer operational tools |
> | Property graph over relational tables | Graph queries on data that stays relational | No new store; depth and speed limited |

<a id="sec-graph-queries-use-cases"></a>

## 7.2 Graph Queries and Use Cases

Graphs answer questions about paths, neighbourhoods and structure. This section describes the kinds of query and the uses where they pay (<a href="#fig-7-2">Figure 7.2</a>).



<a id="fig-7-2"></a>

![Graph queries serve several kinds of question](../../assets/diagrams/rendered/ch07-graphuse.png)

*Figure 7.2: Graph queries serve several kinds of question*



<a id="sec_7_2_1"></a>

### 7.2.1 Traversals and Paths

**Definition.** A traversal follows edges from starting nodes; a path query finds sequences of edges that connect nodes under conditions.

**Purpose.** They answer questions that need several joins of unknown depth in SQL.

**What it includes.** “Accessories that fit this drill”, one hop. “Accessories that fit drills this customer bought”, two or three hops. “Shortest route through the supply network”, many hops with weights. “Every product that replaces this one, directly or indirectly”, a variable-length path. Recursive common table expressions in SQL can express these, with more effort and often less speed.

**Why it is needed.** In SQL, each hop is a join, and an unknown number of hops needs recursion. Graph queries express the same in one line and run it efficiently. That is the core of the graph proposition.

<a id="sec_7_2_2"></a>

### 7.2.2 Graph Algorithms

**Definition.** Graph algorithms compute properties of a graph as a whole or of its parts, such as importance, communities and similarity.

**Purpose.** They find structure that no single query reveals.

**What it includes.** Centrality measures, such as PageRank and betweenness, find influential nodes. Community detection finds clusters. Similarity algorithms find nodes with similar neighbourhoods. Shortest paths and spanning trees find routes. Algorithms often run in separate analytical engines or libraries over a snapshot, not in the operational graph. Results are written back as properties.

**Why it is needed.** Fraud rings, central suppliers and product communities show up in graph algorithms long before they show up in reports. These algorithms are the analytical side of graph databases and often their main value.

<a id="sec_7_2_3"></a>

### 7.2.3 Graph Data Science Workflows

**Definition.** A graph data science workflow projects part of a graph into memory, runs algorithms on it and writes results back.

**Purpose.** It lets analysts use graph structure without slowing the operational store.

**What it includes.** The workflow selects nodes and edges, often filtered by type and date, into an in-memory projection. Algorithms run on the projection: centrality, communities, similarity or embeddings of nodes. Results return as properties or as a new table for the lakehouse. Node embeddings can feed machine learning models as features. Projections are rebuilt on a schedule, so results carry a date.

**Why it is needed.** Running heavy algorithms against the live graph competes with traversals that serve customers. A projection isolates the load and makes the results reproducible. Each result needs a date and the version of the algorithm, like any other derived data.

<a id="sec_7_2_4"></a>

### 7.2.4 Operational Use Cases

**Definition.** Operational use cases are workloads where graph queries run inside applications with low latency.

**Purpose.** Naming them helps recognize where a graph store pays.

**What it includes.** Recommendations based on what similar customers bought. Fraud checks that look for shared devices, cards or addresses. Identity and access graphs: who can reach which resource through which groups. IT and network dependency maps for incident analysis. Supply chain tracing across suppliers and lots. Master data hierarchies, such as company group structures.

<a id="tbl-7-2"></a>



Table 7.2: Market examples of graph databases (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Property graph databases | <span data-product="memgraph">Memgraph</span> (Business Source License), <span data-product="neo4j">Neo4j</span> (community edition under GPL), <span data-product="tigergraph">TigerGraph</span> | Native graph engines; Cypher or <span data-source="iso-iec-39075">GQL</span>; algorithm libraries |
| Open-source graph layers | <span data-product="apache-age">Apache AGE</span> (PostgreSQL), <span data-product="janusgraph">JanusGraph</span> | Graph over existing storage; Gremlin or openCypher |
| Cloud graph services | <span data-product="amazon-neptune">Amazon Neptune</span>, <span data-product="azure-cosmos-db">Azure Cosmos DB</span> for Apache Gremlin | Managed; property graph and, for some, RDF |
| RDF triple stores | <span data-product="apache-jena-fuseki">Apache Jena Fuseki</span> (open source), <span data-product="graphwise-graphdb">Graphwise GraphDB</span> (formerly Ontotext), <span data-product="stardog">Stardog</span>, <span data-product="virtuoso">Virtuoso</span> (open-source edition) | SPARQL, reasoning, linked data |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** These use cases have in common that the answer depends on connections several steps away. Where the answer depends on attributes of one item, a graph adds cost without benefit.

<a id="sec_7_2_5"></a>

### 7.2.5 Knowledge Graphs

**Definition.** A knowledge graph represents entities of a domain and their relationships, with defined meaning, to support search, integration and reasoning.

**Purpose.** It gives applications and assistants a structured view of what the enterprise knows.

**What it includes.** Entities such as products, components, standards, suppliers, policies and procedures. Relationships with defined types. Links to source documents. Built from master data, documents and extraction by language models, then curated. Assistants use knowledge graphs to retrieve facts with their connections, a method described in <a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a>. The *AI Systems Architecture Handbook* covers graphs in retrieval ([Section 6.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-graphs-structured)).

**Why it is needed.** Retrieval over text passages finds what is said. A knowledge graph finds what is connected, such as every procedure that applies to a product family. The two complement each other.

<a id="sec_7_2_6"></a>

### 7.2.6 Analytical and Operational Graphs

**Definition.** Operational graphs serve short queries inside applications; analytical graphs serve algorithms and large traversals over snapshots.

**Purpose.** The split avoids one engine serving two workloads that harm each other.

**What it includes.** Operational graph stores are tuned for many small traversals with low latency. Analytical graph engines, libraries and dataframe extensions process whole graphs in memory or in parallel. A daily snapshot of the operational graph, or of relational data shaped as a graph, feeds the analytical side. Results flow back as properties or features.

**Why it is needed.** Running PageRank on the operational graph at noon slows every recommendation. Separating the workloads applies the rule of <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> to graphs.

**Example.** The retailer’s fraud team suspected that groups of accounts shared delivery addresses and devices to abuse first-order discounts. A weekly graph of accounts, addresses, devices and cards, analysed with community detection, found 140 clusters with more than ten accounts each. The largest held 380 accounts. The discount rules were changed, and a short graph check now runs at registration.

> [!WARNING]
>
> ### Common Pitfall
>
> Graph algorithms on the live store. A team runs community detection every hour on the operational graph. Recommendation latency rises from 20 to 900 milliseconds while it runs. Run algorithms on a snapshot in an analytical engine and write results back.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where graph algorithms run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the operational graph database | Small graph, light algorithms | No copy; risks latency for applications |
> | In an analytical graph engine over snapshots | Large graph or heavy algorithms | No impact on operations; results are periodic |
> | In the lakehouse with graph libraries | Graph built from analytical data | Shared platform; limited interactive traversal |

<a id="sec-object-oriented-databases"></a>

## 7.3 Object-Oriented Databases

Object databases store the objects of a program directly, with their identity and references. They promised to end the mismatch between objects and tables. This section explains what they are, why they stayed a niche and where they still run (<a href="#fig-7-3">Figure 7.3</a>).



<a id="fig-7-3"></a>

![An object database stores objects with identity and references](../../assets/diagrams/rendered/ch07-objects.png)

*Figure 7.3: An object database stores objects with identity and references*



<a id="sec_7_3_1"></a>

### 7.3.1 The Object Model and Identity

**Definition.** An object-oriented database stores objects with their state, class and identity, and the references between them.

**Purpose.** It lets programs persist complex structures without translating them into tables.

**What it includes.** Each object has an identity independent of its values. Objects reference each other directly, like pointers in memory. Classes, inheritance and sometimes methods are part of the schema. Navigating from object to object is fast. Queries by attribute need indexes and a query language. The Object-Oriented Database System Manifesto of 1989 set out the features such systems should have.

**Why it is needed.** Some domains have deeply nested structures with many references: designs in engineering, network configurations, warehouse layouts. In such domains, object databases can be much faster and simpler than tables.

<a id="sec_7_3_2"></a>

### 7.3.2 The Impedance Mismatch

**Definition.** The impedance mismatch is the difference between the object model of programs and the relational model of databases.

**Purpose.** It explains why object databases were invented and why mapping layers exist.

**What it includes.** Objects have identity, inheritance and references; tables have keys, rows and foreign keys. Collections inside objects become separate tables. Inheritance becomes one of several table patterns. Object-relational mapping frameworks translate between the two, with their own costs: hidden queries, loading too much or too little. The *Software Architecture Handbook* covers mapping inside a system ([Section 10.2](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-persistence-orm)).

**Why it is needed.** The mismatch is real, but most enterprises accepted the mapping cost in return for the relational model’s query power and tools. Knowing the mismatch helps explain both the niche of object databases and the problems of mapping layers.

<a id="sec_7_3_3"></a>

### 7.3.3 Standards and History

**Definition.** The history of object databases covers their rise in the late 1980s and 1990s, their standard and their retreat into niches.

**Purpose.** It explains what remains of them today.

**What it includes.** Commercial object databases appeared in the late 1980s. The Object Data Management Group published the ODMG standard, whose version 3.0 appeared in 2000, with an object definition language and an object query language. Relational vendors added object features, and the <span data-source="iso-iec-9075">SQL standard</span> gained user-defined types in 1999. Mapping frameworks made relational storage convenient for object programs. Object databases kept a place in engineering, telecommunications, finance and embedded systems.

**Why it is needed.** Inherited object databases still run critical systems. A data architect who meets one needs to know its model, its limits and the options for leaving or keeping it.

<a id="sec_7_3_4"></a>

### 7.3.4 Persistence by Reachability

**Definition.** Persistence by reachability stores every object that can be reached from a persistent root.

**Purpose.** It makes persistence transparent to most program code.

**What it includes.** The program marks a root object as persistent. Every object it references, directly or indirectly, is saved with it. Removing the last reference makes an object eligible for deletion. Transactions group changes. The model is elegant for programs and unfamiliar for reporting, backup and data extraction, which expect tables or files.

**Why it is needed.** Extracting data from an object database for analytics often requires the application’s own classes and code. That coupling is the main cost of keeping such a database in a modern estate.

<a id="sec_7_3_5"></a>

### 7.3.5 Object Databases Today

**Definition.** Object databases today are a small group of engines used in specialized and embedded systems, and as object layers over other storage.

**Purpose.** Knowing the current market helps decide whether to keep, replace or wrap an inherited system.

**What it includes.** Some engines continue as products with long support histories. Others have been discontinued, and their users face migrations. Embedded object stores have served mobile applications, though some have been deprecated. Several multi-model engines store objects natively alongside tables.

<a id="tbl-7-3"></a>



Table 7.3: Market examples of object databases (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Object databases | <span data-product="actian-nosql">Actian NoSQL</span> (formerly Versant), <span data-product="gemstone-s">GemStone/S</span>, <span data-product="objectdb">ObjectDB</span> | Long-lived commercial engines for objects |
| Open-source object stores | <span data-product="zodb">ZODB</span> | Python objects, used in content systems |
| Object and multi-model engines | <span data-product="intersystems-iris">InterSystems IRIS</span> | Objects, tables and documents in one engine |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** An object database whose vendor is small or whose product is deprecated is a risk to plan for. Its data is often locked into classes that only one application understands.

<a id="sec_7_3_6"></a>

### 7.3.6 Object-Relational Features

**Definition.** Object-relational features are extensions of relational engines with user-defined types, inheritance, arrays and composite values.

**Purpose.** They bring some object modeling into relational engines without leaving them.

**What it includes.** User-defined composite types and domains. Table inheritance in some engines. Arrays and nested types. JSON for flexible nested data. Stored procedures in several languages. These features cover many cases that once required object databases.

**Why it is needed.** A team that needs nested values and custom types often finds them in its relational engine. Using them avoids a niche store. Using too many makes the database hard to migrate later.

**Example.** The retailer’s warehouse management system, bought around 2004, ran on an object database. It stored the warehouse layout as objects: zones, aisles, racks, bins and the items in them. Navigating from a bin to its rack and zone took microseconds. Extracting stock by bin for the lakehouse required a nightly job that used the vendor’s classes, and it broke at every upgrade.

> [!WARNING]
>
> ### Common Pitfall
>
> Leaving without reading the classes. A team plans to migrate an object database by exporting its files. The export contains serialized objects that only the application’s code can read. Understand the class model and the access paths, and plan extraction through the application or its interfaces.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to do with an inherited object database.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep it, with a stable extraction interface | System works, vendor supported | Low risk now; coupling remains |
> | Wrap it with change events to other stores | Others need fresh data | Decouples consumers; extra component to run |
> | Replace the system or migrate the data | Vendor risk, end of support | Removes the niche engine; large project |

<a id="sec-multi-model-databases"></a>

## 7.4 Multi-Model Databases

Multi-model databases offer several data models in one engine. This section explains the forms they take, their benefits and their limits (<a href="#fig-7-4">Figure 7.4</a>).



<a id="fig-7-4"></a>

![One engine, several models, one set of operations](../../assets/diagrams/rendered/ch07-multimodel.png)

*Figure 7.4: One engine, several models, one set of operations*



<a id="sec_7_4_1"></a>

### 7.4.1 The Multi-Model Idea

**Definition.** A multi-model database supports two or more data models in one engine, such as documents, graphs, key-value and tables. It offers one query interface or several.

**Purpose.** It aims to give polyglot persistence with one engine to operate.

**What it includes.** One storage layer, one replication and backup method, one security model and one set of skills. Data in different models can be combined in one query or transaction. The approach responds to the cost of running many engines (<a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a>). The *Solutions Architecture Handbook* introduces the choice of stores in one solution ([Section 9.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_2)).

**Why it is needed.** An enterprise that needs documents, a moderate graph and key-value access for one system would otherwise run three stores. A multi-model engine can serve all three, if each model is good enough for the workload.

<a id="sec_7_4_2"></a>

### 7.4.2 Native Multi-Model Engines

**Definition.** Native multi-model engines are designed from the start to treat several models as equal.

**Purpose.** They offer consistent features across models.

**What it includes.** A document core with graph edges stored as documents. A key-value core with document, graph and search layers. Queries can traverse a graph and filter documents in one statement. Transactions can span models. The engines are usually younger and smaller than specialized leaders in each model.

**Why it is needed.** Native multi-model engines fit systems where several models are used together and none at extreme scale. Their breadth comes at the price of a smaller ecosystem.

<a id="sec_7_4_3"></a>

### 7.4.3 Multi-Model by Extension

**Definition.** Multi-model by extension adds models to an engine designed around one, such as graph and vector extensions to a relational engine.

**Purpose.** It brings new models to an engine the enterprise already runs.

**What it includes.** Relational engines with JSON, full-text, spatial, graph queries through <span data-source="iso-iec-9075-16">SQL/PGQ</span> and vectors. Document databases with search and vector indexes. Cloud services that offer several interfaces over one storage. Converged databases from large vendors bundle many models. The base model remains the strongest; others are added with varying depth.

<a id="tbl-7-4"></a>



Table 7.4: Market examples of multi-model engines (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Native multi-model engines | <span data-product="arangodb">ArangoDB</span> (Business Source License), <span data-product="surrealdb">SurrealDB</span> (Business Source License) | Documents, graphs and key-value as equal models |
| Multi-interface cloud services | <span data-product="azure-cosmos-db">Azure Cosmos DB</span> | Several interfaces, one distributed storage |
| Converged and extended engines | <span data-product="couchbase">Couchbase</span> Server, <span data-product="oracle-database">Oracle Database</span>, <span data-product="postgresql">PostgreSQL</span> with extensions | Strong base model with others added |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** For most enterprises, multi-model by extension is the cheapest path. The engine is already run, secured and backed up. The question is whether the extension is deep enough for the workload.

<a id="sec_7_4_4"></a>

### 7.4.4 Benefits and Limits

**Definition.** The benefits and limits of multi-model engines are what they gain and lose compared with specialized stores.

**Purpose.** They frame a fair comparison.

**What it includes.** Benefits: fewer engines, no synchronization between stores, transactions across models, one security and recovery design. Limits: each secondary model may be less mature, slower at scale or poorer in tools. Teams may still need specialists for each model. Lock-in to one engine grows as more models depend on it.

<a id="tbl-7-5"></a>



Table 7.5: Multi-model engines and specialized stores compared

| Aspect | Multi-model engine | Specialized stores |
|:---|:---|:---|
| Engines to run | One | One per model |
| Synchronization | None inside the engine | Flows between stores |
| Depth per model | Varies, often less | Highest |
| Transactions across models | Often supported | Not across stores |
| Lock-in | Concentrated in one engine | Spread across several |



**Why it is needed.** Neither approach is right in general. The decision depends on scale per model and on the cost of running additional engines in the enterprise.

<a id="sec_7_4_5"></a>

### 7.4.5 Choosing Multi-Model

**Definition.** Choosing multi-model means deciding whether one engine with several models serves the workloads better than separate stores.

**Purpose.** It applies the decision method of <a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a> to the special case of models in one engine.

**What it includes.** List the access patterns per model with their scale. Check which the multi-model candidate serves within targets. Prove the weakest model first, because it decides. Compare the cost of one engine with the cost of several, including synchronization. Plan the exit for each model separately, in case one outgrows the engine.

**Why it is needed.** Teams often test the strongest model of a multi-model engine and assume the rest. The graph or vector layer then fails at the first real load. Testing the weakest model first avoids that.

**Example.** The retailer’s store knowledge assistant needed passages, metadata and a small graph of products and procedures. The relational engine, with vector and graph extensions, held all three for a first trial. When passages grew to 410,000, the team needed hybrid keyword and vector search with filters. Passages moved to the search engine, as <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a> describes, and the graph stayed relational.

> [!WARNING]
>
> ### Common Pitfall
>
> Every model at once. A team chooses a multi-model engine and uses five models in the first release because it can. Each model needs its own skills, indexes and tuning. Use the models the access patterns need, and add others only with a reason.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide between a multi-model engine and specialized stores.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Extend the existing engine | Moderate scale, engine already run | Fewest engines; depth limited by extensions |
> | Native multi-model engine | Several models used together at moderate scale | Consistency across models; a new engine and ecosystem |
> | Specialized stores per model | Large scale or demanding queries per model | Best depth; synchronization and more engines |

<a id="sec-when-graph-worth-it"></a>

## 7.5 When a Graph Is Worth It

Graph databases are attractive in demonstrations and costly in operation. This section gives signals for when a graph pays and ways to try one cheaply (<a href="#fig-7-5">Figure 7.5</a>).



<a id="fig-7-5"></a>

![Signals that a graph database pays](../../assets/diagrams/rendered/ch07-worth.png)

*Figure 7.5: Signals that a graph database pays*



<a id="sec_7_5_1"></a>

### 7.5.1 Signals for a Graph

**Definition.** Signals for a graph are properties of the questions and data that make a graph store pay for itself.

**Purpose.** They separate graph-shaped problems from data that only looks connected.

**What it includes.** Queries follow relationships across several hops, often of variable depth. The most important questions are about paths, neighbourhoods or patterns. Relationships have types and properties and change often. Graph algorithms such as centrality or communities answer business questions. Recursive SQL for the same questions is slow or unreadable.

**Why it is needed.** Almost all data is connected in some way. That alone does not justify a graph. The signals concern the questions, not the data.

<a id="sec_7_5_2"></a>

### 7.5.2 Graphs in Relational Engines

**Definition.** Graphs in relational engines store nodes and edges as tables and query them with recursive queries or <span data-source="iso-iec-9075-16">SQL/PGQ</span>.

**Purpose.** They serve moderate graph needs without a new store.

**What it includes.** An edge table with source, target and type, indexed both ways. Recursive common table expressions for paths. Graph extensions that add Cypher-like queries over tables. SQL/PGQ, where supported, defines a graph view over existing tables. Performance is acceptable for a few hops on millions of edges.

**Why it is needed.** Many graph questions are shallow and touch modest data. A relational edge table answers them with existing skills and backups. A dedicated graph store becomes necessary when depth or scale grows.

<a id="sec_7_5_3"></a>

### 7.5.3 The Graph as a Derived Store

**Definition.** A derived graph store is built from systems of record and kept in step by flows, rather than being the system of record itself.

**Purpose.** It lets graph queries run without moving ownership of data into the graph.

**What it includes.** Products from the catalogue, customers from the customer system, orders from the order platform, combined into a graph. Change data capture or events keep it current. The graph can be rebuilt from sources. Ownership of each attribute stays with its system. Edges that exist only in the graph, such as compatibility, need an owner and a source of their own.

**Why it is needed.** A graph that becomes a second copy of customer and product data without clear ownership drifts. As a derived store with defined sources and rebuild, it stays trustworthy.

<a id="sec_7_5_4"></a>

### 7.5.4 The Cost of a Graph Store

**Definition.** The cost of a graph store includes the engine, the flows that feed it, skills and the operational work of another family.

**Purpose.** It must be weighed against the value of the questions it answers.

**What it includes.** Licences or service fees. Flows from sources and their monitoring. Modeling and query skills that are rarer than SQL. Backup, security and upgrades. Scaling graph engines horizontally is harder than scaling key-value stores, because traversals cross partitions. Some engines scale reads with replicas and keep writes on one primary.

**Why it is needed.** A graph that answers one recommendation query may cost more than the revenue it adds. Measuring the value of the questions keeps graph projects honest.

<a id="sec_7_5_5"></a>

### 7.5.5 Security and Privacy in Graphs

**Definition.** Security and privacy in graphs are the controls that limit what a traversal may reveal, beyond what each node shows alone.

**Purpose.** Graphs combine facts, and combined facts can disclose more than the parts.

**What it includes.** A customer node may be harmless, and an address node too. A path that links ten accounts to one address and one device reveals a household or a fraud ring. Access control in graph engines works on labels, properties and sometimes edge types. Fine-grained rules for paths are rare, so sensitive edges are often kept out of the shared graph. Personal data in a graph is covered by the same erasure duties as elsewhere, including derived edges. The *Data Governance Handbook*, [Chapter 10 (Privacy Governance)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch10-privacy-governance.md#sec-privacy-governance) sets the rules for combining personal data.

**Why it is needed.** A graph built for recommendations can be queried to infer who lives with whom. Deciding which edges exist, and who may traverse them, is part of the design, not an afterthought.

<a id="sec_7_5_6"></a>

### 7.5.6 Trying a Graph Cheaply

**Definition.** Trying a graph cheaply means testing graph questions on real data with minimal investment before choosing a store.

**Purpose.** It shows whether the questions deliver value and how the data behaves as a graph.

**What it includes.** Export a sample into a local graph engine or a graph library. Model it on a whiteboard first, then load it. Run the target queries and algorithms. Measure depth, fan-out and speed. Show results to the business owner. Decide on a store only after the questions prove useful. The whole trial takes one to three weeks.

**Why it is needed.** Many graph projects fail because the questions turned out to be less valuable than expected, not because of the technology. A cheap trial finds that out before a platform is built.

**Example.** The retailer’s service team asked for a graph of customers, orders and service cases to find “related complaints”. A two-week trial on a sample found that most complaints were linked only by product, a single hop. A relational query answered the same. No graph store was built for that case.

> [!WARNING]
>
> ### Common Pitfall
>
> A graph because it looks good. A team shows a graph visualization of customers and products in a steering meeting. Everyone is impressed, and a graph platform is approved. A year later, it answers two queries that a relational index could have served. Prove the value of the questions before buying the store.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to store a graph needed by one system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Edge table in the relational engine | Few hops, moderate size | No new store; slower deep traversals |
> | Graph extension in an existing engine | Graph queries needed, scale moderate | Graph language without a new engine; limited depth |
> | Dedicated graph database as derived store | Deep traversals or algorithms at scale | Best performance; flows and a new engine to run |

<a id="sec-product-compatibility-graph"></a>

## 7.6 Worked Example — Product Compatibility as a Graph

**Context and constraints.** The retailer sold about 85,000 active products and 240,000 variants. For tools, electronics and appliances, customers asked which accessories, spare parts and consumables fitted what they owned. The data lived in supplier spreadsheets, a table of 400,000 “fits” rows and the heads of experienced staff. Product pages showed at most one level of compatibility. Returns of items that did not fit cost an estimated 2.3 million euros a year.

**Alternatives considered.** The catalogue team compared three designs.

<a id="tbl-7-6"></a>



Table 7.6: Options considered for product compatibility

| Option | Strength | Weakness |
|:---|:---|:---|
| Extend the relational fits table | No new store | Replacements and multi-hop queries slow and complex |
| Graph extension in the relational engine | Graph queries, same engine | Depth and algorithm support limited at expected size |
| Dedicated graph database as derived store | Fast deep traversals, algorithms | New engine; flows from catalogue and orders |



**Decision.** After a two-week trial, the team chose a dedicated property graph database as a derived store. Nodes were products, variants, product families and standards such as battery platforms. Edges were “fits”, “requires”, “replaces” and “is part of”. The catalogue remained the system of record for product attributes. Compatibility edges got their own owner in Merchandising and a source in a curated table.

**Outcome.** The graph held about 1.4 million edges after merging supplier data and staff knowledge.

<a id="tbl-7-7"></a>



Table 7.7: Compatibility queries and their response times

| Query | Hops | Response, 99th percentile |
|:---|:---|:---|
| Accessories that fit this product | 1–2 | 12 ms |
| Spare parts for a product the customer bought, including replacements | 2–4 | 35 ms |
| Everything compatible with a battery platform | Variable | 80 ms |
| Products whose spare parts are no longer sold | Algorithm over snapshot | Weekly batch |





<a id="fig-7-6"></a>

![Product compatibility as a derived graph, and the edge whose meaning was unclear. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch07-compat.png)

*Figure 7.6: Product compatibility as a derived graph, and the edge whose meaning was unclear. Dashed arrows: the failure path*



**Costs and measures.** The graph service cost about 90,000 euros a year. The flows and modeling took four months for three people. In the first year, returns marked “does not fit” fell by about 28 % in the categories covered. The warehouse management system’s object database was left alone. Its bins were not part of the graph (<a href="#fig-7-6">Figure 7.6</a>).

**Failure scenario.** Eight months after launch, the app recommended a charger as compatible with a drill. Customers who bought it found that it did not fit the batteries of the newer drill, whose battery format had changed. The graph contained “drill model B replaces drill model A” and “charger fits drill model A”. The query for compatible accessories followed “replaces” edges in both directions, so everything that fitted model A was offered for model B. Replacement meant that B could be bought instead of A, not that B accepted A’s accessories.

The team split the edge into two types: “succeeds in the range” for catalogue replacement and “is backward compatible with” for accessory compatibility. Only the second was followed in accessory queries. A shape check now rejects edges without a defined type. The 1,700 edges of type “replaces” were reviewed by the category managers in three weeks. The definitions of all edge types were added to the catalogue’s glossary.

> [!NOTE]
>
> ### Review Checklist — Graph, Object and Multi-Model Databases
>
> - □ Graph projects start from questions that follow relationships across several hops.
> - □ Edge types have definitions, directions and owners.
> - □ Graph data is validated with shapes or schema rules.
> - □ Operational graph queries and graph algorithms run on separate workloads.
> - □ Graph stores are derived from systems of record unless the graph is the source.
> - □ A cheap trial proves the value of graph questions before a store is chosen.
> - □ Inherited object databases have a stable extraction path and a plan for their future.
> - □ Multi-model engines are tested on their weakest required model first.
> - □ Standard query languages (<span data-source="iso-iec-39075">GQL</span>, <span data-source="iso-iec-9075-16">SQL/PGQ</span>, SPARQL) are preferred where engines support them.

*Developed as a case:* [A product graph and four thousand fridges](https://cesarcastrocuba.github.io/docforge-data-architecture/site/specialized-stores/index.html).

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- Property graphs suit operational connected data; RDF suits integration across owners.
- <span data-source="iso-iec-39075">GQL</span> and <span data-source="iso-iec-9075-16">SQL/PGQ</span>, published in 2024 and 2023, reduce lock-in to graph dialects.
- A graph pays when questions follow many hops, not merely because data is connected.
- Keep graphs as derived stores with defined sources and rebuild.
- Edge types need definitions as precise as columns.
- Object databases still run niche systems; plan extraction through their classes.
- Multi-model engines trade depth per model for fewer engines.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  When would you choose RDF rather than a property graph (<a href="#sec-property-graphs-rdf">Section 7.1</a>)?
2.  Why should graph algorithms run on a snapshot rather than on the operational store (<a href="#sec-graph-queries-use-cases">Section 7.2</a>)?
3.  What makes extracting data from an object database harder than from a relational one (Section 7.3)?
4.  Why test the weakest model of a multi-model engine first (<a href="#sec-multi-model-databases">Section 7.4</a>)?
5.  How did the edge type “replaces” lead to a wrong recommendation, and what fixed it (<a href="#sec-product-compatibility-graph">Section 7.6</a>)?

<a id="sec_7_8"></a>

## 7.8 Further Reading

<!-- library:further-reading ch07 -->

- Robinson, I., Webber, J. and Eifrem, E. *Graph Databases*, 2nd ed. O’Reilly, 2015.
- Angles, R. et al. “Foundations of Modern Query Languages for Graph Databases”. *ACM Computing Surveys*, 2017.
- ISO/IEC 39075:2024, Information technology — Database languages — GQL.
- ISO/IEC 9075-16:2023, Information technology — Database languages SQL — Part 16: Property Graph Queries (SQL/PGQ).
- W3C. *RDF 1.1 Concepts and Abstract Syntax*, *SPARQL 1.1 Query Language* and *Shapes Constraint Language (SHACL)*. 2013–2017.
- Hogan, A. et al. “Knowledge Graphs”. *ACM Computing Surveys*, 2021.
- Atkinson, M. et al. “The Object-Oriented Database System Manifesto”. *DOOD*, 1989.
- Cattell, R. G. G. et al. *The Object Data Standard: ODMG 3.0*. Morgan Kaufmann, 2000.
- Lu, J. and Holubová, I. “Multi-model Databases: A New Journey to Handle the Variety of Data”. *ACM Computing Surveys*, 2019.
- Page, L. et al. “The PageRank Citation Ranking: Bringing Order to the Web”. Stanford InfoLab,
  1999. 

<!-- /library -->

---

← [6. Key-Value, Document and Wide-Column Stores](ch06-key-value-document-and-wide-column-stores.md) · [Contents](../../README.md) · [8. Time-Series, Search, Ledger and In-Memory Stores](ch08-time-series-search-ledger-and-in-memory-stores.md) →
