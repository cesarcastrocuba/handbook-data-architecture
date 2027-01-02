← [8. Time-Series, Search, Ledger and In-Memory Stores](ch08-time-series-search-ledger-and-in-memory-stores.md) · [Contents](../../README.md) · [10. Distributed Data Systems](ch10-distributed-data-systems.md) →

<a id="sec-vector-databases-indexes"></a>

# 9. Vector Databases and Indexes

A customer photographs a lamp in a friend’s flat and asks the app for something similar. A store employee asks the assistant how to handle a returned freezer. Neither question can be answered by matching words or keys. Both can be answered by turning the picture, the question and every candidate into lists of numbers, called vectors, and finding the nearest ones. Since 2022, the demand for this kind of search has grown from a few research teams to almost every enterprise. A whole family of databases has appeared, and every existing family has added vector indexes. This chapter explains vectors, similarity and the index algorithms that make similarity search fast. It then compares kinds of vector store, hybrid search with filters and the work of running indexes at scale. It ends with the retailer’s choice of vector stores for products and procedures.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A product, search or assistant feature needs similarity search over text, images or other content.
> - A team proposes a dedicated vector database and you must compare it with extensions of existing stores.
> - Vector search returns poor results or becomes slow and expensive as data grows.
> - The embedding model will change, and all vectors must be rebuilt.
> - Vector search must respect permissions, tenants or business filters.

> [!TIP]
>
> ### Key Takeaway
>
> A vector index trades exactness for speed, so state the recall you need and measure it. Prefer vectors inside a store you already run, combine them with words and filters, and plan for the day the embedding model changes.

<a id="sec-vectors-and-similarity"></a>

## 9.1 Vectors and Similarity

Before choosing a store, it helps to know what is stored and what “near” means. This section explains embeddings, distances and the exactness that indexes give up (<a href="#fig-9-1">Figure 9.1</a>).



<a id="fig-9-1"></a>

![Content becomes vectors, and nearness stands for similarity](../../assets/diagrams/rendered/ch09-vectors.png)

*Figure 9.1: Content becomes vectors, and nearness stands for similarity*



<a id="sec_9_1_1"></a>

### 9.1.1 Embeddings

**Definition.** An embedding is a vector of numbers that a model produces for a piece of content, so that similar content has nearby vectors.

**Purpose.** It turns meaning into geometry, which computers can search.

**What it includes.** Text models embed words, sentences or passages. Image models embed pictures. Multimodal models place text and images in the same space, so a sentence can find a picture. Typical vectors have between 256 and 4,096 dimensions. Each model has its own space: vectors from two models cannot be compared. The choice of embedding model is made in the *AI Systems Architecture Handbook* ([Section 6.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-embeddings-indexes)). This chapter covers how the vectors are stored and searched.

**Why it is needed.** Vector stores are only as good as the embeddings in them. A perfect index over poor embeddings returns the wrong neighbours very quickly. The store and the model are chosen together and tested together.

<a id="sec_9_1_2"></a>

### 9.1.2 Distance Measures

**Definition.** A distance measure defines how near two vectors are.

**Purpose.** It must match the measure the embedding model was trained for, or results degrade.

**What it includes.** Cosine similarity compares directions and ignores length. Dot product combines direction and length. Euclidean distance, L2, measures straight-line distance. For vectors normalized to length one, cosine and dot product give the same ranking. Hamming distance applies to binary vectors. The model’s documentation states which measure to use. The index is built for one measure.

<a id="tbl-9-1"></a>



Table 9.1: Distance measures for vectors

| Measure | Compares | Typical use | Note |
|:---|:---|:---|:---|
| Cosine | Direction | Most text embeddings | Same as dot product on normalized vectors |
| Dot product | Direction and length | Models trained for it, recommendations | Fastest to compute |
| Euclidean (L2) | Straight-line distance | Some image models, clustering | Sensitive to length |
| Hamming | Differing bits | Binary quantized vectors | Very fast, less precise |



**Why it is needed.** An index built with Euclidean distance for a model trained with cosine returns plausible but worse results. The error is silent. Only a measurement of recall shows it.

<a id="sec_9_1_3"></a>

### 9.1.3 Dimensions and Memory

**Definition.** The dimensions of a vector, and the bytes per dimension, decide how much memory and storage a vector index needs.

**Purpose.** They drive the cost of vector search more than any other factor.

**What it includes.** A vector of 1,024 dimensions in 32-bit floats takes 4 kilobytes. Ten million such vectors take 40 gigabytes before index overhead. Graph indexes add links per vector. Many models allow shorter vectors, by truncation trained into the model, with a small loss of quality. Quantization reduces bytes per dimension (<a href="#sec-index-algorithms">Section 9.2</a>).

<a id="tbl-9-2"></a>



Table 9.2: Raw size of vectors by count and dimensions

| Vectors     | Dimensions | Raw size in 32-bit floats | With 8-bit quantization |
|:------------|:-----------|:--------------------------|:------------------------|
| 400,000     | 1,024      | About 1.6 GB              | About 0.4 GB            |
| 10 million  | 1,024      | About 41 GB               | About 10 GB             |
| 100 million | 768        | About 307 GB              | About 77 GB             |
| 1 billion   | 768        | About 3 TB                | About 770 GB            |



