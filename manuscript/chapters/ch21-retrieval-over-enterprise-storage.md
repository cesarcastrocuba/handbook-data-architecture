← [20. Data Architecture for AI](ch20-data-architecture-for-ai.md) · [Contents](../../README.md) · [22. Data Operations and Observability](ch22-data-operations-observability.md) →

<a id="sec-retrieval-over-enterprise-storage"></a>

# 21. Retrieval over Enterprise Storage

Most enterprise knowledge does not sit in databases. It sits in files: procedures, contracts, manuals, presentations, scanned forms and spreadsheets in file shares, collaboration drives and object storage. For years, this knowledge was hard to search and impossible to use in applications. Retrieval-augmented generation changed that. An assistant can now answer from these files, if they are found, read, divided, indexed and filtered by permission. The work starts in storage, not in the model. The *AI Systems Architecture Handbook* covers retrieval from the AI system’s side: chunking, embeddings, hybrid search and citations ([Section 6.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-ingestion-chunking), [Section 6.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-hybrid-reranking)). This chapter covers the data architecture underneath. It describes indexers that crawl object and file storage, and managed AI search services that bundle indexing and retrieval. It then covers retrieval that respects permissions, freshness through change feeds, and knowledge graphs for questions that text search cannot answer. It closes with a retailer that indexed its procedures library for a store assistant and found a permission it had not meant to grant.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An assistant or search application must answer from documents in file shares, drives or object storage.
> - You must choose between building a retrieval pipeline and using a managed AI search service.
> - Users may see only the documents they are allowed to read, and the index must enforce it.
> - Documents change daily, and answers must reflect changes within minutes.
> - Questions span relationships between entities that passages alone cannot answer.

> [!TIP]
>
> ### Key Takeaway
>
> Retrieval over enterprise storage is a data pipeline: crawl, extract, divide, enrich, index, filter and keep current. Permissions and deletions travel with every document into the index. The index is a copy of the content and is governed like the source.

<a id="sec-indexers-over-object-and-file-storage"></a>

## 21.1 Indexers over Object and File Storage

An indexer reads documents from storage and turns them into searchable entries. This section describes the sources, the steps of an indexer and the design choices that decide its quality (<a href="#fig-21-1">Figure 21.1</a>).



<a id="fig-21-1"></a>

![An indexer turns files in storage into enriched, searchable entries](../../assets/diagrams/rendered/ch21-indexer.png)

*Figure 21.1: An indexer turns files in storage into enriched, searchable entries*



<a id="sec_21_1_1"></a>

### 21.1.1 Indexer

**Definition.** An indexer is a process that reads documents from a source, extracts their content and writes searchable entries into an index.

**Purpose.** It makes knowledge held in files available to search and to AI systems.

**What it includes.** An indexer connects to a source with credentials and reads documents and their metadata. It extracts text and structure, divides content into passages and adds metadata and embeddings. It writes entries to an index that supports search by words and by vectors. It runs on a schedule or reacts to changes. It records which documents it has processed and with which result. Indexers exist as features of search services and as components of custom pipelines.

**Why it is needed.** Files are written for people, not machines. Without an indexer, an assistant cannot see them. With a poor indexer, it sees them badly: broken tables, missing headings, outdated versions.

<a id="sec_21_1_2"></a>

### 21.1.2 Enterprise Sources

**Definition.** Enterprise sources are the storage systems that hold documents to be indexed: object storage, file shares, collaboration suites, document management systems and line-of-business applications.

**Purpose.** Each source has its own access methods, metadata and permission model, which the indexer must handle.

**What it includes.** Object storage offers simple listing and change notifications but little permission detail per file. File shares offer folder permissions inherited by files. Collaboration suites offer rich metadata, versions, sharing links and groups. Document management systems add workflows and record status. Applications hold attachments in databases. Connectors translate each source into a common model of document, metadata and permissions.

<a id="tbl-21-1"></a>



Table 21.1: Enterprise sources for retrieval

| Source | Change detection | Permission model | Typical difficulty |
|:---|:---|:---|:---|
| Object storage | Event notifications, listings | Bucket or prefix policies | No per-user rights on files |
| File shares | Change journals, scans | Folder access lists, inheritance | Deep inheritance, local groups |
| Collaboration suites | Change feeds, delta queries | Sites, groups, sharing links | Links shared with “everyone” |
| Document management | Events, versions | Roles per library and record | Drafts versus approved versions |
| Applications | Database change capture | Application roles | Rights live in code |



**Why it is needed.** Teams often index one convenient source and miss where the current version lives. An assistant then answers from an old copy on a file share while the approved version sits in a document system.

<a id="sec_21_1_3"></a>

### 21.1.3 Extraction and Cracking

**Definition.** Extraction, sometimes called document cracking, turns files of many formats into text, structure, tables and images that later steps can use.

**Purpose.** Its quality bounds the quality of every answer built on the index.

**What it includes.** Office documents and PDFs carry text, headings, tables and images. Scanned documents need optical character recognition. Layout models detect headings, lists and table cells. Images may be described by models. Spreadsheets need special handling, because their meaning lies in rows and columns. The *AI Systems Architecture Handbook* tells how cut tables in food safety procedures caused wrong answers until extraction kept headings with every table ([Section 6.6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-store-procedures)).

