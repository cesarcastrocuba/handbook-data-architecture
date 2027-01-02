← [9. Vector Databases and Indexes](ch09-vector-databases-and-indexes.md) · [Contents](../../README.md) · [11. Data Warehouses](ch11-data-warehouses.md) →

<a id="sec-distributed-data-systems"></a>

# 10. Distributed Data Systems

A single database on a single server is easy to reason about. There is one copy, one clock and one order of events. As soon as data lives on two machines, every one of these certainties goes. Copies disagree for a moment, or for longer. Clocks drift. A network cable fails and each side believes the other is dead. These are not rare accidents. In a cluster of a hundred nodes, something is always failing. Distributed data systems are designed around that fact. This chapter covers replication, partitioning, consistency models and consensus, distributed transactions and sagas, and data across several regions. It ends with the retailer’s stock, kept correct across two cloud regions on its busiest day.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A data set must survive the loss of a server, a zone or a region.
> - Data or load grows beyond one machine and must be split.
> - Copies of data disagree, and the team needs to know which guarantees the store gives.
> - A business process changes data in several services or stores and must stay correct.
> - Users or law require data in more than one region or country.

> [!TIP]
>
> ### Key Takeaway
>
> Every copy and every partition is a choice about what may be stale, lost or unavailable during a failure. State the guarantees per data set, prefer one writer per item, and design for the network that will fail.

<a id="sec-replication"></a>

## 10.1 Replication

Replication keeps copies of the same data on several nodes. It serves availability, durability and read capacity. This section describes its forms and their trade-offs (<a href="#fig-10-1">Figure 10.1</a>).



<a id="fig-10-1"></a>

![Three forms of replication, with the retailer’s example](../../assets/diagrams/rendered/ch10-repl.png)

*Figure 10.1: Three forms of replication, with the retailer’s example*



<a id="sec_10_1_1"></a>

### 10.1.1 Single-Leader Replication

**Definition.** In single-leader replication, one node accepts writes and sends its changes to followers, which serve reads.

**Purpose.** It gives one order of writes, which keeps conflicts out, and multiplies read capacity.

**What it includes.** The leader writes to its log and ships the log or the changes to followers. Followers apply changes in the same order. Clients write to the leader and may read from followers. Relational engines, many document stores and streaming platforms use this form. If the leader fails, a follower is promoted. The design is simple and well understood.

**Why it is needed.** Most operational data needs a single order of writes. Single-leader replication gives it with modest complexity. Its limits are write capacity, which is one node’s, and the time a failover takes.

<a id="sec_10_1_2"></a>

### 10.1.2 Synchronous and Asynchronous Replication

**Definition.** In synchronous replication, the leader waits for followers to confirm each write; in asynchronous replication, it does not.

**Purpose.** The choice trades write latency against data loss on failover.

**What it includes.** Synchronous replication to at least one follower means a confirmed write exists on two nodes. If the leader dies, nothing confirmed is lost. Every write waits for the network round trip, and a slow follower slows the leader. Asynchronous replication confirms writes immediately; followers lag by milliseconds or more, and a failover can lose the latest writes. Semi-synchronous designs wait for one follower and ship to the rest asynchronously.

<a id="tbl-10-1"></a>



Table 10.1: Synchronous and asynchronous replication compared

| Mode | Data lost on leader failure | Write latency | Risk |
|:---|:---|:---|:---|
| Synchronous to all followers | None | Highest; slowest follower decides | One slow follower stalls writes |
| Synchronous to one, asynchronous to others | None, if the synchronous follower is promoted | Moderate | Promotion must pick the right follower |
| Asynchronous | Writes not yet shipped | Lowest | Silent loss on failover |



**Why it is needed.** The recovery point objective of a data set decides the mode. An RPO of zero needs synchronous replication. Asynchronous replication with an RPO of zero is a contradiction that is often written down.

<a id="sec_10_1_3"></a>

### 10.1.3 Multi-Leader Replication

**Definition.** In multi-leader replication, several nodes accept writes and replicate them to each other.

**Purpose.** It allows writes in several places, such as data centres or offline devices.

**What it includes.** Each leader accepts local writes with low latency. Changes travel to other leaders asynchronously. Concurrent writes to the same item in two places conflict and must be resolved: by last writer wins, by merge rules or by the application. Offline clients that synchronize later are a form of multi-leader replication. Collaborative editing is another.

**Why it is needed.** Multi-leader designs look attractive for multiple regions. Their conflicts are subtle, and many teams discover them only in production. Avoiding conflicts by design, for instance by giving each item a home leader, is usually better than resolving them.

<a id="sec_10_1_4"></a>

### 10.1.4 Leaderless Replication

**Definition.** In leaderless replication, clients write to and read from several replicas directly, using quorums to decide success.

**Purpose.** It keeps writing and reading available when some replicas fail, without a failover.

**What it includes.** <a href="ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">Chapter 6</a> explained quorums: N replicas, W confirmations for a write, R answers for a read. Repair mechanisms bring replicas back into agreement. Leaderless designs avoid the pause of a failover. They need conflict handling for concurrent writes and careful choice of levels per operation.

**Why it is needed.** Leaderless stores serve workloads that must always accept writes, such as carts, sessions and events. Their eventual consistency must be acceptable for every operation that uses them.

<a id="sec_10_1_5"></a>

### 10.1.5 Replication Lag and Its Anomalies

**Definition.** Replication lag is the delay between a write on the leader and its application on a follower; its anomalies are the wrong views that readers of followers may see.