**Why it is needed.** A team embeds every image and passage at 3,072 dimensions without testing 1,024. It triples its memory bill for little gain. Dimensions are a cost decision as well as a quality one.

<a id="sec_9_1_4"></a>

### 9.1.4 Exact and Approximate Search

**Definition.** Exact nearest neighbour search compares the query with every vector; approximate nearest neighbour search, ANN, examines only part of them.

**Purpose.** Approximation makes search fast at scale at the cost of sometimes missing the true nearest neighbours.

**What it includes.** Exact search is simple and always correct. Its cost grows with the number of vectors. Beyond a few hundred thousand vectors on CPU, or a few million with accelerators, it becomes too slow for interactive use. Approximate search uses an index to visit a small fraction of vectors. Parameters trade speed against accuracy. For small collections, exact search is often fast enough and removes a source of error.

**Why it is needed.** A collection of 50,000 vectors needs no approximate index; exact search answers in milliseconds. Adding an index there adds parameters, memory and errors without benefit.

<a id="sec_9_1_5"></a>

### 9.1.5 Recall

**Definition.** Recall at k is the share of the true k nearest neighbours that an approximate search returns.

**Purpose.** It measures what the index gives up, so that the trade-off is chosen, not suffered.

**What it includes.** Compute true neighbours for a sample of queries by exact search. Run the same queries through the index. Recall at 10 of 0.95 means that, on average, 9.5 of the 10 true neighbours are found. Higher recall needs more work per query. Recall of the index is distinct from relevance of the results: an index with perfect recall over poor embeddings still returns irrelevant items. Public benchmarks such as ANN-Benchmarks compare algorithms on standard data sets.

**Why it is needed.** Vector stores are often compared by speed alone. A store that is twice as fast at recall 0.80 may be worse than a slower one at 0.98. Recall must be stated with every speed figure.

**Example.** The retailer’s product team embedded 240,000 product variants with an image and text model at 1,024 dimensions. Exact search took about 70 milliseconds per query on one server. An approximate index brought it to 4 milliseconds at a recall at 10 of 0.97. The team kept a weekly exact search on 500 sample queries to watch recall.

> [!WARNING]
>
> ### Common Pitfall
>
> Speed without recall. A vendor demonstration shows search over a billion vectors in two milliseconds. Nobody asks for the recall. In production, a third of the best matches never appear. Ask for recall at the stated speed, on data like yours, and measure it yourself.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a collection needs an approximate index.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Exact search | Up to a few hundred thousand vectors on CPU, or millions with accelerators or in batch | Always correct; cost grows linearly |
> | Approximate index with high recall | Larger collections, interactive latency | Fast; some misses, parameters to tune |
> | Approximate index plus exact rerank of candidates | Precision matters and collection is large | Near-exact top results; more computation |

<a id="sec-index-algorithms"></a>

## 9.2 Index Algorithms

Approximate search depends on the index. This section describes the main families of algorithms and how to choose among them (<a href="#fig-9-2">Figure 9.2</a>).



<a id="fig-9-2"></a>

![Main families of vector index algorithms](../../assets/diagrams/rendered/ch09-algos.png)

*Figure 9.2: Main families of vector index algorithms*



<a id="sec_9_2_1"></a>

### 9.2.1 Flat Indexes

**Definition.** A flat index stores vectors without structure and compares the query with every vector.

**Purpose.** It gives exact results and serves as the reference for measuring recall.

**What it includes.** The implementation is simple and benefits from vectorized instructions and accelerators. Its cost per query grows with the number of vectors. Memory equals the raw vectors. Flat search over a filtered subset, such as one customer’s documents, is often the right choice even in large systems.

**Why it is needed.** Flat search is underrated. When filters cut the candidates to thousands, it beats every approximate index in both speed and accuracy.

<a id="sec_9_2_2"></a>

### 9.2.2 Inverted File Indexes

**Definition.** An inverted file index, IVF, clusters vectors around centroids and searches only the clusters nearest to the query.

**Purpose.** It reduces the number of comparisons to a small fraction of the collection.

**What it includes.** Training runs a clustering algorithm, such as k-means, on a sample to find centroids. Each vector is assigned to its nearest centroid. A query compares itself with centroids, then searches the vectors in the closest few clusters. The number of clusters searched trades recall for speed. IVF indexes need training and may need retraining when data drifts. Combined with quantization, they handle very large collections in limited memory.

**Why it is needed.** IVF is economical for large, stable collections. Its weakness is drift: when new data falls between old clusters, recall drops until the index is rebuilt.

<a id="sec_9_2_3"></a>

### 9.2.3 Graph Indexes and HNSW

**Definition.** Hierarchical navigable small world graphs, HNSW, link each vector to its near neighbours in several layers. A search walks the graph from coarse to fine.

**Purpose.** They give high recall at low latency and accept inserts without retraining.

**What it includes.** Upper layers hold few vectors with long links; the bottom layer holds all vectors with short links. A query enters at the top and descends, moving to closer neighbours at each step. Parameters set the number of links per vector and the breadth of search when building and querying. Yury Malkov and Dmitry Yashunin published the algorithm in 2016. It is the most common index in vector stores today. Its main cost is memory: vectors and links must stay in memory for speed. Deletes leave gaps that degrade the graph until it is repaired.

**Why it is needed.** HNSW is the default for good reasons. It is also memory-hungry, and its build time grows with the collection. Knowing its parameters lets a team tune recall, speed and memory instead of accepting defaults.