**Why it is needed.** A table read as a stream of numbers loses its meaning. A heading separated from its paragraph loses its context. Extraction errors become confident wrong answers, and they are invisible in counts of documents and passages.

<a id="sec_21_1_4"></a>

### 21.1.4 Chunking and Enrichment

**Definition.** Chunking divides extracted content into passages for retrieval; enrichment adds metadata, summaries, entities and embeddings to each passage.

**Purpose.** Together they make each passage findable, understandable alone and filterable.

**What it includes.** Passages follow the structure of documents: sections, steps, table rows with their headings. Each passage carries the document’s title, section path, validity dates, country, language, owner and class. Embeddings are computed per passage, as <a href="ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a> described. Entities, such as product groups or equipment types, can be extracted for filters and graphs. Enrichment steps are configured per source and document type.

**Why it is needed.** Passages without context answer the wrong question. A passage “keep at most 4 degrees” means nothing without the product it refers to. Enrichment carries the context into the index.

<a id="sec_21_1_5"></a>

### 21.1.5 Indexing at Scale

**Definition.** Indexing at scale is the design of indexers for millions of documents, with throughput, error handling and cost under control.

**Purpose.** Enterprise collections are large, and a naive indexer takes weeks or fails on the first odd file.

**What it includes.** Indexers run in parallel per source partition. Errors on single documents are recorded and retried, not allowed to stop the run. Throughput is limited by source throttling, extraction and embedding. Costs come from extraction services, embedding models and index storage. A first full run may take hours or days; later runs are incremental. Monitoring shows documents processed, failed, skipped and stale.

**Example.** The retailer’s first full indexing of the procedures library took about nine hours. The *Data Engineering Handbook* records it in [Chapter 21 (Building Ingestion for Retrieval)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval). About 2 % of documents failed on the first run, mostly password-protected files and scans without text. Their owners received a list and fixed or replaced them within a month.

**Why it is needed.** An indexer that stops at the first broken file never finishes. One that skips failures silently leaves holes nobody sees. Recorded failures with owners turn holes into a backlog.

> [!WARNING]
>
> ### Common Pitfall
>
> Indexing everything. A team points an indexer at all file shares and drives to “make all knowledge searchable”. The index fills with drafts, duplicates, personal files and outdated versions. Answers quote the wrong ones. Index curated sources with owners, and exclude the rest by default.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which sources an assistant’s index includes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Everything the indexer can reach | Exploration only, never production | Maximum coverage; wrong, outdated and sensitive answers |
> | Curated libraries with owners and review dates | Production assistants | Reliable answers; curation effort |
> | Curated libraries plus search of other sources on request | Broad knowledge with clear labels | Coverage with warnings; two quality levels |

<a id="sec-managed-ai-search-services"></a>

## 21.2 Managed AI Search Services

Cloud providers and search vendors offer services that combine connectors, indexers, enrichment, vector and keyword search and ranking. This section describes what they provide and how to decide between them and a custom pipeline (<a href="#fig-21-2">Figure 21.2</a>).



<a id="fig-21-2"></a>

![A managed AI search service bundles indexing and retrieval behind one interface](../../assets/diagrams/rendered/ch21-managed.png)

*Figure 21.2: A managed AI search service bundles indexing and retrieval behind one interface*



<a id="sec_21_2_1"></a>

### 21.2.1 Managed AI Search Service

**Definition.** A managed AI search service is a cloud service that indexes enterprise content and serves keyword, vector and hybrid search with ranking.

**Purpose.** It shortens the path from documents to retrieval and moves operation to the provider.

**What it includes.** Typical features are connectors or indexers for object storage, data lakes, databases and collaboration suites. Enrichment steps handle extraction, chunking and embedding. They also include hybrid search with semantic reranking, filters, security trimming and interfaces for retrieval-augmented generation. Some services index content into an index the customer configures. Others offer a ready-made enterprise search with connectors to many applications. The *AI Systems Architecture Handbook* discusses ready-made assistants over documents ([Section 6.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-permissions-freshness-citations)).

**Why it is needed.** Building connectors, extraction, chunking, embedding, indexing and ranking takes months. A managed service provides them in days. The question is whether its choices fit the documents and the rules.

<a id="sec_21_2_2"></a>

### 21.2.2 Indexers for Cloud Storage

**Definition.** Indexers for cloud storage are built-in components of search services. They read files from object storage and data lakes on a schedule or on change.

**Purpose.** They connect the largest stores of unstructured data to search with little code.

**What it includes.** The indexer is configured with a source container, a schedule and a set of enrichment steps. It detects new and changed blobs by timestamps or change tracking and deletions by soft-delete markers or listings. Metadata from the storage, such as tags and custom properties, map to index fields. Permissions from storage access lists can be carried to the index on some services. Large collections are split across several indexers.

<a id="tbl-21-2"></a>



Table 21.2: Indexer settings for cloud storage