**Purpose.** Naming the anomalies lets teams choose which guarantees each read needs.

**What it includes.** Read-your-writes: a user does not see their own change because the read went to a lagging follower. Monotonic reads: a user sees a change, then refreshes and sees the older state from another follower. Consistent prefix: a reader sees an answer before the question. Three remedies exist. Route a user’s reads to the leader for a while after a write. Pin a user to one follower. Or read with a minimum position in the log.

**Why it is needed.** <a href="ch05-relational-and-distributed-sql-databases.md#sec-relational-distributed-sql">Chapter 5</a> showed a customer who placed an order and did not see it, and placed it again. Each anomaly has a business consequence. A remedy per read path prevents it.

<a id="sec_10_1_6"></a>

### 10.1.6 Failover

**Definition.** Failover replaces a failed leader with a follower and redirects clients to it.

**Purpose.** It restores write availability after a leader failure.

**What it includes.** Detection by heartbeats and timeouts. Election of a new leader, ideally the most up-to-date follower. Redirection of clients through a virtual address, a proxy or service discovery. Fencing of the old leader so that it cannot accept writes if it comes back. Automatic failover is fast and risks false detection. Manual failover is slow and safer for some data. Both must be tested.

**Why it is needed.** A failover that promotes a lagging follower loses data. One that leaves the old leader writing creates two leaders, called split brain, and corrupts data. Untested failover is the most common reason why high-availability designs fail on the day they are needed.

**Example.** The retailer’s order database ran with one synchronous follower in a second zone and two asynchronous followers. A planned failover test promoted the synchronous follower in 22 seconds without data loss. A second test cut the network to the leader instead of stopping it. The replication had fallen back to asynchronous mode after a timeout. The old leader kept accepting writes from one application server for 40 seconds. Those test writes diverged from the new leader and were discarded. Fencing was then added to the failover procedure.

> [!WARNING]
>
> ### Common Pitfall
>
> Replicas as backups. A team keeps three replicas and no other copies. A faulty migration drops a column. All replicas apply it in seconds. Replication protects against node failure, not against errors that travel through the log (<a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a>).

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the replication mode of an operational database.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Asynchronous followers only | Small data loss on failover is acceptable | Fast writes; recent writes may be lost |
> | One synchronous follower, others asynchronous | RPO of zero within a region | No loss on failover; some write latency |
> | Consensus-based replication | RPO of zero and automatic failover required | Strong guarantees; latency of a majority round trip |

<a id="sec-partitioning-sharding"></a>

## 10.2 Partitioning and Sharding

When data or load exceeds one node, it must be divided. This section describes how data is partitioned, how indexes and rebalancing work and how skew is avoided (<a href="#fig-10-2">Figure 10.2</a>).



<a id="fig-10-2"></a>

![Partitioning divides keys among nodes](../../assets/diagrams/rendered/ch10-part.png)

*Figure 10.2: Partitioning divides keys among nodes*



<a id="sec_10_2_1"></a>

### 10.2.1 Range Partitioning

**Definition.** Range partitioning assigns contiguous ranges of keys to partitions.

**Purpose.** It keeps related keys together, which makes range queries efficient.

**What it includes.** Keys are sorted, and each partition holds a range, such as customer numbers 1 to 1 million. Range scans touch only the partitions that cover the range. Partitions split when they grow. The risk is that writes concentrate in one range, such as the latest timestamps, creating a hot partition. Distributed SQL engines and some wide-column stores use range partitioning.

**Why it is needed.** Time-ordered keys with range partitioning send all new writes to the last partition. The cluster’s capacity is then one node’s. Adding a prefix that spreads writes, or using hash partitioning, avoids it.

<a id="sec_10_2_2"></a>

### 10.2.2 Hash Partitioning

**Definition.** Hash partitioning assigns keys to partitions by a hash of the key.

**Purpose.** It spreads keys and load evenly, whatever their values.

**What it includes.** A hash function turns the key into a number, and the number decides the partition. Similar keys land on different partitions, so ranges must query all of them. Consistent hashing places partitions on a ring, so that adding a node moves only a fraction of keys. Many key-value and wide-column stores use it. Composite keys combine a hash on one part with order on another, such as hash of the customer and order by date.

**Why it is needed.** Hash partitioning makes even load the default and range queries expensive. The partition key must match how data is read, or every query becomes a scatter across all nodes.

<a id="sec_10_2_3"></a>

### 10.2.3 Secondary Indexes in Partitioned Data

**Definition.** Secondary indexes in partitioned data are either local, covering only one partition, or global, partitioned by the indexed value.

**Purpose.** The choice decides whether queries by other attributes scan all partitions or update across partitions.

**What it includes.** A local index lives with each partition. Writes update only the local index; queries by the indexed value must ask every partition and merge results. A global index is partitioned by the indexed value. Queries go to one index partition; writes must update an index partition elsewhere, often asynchronously, so the index may lag.

<a id="tbl-10-2"></a>



Table 10.2: Local, global and separate-table indexes in partitioned data

| Index | Writes | Queries by indexed value | Consistency |
|:---|:---|:---|:---|
| Local | Update own partition only | Ask all partitions | Consistent with partition |
| Global | Update a remote index partition | Ask one index partition | Often lags, asynchronous |
| None, separate table per query | Write both tables | Ask one table | Depends on how both are written |



**Why it is needed.** Teams discover the cost of secondary indexes late: queries that scatter to 200 partitions or indexes that lag seconds behind. The choice is made with the access patterns, not after.

<a id="sec_10_2_4"></a>