<a id="sec_9_2_4"></a>

### 9.2.4 Quantization

**Definition.** Quantization compresses vectors by representing each value or group of values with fewer bits.

**Purpose.** It cuts memory and speeds comparisons, with a controlled loss of accuracy.

**What it includes.** Scalar quantization maps 32-bit floats to 8-bit integers, a quarter of the size. Binary quantization keeps one bit per dimension, a thirty-second, and works well with some models. Product quantization splits a vector into sub-vectors and replaces each with the identifier of a code, achieving high compression. Hervé Jégou and colleagues described product quantization in 2011. Rescoring the top candidates with full vectors recovers most of the lost accuracy.

<a id="tbl-9-3"></a>



Table 9.3: Quantization methods compared

| Method | Size relative to 32-bit floats | Accuracy loss | Typical use |
|:---|:---|:---|:---|
| Scalar, 8-bit | 1/4 | Small | Default compression |
| Binary | 1/32 | Moderate; rescoring advised | Very large collections, compatible models |
| Product quantization | 1/16 to 1/64 | Moderate to large | Billions of vectors, IVF indexes |
| Half precision, 16-bit | 1/2 | Very small | Accelerators, safe first step |



**Why it is needed.** Memory is the main cost of vector search. Quantization with rescoring often halves or quarters that cost with no visible change in results. It deserves a test before any capacity plan.

<a id="sec_9_2_5"></a>

### 9.2.5 Disk-Based Indexes

**Definition.** Disk-based vector indexes keep most of the index and the full vectors on solid-state drives and only compressed data in memory.

**Purpose.** They make very large collections affordable.

**What it includes.** DiskANN, published by Microsoft researchers in 2019, builds a graph designed for few disk reads per query. Compressed vectors in memory guide the search. Other designs store IVF lists on disk or in object storage. Latency is higher than in-memory HNSW, typically a few milliseconds more, at a fraction of the memory cost. Some services store vectors in object storage for very large, rarely queried collections.

**Why it is needed.** A billion vectors in memory need terabytes of memory. On solid-state drives with a disk-based index, they fit on a few servers. For collections of that size, disk-based indexes are the difference between possible and unaffordable.

<a id="sec_9_2_6"></a>

### 9.2.6 Choosing an Index

**Definition.** Choosing an index matches algorithm and parameters to the collection’s size, update rate, latency target and budget.

**Purpose.** It avoids defaults that fit someone else’s workload.

**What it includes.** The table summarizes common choices. The decision is confirmed by measuring recall and latency on a sample of the real collection with real queries. Parameters are recorded with the index, because a rebuild with different ones changes results.

<a id="tbl-9-4"></a>



Table 9.4: Choosing a vector index by situation

| Situation | Typical index | Reason |
|:---|:---|:---|
| Under a few hundred thousand vectors, or small filtered subsets | Flat | Exact and fast enough |
| Millions, frequent inserts, low latency | HNSW, possibly with 8-bit quantization | High recall, no retraining |
| Tens of millions to billions, memory-limited | IVF with product quantization, or disk-based graph | Affordable memory |
| Very large, rarely queried | Vectors in object storage with coarse index | Lowest cost, higher latency |



**Why it is needed.** Each algorithm fails in its own way: IVF with drift, HNSW with memory and deletes, quantization with precision. Choosing by the workload means knowing which failure is acceptable.

**Example.** The retailer’s procedures library produced about 410,000 passages at 1,024 dimensions. Full vectors in 32-bit floats take about 1.7 gigabytes. An HNSW index with 8-bit quantization held about 0.4 gigabytes of vectors plus about 0.2 gigabytes of links in memory. The full vectors for rescoring the top 100 stayed on disk. Recall at 10 was 0.98 against exact search. Without quantization, the index needed about 2 gigabytes of memory, for a recall gain too small to measure in answer quality.

> [!WARNING]
>
> ### Common Pitfall
>
> Default parameters forever. A team builds an HNSW index with default settings on 100,000 vectors. Two years later, the collection holds 30 million, and recall has fallen to 0.82 without anyone noticing. Record parameters, measure recall on a schedule and rebuild when the collection grows by an order of magnitude.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to reduce memory for a large vector index.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Scalar quantization with rescoring | First step for any large index | Quarter memory, small loss |
> | Shorter vectors from the same model | Model supports it, quality tested | Less memory and compute; small loss |
> | Disk-based index | Collection too large for memory at any quantization | Far less memory; higher latency |

<a id="sec-kinds-of-vector-stores"></a>

## 9.3 Dedicated, Integrated and Library Vector Stores

Vector search is offered in four forms: libraries, extensions of existing databases, search engines with vectors and dedicated vector databases. This section compares them (<a href="#fig-9-3">Figure 9.3</a>).



<a id="fig-9-3"></a>

![Four forms of vector search](../../assets/diagrams/rendered/ch09-kinds.png)

*Figure 9.3: Four forms of vector search*



<a id="sec_9_3_1"></a>

### 9.3.1 Vector Libraries

**Definition.** A vector library provides index algorithms inside an application process, without a database around them.

**Purpose.** It gives full control and speed for teams that build their own serving layer.

**What it includes.** Libraries offer flat, IVF, HNSW and quantized indexes, often with accelerator support. The application loads vectors, builds the index, saves it to files and answers queries. There is no replication, no access control, no transactions and no filtering beyond what the application writes. Libraries are common in research, batch jobs and as engines inside other products.