| Setting | Purpose | Common mistake |
|:---|:---|:---|
| Data source and container | What is indexed | Pointing at a whole account |
| Change detection | Incremental runs | Relying on full scans |
| Deletion detection | Remove deleted files | Not configured; deleted files stay findable |
| Enrichment steps | Extraction, chunking, embeddings | Default chunking for every document type |
| Field mappings | Metadata into filters | Metadata left out, filters impossible |



**Why it is needed.** Storage holds the files; the indexer decides whether they appear in answers. Small configuration choices, such as deletion detection, decide whether a deleted contract keeps being quoted.

<a id="sec_21_2_3"></a>

### 21.2.3 Enterprise Search Products

**Definition.** Enterprise search products are ready-made search and assistant services with connectors to many applications and permission sync.

**Purpose.** They offer broad coverage quickly for organizations with many sources.

**What it includes.** They connect to collaboration suites, ticket systems, code repositories, customer systems and file shares. They sync permissions and identities to show each user only what they may see. They provide a search interface and often an assistant. Customization of chunking, ranking and data handling is more limited than in a custom index. Data leaves the sources into the product’s index, which governance must accept.

**Why it is needed.** For broad internal search, a ready-made product reaches many sources in weeks. For a narrow, high-stakes assistant, such as food safety, the control of a custom index may matter more.

<a id="sec_21_2_4"></a>

### 21.2.4 Build, Buy or Compose

**Definition.** Build, buy or compose describes the choice between a custom retrieval pipeline, a ready-made service and a combination of managed components.

**Purpose.** It matches the effort to the quality, control and coverage required.

**What it includes.** Building gives full control over extraction, chunking, ranking and data flows, at high effort. Buying a ready-made product gives coverage and speed, with less control. Composing uses a managed search index with custom enrichment and the enterprise’s own pipelines. The choice may differ per use: a ready-made product for general search, a composed design for critical assistants.

**Why it is needed.** Enterprises that build everything spend a year on connectors. Those that buy everything find they cannot fix the extraction of one critical document type. Composing is often the balance.

<a id="sec_21_2_5"></a>

### 21.2.5 Criteria for Choosing a Service

**Definition.** Criteria for choosing a service are the properties against which retrieval options are compared: sources, extraction quality, permission handling, freshness, residency, cost and exit.

**Purpose.** They turn vendor demonstrations into comparable evidence.

**What it includes.** The test uses the enterprise’s own documents and questions, not demonstrations. It measures extraction of tables and scans, retrieval quality on real questions and permission trimming. It also measures time from change to index and cost per thousand documents and queries. It checks where indexes and enrichment run, for residency. It checks whether indexes and enrichment can be exported, for exit.

<a id="tbl-21-3"></a>