### 10.2.4 Rebalancing

**Definition.** Rebalancing moves partitions between nodes when nodes are added, removed or overloaded.

**Purpose.** It keeps load even as the cluster changes.

**What it includes.** Fixed number of partitions, many more than nodes, assigned and moved as whole units. Dynamic splitting of partitions that grow too large. Moves copy data in the background and switch ownership when done. Automatic rebalancing reacts to failures and growth; manual rebalancing gives control. Moves consume network and disk and must not compete with the peak.

**Why it is needed.** A node added in a hurry on Black Friday starts a rebalance. The rebalance slows the cluster when it is busiest. Capacity is added before peaks, and rebalancing is throttled during them.

<a id="sec_10_2_5"></a>

### 10.2.5 Skew and Hot Spots

**Definition.** Skew is uneven distribution of data or load across partitions; a hot spot is a partition that receives far more than its share.

**Purpose.** It defeats the purpose of partitioning.

**What it includes.** Data skew: some keys have far more data, such as a large supplier with millions of products. Load skew: some keys are read or written far more, such as a viral product. Remedies: split hot keys with suffixes, cache hot reads, use finer partitions, isolate large tenants. Monitoring per partition shows skew before it causes trouble.

**Why it is needed.** Average load across a cluster can look healthy while one partition is saturated. Users of that partition see failures; the dashboard shows green. Per-partition metrics are mandatory.

<a id="sec_10_2_6"></a>

### 10.2.6 Choosing a Partition Key

**Definition.** Choosing a partition key selects the attribute or combination by which data is divided.

**Purpose.** It is the most important and least reversible design decision in a partitioned store.

**What it includes.** The key should match the main access pattern, so that common queries touch one partition. It should have many distinct values and even load. It should not change for an item. It should keep data that must be updated together in one partition, where the store offers transactions only within a partition. A change of partition key later means rewriting all data.

**Why it is needed.** A poor partition key is visible on the first busy day and costs a migration to fix. A day of analysis with the access patterns and the expected hot keys avoids it.

**Example.** The retailer’s loyalty events were partitioned by member and day. One member account belonged to a corporate customer that bought for 600 employees under one number. Its partitions held 2,000 times the average events, and reads for that member took seconds. The team moved corporate accounts to a separate table partitioned by employee and day.

> [!WARNING]
>
> ### Common Pitfall
>
> Time as the leading key. A team partitions sensor data by timestamp range. All writes go to the current partition, on one node, while the other nodes idle. Lead with an attribute that spreads writes, such as the device, and add time as a bucket or clustering column.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to partition a large operational data set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Range partitioning on a natural key | Range queries dominate, writes are spread | Efficient ranges; risk of hot ranges |
> | Hash partitioning on an entity key | Lookups by entity dominate | Even load; ranges across partitions are expensive |
> | Composite: hash on entity, order on time | Reads by entity and time window | Both patterns served; key design must be right |

<a id="sec-consistency-models-consensus"></a>

## 10.3 Consistency Models and Consensus

Distributed stores make promises about what readers see. This section names the main promises, explains the theorems that limit them and describes consensus, which underlies the strongest (<a href="#fig-10-3">Figure 10.3</a>).



<a id="fig-10-3"></a>

![Consistency models from strongest to weakest](../../assets/diagrams/rendered/ch10-cons.png)

*Figure 10.3: Consistency models from strongest to weakest*



<a id="sec_10_3_1"></a>

### 10.3.1 Linearizability

**Definition.** Linearizability is the guarantee that a replicated store behaves as if there were one copy. Every operation takes effect at one instant between its start and end.

**Purpose.** It gives the simplest mental model and the strongest guarantee for single items.

**What it includes.** Once a write completes, every later read returns it or a newer value. Linearizable operations allow locks, leader election, unique names and stock reservations without races. They need coordination, usually consensus, which costs round trips and becomes unavailable on the minority side of a network partition. Maurice Herlihy and Jeannette Wing defined the property in 1990.

**Why it is needed.** Some operations are only correct with linearizability: the last item, a unique username, a lock. Knowing which operations need it, and paying for it only there, is the art of distributed data design.

<a id="sec_10_3_2"></a>

### 10.3.2 Causal and Session Guarantees

**Definition.** Causal consistency ensures that operations which depend on each other are seen in order by everyone; session guarantees give each client a consistent view of its own operations.

**Purpose.** They give useful order without the cost of global coordination.

**What it includes.** Causal: a reply is never seen before the message it answers. Session guarantees: read-your-writes, monotonic reads, monotonic writes and writes-follow-reads. They can be provided with version tokens carried by the client. Some cloud services offer session consistency as a level. Most user-facing anomalies are violations of these guarantees, not of linearizability.

**Why it is needed.** Users notice when their own change disappears or when they see time go backwards. Session guarantees prevent exactly that, at a fraction of the cost of linearizability.

<a id="sec_10_3_3"></a>

### 10.3.3 The CAP and PACELC Theorems

**Definition.** The CAP theorem states that during a network partition, a distributed store must choose between consistency and availability; PACELC adds that without a partition, it chooses between latency and consistency.

**Purpose.** They frame the unavoidable trade-offs of distributed data.

**What it includes.** Eric Brewer stated the conjecture in 2000. Seth Gilbert and Nancy Lynch proved it in 2002. “Consistency” in CAP means linearizability, and “availability” means every non-failed node answers. Daniel Abadi proposed PACELC in 2012, pointing out that the latency trade-off applies all the time, not only during partitions. Stores are often labelled “CP” or “AP”, which hides that many offer choices per operation.