**Why it is needed.** Libraries are the fastest way to experiment and the hardest way to run production search. Teams that start with a library often rebuild half a database around it before choosing one.

<a id="sec_9_3_2"></a>

### 9.3.2 Vector Extensions of Existing Databases

**Definition.** Vector extensions add a vector type, distance functions and approximate indexes to databases designed for other models.

**Purpose.** They let vectors live next to the data they describe, in a store that is already run.

**What it includes.** Relational engines with vector types and HNSW or IVF indexes. Document databases with vector search over fields. Key-value stores with vector modules. Vectors share transactions, backups, access control and joins with the rest of the data. Filters can use ordinary columns. Scale and index choice are more limited than in dedicated stores, but grow with each release.

**Why it is needed.** For most enterprises, the first vector workloads involve thousands to a few million vectors. An extension serves them without a new engine, a new backup or a new security review.

<a id="sec_9_3_3"></a>

### 9.3.3 Search Engines with Vectors

**Definition.** Search engines with vectors combine inverted indexes for words with vector indexes for meaning.

**Purpose.** They serve hybrid search, where words and meaning together give the best results.

**What it includes.** Documents carry text fields and vector fields. Queries combine a keyword query, a vector query and filters, then merge scores. Engines add learned sparse representations and reranking. Facets and aggregations remain available. Cloud AI search services build on this form and add indexers and enrichment (<a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a>).

**Why it is needed.** Most document retrieval benefits from both words and meaning. A search engine that already serves product search can add vectors and answer both in one query. A pure vector database may do this less well, although several now combine word and vector search.

<a id="sec_9_3_4"></a>

### 9.3.4 Dedicated Vector Databases

**Definition.** A dedicated vector database is built primarily for storing and searching vectors, with metadata, filters and distribution.

**Purpose.** It offers the widest choice of indexes and the highest scale for vector workloads.

**What it includes.** Multiple index types, quantization options and disk-based indexes. Sharding and replication designed for vectors. Filtering integrated into the index search. Multi-tenancy for many collections. Interfaces in many languages. Most started after 2019 and evolve quickly. They add a new engine to operate, secure and back up, and keep metadata that must stay in step with systems of record.

**Why it is needed.** Collections of hundreds of millions of vectors, many tenants or demanding filters push extensions to their limits. Dedicated stores were built for that. Below that scale, their benefits must be weighed against one more engine.

<a id="sec_9_3_5"></a>

### 9.3.5 Cloud Vector Services

**Definition.** Cloud vector services offer vector search as a managed service, either as a feature of other services or as a dedicated product.

**Purpose.** They remove operational work and integrate with the provider’s storage and AI services.

**What it includes.** Vector search inside managed databases and search services. Vector buckets in object storage for very large, low-cost collections. AI search services that index files from storage and embed them automatically. Pricing by stored vectors, queries or capacity units. Data stays in that provider’s region and account.

<a id="tbl-9-5"></a>



Table 9.5: Market examples of vector search (December 2026)

| Kind | Examples | Fits when |
|:---|:---|:---|
| Vector libraries | <span data-product="faiss">FAISS</span>, <span data-product="hnswlib">hnswlib</span>, <span data-product="scann">ScaNN</span> | Custom serving, batch jobs, research |
| Extensions of existing databases | <span data-product="mongodb">MongoDB</span> Vector Search (Atlas and self-managed), <span data-product="oracle-ai-vector-search">Oracle AI Vector Search</span> (commercial), <span data-product="pgvector">pgvector for PostgreSQL</span>, <span data-product="redis">Redis</span> vector search (AGPL option) | Vectors beside existing data, moderate scale |
| Search engines with vectors | <span data-product="elasticsearch">Elasticsearch</span> (AGPL option), <span data-product="opensearch">OpenSearch</span>, <span data-product="vespa">Vespa</span> | Words and meaning in one query |
| Dedicated vector databases | <span data-product="lancedb">LanceDB</span>, <span data-product="milvus">Milvus</span>, <span data-product="pinecone">Pinecone</span> (managed service only), <span data-product="qdrant">Qdrant</span>, <span data-product="weaviate">Weaviate</span> | Very large collections, many tenants |
| Cloud vector services | <span data-product="amazon-s3-vectors">Amazon S3 Vectors</span>, <span data-product="azure-ai-search">Azure AI Search</span>, <span data-product="google-vector-search">Vector Search in Google Cloud</span> | Little operation, data in that cloud |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Cloud services are quick to start and tie vectors to one provider’s region, pricing and models. An exit plan states how vectors and metadata would be exported, or regenerated from sources.

<a id="sec_9_3_6"></a>

### 9.3.6 Choosing the Form

**Definition.** Choosing the form of vector store applies the decision method of <a href="ch03-choosing-data-stores.md#sec-choosing-data-stores">Chapter 3</a> to vector workloads.

**Purpose.** It avoids adding a vector database where an extension suffices, and the reverse.

**What it includes.** Start from size, growth, query rate, latency, filters, tenancy and the stores that hold the source data. Prefer the store where the data already lives. Move to a search engine when words matter. Move to a dedicated store when scale, tenancy or index choice exceed what the existing store offers. Prove the leading option with real vectors and queries, including filters and recall.

