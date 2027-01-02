← [19. Performance, Scale and Cost](ch19-performance-scale-cost.md) · [Contents](../../README.md) · [21. Retrieval over Enterprise Storage](ch21-retrieval-over-enterprise-storage.md) →

<a id="sec-data-architecture-for-ai"></a>

# 20. Data Architecture for AI

AI systems are built from data more than from code. A forecast learns from years of sales. A recommendation model learns from clicks. An assistant answers from documents and acts through tools that read and write records. Each of these needs data in forms that older platforms did not offer. Features must be computed the same way in training and in production. History must be reproducible, and text and images become embeddings. Agents need controlled access, and every output needs a record of what the system saw and did. The *AI Systems Architecture Handbook* describes the data of an AI system from the system’s point of view ([Section 5.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-data-sources-ownership)). This chapter describes the stores and platforms underneath. It covers feature stores, training data architecture and embedding pipelines. It then covers data access for agents and the storage of evaluation and feedback data. It closes with a retailer that served a forecast and an assistant from one platform. The move exposed a leak of future data in its features.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Several teams build models and compute the same features in different ways.
> - Models must be retrained and their training data reproduced months later.
> - Documents, products or images must be turned into embeddings and kept current.
> - Agents need to read or change enterprise data through tools.
> - Evaluation results, traces and user feedback must be stored and governed.

> [!TIP]
>
> ### Key Takeaway
>
> AI workloads need data that is consistent between training and serving, reproducible in time and governed like any other data. Feature stores, versioned training sets, embedding pipelines, controlled agent access and feedback stores are the architecture for it. Leakage of future data and silent drift are the usual failures.

<a id="sec-feature-stores"></a>

## 20.1 Feature Stores

Features are the inputs that models learn from and predict with. This section describes feature stores, which compute, keep and serve features consistently for training and production (<a href="#fig-20-1">Figure 20.1</a>).



<a id="fig-20-1"></a>

![A feature store serves the same features offline for training and online for prediction](../../assets/diagrams/rendered/ch20-featurestore.png)

*Figure 20.1: A feature store serves the same features offline for training and online for prediction*



<a id="sec_20_1_1"></a>

### 20.1.1 Feature

**Definition.** A feature is a measurable property derived from data and used as an input to a model.

**Purpose.** Features turn raw records into signals that models can learn from.

**What it includes.** Examples include sales of a product in a store over the last four weeks and days since a customer’s last order. Another is the average temperature of a refrigerated cabinet. Features have a definition, a source, an entity they describe, a time at which they are valid and an owner. Some are computed in batch, some from streams, some at request time. The *AI Systems Architecture Handbook* describes features and their reuse ([Section 5.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-feature-embedding-stores)).

**Why it is needed.** Features carry most of a model’s knowledge. Two teams that compute “sales last four weeks” differently build models that disagree. A shared definition makes features reusable and comparable.

<a id="sec_20_1_2"></a>

### 20.1.2 Feature Store

**Definition.** A feature store is a platform that manages feature definitions and serves feature values for training and for prediction.

**Purpose.** It keeps features consistent between training and serving and lets teams reuse them.

**What it includes.** It has a registry of definitions with owners and versions. An offline store keeps historical values for training, usually as lakehouse tables. An online store keeps the latest values in a low-latency store for prediction. Pipelines compute values once and write both stores. Point-in-time joins produce training sets with the values known at each moment. Monitoring compares feature distributions over time.

<a id="tbl-20-1"></a>



Table 20.1: Components of a feature store

| Component | Store type | Serves | Latency |
|:---|:---|:---|:---|
| Registry | Catalog or database | People and pipelines | Not critical |
| Offline store | Lakehouse tables | Training, backtesting | Minutes to hours |
| Online store | Key-value or in-memory store | Prediction services | Milliseconds |
| Streaming computation | Stream processor | Fresh features | Seconds |



**Why it is needed.** Without a feature store, data scientists compute features in notebooks for training, and engineers rewrite them for production. The two versions differ in small ways, and the model behaves worse in production than in tests.

<a id="sec_20_1_3"></a>

### 20.1.3 Training-Serving Skew

**Definition.** Training-serving skew is a difference between the features a model saw in training and those it receives in production.

**Purpose.** Avoiding it keeps model quality in production close to the quality measured in tests.

**What it includes.** Skew arises when logic differs, such as two definitions of a week, when sources differ, or when timing differs. A feature available in training may arrive late in production. One definition executed by one pipeline for both stores removes the logic difference. Monitoring compares production feature values with training distributions. The *Data Engineering Handbook*, [Chapter 20 (Data Pipelines for Machine Learning)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning) tells of a fresh-food forecast whose error fell after such a fix.

**Why it is needed.** Skew is silent. The model returns predictions, only worse ones. Teams blame the model and retrain it, while the cause sits in a feature pipeline.

<a id="sec_20_1_4"></a>

### 20.1.4 Point-in-Time Correctness

**Definition.** Point-in-time correctness means that each training example uses only feature values that were known at the moment of the example.

**Purpose.** It prevents models from learning from the future and failing in production.