Table 21.3: Market examples of AI search and retrieval services (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Managed AI search and RAG services | — | <span data-product="amazon-bedrock-knowledge-bases">Amazon Bedrock Knowledge Bases</span>, <span data-product="azure-ai-search">Azure AI Search</span>, <span data-product="search-gemini-enterprise-agent-platform">Agent Search in Gemini Enterprise Agent Platform</span> |
| Search engines with vector and hybrid search | <span data-product="apache-solr">Apache Solr</span>, <span data-product="elasticsearch">Elasticsearch</span> (AGPL option), <span data-product="opensearch">OpenSearch</span>, <span data-product="vespa">Vespa</span> | <span data-product="amazon-opensearch-service">Amazon OpenSearch Service</span>, <span data-product="elastic-cloud">Elastic Cloud</span>, Vespa Cloud |
| Enterprise search and assistant products | <span data-product="onyx">Onyx</span> | <span data-product="coveo">Coveo</span>, <span data-product="glean">Glean</span>, <span data-product="microsoft-365-copilot">Microsoft 365 Copilot</span> connectors |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer tested three options with 300 real employee questions and 2,000 procedures. The decisive criteria were extraction of tables and the handling of drive permissions. It chose a managed search index with its own extraction for tables, the composed approach.

**Why it is needed.** Choices based on demonstrations fail on the first scanned form or nested permission. Tests with real documents reveal these limits before the contract.

> [!WARNING]
>
> ### Common Pitfall
>
> The search service as a black box. A team configures a managed service with default settings and never inspects its passages. Answers are poor, and the team changes the model three times. Look at what the indexer produced before blaming the model.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to build retrieval for an assistant over documents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Ready-made enterprise search product | Broad internal search, many sources | Fast and wide; limited control of extraction and ranking |
> | Managed search index with custom enrichment | Critical assistant, specific document types | Control where it matters; integration work |
> | Fully custom pipeline and search engine | Special requirements, strong team | Full control; high effort and operation |

<a id="sec-permission-aware-retrieval"></a>

## 21.3 Permission-Aware Retrieval

An index copies content from many sources into one place. If it ignores permissions, it becomes the easiest way to read what one should not. This section describes how retrieval respects permissions (<a href="#fig-21-3">Figure 21.3</a>).



<a id="fig-21-3"></a>

![Permissions are carried into the index and applied at query time](../../assets/diagrams/rendered/ch21-perms.png)

*Figure 21.3: Permissions are carried into the index and applied at query time*



<a id="sec_21_3_1"></a>

### 21.3.1 Permission-Aware Retrieval

**Definition.** Permission-aware retrieval returns only passages from documents that the requesting user is allowed to read in the source.

**Purpose.** It prevents the index and the assistant from becoming a path around access control.

**What it includes.** Each index entry carries the identities or groups allowed to read its document. At query time, the search filters entries by the user’s identities. The user’s identity comes from the application, not from the model. Permissions in the source change, so they are synchronized regularly. The *AI Systems Architecture Handbook* describes permissions in the search from the system’s side ([Section 6.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-permissions-freshness-citations)).

**Why it is needed.** Take an assistant that answers from all documents with a service account. It shows salary tables, investigation reports and drafts to anyone who asks the right question. Permission-aware retrieval keeps each answer within what the user could open anyway.

<a id="sec_21_3_2"></a>

### 21.3.2 Early and Late Binding

**Definition.** Early binding stores permissions in the index and filters at query time; late binding checks each result against the source at query time.

**Purpose.** The choice trades speed against accuracy of permissions.

**What it includes.** Early binding is fast: the filter runs inside the search engine. Its permissions are as current as the last sync. Late binding asks the source whether the user may read each result. It is always current but slower and loads the source. Hybrid designs filter early and verify the top results late. Sensitive collections may justify late binding.

<a id="tbl-21-4"></a>



Table 21.4: Early and late binding of permissions

| Approach | Speed | Freshness of rights | Load on source |
|:---|:---|:---|:---|
| Early binding with periodic sync | Fast | Minutes to hours old | Low |
| Late binding per result | Slower | Current | High |
| Early filter plus late check of top results | Medium | Current for shown results | Medium |
| Separate indexes per audience | Fast | As current as rebuilds | Low |



**Why it is needed.** A user removed from a group may still see documents for hours with early binding. With late binding, the assistant may be too slow. The design must state which delay is acceptable for which content.

<a id="sec_21_3_3"></a>

### 21.3.3 Filters in Vector Search

**Definition.** Filters in vector search restrict similarity results to passages that meet conditions, such as the groups that may read them.

**Purpose.** They are how permissions and metadata reach a nearest-neighbour index.

**What it includes.** Post-filtering searches first and drops forbidden results, which can leave too few when the filter matches little. Pre-filtering or filter-aware graph search applies the condition during the search and keeps recall. Users in hundreds of groups produce long filter lists, which some services limit. Source permissions may include deny entries that a plain list of allowed groups cannot express; such documents need special handling or exclusion. Recall must be measured per filter, especially for small groups.

**Why it is needed.** A permission filter that silently lowers recall makes the assistant look ignorant for some users. A filter that ignores deny entries shows them documents they must not see. Both must be tested with real users and groups (<a href="ch09-vector-databases-and-indexes.md#sec-hybrid-search-filters">Section 9.4</a>).

<a id="sec_21_3_4"></a>

### 21.3.4 Identity and Group Resolution

**Definition.** Identity and group resolution maps users to all the groups and identities that grant them access in each source.

**Purpose.** Permissions only work if the index knows who belongs to which group.

**What it includes.** Sources use groups from the directory, local groups, nested groups and sharing links. The indexer expands groups or stores group identifiers and resolves the user’s memberships at query time. Links shared with “everyone in the organization” or “anyone with the link” need explicit rules. Identities from acquired companies or partners may live in other directories. Guest accounts need special care.

**Why it is needed.** Most permission errors in retrieval come from groups, not from documents. A group that grants all staff read access, added for a test, exposes a whole drive to the assistant.

<a id="sec_21_3_5"></a>

### 21.3.5 Sensitive Content and Exclusions

**Definition.** Sensitive content handling decides which documents or passages are excluded, redacted or restricted before indexing.

**Purpose.** It keeps the index from concentrating sensitive content, even where permissions would allow it.

**What it includes.** Scans before indexing detect personal data, credentials and restricted classes. Documents may be excluded, redacted or indexed in a restricted collection. Labels from the source, such as sensitivity labels, map to index fields and policies. The retailer’s scan of its procedures library found about 1,240 documents with personal data, such as staff lists and incident reports. They were excluded or redacted, as the *Data Governance Handbook*, [Chapter 19 (Governing Data for AI)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai) records.

**Why it is needed.** Permissions protect against the wrong reader. Exclusions protect against the wrong content being concentrated in a place built for easy finding. Both are needed.

<a id="sec_21_3_6"></a>

### 21.3.6 Auditing Retrieval

**Definition.** Auditing retrieval records which passages were returned to which user, for which question.

**Purpose.** It shows what an assistant revealed and supports investigation of leaks.

**What it includes.** The trace of each answer records the user, the question, the passages retrieved and the documents they came from. Access to restricted collections is logged like access to restricted tables, as <a href="ch16-data-security-architecture.md#sec-data-security-architecture">Chapter 16</a> described. Reports show which documents are retrieved most and by whom. Alerts flag retrieval of documents marked sensitive.

<a id="tbl-21-5"></a>



Table 21.5: Market examples of security trimming and sensitivity labels (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Security trimming in search services | <span data-product="opensearch">OpenSearch</span> document-level security, <span data-product="apache-solr">Solr</span> filter queries | <span data-product="amazon-bedrock-knowledge-bases">Amazon Bedrock Knowledge Bases</span> metadata filters, <span data-product="azure-ai-search">Azure AI Search</span> document-level access, <span data-product="elasticsearch">Elasticsearch</span> document level security, access control in <span data-product="search-gemini-enterprise-agent-platform">Agent Search in Gemini Enterprise Agent Platform</span> |
| Sensitivity labels and discovery | <span data-product="microsoft-presidio">Microsoft Presidio</span> | Google Cloud <span data-product="google-sensitive-data-protection">Sensitive Data Protection</span>, <span data-product="microsoft-purview">Microsoft Purview</span> Information Protection, <span data-product="varonis">Varonis</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s assistant traces store, for each answer, the employee, the store, the documents retrieved and their sensitivity labels. A monthly report lists documents labelled confidential that were retrieved at all. In the first months, it listed none.

**Why it is needed.** Without an audit trail, a leak through an assistant cannot be measured or proven absent. With it, the enterprise can answer who saw what.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting the model to keep secrets. A team indexes all documents and instructs the model “do not reveal confidential information”. A user asks indirectly, and the model complies helpfully. Permissions must be enforced in retrieval, before the model sees anything.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how retrieval enforces document permissions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Early binding with frequent sync | Most collections, minutes of delay acceptable | Fast; short window of stale rights |
> | Early filter plus late check of shown results | Sensitive collections | Accurate for what users see; more latency |
> | Separate indexes per audience | Few, stable audiences | Simple and safe; duplication and rebuilds |

<a id="sec-freshness-and-change-feeds"></a>

## 21.4 Freshness and Change Feeds

Documents change: procedures are revised, contracts expire, files are deleted. This section describes how indexes stay current through change feeds, deletion handling and versioning (<a href="#fig-21-4">Figure 21.4</a>).



<a id="fig-21-4"></a>

![Change feeds keep the index current, including deletions and permission changes](../../assets/diagrams/rendered/ch21-fresh.png)

*Figure 21.4: Change feeds keep the index current, including deletions and permission changes*



<a id="sec_21_4_1"></a>

### 21.4.1 Freshness of an Index

**Definition.** Freshness of an index is the delay between a change in a source and its effect on search results.

**Purpose.** It decides whether answers reflect current knowledge.

**What it includes.** Freshness has several parts: detection of the change, processing, embedding and publication in the index. Each source and indexer adds delay. A freshness target is set per collection, such as 15 minutes for procedures and a day for archives. Freshness applies to additions, edits, deletions and permission changes, which may have different targets.

**Why it is needed.** A procedure changed after a food incident must reach the assistant before the next shift asks. An assistant that quotes yesterday’s version can cause the harm the change was meant to prevent.

<a id="sec_21_4_2"></a>

### 21.4.2 Change Feeds and Notifications

**Definition.** Change feeds and notifications are mechanisms by which sources report new, changed and deleted items to consumers.

**Purpose.** They allow incremental indexing without scanning whole collections.

**What it includes.** Object storage emits events for created and deleted objects. Collaboration suites offer delta queries that return changes since a token. File shares offer change journals. Databases offer change data capture, as <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> described. Where no feed exists, periodic listing with timestamps is the fallback, at higher cost and delay. Feeds can lose events, so periodic reconciliation compares the index with the source.

<a id="tbl-21-6"></a>



Table 21.6: Change feeds and reconciliation per source

| Source | Mechanism | Reconciliation |
|:---|:---|:---|
| Object storage | Event notifications | Periodic listing compared with index |
| Collaboration suite | Delta queries with tokens | Weekly full comparison |
| File share | Change journal or scheduled scan | Nightly scan of timestamps |
| Database attachments | Change data capture | Counts per table |



**Why it is needed.** Full scans of millions of documents every few minutes are impossible. Feeds make frequent updates cheap. Reconciliation catches the events that feeds lose.

<a id="sec_21_4_3"></a>

### 21.4.3 Deletion and Retention in the Index

**Definition.** Deletion in the index removes entries when their source document is deleted, expires or must be erased.

**Purpose.** It keeps the index from outliving the rules that govern its sources.

**What it includes.** Deletions arrive through feeds, soft-delete markers or reconciliation. All passages and vectors of a document are removed together, found by document identifier. Retention rules of the source apply to the index. Erasure requests that reach a document must reach its index entries. The retailer deletes index entries within 24 hours of source deletion, as its governance requires.

**Why it is needed.** Deleted documents that remain in an index are quoted as if valid. Personal data erased from the source but present in the index breaks the erasure promise.

<a id="sec_21_4_4"></a>

### 21.4.4 Versions and Validity

**Definition.** Version and validity handling ensures that the index serves the approved, currently valid version of each document.

**Purpose.** It prevents answers from drafts, superseded versions or rules not yet in force.

**What it includes.** Documents carry status, such as draft or approved, and validity dates. Indexers include only approved versions in production collections. Validity dates become filters, so that a rule valid from next month is not served today. Superseded versions are removed or moved to an archive collection with clear labels.

**Why it is needed.** Collaboration suites keep many versions and drafts in the same place. An indexer that reads everything serves the draft as readily as the approved procedure.

<a id="sec_21_4_5"></a>

### 21.4.5 Monitoring Index Health

**Definition.** Monitoring index health measures freshness, completeness, failures and quality of an index over time.

**Purpose.** It shows whether the index still reflects its sources.

**What it includes.** Measures include the age of the oldest unprocessed change and documents in source versus in index. Others are failed documents, entries without required metadata and retrieval quality on a fixed set of questions. Alerts fire when freshness or completeness breaks its target. <a href="ch22-data-operations-observability.md#sec-data-operations-observability">Chapter 22</a> describes data observability across the platform.

**Example.** The retailer’s index dashboard shows the delay of the last change processed, documents per drive in source and in index and failed documents. One Monday, the delay rose to four hours because the collaboration suite throttled the indexer after a bulk upload. The team added throttling limits to the indexer’s schedule.

**Why it is needed.** An index can drift from its sources for weeks without anyone noticing. Answers degrade slowly. Monitoring turns drift into an alert.

> [!WARNING]
>
> ### Common Pitfall
>
> Deletions forgotten. A team configures incremental indexing for new and changed documents and forgets deletions. A withdrawn procedure for handling a recalled product stays in the index for months. Treat deletion as a first-class change, with its own target.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the index learns about source changes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Scheduled full scans | Small collections, no feeds | Simple; slow and costly at scale |
> | Change feeds with periodic reconciliation | Most enterprise sources | Fresh and efficient; feed handling needed |
> | Event-driven updates with immediate indexing | Urgent content, such as recalls | Freshest; more complexity and cost |

<a id="sec-knowledge-graphs-graph-based-retrieval"></a>

## 21.5 Knowledge Graphs and Graph-Based Retrieval

Some questions are about relationships: which products contain an allergen, which stores use a piece of equipment, which procedures depend on a regulation. This section describes knowledge graphs and how they complement passage retrieval (<a href="#fig-21-5">Figure 21.5</a>).



<a id="fig-21-5"></a>

![Graph-based retrieval follows relationships that passages alone cannot answer](../../assets/diagrams/rendered/ch21-graph.png)

*Figure 21.5: Graph-based retrieval follows relationships that passages alone cannot answer*



<a id="sec_21_5_1"></a>

### 21.5.1 Knowledge Graph

**Definition.** A knowledge graph represents entities and their relationships as typed nodes and edges, so that they can be queried and reasoned over.

**Purpose.** It answers questions that require following relationships across many documents and records.

**What it includes.** Nodes are entities: products, stores, equipment, suppliers, regulations, procedures. Edges are relationships: contains, located in, supplied by, governed by. The graph is built from structured data, such as product master data, and from entities extracted from documents. Property graphs and RDF are the two main models, as <a href="ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model">Chapter 7</a> described. Queries traverse paths, which text search cannot do.

**Why it is needed.** Passage search finds text that resembles the question. “Which procedures apply to stores with this freezer model?” needs a list of stores, their equipment and the procedures linked to each. Only a graph or structured data can answer it completely.

<a id="sec_21_5_2"></a>

### 21.5.2 Building a Graph from Enterprise Data

**Definition.** Building a graph from enterprise data combines master data, reference data and entities extracted from documents into one connected model.

**Purpose.** It turns scattered knowledge into a structure that can be navigated.

**What it includes.** Master data provides reliable nodes for products, stores and suppliers. Reference data provides categories and codes. Extraction from documents finds mentions of these entities and links passages to them. Entity resolution matches mentions to existing nodes. A schema, or ontology, defines types and relationships. Owners maintain parts of the graph like data products.

<a id="tbl-21-7"></a>



Table 21.7: Sources of an enterprise knowledge graph

| Source | Contributes | Reliability |
|:---|:---|:---|
| Product master data | Products, groups, allergens | High |
| Store and asset registers | Stores, equipment, models | High |
| Procedures and manuals | Links from procedures to equipment and products | Medium, depends on extraction |
| Regulations library | Rules and their scope | Medium to high |
| Incident reports | Equipment failures, causes | Medium; may contain personal data |



**Why it is needed.** Graphs built only from extraction are noisy. Graphs anchored in master data are reliable where it matters and enriched where it helps.

<a id="sec_21_5_3"></a>

### 21.5.3 Graph-Based Retrieval

**Definition.** Graph-based retrieval uses a knowledge graph to find entities, relationships and linked passages that answer a question.

**Purpose.** It improves answers to questions about relationships, aggregates and overviews.

**What it includes.** One method finds entities in the question, follows edges in the graph and retrieves passages linked to the entities found. Another builds summaries of communities of related entities, which help with questions about whole collections. Research on graph-based retrieval has shown gains on such overview questions. Graph queries can also be generated from the question and run directly. The *AI Systems Architecture Handbook* introduces graphs and structured knowledge in retrieval ([Section 6.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-graphs-structured)).

**Why it is needed.** Assistants that only search passages answer “how do I clean freezer model X” well. They answer “which stores have freezer model X” poorly. Graphs close this gap.

<a id="sec_21_5_4"></a>

### 21.5.4 Structured Data alongside Documents

**Definition.** Structured data alongside documents means answering parts of questions from tables and data products instead of from text.

**Purpose.** It gives exact answers where text would only approximate.

**What it includes.** Questions about stock, prices, opening hours or counts are answered by tools over data products, as <a href="ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a> described. Questions about rules and procedures are answered by passages. Questions about relationships use the graph. A router or the agent decides which source to use. Each answer cites its source: a document passage, a record or a graph path.

**Why it is needed.** Text about stock levels is always out of date. A tool that reads the stock product is current. Mixing kinds of knowledge gives each question its most reliable source.

<a id="sec_21_5_5"></a>

### 21.5.5 Costs and Limits of Graphs

**Definition.** The costs and limits of graphs are the effort to build and maintain them and the questions they still cannot answer.

**Purpose.** Knowing them keeps graphs for the cases that justify them.

**What it includes.** Building a graph needs a schema, entity resolution and owners. Extraction by models is costly and imperfect, and needs review. Graphs must be kept current like indexes. They also hold the same permissions problem: edges can reveal relationships that users may not see. Many assistants need no graph at all; others need one only for a few entity types.

<a id="tbl-21-8"></a>



Table 21.8: Market examples of graph databases and graph retrieval (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Graph databases | <span data-product="apache-age">Apache AGE</span>, <span data-product="janusgraph">JanusGraph</span>, <span data-product="neo4j">Neo4j</span> Community Edition | <span data-product="amazon-neptune">Amazon Neptune</span>, <span data-product="azure-cosmos-db">Azure Cosmos DB</span> for Apache Gremlin, Neo4j AuraDB, <span data-product="tigergraph">TigerGraph</span> |
| Graph-based retrieval frameworks | <span data-product="lightrag">LightRAG</span>, <span data-product="microsoft-graphrag">Microsoft GraphRAG</span>, Neo4j GraphRAG for Python | Graph retrieval in <span data-product="amazon-bedrock-knowledge-bases">Amazon Bedrock Knowledge Bases</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer built a small graph of stores, refrigeration equipment models and the procedures for each model. It came from the asset register and procedure metadata. The assistant uses it for one kind of question: what applies to the equipment in this store. Everything else uses passages and tools.

**Why it is needed.** A graph built for every question costs more than it returns. A graph built for the questions passages cannot answer earns its upkeep.

> [!WARNING]
>
> ### Common Pitfall
>
> A graph to fix bad passages. A team builds a knowledge graph because the assistant’s answers are poor. The real cause is extraction that cuts tables in half. The graph inherits the broken content. Fix extraction first; add a graph for relationship questions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether an assistant needs a knowledge graph.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Passages and tools only | Questions about rules and current records | Simple; relationship questions answered poorly |
> | Small graph for selected entity types | A few frequent relationship questions | Targeted gain; graph upkeep for those types |
> | Broad enterprise knowledge graph | Many relationship and overview questions | Strong coverage; large build and governance effort |

<a id="sec-indexing-procedures-library-assistant"></a>

## 21.6 Worked Example — Indexing the Procedures Library for an Assistant

**Context and constraints.** The reference retailer’s store assistant answers employees from the procedures library: about 38,000 documents in the collaboration suite’s 14 shared drives and in two older file shares. They covered food safety, returns, cash handling, safety at work and equipment. <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a> chose the store, the search engine already used for catalogue and order search; this example covers extraction, permissions and indexing. The *AI Systems Architecture Handbook* describes the assistant’s retrieval and answer quality ([Section 6.6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-store-procedures)). This example covers the storage and indexing layer. The requirements were a freshness of 15 minutes for changes and permissions as in the drives. Personal data had to be excluded, and deletions applied within 24 hours.

**Alternatives considered.** The architects compared three designs.

<a id="tbl-21-9"></a>



Table 21.9: Options considered for indexing the procedures

| Option | Control of extraction | Permissions | Verdict |
|:---|:---|:---|:---|
| Ready-made enterprise search product | Low | Synced automatically | Rejected: tables extracted poorly |
| Search engine of <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a>, managed, with custom extraction and permission sync | High where needed | Synced every 5 minutes | Chosen |
| Custom pipeline and self-hosted search engine | Full | Custom build | Rejected: effort and operation |



**Decision.** A custom extraction step kept tables with their headings. The managed search engine chosen in <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">Chapter 9</a> served hybrid search with filters. Change feeds from the collaboration suite drove incremental indexing every ten minutes. The two file shares, which held old reference documents, were scanned nightly and had a freshness target of one day. Permissions of the 14 drives were synced every five minutes and applied at query time as filters on group identifiers. A scan before indexing excluded or redacted documents with personal data.

**Outcome.** Of about 38,000 documents, about 760 failed on the first run, and about 440 with personal data were excluded. About 800 more were redacted and indexed. The index held about 410,000 passages from about 36,800 documents.

<a id="tbl-21-10"></a>



Table 21.10: Targets and results of the procedures index

| Measure | Target | Result |
|:---|:---|:---|
| Freshness of edits in the drives, p95 | 15 min | About 12 min |
| Permission sync | — | Every 5 min |
| Deletion from index after source deletion | 24 h | Under 1 h in practice |
| Documents with personal data excluded or redacted | All found | About 1,240 (440 excluded, 800 redacted) |
| Failed documents on first run | — | About 2 %, fixed by owners within a month |





<a id="fig-21-6"></a>

![Drives feed a permission-aware index; a forgotten group exposed about 230 HR drafts. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch21-worked.png)

*Figure 21.6: Drives feed a permission-aware index; a forgotten group exposed about 230 HR drafts. Dashed arrows: the failure path*



**Costs and measures.** The design and build took about four months with three engineers. The first full run took about nine hours. Running costs, mostly extraction and embedding of changes and the search service, were a small share of the assistant’s total cost. Owners of the drives received a monthly report of failed and stale documents (<a href="#fig-21-6">Figure 21.6</a>).

**Failure scenario.** Six weeks after the pilot started, a store employee asked the assistant about holiday rules. The answer cited a draft from the HR department. The draft proposed changes to shift allowances that had not been announced. The citation linked to a drive the employee had never opened. Permissions were working as designed. The drive “HR procedures” had a group with read access named “all staff, temporary”. An HR coordinator had added it months earlier to share one approved document during a migration and had never removed it. The group gave every employee read access to the whole drive, including about 230 draft documents.

The documents had been readable by everyone in the collaboration suite all along. Nobody had found them, because nobody browsed that drive. The assistant had made them findable in seconds. The group was removed within the hour, and the index followed within five minutes. The HR drafts moved to a separate drive that is not indexed. The retailer added a monthly review of the permissions of all 14 drives, as the *Data Governance Handbook*, [Chapter 19 (Governing Data for AI)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai) records. The pilot’s filter excluded documents marked as draft. The HR drive carried no status metadata, so its drafts passed. The index now rejects documents without a status, whatever their permissions. The review stated the lesson plainly: retrieval does not create permission problems, it reveals them.

> [!NOTE]
>
> ### Review Checklist — Retrieval over Enterprise Storage
>
> - □ The index covers curated sources with owners; other sources are excluded by default.
> - □ Extraction is checked per document type, and tables keep their headings.
> - □ Passages carry metadata for validity, country, language, class and permissions.
> - □ The choice between ready-made, managed and custom retrieval was tested with real documents and questions.
> - □ Permissions are synced and applied in retrieval, with a stated maximum delay.
> - □ Groups that grant broad access to indexed sources are reviewed regularly.
> - □ Documents with personal data or draft status are excluded or restricted before indexing.
> - □ Change feeds keep the index fresh, including deletions, with periodic reconciliation.
> - □ Index health is monitored for freshness, completeness and failures.

*Developed as a case:* [Thirty-eight thousand procedures for the store assistant](https://cesarcastrocuba.github.io/docforge-data-architecture/site/procedures-index/index.html).

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Retrieval over enterprise storage is a data pipeline from storage to index, not a model feature.
- Extraction quality bounds answer quality; check tables, headings and scans.
- Managed AI search services shorten the path, if their extraction and permissions fit.
- Permissions and deletions must travel with every document into the index.
- Retrieval reveals permission problems that browsing hid; review broad groups.
- Freshness covers additions, edits, deletions and permission changes, each with a target.
- Knowledge graphs answer relationship questions that passages cannot.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  Why does the quality of extraction bound the quality of an assistant’s answers (<a href="#sec-indexers-over-object-and-file-storage">Section 21.1</a>)?
2.  Which criteria would you test before choosing a managed AI search service (<a href="#sec-managed-ai-search-services">Section 21.2</a>)?
3.  What is the trade-off between early and late binding of permissions (<a href="#sec-permission-aware-retrieval">Section 21.3</a>)?
4.  How should an index learn about deletions, and why does it matter for erasure (<a href="#sec-freshness-and-change-feeds">Section 21.4</a>)?
5.  Why did the assistant reveal HR drafts, and which two rules now prevent it (<a href="#sec-indexing-procedures-library-assistant">Section 21.6</a>)?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- Lewis, P. et al. “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks”. *Advances in Neural Information Processing Systems 33*, 2020.
- Manning, C. D., Raghavan, P. and Schütze, H. *Introduction to Information Retrieval*. Cambridge University Press, 2008.
- Robertson, S. and Zaragoza, H. “The Probabilistic Relevance Framework: BM25 and Beyond”. *Foundations and Trends in Information Retrieval*, 2009.
- Cormack, G., Clarke, C. and Büttcher, S. “Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods”. *ACM SIGIR Conference*, 2009.
- Malkov, Y. and Yashunin, D. “Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs”. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 42(4), 2020.
- Edge, D. et al. “From Local to Global: A Graph RAG Approach to Query-Focused Summarization”. arXiv 2404.16130, 2024.
- Hogan, A. et al. “Knowledge Graphs”. *ACM Computing Surveys*, 2021.

<!-- /library -->

---

← [20. Data Architecture for AI](ch20-data-architecture-for-ai.md) · [Contents](../../README.md) · [22. Data Operations and Observability](ch22-data-operations-observability.md) →