**Why it is needed.** The vector database market grew so fast that many enterprises adopted a dedicated store before their first use case. Several later moved vectors back into their main databases. Starting small and moving on measured need avoids that round trip.

**Example.** The retailer’s architects listed four vector workloads: product similarity, procedures for the store assistant, customer service case notes and supplier documents. Together they held under two million vectors. All four fitted extensions of stores already run: the relational engine for products and cases, the search engine for procedures and supplier documents. A dedicated vector store was recorded as an option above 50 million vectors.

> [!WARNING]
>
> ### Common Pitfall
>
> A vector database before a use case. A platform team installs a dedicated vector database “for AI”, before any team has a workload. Two teams use it, one with 8,000 vectors. Its operation costs more than both features earn. Start with the workload and the store where its data lives.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to store the vectors of a new workload.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Extension of the store that holds the source data | Moderate scale, filters on existing columns | One engine, joins and transactions; scale limits |
> | Search engine with vectors | Text retrieval where words matter | Hybrid search in one query; cluster to run |
> | Dedicated vector database or service | Very large scale, many tenants, special indexes | Best vector features; another engine and synchronization |

<a id="sec-hybrid-search-filters"></a>

## 9.4 Hybrid Search and Filters

Real queries rarely ask for similarity alone. They ask for similar items that are in stock, in a category, visible to this user and matching some words. This section covers how vector search combines with filters and with word search (<a href="#fig-9-4">Figure 9.4</a>).



<a id="fig-9-4"></a>

![Hybrid search merges word and vector results under filters](../../assets/diagrams/rendered/ch09-hybrid.png)

*Figure 9.4: Hybrid search merges word and vector results under filters*



<a id="sec_9_4_1"></a>

### 9.4.1 Filtering Strategies

**Definition.** Filtering strategies decide when metadata filters are applied relative to the vector search.

**Purpose.** They decide whether filtered queries stay accurate and fast.

**What it includes.** Post-filtering searches vectors first and removes results that fail the filter; with selective filters, few or no results remain. Pre-filtering applies the filter first and searches only matching vectors; with an approximate index, this can break the graph or clusters. Filtered index search applies the filter during the traversal, which modern stores support. For very selective filters, exact search over the filtered set is best.

<a id="tbl-9-6"></a>



Table 9.6: Filtering strategies in vector search

| Strategy | Works well when | Fails when |
|:---|:---|:---|
| Post-filtering | Filter keeps most vectors | Filter is selective: results disappear |
| Pre-filtering with exact search | Filter keeps few vectors | Filter keeps many: exact search too slow |
| Filtered index traversal | Most cases in modern stores | Extremely selective filters on graph indexes |
| Partition by filter value | Filter is always present, such as tenant | Many small partitions, cross-partition queries |



**Why it is needed.** A product search asks for “similar, in stock, size M”, and only 2 % of items match. With post-filtering, it returns nothing. Customers see an empty page. The filtering strategy is tested with the real selectivity of filters.

<a id="sec_9_4_2"></a>

### 9.4.2 Hybrid Search

**Definition.** Hybrid search runs a word search and a vector search for the same query and combines their results.

**Purpose.** It finds both exact terms, such as product codes and names, and meanings, such as paraphrases.

**What it includes.** Word search excels at rare terms, codes, names and exact phrases. Vector search excels at paraphrases and concepts. Results are merged by score normalization or by reciprocal rank fusion, which adds 1/(k + rank) for each list, with k often 60. Weights between the two can be tuned per use case. Most evaluations of document retrieval find hybrid better than either alone. The *AI Systems Architecture Handbook* discusses hybrid search and reranking ([Section 6.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-hybrid-reranking)).

**Why it is needed.** Pure vector search cannot find “order 2026-118734” or “model XR-200” reliably. Pure word search cannot find “how do I deal with a cold room that is too warm” in a document titled “Temperature excursions”. Hybrid search finds both.

<a id="sec_9_4_3"></a>

### 9.4.3 Sparse and Learned Representations

**Definition.** Sparse vectors represent text by weights on terms of a vocabulary; learned sparse models predict those weights, including for terms that do not appear.

**Purpose.** They combine the precision of words with some understanding of meaning, in an inverted index.

**What it includes.** Classic word search is a sparse representation with BM25 weights. Learned sparse models, such as SPLADE, expand a passage with related terms and weight them. They are stored in inverted indexes and searched like words. Some stores support sparse and dense vectors in one query. Sparse models can be easier to explain, because their terms are visible.

**Why it is needed.** Learned sparse retrieval narrows the gap between word and vector search and runs on infrastructure many enterprises already have. It is a third option worth testing.

<a id="sec_9_4_4"></a>

### 9.4.4 Reranking

**Definition.** Reranking reorders the top candidates from a first search with a more precise but slower model.

**Purpose.** It improves the top results without running the expensive model on the whole collection.

**What it includes.** The first stage retrieves 50 to 200 candidates with hybrid search. A cross-encoder model reads the query and each candidate together and scores relevance. The top ten are returned. Reranking adds tens to hundreds of milliseconds. Some search services include rerankers. Late-interaction models, such as ColBERT, compare token-level vectors and sit between first-stage search and full reranking.

**Why it is needed.** First-stage search is optimized for speed and recall. Reranking is optimized for precision at the top, where users look. Together they give the best results at acceptable cost.