**What it includes.** Training sets join labels, such as sales of a week, with features, such as planned promotions. If the join uses the current value of a feature, it may include corrections made after the fact. Point-in-time joins use the value as it was recorded and known at the example’s time. That needs history with valid-time and record-time stamps. Bitemporal tables keep both: when a fact was true and when the enterprise recorded it. Lakehouse time travel gives record-time versions, but snapshot expiry and the cost of joining many snapshots limit it.

**Why it is needed.** Leakage of future data makes models look excellent in tests and poor in production. <a href="#sec-data-forecasting-and-assistants">Section 20.6</a> shows a forecast that learned promotions recorded after the sales they explained.

<a id="sec_20_1_5"></a>

### 20.1.5 Choosing a Feature Store Approach

**Definition.** Choosing a feature store approach means deciding between a dedicated platform, functions of the data platform, or lakehouse tables with a key-value store.

**Purpose.** It matches the investment to the number of models and teams.

**What it includes.** A few models with batch predictions may need only versioned lakehouse tables. Many models with online predictions benefit from a feature store with registry and online serving. Data platforms increasingly include feature store functions. Open-source feature stores provide registries and serving over existing stores.

<a id="tbl-20-2"></a>



Table 20.2: Market examples of feature stores (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Feature store frameworks | <span data-product="feast">Feast</span>, <span data-product="hopsworks">Hopsworks</span> (open source edition) | Hopsworks |
| Feature stores in data or ML platforms | — | <span data-product="amazon-sagemaker-ai">Amazon SageMaker</span> Feature Store, <span data-product="databricks">Databricks</span> Feature Engineering in Unity Catalog, Feature Store in <span data-product="gemini-enterprise-agent-platform">Gemini Enterprise Agent Platform</span> (formerly Vertex AI), <span data-product="snowflake">Snowflake</span> Feature Store |
| Real-time feature platforms | — | <span data-product="tecton">Tecton</span> (Databricks) |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer started with lakehouse tables for features of its demand forecast. When the second team, fraud detection, needed online features, it adopted a feature store with a registry over the lakehouse and a key-value online store. Twenty-six features were shared between the two teams in the first year.

**Why it is needed.** A dedicated platform for one batch model adds cost without benefit. Many teams without one repeat work and errors. The number of models and the need for online features decide.

> [!WARNING]
>
> ### Common Pitfall
>
> Features computed twice. Data scientists build features in a notebook and hand a document to engineers, who write a production version. Months later, the two disagree on how they treat returns. Compute features once, in one pipeline, for both training and serving.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to provide features to models.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Versioned lakehouse tables only | Few models, batch predictions | Simple; no online serving or registry |
> | Feature store over the lakehouse with online serving | Several teams, online predictions | Consistency and reuse; platform to run |
> | Features computed in each model’s pipeline | Single experimental model | Fast start; skew and duplication later |

<a id="sec-training-data-architecture"></a>

## 20.2 Training Data Architecture

Models are trained on sets of data that must be reproducible, documented and lawful. This section covers how training data is stored, versioned and governed (<a href="#fig-20-2">Figure 20.2</a>).



<a id="fig-20-2"></a>

![Training sets are versioned snapshots with documentation and lineage](../../assets/diagrams/rendered/ch20-training.png)

*Figure 20.2: Training sets are versioned snapshots with documentation and lineage*



<a id="sec_20_2_1"></a>

### 20.2.1 Training Data Set

**Definition.** A training data set is the collection of examples, with features and labels, from which a model learns.

**Purpose.** It decides what the model can know and what biases it inherits.

**What it includes.** A training set has a scope, a time range, a selection rule, features, labels and splits into training, validation and test parts. It may combine tables, files, images and text. It is built by a pipeline from sources in the lakehouse or elsewhere. For language models, training sets for fine-tuning are curated documents or examples. The *AI Systems Architecture Handbook* describes the training pipeline ([Section 5.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-pipelines)).

**Why it is needed.** A model is only as good as its examples. Unknown selection rules or mixed time ranges make results impossible to explain. A defined training set makes the model’s knowledge inspectable.

<a id="sec_20_2_2"></a>

### 20.2.2 Versioning and Reproducibility

**Definition.** Versioning of training data records each training set as an immutable version linked to the code and models that used it.

**Purpose.** It allows any model to be retrained, audited or compared with the same data.

**What it includes.** Lakehouse snapshots or tags fix the state of tables at training time. Data version control tools track files and their hashes. Each model version records the training set version, feature versions and code version. Retention keeps training sets as long as their models are in use and audits may ask. Erasure requests complicate retention: personal data in a training set may have to be removed, which governance decides.

<a id="tbl-20-3"></a>



Table 20.3: What is recorded for reproducible training

| Element | Recorded as | Why |
|:---|:---|:---|
| Source tables | Snapshot identifiers or tags | Reproduce the exact rows |
| Features | Feature definitions and versions | Reproduce the inputs |
| Selection and splits | Code version and parameters | Reproduce the sample |
| Labels | Source and version | Reproduce the targets |
| Model | Link to all of the above | Trace from model to data |



**Why it is needed.** A regulator, an auditor or an engineer asks why a model behaved as it did. Without versions, the team cannot even reproduce the data the model learned from. With them, the answer is a query.

<a id="sec_20_2_3"></a>

### 20.2.3 Documentation of Data Sets

**Definition.** Documentation of data sets describes their origin, contents, purpose, collection, limits and licence in a standard form.

**Purpose.** It lets users judge whether a data set fits their model and their obligations.

**What it includes.** Datasheets for data sets, proposed in research and now common practice, answer questions about motivation, composition, collection, preprocessing, uses and maintenance. Data cards serve the same purpose in a shorter form. For high-risk AI systems, the European <span data-source="eu-regulation-2024-1689">AI Act</span> requires data governance practices for training, validation and testing data. These include examination of possible biases. The Digital Omnibus on AI, <span data-source="eu-regulation-2026-1744">Regulation (EU) 2026/1744</span>, in force since 27 July 2026, postponed the high-risk obligations. They apply from December 2027 for most listed uses and from August 2028 for AI in regulated products. The catalog holds the documentation next to the data set.

**Why it is needed.** Data sets are reused far beyond their original purpose. Without documentation, a model for one country is trained on data from another, or a licence forbids the use. Documentation makes these limits visible.

<a id="sec_20_2_4"></a>

### 20.2.4 Lawful and Licensed Data

**Definition.** Lawful and licensed data is training data whose use for the purpose is allowed by privacy law, contracts and licences.

**Purpose.** It keeps models from being built on data the enterprise may not use.

**What it includes.** Personal data needs a lawful basis for training, which may differ from the basis for which it was collected. Customer data may be excluded by policy; the retailer, for example, does not train models on customer data without a new decision. External data comes with licences that may forbid training. Generated data inherits rights questions from its sources. Governance decides; architecture enforces by tags, purposes and pipeline checks.

**Why it is needed.** Models trained on unlawful data may have to be withdrawn, with all the work built on them. A check before training costs minutes; a withdrawal costs months.

<a id="sec_20_2_5"></a>

### 20.2.5 Storage for Unstructured Training Data

**Definition.** Storage for unstructured training data keeps images, documents, audio and video for training and evaluation, with metadata and access control.

**Purpose.** Unstructured data is large, varied and often sensitive, and needs its own organization.

**What it includes.** Object storage holds files, organized by data set and version. Metadata tables in the lakehouse describe each file: source, labels, licence, class. Formats optimized for machine learning store samples with metadata for fast reading. Access control follows the class of the content, which may differ from file to file. Deduplication and filtering remove copies and unwanted content before training.

<a id="tbl-20-4"></a>



Table 20.4: Market examples of training data tools (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Data versioning | <span data-product="dvc">DVC</span>, <span data-product="lakefs">lakeFS</span> | lakeFS Cloud, <span data-product="weights-biases-artifacts">Weights & Biases Artifacts</span> |
| Labelling | <span data-product="cvat">CVAT</span>, <span data-product="label-studio">Label Studio</span> | <span data-product="amazon-sagemaker-ai">Amazon SageMaker</span> Ground Truth, data labelling in <span data-product="gemini-enterprise-agent-platform">Gemini Enterprise Agent Platform</span>, <span data-product="labelbox">Labelbox</span>, <span data-product="scale-ai">Scale AI</span> |
| Formats and stores for ML data | <span data-product="lance">Lance</span>, <span data-product="webdataset">WebDataset</span> | <span data-product="lancedb">LanceDB</span> Cloud |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer keeps training images of shelf photos in object storage, one prefix per data set version. A metadata table records store, date, labels and whether staff are visible. Photos with visible staff are excluded from training sets by a pipeline rule agreed with the works council.

**Why it is needed.** Files without metadata cannot be filtered by licence, class or quality. They end up in training sets by accident. A metadata table makes every file selectable by rule.

> [!WARNING]
>
> ### Common Pitfall
>
> The training set in a notebook folder. A data scientist exports a training set to a personal folder, trains a model and leaves. A year later, the model must be retrained after a complaint. Nobody can rebuild the data. Training sets are versioned platform assets, not files on a workstation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how training data is versioned.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Lakehouse snapshots and tags | Tabular data in open tables | Built in; snapshot expiry must be extended |
> | Data version control over object storage | Files, images, documents | Fine-grained versions; another tool to run |
> | Full copies per training run | Small data sets, strict audit | Simple to understand; storage grows fast |

<a id="sec-embedding-pipelines"></a>

## 20.3 Embedding Pipelines

Embeddings turn text, images and products into vectors that capture meaning. This section describes the pipelines that produce them and the architecture that keeps them current (<a href="#fig-20-3">Figure 20.3</a>).



<a id="fig-20-3"></a>

![An embedding pipeline turns sources into vectors and keeps them current](../../assets/diagrams/rendered/ch20-embed.png)

*Figure 20.3: An embedding pipeline turns sources into vectors and keeps them current*



<a id="sec_20_3_1"></a>

### 20.3.1 Embedding Pipeline

**Definition.** An embedding pipeline extracts content from sources, divides it into units, computes embeddings with a model and writes them to an index.

**Purpose.** It makes enterprise content searchable by meaning and usable by AI systems.

**What it includes.** Steps include extraction of text or features, cleaning and chunking into passages. Enrichment with metadata, embedding by a model and writing to a vector index follow. Each step has its own failure modes, such as broken tables or lost headings. The *AI Systems Architecture Handbook* covers ingestion, chunking and embeddings in depth ([Section 6.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-ingestion-chunking), [Section 6.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-embeddings-indexes)). <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a> described vector stores, and <a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a> describes indexers over enterprise storage.

**Why it is needed.** Assistants and semantic search are only as good as the content they find. A pipeline that drops headings or misses updates produces wrong answers that look confident.

<a id="sec_20_3_2"></a>

### 20.3.2 Batch and Incremental Embedding

**Definition.** Batch embedding processes all content at once; incremental embedding processes only new or changed content.

**Purpose.** The choice balances simplicity against freshness and cost.

**What it includes.** A first load embeds everything, which may take hours. Afterwards, change feeds from storage or databases trigger embedding of changed items only. Deleted items are removed from the index. Batch reprocessing is needed when chunking rules or the embedding model change. Costs depend on volume and model price; incremental runs keep them proportional to change.

<a id="tbl-20-5"></a>



Table 20.5: Batch and incremental embedding compared

| Mode | Freshness | Cost | Use |
|:---|:---|:---|:---|
| Full batch | As of last run | High per run | First load, model change |
| Scheduled incremental | Minutes to hours | Proportional to change | Most document sources |
| Event-driven incremental | Seconds to minutes | Proportional to change | Product data, urgent content |
| Full rebuild, new index | After rebuild | Highest | New model or chunking rules |



**Why it is needed.** Full rebuilds every night waste compute on unchanged content and still leave the index a day old. Incremental pipelines keep indexes current at a fraction of the cost.

<a id="sec_20_3_3"></a>

### 20.3.3 Embedding Model Versions

**Definition.** Embedding model versioning records which model produced each vector and manages transitions between models.

**Purpose.** Vectors from different models cannot be compared, so a model change is a migration.

**What it includes.** Each index records its model and version. A new model requires re-embedding all content into a new index. Queries must use the same model as the index. Blue-green switching builds the new index beside the old, tests it with real questions and switches traffic. The *Data Engineering Handbook*, <a href="ch22-data-operations-observability.md#sec-data-operations-observability">Chapter 22</a> (Working with Vector and Search Stores), tells of a switch of 410,000 passages. It took about five hours and improved recall. The *AI Systems Architecture Handbook* discusses changing embedding models ([Section 5.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-feature-embedding-stores)).

**Why it is needed.** Mixing vectors from two models in one index produces nonsense rankings without errors. A versioned index and a planned switch avoid it.

<a id="sec_20_3_4"></a>

### 20.3.4 Metadata and Filters

**Definition.** Metadata in embedding pipelines are attributes stored with each vector, such as source, date, language, class and permissions, used to filter searches.

**Purpose.** They make searches precise and enforce rules that similarity alone cannot.

**What it includes.** Each passage carries its document identifier, section, validity, country, language, class and access groups. Searches filter on these before or during similarity search. Permissions in metadata let the index return only passages the user may read, as <a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a> describes. Metadata also supports deletion: all passages of a document can be found and removed.

**Why it is needed.** Similarity finds what is close in meaning, not what is valid, allowed or current. Filters on metadata add those rules. Without them, an assistant quotes an expired procedure from another country.

<a id="sec_20_3_5"></a>

### 20.3.5 Embeddings as Personal Data

**Definition.** Embeddings as personal data are vectors computed from content that contains personal data and inherit its protection needs.

**Purpose.** Treating them so avoids a new, unprotected copy of sensitive content.

**What it includes.** Research, such as Morris and colleagues’ work, has shown that text can be partly reconstructed from its embeddings. An index built from documents with personal data is therefore personal data. It needs the classification, access control, retention and deletion of its sources. Erasure in a source must reach the index. Pipelines can exclude or redact sensitive content before embedding, as the retailer did for about 1,240 documents of its procedures library.

<a id="tbl-20-6"></a>



Table 20.6: Market examples of embedding models and ingestion frameworks (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Embedding models | <span data-product="bge">BGE</span>, <span data-product="e5">E5</span>, <span data-product="nomic-embed">Nomic Embed</span>, <span data-product="sentence-transformers">Sentence Transformers</span> | <span data-product="amazon-titan-embeddings">Amazon Titan Embeddings</span>, <span data-product="cohere-embed">Cohere Embed</span>, Google <span data-product="gemini-embedding">Gemini Embedding</span>, <span data-product="openai-embeddings">OpenAI embeddings</span>, <span data-product="voyage-ai">Voyage AI</span> |
| Ingestion and pipeline frameworks | <span data-product="haystack">Haystack</span>, <span data-product="langchain">LangChain</span>, <span data-product="llamaindex">LlamaIndex</span>, <span data-product="unstructured">Unstructured</span> | Unstructured Platform, <span data-product="vectorize">Vectorize</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s privacy office classified the procedures index as Internal, like the procedures. It confirmed that documents with personal data were excluded or redacted before embedding. Index entries are deleted within 24 hours of their source document.

**Why it is needed.** Teams treat vectors as anonymous numbers and copy them freely. The vectors may reveal the content they came from. Inheriting the source’s class keeps protection consistent.

> [!WARNING]
>
> ### Common Pitfall
>
> One giant index for everything. A team embeds all documents of the enterprise into one index without metadata for country, validity or permissions. The assistant answers with the right words from the wrong documents. Embed with metadata, and filter by it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to keep an embedding index current.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Nightly full rebuild | Small, slowly changing content | Simple; stale by a day, costly at scale |
> | Incremental updates from change feeds | Most enterprise content | Fresh and efficient; deletes and failures must be handled |
> | Event-driven updates per item | Product or price data needing seconds | Freshest; more moving parts |

<a id="sec-data-access-for-agents"></a>

## 20.4 Data Access for Agents

Agents use models to decide and tools to act. Their tools read and write enterprise data. This section describes how to give agents data access that is useful, limited and traceable (<a href="#fig-20-4">Figure 20.4</a>).



<a id="fig-20-4"></a>

![Agents reach data through tools with scoped access and full traces](../../assets/diagrams/rendered/ch20-agents.png)

*Figure 20.4: Agents reach data through tools with scoped access and full traces*



<a id="sec_20_4_1"></a>

### 20.4.1 Data Access for Agents

**Definition.** Data access for agents is the design of how AI agents read and change enterprise data through tools.

**Purpose.** It gives agents the data they need while keeping access limited and accountable.

**What it includes.** Agents call tools: retrieval over documents, queries over data products, lookups of records and actions that create or change records. Each tool has a schema, an owner, limits and a defined identity under which it runs. Protocols for tools, such as the Model Context Protocol, standardize how agents discover and call them. The *AI Systems Architecture Handbook* describes integration and tool architecture for AI systems. This section covers the data side.

**Why it is needed.** Agents can generate any query. A tool with broad database access lets an agent read or change far more than its task needs. Data access designed for agents keeps the power of tools within the rights of the person and the task.

<a id="sec_20_4_2"></a>

### 20.4.2 Acting on Behalf of the User

**Definition.** Acting on behalf of the user means that an agent’s data access runs with the rights of the user who asked.

**Purpose.** It prevents agents from becoming a path around access control.

**What it includes.** The agent passes the user’s identity to tools, which apply the user’s row, column and purpose policies, as <a href="ch16-data-security-architecture.md#sec-data-security-architecture">Chapter 16</a> described. Where a service identity is unavoidable, its rights are narrowed to the task, and the user’s identity is recorded. Delegation tokens with limited scope and lifetime carry the user’s authority. An agent never sees data that the user could not see.

**Why it is needed.** Take an assistant with a service account that reads all customer records. Sooner or later, it will show one customer’s data to another user. Running as the user closes that door.

<a id="sec_20_4_3"></a>

### 20.4.3 Tools over Data Products

**Definition.** Tools over data products expose governed data through defined operations instead of free queries.

**Purpose.** They give agents reliable, documented data with contracts, and limit what can go wrong.

**What it includes.** A tool such as “get available stock for product and store” calls the stock product’s interface. Another, such as “sales by store and week”, runs a parameterized query on a gold table. Tools have descriptions that tell the model what they do and when to use them. Free SQL access is reserved for analytical agents in sandboxes, with read-only rights, cost limits and masked data. Data products with query interfaces, described in <a href="ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a>, are natural sources for tools.

<a id="tbl-20-7"></a>



Table 20.7: Tool styles over data products

| Tool style | Example | Risk | Fits |
|:---|:---|:---|:---|
| Defined operation on a product | Available stock for a product and store | Low | Operational assistants |
| Parameterized query | Sales by store and week | Low to medium | Reporting assistants |
| Retrieval over documents | Search procedures | Medium: content quality | Knowledge assistants |
| Free SQL, read-only, masked | Analyst agent in a sandbox | Medium to high | Analysis with human review |
| Write action | Create a return | High | Only with confirmation and limits |



**Why it is needed.** Free queries generated by a model can be wrong, slow or expensive, and they bypass the meaning that contracts give. Defined tools put the product owner’s knowledge between the agent and the data.

<a id="sec_20_4_4"></a>

### 20.4.4 Limits, Approvals and Write Actions

**Definition.** Limits and approvals constrain how much an agent can read or change and when a human must confirm.

**Purpose.** They contain the damage of mistakes and manipulation.

**What it includes.** Read limits cap rows returned and queries per session. Cost limits cap compute. Write actions require confirmation by the user or a reviewer above defined thresholds. Some actions are forbidden for agents altogether. Idempotent tools and logs allow undoing mistakes. Prompt injection through retrieved content can trick agents into unwanted calls, so tools validate inputs and do not trust instructions in data.

**Why it is needed.** An agent manipulated by a malicious document might export data or change records at machine speed. Limits and approvals turn a potential disaster into a blocked request.

<a id="sec_20_4_5"></a>

### 20.4.5 Traces of Agent Data Access

**Definition.** Traces of agent data access record every tool call, its inputs, the data returned and the user and agent involved.

**Purpose.** They make agent behaviour auditable and help find causes of wrong answers.

**What it includes.** Traces link the user’s request, the model’s decisions, each tool call and the response. Data returned to the model is recorded in a form that respects its class: identifiers, row counts or masked content. Traces are personal data and follow retention rules. The *AI Systems Architecture Handbook* covers traces of AI systems ([Section 21.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch21-observability-and-production-evaluation.md#sec-ai-traces)).

<a id="tbl-20-8"></a>



Table 20.8: Market examples of agent tools and natural language query (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Tool protocol and servers | <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> and its reference servers | Managed MCP servers of data platforms and clouds |
| Agent tool gateways and policy | <span data-product="litellm">LiteLLM</span> proxy, <span data-product="open-policy-agent">Open Policy Agent</span> | <span data-product="amazon-bedrock-agentcore">Amazon Bedrock AgentCore</span> Gateway, <span data-product="azure-api-management">Azure API Management</span> for AI, Google Cloud <span data-product="apigee">Apigee</span> for AI |
| Natural language query over data | <span data-product="vanna">Vanna</span> | <span data-product="amazon-quick-suite">Amazon Quick Suite</span> (formerly Q in QuickSight), <span data-product="databricks">Databricks</span> AI/BI Genie, <span data-product="snowflake">Snowflake</span> Cortex Analyst |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s store assistant has four tools: search procedures, available stock, opening hours and create a maintenance ticket. Each tool runs with the employee’s identity. The ticket tool shows the employee a summary to confirm before it writes. Every call is traced with the employee, store and tool.

**Why it is needed.** When an agent gives a wrong answer, the trace shows whether the data, the tool or the model failed. Without it, teams guess, and the same failure repeats.

> [!WARNING]
>
> ### Common Pitfall
>
> The agent with a database password. A team connects an assistant to the data warehouse with a technical account so that it can “answer any question”. Within weeks, it shows salary data to a store manager who asked about staff costs. Agents act on behalf of users, through tools with limits.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how an assistant accesses enterprise data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Free queries with a service account | Never for production users | Flexible; bypasses access control |
> | Defined tools over data products, user identity | Operational and knowledge assistants | Safe and governed; tools to build |
> | Read-only free queries in a masked sandbox | Analytical agents with human review | Flexible analysis; limited to masked data |

<a id="sec-evaluation-and-feedback-data"></a>

## 20.5 Evaluation and Feedback Data

AI systems improve by measuring their outputs and learning from users. This section describes the data stores for evaluation sets, traces and feedback (<a href="#fig-20-5">Figure 20.5</a>).



<a id="fig-20-5"></a>

![Evaluation and feedback data close the loop from production back to development](../../assets/diagrams/rendered/ch20-feedback.png)

*Figure 20.5: Evaluation and feedback data close the loop from production back to development*



<a id="sec_20_5_1"></a>

### 20.5.1 Evaluation Data

**Definition.** Evaluation data comprises the cases, expected results and scores used to measure the quality of models and AI systems.

**Purpose.** It shows whether a system is good enough and whether a change made it better or worse.

**What it includes.** Evaluation sets hold inputs with expected outputs or criteria. They are versioned and kept separate from training data, so that models are not tested on what they learned. Results of each run are stored with the system version, scores per case and costs. Golden sets for critical topics, such as food safety, are reviewed by experts. The *AI Systems Architecture Handbook* describes the evaluation pipeline ([Section 5.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-pipelines)).

**Why it is needed.** Without stored evaluations, teams cannot compare versions or show that quality held after a change. Evaluation data turns opinions about a model into measurements.

<a id="sec_20_5_2"></a>

### 20.5.2 Production Traces as Data

**Definition.** Production traces as data are the stored records of real requests, outputs and tool calls, used for analysis and improvement.

**Purpose.** They show how the system behaves with real users and real data.

**What it includes.** Traces flow into a store, often the lakehouse, with fields for time, user group, system version, inputs, outputs, tools and latency. Sensitive content is masked or kept in a restricted zone. Sampling reduces volume where full capture is not needed. Analysts and evaluators query traces to find failure patterns. Retention follows governance, as traces contain personal data.

**Why it is needed.** Tests cover what developers imagine. Traces show what users actually ask. The gap between the two is where most quality problems hide.

<a id="sec_20_5_3"></a>

### 20.5.3 Feedback Data

**Definition.** Feedback data records signals from users and reviewers about outputs: ratings, corrections, escalations and outcomes.

**Purpose.** It identifies failures and supplies new evaluation cases.

**What it includes.** Explicit feedback includes ratings and comments. Implicit feedback includes repeated questions, abandoned sessions and actions taken after an answer. Corrections by experts are the most valuable signal. Feedback is linked to traces by identifiers, so that each signal shows what the system did. The *AI Systems Architecture Handbook* describes feedback data and its loops ([Section 5.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-feedback-data)).

<a id="tbl-20-9"></a>



Table 20.9: Feedback signals for AI systems

| Signal | Source | Strength | Use |
|:---|:---|:---|:---|
| Rating | User | Weak, biased | Trends, sampling for review |
| Correction | Expert reviewer | Strong | New evaluation cases, fixes |
| Repeated question | Behaviour | Medium | Find unclear answers |
| Escalation to a person | Behaviour | Strong | Find failures and gaps |
| Business outcome | Systems of record | Strong, delayed | Measure real value |



**Why it is needed.** Feedback without a link to the trace says only that something went wrong. Linked feedback shows what went wrong and lets a case join the evaluation set.

<a id="sec_20_5_4"></a>

### 20.5.4 Feedback Loops and Their Risks

**Definition.** Feedback loops use data produced by a system’s own outputs to change the system, which can amplify errors or biases.

**Purpose.** Recognizing them prevents systems from learning their own mistakes.

**What it includes.** A recommendation model trained on clicks it caused learns to recommend what it already showed. A forecast that drives orders influences the sales it later learns from. Remedies include holding out random samples, recording what the system showed and why, and separating effects of the system from natural behaviour. Architecture supports this by storing exposures and decisions, not only outcomes.

**Why it is needed.** Loops are invisible in single metrics. A model can appear to improve while it narrows its world. Stored exposures make the loop measurable.

<a id="sec_20_5_5"></a>

### 20.5.5 Governance of AI Data

**Definition.** Governance of AI data applies classification, retention, access and lineage to features, training sets, embeddings, traces and feedback.

**Purpose.** It keeps AI data from becoming an ungoverned shadow of the platform.

**What it includes.** Each AI data set has an owner, a class and a retention period. Lineage links models to training sets and training sets to sources. Erasure requests reach traces and feedback, and governance decides how they reach training sets. Access to traces with content is restricted. The *Data Governance Handbook*, [Chapter 19 (Governing Data for AI)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai) covers AI data governance; the architecture puts these stores into the same catalog as all other data.

<a id="tbl-20-10"></a>



Table 20.10: Market examples of AI tracing, evaluation and registries (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Tracing and evaluation platforms | <span data-product="arize-phoenix">Arize Phoenix</span>, <span data-product="langfuse">Langfuse</span>, <span data-product="mlflow">MLflow</span> | <span data-product="arize-ax">Arize AX</span>, <span data-product="braintrust">Braintrust</span>, <span data-product="langsmith">LangSmith</span>, <span data-product="weights-biases-weave">Weights & Biases Weave</span> |
| Experiment and model registries | MLflow | <span data-product="amazon-sagemaker-ai">Amazon SageMaker</span> Model Registry, <span data-product="databricks">Databricks</span> managed MLflow, Model Registry in <span data-product="gemini-enterprise-agent-platform">Gemini Enterprise Agent Platform</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer stores traces of its two assistants in a restricted lakehouse zone for 90 days, with content masked for employee names. Expert corrections become cases in versioned evaluation sets. Each release of an assistant runs against them before it goes live.

**Why it is needed.** AI data grows quickly and outside the usual pipelines. Without governance, traces with personal data stay forever, and nobody knows which data trained which model.

> [!WARNING]
>
> ### Common Pitfall
>
> Feedback stored without context. A team collects thumbs up and down for an assistant in a separate tool, without system version or trace. After a year, it has 40,000 ratings and cannot explain any of them. Link every signal to the trace and the version.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where traces and feedback of AI systems are stored.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the AI tool’s own store | Early pilots | Quick; outside platform governance |
> | In the lakehouse, restricted zone, linked to the catalog | Production systems | Governed and queryable; pipeline needed |
> | Both: tool for debugging, lakehouse as record | Many systems, active development | Best of both; duplication to manage |

<a id="sec-data-forecasting-and-assistants"></a>

## 20.6 Worked Example — Data for Forecasting and Assistants

**Context and constraints.** The reference retailer ran 47 AI systems. Two depended most on the data platform. The weekly demand forecast predicted sales for about 240,000 sellable variants in about 220 stores, about 53 million series. The stores were 180 own and 40 of the acquired chain. The store knowledge assistant answered employees from the procedures library and called tools for stock and tickets. Both teams had built their own data paths: the forecast from extracts, the assistant from a copy of the file shares. The chief data officer asked for one platform design that served both and could be audited.

**Alternatives considered.** The architects compared three designs.

<a id="tbl-20-11"></a>



Table 20.11: Options considered for data for forecasting and the assistant

| Option | Consistency | Audit | Verdict |
|:---|:---|:---|:---|
| Keep separate data paths per AI system | Low | Hard | Rejected |
| One ML platform separate from the lakehouse | Medium | Medium | Rejected: second copy of data |
| AI stores on the lakehouse: features, training sets, embeddings, traces | High | Lineage end to end | Chosen |



**Decision.** The forecast’s features moved into a feature store with offline tables in the lakehouse and an online store for intraday corrections. Training sets became tagged lakehouse snapshots linked to model versions. The assistant’s index was fed by an incremental embedding pipeline from the collaboration suite and file shares, described in <a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a>. Assistant tools ran with the employee’s identity. Traces and feedback of both systems went to a restricted lakehouse zone.

**Outcome.** Both systems ran on the shared platform within seven months. Every model and index version could be traced to its data.

<a id="tbl-20-12"></a>



Table 20.12: Data for forecasting, fraud detection and the assistant before and after

| Measure | Before | After |
|:---|:---|:---|
| Data paths for the two systems | 2 separate | 1 platform |
| Features shared between forecasting and fraud detection | 0 | 26 |
| Training sets reproducible | Not reliably | All, by tag |
| Assistant tools running as the user | 1 of 4 | 4 of 4 |
| Traces stored with retention | Partly | All, 90 days |





<a id="fig-20-6"></a>

![Forecast and assistant share one platform; corrected promotions leaked the future into training. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch20-worked.png)

*Figure 20.6: Forecast and assistant share one platform; corrected promotions leaked the future into training. Dashed arrows: the failure path*



**Costs and measures.** The design and migration took about five engineers for seven months, shared between the platform and the two AI teams. Compute for the forecast fell slightly because features were computed once. The extracts and the file share copy were retired, removing two copies of data, one with personal data (<a href="#fig-20-6">Figure 20.6</a>).

**Failure scenario.** After moving to the feature store, the forecast’s backtests improved sharply. Error on promotion weeks fell by almost a third, far more than expected. In production, the first promotion weeks showed no improvement at all. An analyst compared backtest features with the values the production pipeline had seen. The promotion features differed. Merchandising often edited promotions after they ended, adding last-minute extensions and correcting discounts to what stores had actually applied. The offline store kept only the latest version of each promotion. Training examples saw the corrected promotions, which reflected what had happened, including the sales. Production saw the plan.

The team rebuilt the promotion source as a bitemporal table, with the time a promotion was valid and the time each version was recorded. Training sets now join features as they were recorded before the forecast date. Backtest error on promotion weeks returned to a modest improvement, which production then confirmed. The platform added a rule for every feature source: it must state whether records are corrected after the fact, and corrected sources must keep record time. The review noted that the leak had been invisible to every test, because every test used the same leaked data.

> [!NOTE]
>
> ### Review Checklist — Data Architecture for AI
>
> - □ Features are defined once, with owners and versions, and served offline and online from one pipeline.
> - □ Training sets use point-in-time joins on sources with record time where facts are corrected later.
> - □ Training sets are versioned and linked to model, feature and code versions.
> - □ Data sets for training are documented, lawful and licensed for the purpose.
> - □ Embedding pipelines are incremental, versioned by model and carry metadata for filters and deletion.
> - □ Embeddings inherit the class and retention of their sources.
> - □ Agents access data through tools that run with the user’s identity, with limits and approvals.
> - □ Evaluation sets are versioned and separate from training data.
> - □ Traces and feedback are linked, governed and stored with retention.

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- AI workloads need consistent features, reproducible training data and governed embeddings.
- A feature store computes features once and serves them for training and prediction alike.
- Point-in-time correctness prevents leakage of future data; corrected sources need record time.
- Embedding pipelines are versioned migrations when the model changes, and need metadata to filter.
- Embeddings of personal data are personal data.
- Agents reach data through defined tools, acting as the user, with limits and traces.
- Evaluation, trace and feedback data close the loop and must be governed like any other data.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  How does a feature store prevent training-serving skew (<a href="#sec-feature-stores">Section 20.1</a>)?
2.  What must be recorded so that a model’s training data can be reproduced a year later (Section 20.2)?
3.  Why is a change of embedding model a migration and not an update (<a href="#sec-embedding-pipelines">Section 20.3</a>)?
4.  Why should an assistant’s tools run with the user’s identity (<a href="#sec-data-access-for-agents">Section 20.4</a>)?
5.  How did promotion features leak future data in the forecast, and what rule now prevents it (<a href="#sec-data-forecasting-and-assistants">Section 20.6</a>)?

<a id="sec_20_8"></a>

## 20.8 Further Reading

<!-- library:further-reading ch20 -->

- Huyen, C. *Designing Machine Learning Systems*. O’Reilly Media, 2022.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.
- Gebru, T. et al. “Datasheets for Datasets”. *Communications of the ACM*, 64(12), 2021.
- Polyzotis, N., Roy, S., Whang, S. E. and Zinkevich, M. “Data Lifecycle Challenges in Production Machine Learning: A Survey”. *ACM SIGMOD Record* 47(2), 2018.
- Lewis, P. et al. “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks”. *Advances in Neural Information Processing Systems 33*, 2020.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI).
- Regulation (EU) 2026/1744 of 8 July 2026 amending Regulations (EU) 2024/1689, (EU) 2018/1139 and (EU) 2023/1230 (Digital Omnibus on AI).
- Morris, J. X. et al. “Text Embeddings Reveal (Almost) As Much As Text”. *EMNLP*, 2023.
- Agentic AI Foundation. *Model Context Protocol Specification*, version 2026-07-28.

<!-- /library -->

---

← [19. Performance, Scale and Cost](ch19-performance-scale-cost.md) · [Contents](../../README.md) · [21. Retrieval over Enterprise Storage](ch21-retrieval-over-enterprise-storage.md) →