<a id="tbl-10-3"></a>



Table 10.3: Choices between consistency and availability or latency

| Situation | Choose consistency | Choose availability or latency |
|:---|:---|:---|
| Network partition | Minority side refuses requests | Both sides answer; data may diverge |
| Normal operation | Wait for coordination | Answer from nearest copy; may be stale |
| Typical data | Stock reservations, money, locks | Carts, recommendations, counters |



**Why it is needed.** CAP is cited to justify almost anything. Its real lesson is narrow: during a partition, you cannot have both. PACELC’s lesson matters more day to day: strong guarantees cost latency always.

<a id="sec_10_3_4"></a>

### 10.3.4 Clocks and Ordering

**Definition.** Clocks and ordering mechanisms decide which of two events in a distributed system came first.

**Purpose.** They let replicas agree on versions, transactions and time-based reads.

**What it includes.** Physical clocks drift and can jump, so timestamps from different nodes cannot be compared exactly. Logical clocks count events and capture causality without real time. Hybrid logical clocks combine both, staying close to real time while preserving causal order. Some engines use clocks with a known error bound and wait out the uncertainty before committing. Strict serializability combines serializable transactions with real-time order.

**Why it is needed.** Last-write-wins by timestamp silently drops writes when clocks disagree. Knowing how an engine orders events explains its anomalies and its latency. Fault injection that skews clocks and cuts networks belongs in the tests of any distributed store.

<a id="sec_10_3_5"></a>

### 10.3.5 Consensus

**Definition.** Consensus is the problem of making several nodes agree on a value or a sequence of values despite failures.

**Purpose.** It underlies linearizable stores, leader election and replicated logs.

**What it includes.** Paxos, described by Leslie Lamport, and Raft, described by Diego Ongaro and John Ousterhout in 2014, are the common protocols. A leader proposes entries to a log; an entry is committed when a majority accepts it. With five nodes, two may fail. Consensus systems store configuration, locks and metadata for clusters, and replicate data ranges in distributed SQL engines. An odd number of nodes is preferred, with low-latency links between them.

**Why it is needed.** Consensus is the price of agreement. Each commit waits for a majority. Placing consensus nodes across distant regions adds that distance to every write.

<a id="sec_10_3_6"></a>

### 10.3.6 Leases, Fencing and Split Brain

**Definition.** A lease grants a node a role, such as leader, for a limited time; fencing prevents a node whose lease expired from acting; split brain is the state in which two nodes both act as leader.

**Purpose.** They protect data from nodes that believe they still hold a role they have lost.

**What it includes.** A node with a lease must renew it before it expires. Paused processes, long garbage collection or clock jumps can make a node act after its lease ended. Fencing tokens, increasing numbers attached to each lease, let storage reject writes from older leaseholders. Martin Kleppmann’s analysis of distributed locks shows why timeouts alone are not enough.

**Why it is needed.** Split brain corrupts data silently: two leaders accept conflicting writes, and merging them afterwards is manual work. Fencing is cheap compared with that cleanup.

<a id="sec_10_3_7"></a>

### 10.3.7 Market Examples of Coordination Services

**Definition.** Market examples of coordination services are consensus-based stores and libraries available in December 2026.

**Purpose.** They illustrate where consensus is usually bought rather than built.

**What it includes.** Coordination services keep small, critical state: leaders, locks, configuration and membership. They run consensus among three or five nodes. Raft libraries let a database embed consensus itself. Most distributed databases already contain such a library.

<a id="tbl-10-4"></a>



Table 10.4: Market examples of coordination services (December 2026)

| Kind | Examples | Typical use |
|:---|:---|:---|
| Coordination services | <span data-product="apache-zookeeper">Apache ZooKeeper</span>, <span data-product="etcd">etcd</span>, <span data-product="consul">HashiCorp Consul</span> (Business Source License) | Leader election, locks, configuration, service membership |
| Consensus libraries | <span data-product="apache-ratis">Apache Ratis</span>, etcd raft, <span data-product="hashicorp-raft">HashiCorp Raft</span> | Replication inside a database or service |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Consensus is easy to describe and hard to implement correctly. A team that needs a lock or a leader should use a proven service or library. It should also keep only small, critical state in it, because these services are not general databases.

<a id="sec_10_3_8"></a>

### 10.3.8 Stating Guarantees per Data Set

**Definition.** Stating guarantees per data set records which consistency model each data set and operation needs.

**Purpose.** It replaces vague words like “consistent” with testable promises.

**What it includes.** For each data set: write guarantee, read guarantee per read path, behaviour during partition, maximum staleness for replicas and caches. For example: “Stock reservations are linearizable; stock shown on product pages may be 60 seconds stale; during a partition, reservations stop in the minority region.” The statements go into the store decision record.

**Why it is needed.** Without stated guarantees, each engineer assumes their own. The bug appears when two assumptions meet in production.

**Example.** The retailer listed guarantees for stock. Reservations at checkout needed linearizability per product and location. Available stock on product pages could be up to 60 seconds old, the freshness of the enterprise data product. Store tills could sell offline and reconcile later, accepting rare oversells for in-store items. Three guarantees for one data set, each stated and owned.

> [!WARNING]
>
> ### Common Pitfall
>
> Eventual without a bound. A design says “eventually consistent” and stops. Nobody knows whether eventually means 50 milliseconds or two days. State the expected and maximum staleness, and monitor it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the consistency guarantee for a read path.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Linearizable read | Decision depends on the latest value, such as a reservation | Correct; higher latency, unavailable on minority side |
> | Session guarantee | User must see their own changes | Good user experience; cheaper than linearizable |
> | Bounded staleness | Display or analytics tolerate a known delay | Fast and available; delay must be monitored |