<a id="sec_9_4_5"></a>

### 9.4.5 Multi-Vector and Multimodal Search

**Definition.** Multi-vector search represents one item with several vectors; multimodal search compares content across text, images and other media.

**Purpose.** They capture items that one vector describes poorly.

**What it includes.** A long document split into passages, each with its own vector, retrieved at passage level and grouped by document. A product with vectors for its image, its title and its description. Late-interaction models store one vector per token. Multimodal models let a text query find images or the reverse. Storage grows with the number of vectors per item, so these designs need careful sizing.

**Why it is needed.** A product photographed from three angles and described in nine languages is poorly served by one vector. Multi-vector designs improve results and multiply storage. The gain must be measured against the cost.

<a id="sec_9_4_6"></a>

### 9.4.6 Evaluating Search Quality

**Definition.** Evaluating search quality measures how well a search returns relevant results for representative queries.

**Purpose.** It turns tuning from opinion into measurement.

**What it includes.** A test set of queries with judged relevant results, built from logs and expert judgement. Metrics such as recall at k, precision at k and normalized discounted cumulative gain. Separate measurement of index recall (<a href="#sec-vectors-and-similarity">Section 9.1</a>) and of relevance. Online measures: click-through, zero results, conversions. Tests run before changes to models, indexes, weights or filters.

**Why it is needed.** Changes to an embedding model or a fusion weight can improve some queries and break others. Without a test set, nobody knows until customers complain.

**Example.** The retailer’s product search tested three configurations on 1,200 judged queries. Word search alone scored best on queries with codes and brand names. Vector search alone scored best on descriptive queries such as “warm coat for a rainy city”. Hybrid search with reciprocal rank fusion scored best overall, and a reranker on the top 100 added a further gain on descriptive queries. A later test on procedure questions showed a larger gain. The reranker added 60 milliseconds and was used only for the procedures library, where answer quality mattered more than speed.

> [!WARNING]
>
> ### Common Pitfall
>
> Post-filtering with selective filters. An assistant searches procedures and filters by the user’s country after the vector search. For the smallest country, eight of ten results are removed, and answers rely on two passages. Apply selective filters during the search or partition by them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to combine words and vectors in document retrieval.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Vector search only | Queries are descriptive, no codes or names | Simple; misses exact terms |
> | Hybrid with rank fusion | Most document and product search | Robust; two indexes to maintain |
> | Hybrid plus reranking | Precision at the top matters | Best results; added latency and cost |

<a id="sec-vector-indexes-at-scale"></a>

## 9.5 Vector Indexes at Scale

A vector index that works for a prototype meets new problems in production: memory, updates, model changes, permissions and cost. This section covers how to operate vector indexes at scale (<a href="#fig-9-5">Figure 9.5</a>).



<a id="fig-9-5"></a>

![Operating vector indexes means planning for change](../../assets/diagrams/rendered/ch09-scale.png)

*Figure 9.5: Operating vector indexes means planning for change*



<a id="sec_9_5_1"></a>

### 9.5.1 Sizing and Distribution

**Definition.** Sizing and distribution plan memory, storage, shards and replicas for a vector index.

**Purpose.** They keep latency stable as collections and query rates grow.

**What it includes.** Memory equals vectors after quantization plus index overhead, such as links in HNSW, plus metadata. Shards split large collections across nodes; queries search all shards and merge. Replicas add query capacity and availability. Build time for graph indexes grows faster than linearly, which matters for rebuilds. Accelerators can speed builds and queries for very large indexes.

**Why it is needed.** A collection that doubles may need a new shard layout, and a rebuild takes hours. Sizing for the planned growth, not today’s size, avoids rebuilds under pressure.

<a id="sec_9_5_2"></a>

### 9.5.2 Updates and Deletes

**Definition.** Updates and deletes in vector indexes change or remove vectors as source content changes.

**Purpose.** They keep search results aligned with the current content.

**What it includes.** Inserts are cheap in HNSW and need assignment in IVF. Updates are usually delete plus insert. Deletes mark vectors as removed; the graph or clusters degrade until compaction or rebuild. High churn, such as products that change daily, needs regular maintenance. Deletion of personal data must reach the index, its replicas and its backups within the governance deadline.

**Why it is needed.** An index of procedures that never removes old versions returns outdated instructions. An index that deletes without compaction slows down and loses recall. Updates and deletes are part of the design from the start.

<a id="sec_9_5_3"></a>

### 9.5.3 Model Changes and Versioning

**Definition.** Model changes require re-embedding every item with the new model and rebuilding the index, because vectors from different models are not comparable.

**Purpose.** Versioning lets the change happen without downtime or mixed results.

**What it includes.** Each index records the model name and version, the dimensions and the preprocessing. A new model leads to a new index built in parallel from sources. Tests compare quality on the evaluation set. Traffic switches by alias when the new index is better. The old index is kept for rollback for a set time, then deleted. Re-embedding costs compute or service fees in proportion to the collection.

**Why it is needed.** Embedding models improve several times a year, and services retire old versions. A team that cannot rebuild its index from sources is stuck with a model that may disappear. Sources and rebuild pipelines are the real asset; the index is a cache.

<a id="sec_9_5_4"></a>

### 9.5.4 Permissions and Tenancy

**Definition.** Permissions and tenancy in vector search ensure that a query returns only items that the user or tenant may see.