<a id="sec-distributed-transactions-sagas"></a>

## 10.4 Distributed Transactions and Sagas

Business processes often change data in several stores or services. This section covers how to keep them correct: atomic commit across stores, sagas and the techniques that make them reliable (<a href="#fig-10-4">Figure 10.4</a>).



<a id="fig-10-4"></a>

![A saga is a sequence of local transactions with compensations](../../assets/diagrams/rendered/ch10-saga.png)

*Figure 10.4: A saga is a sequence of local transactions with compensations*



<a id="sec_10_4_1"></a>

### 10.4.1 Two-Phase Commit

**Definition.** Two-phase commit, 2PC, makes a transaction across several resources atomic: a coordinator asks all to prepare, then tells all to commit or abort.

**Purpose.** It gives all-or-nothing changes across databases or queues.

**What it includes.** In the first phase, each participant writes its changes durably and votes. If all vote yes, the coordinator writes its decision and tells all to commit. If the coordinator fails after participants prepared, they wait, holding locks, until it recovers. The XA standard defines interfaces for 2PC. Distributed SQL engines use similar protocols internally, with consensus to protect the coordinator.

**Why it is needed.** 2PC across independent systems ties their availability together: if one is down, all wait. Inside one distributed engine, it works well. Across services owned by different teams, it is rarely used.

<a id="sec_10_4_2"></a>

### 10.4.2 Limits of Distributed Transactions

**Definition.** The limits of distributed transactions are the costs that make them unsuitable across services and organizations.

**Purpose.** They explain why sagas and events are used instead.

**What it includes.** Locks held across network round trips reduce throughput. Coordinator failure blocks participants. Many stores and services, including most cloud services and message brokers, do not support XA. Transactions across organizations are impossible. Long business processes, such as an order that ships days later, cannot hold a transaction open.

**Why it is needed.** Teams moving from one database to several services often look for distributed transactions to keep their old guarantees. They exist, but they reintroduce the coupling the split was meant to remove.

<a id="sec_10_4_3"></a>

### 10.4.3 Sagas

**Definition.** A saga is a sequence of local transactions, each in one service, with compensating transactions that undo earlier steps if a later step fails.

**Purpose.** It keeps a multi-step business process correct without a distributed transaction.

**What it includes.** Hector Garcia-Molina and Kenneth Salem described sagas in 1987. Each step commits locally and triggers the next. If a step fails, compensations run in reverse order: release stock, cancel the order. Orchestration uses a central coordinator that calls each step. Choreography lets each service react to events from the others. Compensations are business actions, not rollbacks: a cancelled order still existed.

<a id="tbl-10-5"></a>



Table 10.5: Orchestrated, choreographed and durable-workflow sagas

| Style | Control | Strength | Weakness |
|:---|:---|:---|:---|
| Orchestration | Central coordinator | Process visible in one place | Coordinator is a dependency |
| Choreography | Services react to events | Loose coupling | Process spread across services, hard to follow |
| Durable workflow engine | Coordinator with persisted state | Retries and timers built in | One more platform to run |



**Why it is needed.** Without sagas, failures in the middle of a process leave data half-changed: stock reserved for an order that was never paid. Sagas make every outcome explicit, including failure.

<a id="sec_10_4_4"></a>

### 10.4.4 The Outbox Pattern

**Definition.** The outbox pattern writes a change and the event announcing it in the same local transaction, and publishes the event afterwards.

**Purpose.** It guarantees that a change and its event are never separated.

**What it includes.** The service writes the business change and a row in an outbox table in one transaction. A relay reads the outbox, by polling or change data capture, and publishes events. Events are published at least once, so consumers must handle duplicates. The pattern avoids dual writes, where a database write succeeds and the message publish fails, or the reverse. <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a> covers change data capture.

**Why it is needed.** Dual writes fail rarely and silently. Over a year, a few hundred orders exist without their events, and stock never hears of them. The outbox removes the failure mode.

<a id="sec_10_4_5"></a>

### 10.4.5 Idempotency

**Definition.** An operation is idempotent if performing it several times has the same effect as performing it once.

**Purpose.** It makes retries safe, which every distributed process needs.

**What it includes.** Requests carry an idempotency key, such as an order identifier. The receiver records processed keys and ignores repeats. Upserts by key instead of inserts. Events with unique identifiers and consumers that deduplicate. Payment providers require idempotency keys for exactly this reason.

**Why it is needed.** Networks time out after the work is done but before the answer arrives. The caller retries. Without idempotency, the customer is charged twice.

<a id="sec_10_4_6"></a>

### 10.4.6 Reconciliation

**Definition.** Reconciliation compares data across systems at intervals and corrects differences that processes missed.

**Purpose.** It catches the errors that every distributed design eventually makes.

**What it includes.** Daily comparison of orders with payments, of stock reservations with orders, of events sent with events received. Counts, sums and lists of mismatches. Automatic correction for known cases; queues for people for the rest. Reconciliation is the safety net under sagas, outboxes and idempotency.

**Why it is needed.** No design is perfect. Reconciliation turns silent drift into a daily list of a few items, fixed before customers or auditors notice.

**Example.** The retailer’s checkout ran as an orchestrated saga: create order, reserve stock, authorize payment, confirm. The confirm step wrote only the order and its outbox row. The reservation service converted the reservation when the confirmed-order event arrived through change data capture (<a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>). Reservations not converted within four hours expired. If authorization failed, stock was released and the order marked cancelled. A nightly reconciliation compared reservations with orders. In the first month, it found 37 reservations without orders, caused by a timeout that skipped compensation. The orchestrator gained a timer that compensated any saga idle for 15 minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Compensation as rollback. A team designs a saga whose compensation deletes the order. Customer service cannot explain why a customer’s order vanished, and finance cannot match the payment attempt. Compensations are business actions that leave a record.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to keep a multi-service process correct.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Distributed transaction | All participants in one distributed engine | Atomic; couples availability |
> | Orchestrated saga with outbox and reconciliation | Most multi-service processes | Explicit outcomes; compensations to design |
> | Choreographed saga | Few steps, loosely coupled teams | Little coupling; process hard to follow and test |

<a id="sec-multi-region-data"></a>

## 10.5 Multi-Region Data

Some data must live in more than one region, for resilience, latency or law. This section covers the patterns and the decisions they require (<a href="#fig-10-5">Figure 10.5</a>).



<a id="fig-10-5"></a>

![Patterns for data across regions](../../assets/diagrams/rendered/ch10-regions.png)

*Figure 10.5: Patterns for data across regions*



<a id="sec_10_5_1"></a>

### 10.5.1 Active-Passive Across Regions

**Definition.** In active-passive designs, one region serves writes and replicates to a standby region, which takes over after a regional failure.

**Purpose.** It survives the loss of a region with a simple model.

**What it includes.** Asynchronous replication to the standby region, because synchronous replication across hundreds of kilometres adds too much latency. Failover after a declared regional disaster, with possible loss of the last seconds of writes. Regular tests of the switch and the return. Reads can be served from the standby for latency, with staleness. The standby region’s capacity must be ready or quickly added.

**Why it is needed.** Most enterprises need survival of a region, not writes in two regions at once. Active-passive gives that with far less complexity than active-active.

<a id="sec_10_5_2"></a>

### 10.5.2 Active-Active with Home Regions

**Definition.** In active-active designs with home regions, each item is written in one home region and read anywhere.

**Purpose.** It gives local writes for most users without write conflicts.

**What it includes.** Each customer, store or product-location has a home region. Writes for it go there; other regions hold replicas. A user in the home region writes with low latency. Moving an item’s home is a planned operation. If a region fails and replication is asynchronous, its items are rehomed with the same loss window as active-passive. Consensus across regions removes that loss, at the cost of latency.

**Why it is needed.** Home regions remove conflicts by design, which is far easier than resolving them. They fit data with a natural location, such as stores and their stock.

<a id="sec_10_5_3"></a>

### 10.5.3 Active-Active Multi-Writer

**Definition.** In multi-writer designs, any region accepts writes to any item, and replicas exchange changes and resolve conflicts.

**Purpose.** It gives local writes everywhere and survival of a region without failover.

**What it includes.** Multi-leader replication or leaderless replication across regions. Conflict resolution by last writer wins, merge rules or CRDTs (<a href="ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column">Chapter 6</a>). Some distributed SQL engines provide linearizable writes across regions, at the cost of cross-region latency for each write. Others offer multi-region writes with eventual consistency.

**Why it is needed.** Multi-writer designs are the most demanding. Each data set needs a conflict strategy, and the strategy needs tests that simulate partitions. Few data sets truly need it.

<a id="sec_10_5_4"></a>

### 10.5.4 Data Residency and Sovereignty

**Definition.** Data residency rules require that certain data is stored or processed in specific countries or regions; sovereignty concerns which laws and authorities can reach it.

**Purpose.** They constrain where replicas, backups and processing may be placed.

**What it includes.** Rules come from law, contracts and policy, decided in the *Data Governance Handbook*, [Chapter 13 (Sovereignty, Transfers and Sharing)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing). Personal data transfers outside the European Economic Area need a transfer mechanism under Chapter V of the <span data-source="eu-regulation-2016-679">GDPR</span>. Examples are an adequacy decision and standard contractual clauses. Some sectors and governments require local storage. Backups, logs, caches and analytics copies count, not only the primary. Encryption with keys held in the region, and access controls on provider staff, address part of the sovereignty concern (<a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a>).

**Why it is needed.** A design that replicates customer data to a region outside the allowed area breaks the law, however good its availability. Residency is a constraint checked before replication is designed.

<a id="sec_10_5_5"></a>

### 10.5.5 Latency between Regions

**Definition.** Latency between regions is the round-trip time of network traffic between them, set mostly by distance.

**Purpose.** It limits which consistency guarantees can be offered across regions at acceptable speed.

**What it includes.** Light in fibre travels about 200 kilometres per millisecond. Regions 1,000 kilometres apart have round trips of roughly 10 to 20 milliseconds in practice. Across an ocean, 70 to 150. A consensus write across three regions waits for the slower majority. Designs that need strong consistency place a majority of replicas close together, or accept the latency for few operations.

<a id="tbl-10-6"></a>



Table 10.6: Latency between regions and what it allows

| Distance between regions | Typical round trip | Strong write across regions | Fits |
|:---|:---|:---|:---|
| Same metropolitan area | 1–3 ms | Acceptable for most writes | Synchronous replication, consensus |
| About 1,000 km | 10–20 ms | Acceptable for few writes | Active-passive, home regions |
| Across an ocean | 70–150 ms | Too slow for interactive writes | Asynchronous replication only |