**Purpose.** They prevent retrieval from leaking content across users, teams or customers.

**What it includes.** Permission metadata stored with each vector: groups, roles, owners or tenant. Filters applied during search (<a href="#sec-hybrid-search-filters">Section 9.4</a>). Separate collections or partitions per tenant where isolation must be strong. Permissions synchronized from source systems with a stated lag. Tests with users of different rights. <a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a> covers permission-aware retrieval over enterprise storage.

**Why it is needed.** An assistant retrieves a passage from the board’s minutes for a store employee. It has leaked the passage, whatever the model then says. Permissions belong in the retrieval, not in the prompt.

<a id="sec_9_5_5"></a>

### 9.5.5 Cost of Vector Search

**Definition.** The cost of vector search includes embedding, storage, memory, queries, rebuilds and operation.

**Purpose.** It must be estimated before a workload grows, because it scales with collection size and model choice.

**What it includes.** Embedding cost per item at ingestion and at each model change. Memory and storage for vectors and indexes, multiplied by replicas. Query cost, including reranking. Operational cost of the store. Cost drivers can be reduced by shorter vectors, quantization, tiered storage for rarely queried collections and limiting reranking to queries that need it.

<a id="tbl-9-7"></a>



Table 9.7: Cost drivers of vector search and their levers

| Driver | Lever | Typical effect |
|:---|:---|:---|
| Dimensions | Shorter vectors from the same model | Up to 2–4x less memory |
| Bytes per dimension | Quantization with rescoring | 4x or more less memory |
| Collection size | Index only what is searched; remove old versions | Proportional |
| Replicas | Size by query rate, not by habit | Proportional |
| Reranking | Apply only where precision matters | Large saving on query cost |



**Why it is needed.** Vector search costs grow quietly as teams embed more content at higher dimensions. A cost model per workload keeps the bill in proportion to the value.

<a id="sec_9_5_6"></a>

### 9.5.6 Backup and Recovery of Vector Indexes

**Definition.** Backup and recovery of vector indexes decide whether an index is restored from a copy or rebuilt from sources after a loss.

**Purpose.** They make vector search part of the recovery plan, with a known time to restore.

**What it includes.** Indexes that are derived can be rebuilt from sources, at the cost of embedding and build time. For large collections, that may take days and significant fees. Snapshots of the index restore faster. Metadata that exists only in the vector store, such as user feedback, needs a proper backup. The recovery objectives of the feature decide between snapshot and rebuild (Chapter 18).

**Why it is needed.** A team assumes it can rebuild its index in an hour. After a loss, the rebuild of 80 million vectors takes 30 hours and 12,000 euros of embedding fees. Measured rebuild times belong in the recovery plan.

**Example.** When a new embedding model became available, the retailer rebuilt the procedures index in parallel. Embedding 410,000 passages took about five hours and cost under 100 euros. The new index scored better on 300 judged questions, and traffic switched by alias. The old index was deleted after 30 days. The pipeline that rebuilt it had been tested quarterly, so the change took two days.

> [!WARNING]
>
> ### Common Pitfall
>
> Vectors without sources. A team embeds documents from a file share, keeps only the vectors and passages in the store and later deletes the share. When the embedding model is retired, nothing remains to re-embed. Keep the sources and the pipeline; treat the index as a rebuildable cache.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to recover a large vector index after loss.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rebuild from sources | Collection moderate, rebuild time within recovery objective | No backup to manage; embedding cost and time |
> | Restore from index snapshots | Large collection, tight recovery objective | Fast restore; snapshots to manage |
> | Replicas in another zone or region | Very tight objectives | Fastest; replicas share logical errors |

<a id="sec-choosing-vector-store"></a>

## 9.6 Worked Example — Choosing a Vector Store

**Context and constraints.** The retailer had two new vector workloads. Visual product search in the app needed similarity over about 240,000 product variants, with filters on stock, size and country. The store knowledge assistant needed retrieval over about 38,000 procedure documents, split into about 410,000 passages. It filtered on country, store format and the user’s role. Both had to start within three months. The platform team supported a relational engine with a vector extension and a search engine with vector fields.

**Alternatives considered.** The architects compared three designs across both workloads.

<a id="tbl-9-8"></a>



Table 9.8: Options considered for the vector stores

| Design | Products | Procedures | Main concern |
|:---|:---|:---|:---|
| Dedicated vector database for both | Vectors with metadata copies | Passages and vectors | New engine, metadata synchronization |
| Extensions of existing stores | Relational engine with vector index | Search engine with hybrid search | Scale limits in future |
| One search engine for both | Search engine | Search engine | Product filters on live stock |



**Decision.** Extensions of existing stores. Product vectors lived in the relational engine beside stock and attributes, so filters used ordinary columns and joins. Procedure passages lived in the search engine, where hybrid search and permission filters ran in one query. A dedicated store was recorded as an option if either workload exceeded 50 million vectors or 500 queries per second.

**Outcome.** Both workloads met their targets in the proof and the first months.

<a id="tbl-9-9"></a>



Table 9.9: Results of the two vector workloads

| Measure | Products (relational) | Procedures (search engine) |
|:---|:---|:---|
| Vectors | 240,000, one multimodal vector per variant | 410,000 passages |
| Index | HNSW, reduced-precision vectors | HNSW, 8-bit quantization, plus BM25 |
| Recall at 10 against exact search | 0.97 | 0.98 |
| Latency, 99th percentile, with filters | 18 ms | 45 ms, plus 60 ms rerank |
| Additional engines | None | None |