**Why it is needed.** Physics cannot be negotiated. A design that requires a synchronous transatlantic write for each checkout adds a tenth of a second to every order.

<a id="sec_10_5_6"></a>

### 10.5.6 Market Examples of Multi-Region Databases

**Definition.** Market examples of multi-region databases are services and engines with built-in replication across regions, available in December 2026.

**Purpose.** They illustrate the designs of this section as products offer them.

**What it includes.** Offers differ in where writes go, how conflicts are handled and what consistency reads get. Some offer one writer region with fast failover. Others accept writes in several regions, with conflict rules or with consensus across regions. The documented consistency of each mode decides which data it suits.

<a id="tbl-10-7"></a>



Table 10.7: Market examples of multi-region databases (December 2026)

| Kind | Examples | Write model to check |
|:---|:---|:---|
| Cloud key-value and document services | <span data-product="amazon-dynamodb">Amazon DynamoDB</span> global tables, <span data-product="azure-cosmos-db">Azure Cosmos DB</span> multi-region writes | Writes in several regions; conflict rules or stronger options |
| Cloud relational with global replicas | <span data-product="amazon-aurora">Amazon Aurora</span> Global Database, <span data-product="azure-sql-database">Azure SQL Database</span> active geo-replication | One writer region; replicas and failover elsewhere |
| Distributed SQL across regions | <span data-product="cockroachdb">CockroachDB</span> (proprietary licence since 2024), <span data-product="google-cloud-spanner">Spanner</span> (Google Cloud), <span data-product="yugabytedb">YugabyteDB</span> | Consensus across regions; placement per table or row |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** A multi-region mode is a promise about failure and consistency. It must be read in the documentation and then tested by failing a region, as the next unit shows.

<a id="sec_10_5_7"></a>

### 10.5.7 Testing Regional Failure

**Definition.** Testing regional failure exercises the loss of a region and the switch to another, including data, applications and people.

**Purpose.** It proves that the design works and finds the steps nobody wrote down.

**What it includes.** Planned failover tests at least yearly for important services. Game days that cut network links between regions to test partition behaviour. Measurement of data lost, time to switch and time to return. Tests include dependencies: identity, secrets, DNS, key management. The *Security Architecture Handbook* covers resilience testing ([Section 21.5](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-testing-resilience)).

**Why it is needed.** Regional failover designs that were never tested usually fail on a forgotten dependency. A key service that lived only in the failed region is a typical one. Tests find these before a real failure does.

**Example.** The retailer’s customer and order data had to stay in the European Economic Area. Its two cloud regions were about 900 kilometres apart. Most systems used active-passive replication with an RPO of one minute. Stock, needed by stores in both halves of Europe at peak, was the one candidate for active-active.

> [!WARNING]
>
> ### Common Pitfall
>
> Active-active by default. A team designs every service for multi-region writes because “it is more resilient”. Each data set gets last-writer-wins conflict handling. After a network flap, customer addresses revert, and nobody notices for weeks. Use active-passive or home regions unless a data set truly needs multi-writer.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the multi-region pattern for a data set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Active-passive | Survival of a region is enough | Simple; failover with small loss |
> | Active-active with home regions | Local writes needed, items have a natural home | No conflicts; rehoming on failure |
> | Active-active multi-writer | Writes anywhere are essential | No failover; conflict design and testing |

<a id="sec-stock-across-two-regions"></a>

## 10.6 Worked Example — Stock across Two Regions

**Context and constraints.** The retailer’s available stock was the first enterprise data product, owned by Supply Chain. Its freshness was 60 seconds from a store sale. On Black Friday, stock updates reached about 3,000 per second across stores, warehouses and online orders. Reservations at checkout needed to be correct per product and location. Both cloud regions served stores and online traffic. The stock service had run active-passive. In the regional failover test the year before, online sales had stopped for 50 minutes during the switch.

**Alternatives considered.** The architects compared three designs.

<a id="tbl-10-8"></a>



Table 10.8: Options considered for stock across two regions

| Design | Writes | Regional failure | Main risk |
|:---|:---|:---|:---|
| Active-passive, faster failover | One region | Minutes of downtime | Peak-day outage still possible |
| Active-active with home regions per location | Home region of each store or warehouse | Rehome locations of failed region | Online orders reserving stock in a remote home |
| Multi-writer with conflict merge | Any region | No failover | Oversell when both regions reserve the last item |



**Decision.** Active-active with home regions per location. Each store and warehouse had a home region close to it. Reservations for a location were led from its home region, in a distributed SQL table. The table’s replicas spanned both regions and a small witness in a third region, which voted and kept the replicated log. It held no readable copy and served no traffic. The regions were about 12 milliseconds apart. Each write needed a majority across regions, so losing one region lost no committed reservation. An isolated region lost its majority and could not accept writes, which fenced it. The table was the record of reservable quantity per location: on-hand stock, fed by the stream job of <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>, minus open reservations. A confirmed order converted its reservation and was never subtracted again. Product pages read available stock from the data product of <a href="ch14-data-integration-streaming.md#sec-data-integration-streaming">Chapter 14</a>, with a staleness bound of 60 seconds.

**Outcome.** Measures from the proof and the first peak were recorded.

<a id="tbl-10-9"></a>



Table 10.9: Targets and results of stock across two regions