<a id="fig-9-6"></a>

![Vectors placed beside their data, and the superseded procedure the filters let through. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch09-choice.png)

*Figure 9.6: Vectors placed beside their data, and the superseded procedure the filters let through. Dashed arrows: the failure path*



**Costs and measures.** No new licence or engine was needed. Embedding and indexing cost under 500 euros for both collections. The vector index increased the relational engine’s memory needs by about 2 gigabytes. Visual search was used in about 6 % of app sessions in its first quarter (<a href="#fig-9-6">Figure 9.6</a>).

**Failure scenario.** Three months after launch, store staff in one country reported that the assistant quoted an old procedure for returning electrical goods. The procedure had been replaced two weeks earlier. The new document was in the index. So was the old one. The collaboration suite marked the old version as superseded but did not delete it. By then the index rules excluded drafts and files without a status (<a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a>), but not superseded versions. Both versions scored almost equally, and the reranker preferred the older one, which was longer.

The team added the document status and validity dates to the passage metadata and filtered out superseded documents at query time. The pipeline now deletes passages of documents that become superseded, within the 15-minute freshness target set for the assistant. A test question for each recently changed procedure was added to the evaluation set. The governance office was asked to define every document state that may be retrieved, not only drafts. The rule went into the policy for knowledge sources in the *Data Governance Handbook*, [Chapter 19 (Governing Data for AI)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai).

> [!NOTE]
>
> ### Review Checklist — Vector Databases and Indexes
>
> - □ The embedding model, distance measure and dimensions are recorded with each index.
> - □ Recall is measured against exact search on a schedule, with the target stated.
> - □ Small or heavily filtered collections use exact search.
> - □ Quantization with rescoring is tested before memory is sized.
> - □ Vectors live in a store that already holds the source data unless scale demands otherwise.
> - □ Selective filters run during the search, not after it.
> - □ Hybrid search combines words and vectors for document retrieval.
> - □ Search quality is evaluated on a judged query set before changes.
> - □ Indexes can be rebuilt from sources, and the rebuild time is measured.
> - □ Permissions and document status are filters in retrieval, not instructions in prompts.

*Developed as a case:* [Thirty-eight thousand procedures for the store assistant](https://cesarcastrocuba.github.io/docforge-data-architecture/site/procedures-index/index.html).

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- Vectors from one model live in one space; changing the model means rebuilding the index.
- Approximate indexes trade recall for speed; state and measure recall.
- HNSW is the common default; quantization and disk-based indexes cut memory.
- Extensions of existing stores serve most enterprise vector workloads today.
- Hybrid search with filters and reranking beats vector search alone for documents.
- Sources and rebuild pipelines are the asset; the index is a cache.
- Superseded, deleted or forbidden content must be filtered in the index.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  Why is recall meaningless without the speed, and the reverse (<a href="#sec-vectors-and-similarity">Section 9.1</a>)?
2.  What are the main costs of HNSW, and how does quantization reduce them (<a href="#sec-index-algorithms">Section 9.2</a>)?
3.  When is a dedicated vector database worth one more engine (<a href="#sec-kinds-of-vector-stores">Section 9.3</a>)?
4.  Why does post-filtering fail with selective filters (<a href="#sec-hybrid-search-filters">Section 9.4</a>)?
5.  Why did the assistant quote an old procedure, and which data was missing in the index (Section 9.6)?

<a id="sec_9_8"></a>

## 9.8 Further Reading

<!-- library:further-reading ch09 -->

- Malkov, Y. and Yashunin, D. “Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs”. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 42(4), 2020.
- Jégou, H., Douze, M. and Schmid, C. “Product Quantization for Nearest Neighbor Search”. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 2011.
- Johnson, J., Douze, M. and Jégou, H. “Billion-Scale Similarity Search with GPUs”. *IEEE Transactions on Big Data*, 2021.
- Subramanya, S. J. et al. “DiskANN: Fast Accurate Billion-point Nearest Neighbor Search on a Single Node”. *NeurIPS*, 2019.
- Guo, R. et al. “Accelerating Large-Scale Inference with Anisotropic Vector Quantization”. *ICML*,
  2020. 
- Aumüller, M., Bernhardsson, E. and Faithfull, A. “ANN-Benchmarks: A Benchmarking Tool for Approximate Nearest Neighbor Algorithms”. *Information Systems*, 2020.
- Pan, J. J., Wang, J. and Li, G. “Survey of Vector Database Management Systems”. *The VLDB Journal*, 2024.
- Cormack, G., Clarke, C. and Büttcher, S. “Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods”. *ACM SIGIR Conference*, 2009.
- Khattab, O. and Zaharia, M. “ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT”. *SIGIR*, 2020.
- Formal, T., Piwowarski, B. and Clinchant, S. “SPLADE: Sparse Lexical and Expansion Model for First Stage Ranking”. *SIGIR*, 2021.

<!-- /library -->

---

← [8. Time-Series, Search, Ledger and In-Memory Stores](ch08-time-series-search-ledger-and-in-memory-stores.md) · [Contents](../../README.md) · [10. Distributed Data Systems](ch10-distributed-data-systems.md) →