| Measure | Target | Result |
|:---|:---|:---|
| Stock updates at peak | 3,000 per second | 3,400 per second in proof |
| Reservation latency, local home | Under 50 ms | 21 ms at the 99th percentile |
| Reservation latency, remote home | Under 120 ms | 74 ms at the 99th percentile |
| Staleness of product page stock | Under 60 s | 41 s at the 95th percentile, end to end |
| Regional failover | Under 5 minutes | About 10 seconds in test, no committed reservation lost |





<a id="fig-10-6"></a>

![Stock with home regions per location, consensus with a witness, and the isolation that oversold 187 orders. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch10-stock.png)

*Figure 10.6: Stock with home regions per location, consensus with a witness, and the isolation that oversold 187 orders. Dashed arrows: the failure path*



**Costs and measures.** The distributed SQL service cost about twice the previous single-region database. The project took five months for a team of five. At the next Black Friday, a network partition cut one region off from the other two sites for 11 minutes. The region kept running, so it was not counted as a regional outage. The isolated side stopped accepting reservations. Leadership for its locations moved to the surviving majority in about ten seconds, and online sales continued with a short rise in latency. The locations were moved back for latency after the network returned (<a href="#fig-10-6">Figure 10.6</a>).

**Failure scenario.** After the incident, the network returned and locations were moved back to their home region. During the isolation, the other region had taken reservations for stock in the isolated region’s stores. Over the next hour, 187 of these online orders were confirmed for items that were in fact out of stock. During the 11 minutes of isolation, the tills in those stores had kept selling offline, as designed. When the connection returned, their buffered sales arrived after the online reservations made in the other region. Each system had followed its rules. Together, they oversold (<a href="#fig-10-7">Figure 10.7</a>).



<a id="fig-10-7"></a>

![Timeline of the 11-minute isolation and the oversold orders](../../assets/diagrams/rendered/ch10-isolation-timeline.png)

*Figure 10.7: Timeline of the 11-minute isolation and the oversold orders*



The team changed the rehoming procedure. Locations whose stores sell offline are marked “uncertain” while isolated. Online reservations for them keep a safety stock of two units per product until store sales are reconciled. The tills now send a reconciliation marker when they reconnect, after which the safety stock is lifted. The guarantee for stock was restated: reservations are linearizable per location within its home region, and offline sales are reconciled with a stated buffer. Supply Chain approved the buffer as part of the data product’s terms.

> [!NOTE]
>
> ### Review Checklist — Distributed Data Systems
>
> - □ Each data set states its replication mode and the data loss it allows on failover.
> - □ Read paths that use replicas tolerate their lag, or use session guarantees.
> - □ Failover is automatic or manual by decision, includes fencing and is tested.
> - □ Partition keys spread load and keep transactional data together; skew is monitored per partition.
> - □ Consistency guarantees are stated per data set and read path, with staleness bounds.
> - □ Multi-service processes use sagas with compensations, an outbox and idempotency.
> - □ Reconciliation runs between systems that should agree.
> - □ Multi-region patterns respect residency rules, including backups and logs.
> - □ Cross-region latency is known and fits the consistency chosen.
> - □ Regional failure and return are tested, including offline and buffered sources.

*Developed as a case:* [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html).

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- Replication serves availability and reads; it does not replace backups.
- The recovery point objective decides synchronous or asynchronous replication.
- Partition keys decide scale and are the least reversible choice in a distributed store.
- Linearizability is needed for few operations; session guarantees cover most user needs.
- CAP applies during partitions; the latency cost of consistency applies always.
- Sagas, outboxes, idempotency and reconciliation keep multi-service processes correct.
- Prefer one writer per item, through a single leader or home regions.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  Why is an RPO of zero incompatible with asynchronous replication (<a href="#sec-replication">Section 10.1</a>)?
2.  What is the trade-off between local and global secondary indexes (<a href="#sec-partitioning-sharding">Section 10.2</a>)?
3.  Which operations on stock need linearizability, and which tolerate staleness (<a href="#sec-consistency-models-consensus">Section 10.3</a>)?
4.  Why must saga compensations leave a record rather than delete data (<a href="#sec-distributed-transactions-sagas">Section 10.4</a>)?
5.  How did offline sales and rehoming combine to oversell, and how was the guarantee restated (<a href="#sec-stock-across-two-regions">Section 10.6</a>)?

<a id="sec_10_8"></a>

## 10.8 Further Reading

<!-- library:further-reading ch10 -->

- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 
- Brewer, E. “Towards Robust Distributed Systems”. Keynote, *PODC*, 2000.
- Gilbert, S. and Lynch, N. “Brewer’s Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services.” *ACM SIGACT News* 33(2), 2002.
- Abadi, D. “Consistency Tradeoffs in Modern Distributed Database System Design.” *IEEE Computer* 45(2), 2012.
- Herlihy, M. P. and Wing, J. M. “Linearizability: A Correctness Condition for Concurrent Objects”. *ACM TOPLAS*, 1990.
- Lamport, L. “Paxos Made Simple”. *ACM SIGACT News*, 2001.
- Ongaro, D. and Ousterhout, J. “In Search of an Understandable Consensus Algorithm.” USENIX Annual Technical Conference, 2014.
- Garcia-Molina, H. and Salem, K. “Sagas”. *ACM SIGMOD*, 1987.
- Bailis, P. et al. “Highly Available Transactions: Virtues and Limitations”. *PVLDB*, 2013.
- Karger, D. et al. “Consistent Hashing and Random Trees”. *STOC*, 1997.

<!-- /library -->

---

← [9. Vector Databases and Indexes](ch09-vector-databases-and-indexes.md) · [Contents](../../README.md) · [11. Data Warehouses](ch11-data-warehouses.md) →
