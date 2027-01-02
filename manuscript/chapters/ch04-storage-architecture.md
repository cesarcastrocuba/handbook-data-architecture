← [3. Choosing Data Stores](ch03-choosing-data-stores.md) · [Contents](../../README.md) · [5. Relational and Distributed SQL Databases](ch05-relational-and-distributed-sql-databases.md) →

<a id="sec-storage-architecture"></a>

# 4. Storage Architecture

Every database, lake and backup ends on a disk somewhere. The disk may be a local drive, an array in a data centre or an object service in a cloud region. The physics stay the same. Bytes must be written, kept and read back, and each of these steps has a price in time and money. Storage is often treated as plumbing that someone else provides. Then the bill grows by a third in a year, or a database slows down because its volume ran out of operations per second. This chapter covers the three kinds of storage, the measures of storage performance, and tiers with lifecycle rules. It then covers distributed file systems, including the Hadoop file system, and storage for containers and virtual machines. It closes by placing the retailer’s two petabytes.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A database, lake or archive needs storage and the team must choose its kind and tier.
> - Storage costs grow faster than the data, and nobody knows which data is still read.
> - A database is slow, and the cause may be the volume beneath it.
> - A Hadoop cluster or a file server must be replaced by cloud storage.
> - Containers need persistent storage with snapshots and recovery.

> [!TIP]
>
> ### Key Takeaway
>
> Choose block, file or object storage by how the data is accessed. Size it by latency, operations and throughput, and move data down the tiers by rule as it ages. Storage that nobody reads still costs money, and storage that cannot be restored is not protection.

<a id="sec-block-file-object-storage"></a>

## 4.1 Block, File and Object Storage

Storage is offered in three kinds, each with its own interface and strengths. This section describes them and how to choose (<a href="#fig-4-1">Figure 4.1</a>).



<a id="fig-4-1"></a>

![Three kinds of storage differ in interface and use](../../assets/diagrams/rendered/ch04-kinds.png)

*Figure 4.1: Three kinds of storage differ in interface and use*



<a id="sec_4_1_1"></a>

### 4.1.1 Block Storage

**Definition.** Block storage offers raw volumes divided into fixed-size blocks, attached to one host, which puts its own file system on them.

**Purpose.** It gives databases and virtual machines the lowest latency and the most control.

**What it includes.** Local drives, storage area networks over Fibre Channel or iSCSI, NVMe over fabrics and cloud block volumes. The host sees a disk. Its operating system or database decides how blocks are used. Performance is stated in latency, operations per second and throughput (Section 4.2). Most block volumes attach to one host at a time. Snapshots copy a volume at a point in time.

**Why it is needed.** Databases need predictable latency and control over writes and flushes. Block storage gives both. It does not share well between hosts, and it does not scale to petabytes for one application.

<a id="sec_4_1_2"></a>

### 4.1.2 File Storage

**Definition.** File storage offers a shared hierarchy of folders and files over a network protocol such as NFS or SMB.

**Purpose.** It lets many hosts and people share files with familiar semantics.

**What it includes.** Network-attached storage appliances, file servers, cloud file services and distributed file systems. Files have names, folders, permissions and locks. Protocols follow POSIX semantics more or less closely. File storage serves home folders, shared drives, application files and some analytics. Scale is limited by metadata servers and the protocol.

**Why it is needed.** Many applications expect a file system and cannot use anything else. File shares also hold most of an enterprise’s unstructured data, including much of its personal data. They are a frequent target of ransomware.

<a id="sec_4_1_3"></a>

### 4.1.3 Object Storage

**Definition.** Object storage keeps objects, each with data, metadata and a key, in flat buckets accessed over HTTP.

**Purpose.** It stores very large amounts of data cheaply and durably, for any number of readers.

**What it includes.** Objects are written whole and read whole or by range. Keys can look like paths, but there are no real folders. The Amazon S3 interface has become a common protocol, offered by most providers and by software for one’s own data centre. Durability is achieved by spreading data across devices and sites. Major cloud services have offered strong read-after-write consistency since 2020 or earlier. Features include versioning, lifecycle rules, replication, event notifications and object lock for immutability.

<a id="tbl-4-1"></a>



Table 4.1: Market examples of object storage (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Cloud object services | <span data-product="amazon-s3">Amazon S3</span>, <span data-product="azure-blob-storage">Azure Blob Storage</span>, <span data-product="cloudflare-r2">Cloudflare R2</span>, Google <span data-product="google-cloud-storage">Cloud Storage</span> | Durability across zones, many tiers, transfer charges differ |
| Object software for own sites | <span data-product="cloudian-hyperstore">Cloudian HyperStore</span>, <span data-product="dell-objectscale">Dell ObjectScale</span>, <span data-product="netapp-storagegrid">NetApp StorageGRID</span>, <span data-product="scality-ring">Scality RING</span> | Runs in the data centre; S3 interface; enterprise operates it |
| Open-source object software | <span data-product="ceph">Ceph</span>, <span data-product="seaweedfs">SeaweedFS</span> | Free to run; needs skills to operate at scale |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Lakes, lakehouses, backups and archives all rest on object storage today. Its economics shape every analytics platform. Its interface is simple, but its semantics, such as whole-object writes, decide how engines use it.

<a id="sec_4_1_4"></a>

### 4.1.4 Choosing the Kind

**Definition.** Choosing the kind of storage matches the access pattern of the data to block, file or object.

**Purpose.** It avoids storage that fights the workload.

**What it includes.** Databases and virtual machine disks: block. Shared folders for people and legacy applications: file. Analytics data, backups, archives, media, documents for retrieval: object. Some services blur the line, such as file interfaces over object storage. The table compares the three.

<a id="tbl-4-2"></a>



Table 4.2: Block, file and object storage compared

| Aspect | Block | File | Object |
|:---|:---|:---|:---|
| Interface | Disk blocks | Files and folders | HTTP put, get, list |
| Sharing | One host, usually | Many hosts | Any number of clients |
| Latency | Lowest | Low to moderate | Higher, per request |
| Scale | Terabytes per volume | Up to petabytes | Effectively unlimited |
| Typical use | Databases, virtual machines | Shared drives, applications | Lakes, backups, archives, media |



**Why it is needed.** A lake on block volumes costs several times more than on object storage. A database on object storage cannot commit fast enough. Each kind is cheap and fast only for its own pattern.

<a id="sec_4_1_5"></a>

### 4.1.5 Object Storage Semantics

**Definition.** Object storage semantics are the rules for how objects are written, read, listed, versioned and locked.

**Purpose.** They decide what engines and backups can safely build on object storage.

**What it includes.** Writes replace whole objects; there is no partial update. Conditional writes succeed only if the object is unchanged, which open table formats use to commit safely. Listing can be slow for millions of keys. Versioning keeps old versions after overwrite or delete. Object lock prevents deletion until a date: governance mode allows privileged override, compliance mode allows none. Lifecycle rules move or delete objects by age.

**Why it is needed.** Open table formats (<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>) and immutable backups (<a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a>) depend on these rules. A design that assumes file semantics on objects, such as renaming folders, breaks or becomes slow.

<a id="sec_4_1_6"></a>

### 4.1.6 Protecting Stored Data

**Definition.** Protecting stored data means controlling who can reach storage, encrypting what it holds and making deletion and immutability work as intended.

**Purpose.** Storage is where every other control can be bypassed, so it needs controls of its own.

**What it includes.** Access to storage is granted to identities, never to networks alone. Buckets and shares are private by default, and public access is blocked at account level. Encryption at rest is on by default in most services; the question is who holds the keys (<a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a>). Media that leave service are sanitized according to a standard such as <span data-source="nist-sp-800-88r2">NIST SP 800-88</span>. Logs record who read, wrote and deleted. <span data-source="iso-iec-27040">ISO/IEC 27040</span> collects these controls for storage systems. The *Security Architecture Handbook* covers data security as a whole ([Section 14.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-centric-controls)).

**Why it is needed.** Publicly readable buckets have exposed millions of records in published incidents, usually through one wrong setting. A block on public access at account level removes the whole class of error. Storage controls are cheap and protect everything above them.

**Example.** The retailer stored nightly database exports on a file share, because the backup software wrote files. The share held 180 terabytes on fast disks. Moving the exports to object storage with object lock cut the cost by about 70 %. It also protected them against encryption and deletion by the ransomware that attacks file shares.

> [!WARNING]
>
> ### Common Pitfall
>
> Folders on object storage. A team migrates a Hadoop job that renames a temporary folder at the end of each run. On object storage, the “rename” copies 40,000 objects one by one and takes an hour. Use engines and table formats that commit with object semantics.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the kind of storage for unstructured documents that will be indexed for an assistant.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | File share | Users edit the files in place | Familiar; harder to index at scale, ransomware target |
> | Object storage | Documents are written by systems and read by many | Cheap, events for indexing, immutability options |
> | Collaboration suite | People work on the documents together | Permissions and versions built in; indexing through its interfaces |

<a id="sec-storage-performance"></a>

## 4.2 Performance: Latency, Throughput and IOPS

Storage performance has three measures, and a store can be fast in one and slow in another. This section explains them and how they depend on media and settings (<a href="#fig-4-2">Figure 4.2</a>).



<a id="fig-4-2"></a>

![Three measures of storage performance](../../assets/diagrams/rendered/ch04-perf.png)

*Figure 4.2: Three measures of storage performance*



<a id="sec_4_2_1"></a>

### 4.2.1 Latency

**Definition.** Storage latency is the time between issuing an operation and its completion.

**Purpose.** It decides how long a database waits for each read and each commit.

**What it includes.** Local NVMe drives answer in tens of microseconds. Network block storage adds hundreds of microseconds to a few milliseconds. Hard disk drives need several milliseconds for random access. Object storage requests take tens of milliseconds for the first byte. Latency is stated as percentiles, because the slow tail matters. A database commit waits for the log write, so log latency often decides transaction speed.

**Why it is needed.** A database with a commit latency of 5 milliseconds cannot exceed 200 sequential commits per second on one connection. Many slow systems are slow because of storage latency, not because of the database.

<a id="sec_4_2_2"></a>

### 4.2.2 Operations per Second

**Definition.** Operations per second, IOPS, count the read and write operations that storage completes in one second.

**Purpose.** It limits how many small random operations a database can perform.

**What it includes.** Random reads of small blocks, typical for indexes, need many operations. Cloud block volumes often have a provisioned or size-based limit on IOPS. When the limit is reached, operations queue and latency rises sharply. Bursting allows short peaks above the base limit, paid from credits that run out. Solid-state media offer far more IOPS than hard disks.

**Why it is needed.** A volume that runs out of burst credits slows down suddenly, often at the worst moment. Knowing the sustained limit, not the burst, is part of sizing.

<a id="sec_4_2_3"></a>

### 4.2.3 Throughput

**Definition.** Throughput is the amount of data storage transfers per second.

**Purpose.** It limits large sequential reads and writes, such as scans, backups and loads.

**What it includes.** Throughput equals operations per second times block size, up to the limit of the device or network. Analytical scans read large blocks and need throughput. Backups and restores need throughput too. A restore of ten terabytes at 200 megabytes per second takes about 14 hours. Object storage scales throughput by reading many objects in parallel.

**Why it is needed.** Restore times are usually limited by throughput. A team that sized storage only for daily operations discovers on recovery day that the restore will take two days.

<a id="sec_4_2_4"></a>

### 4.2.4 Block Size and Queue Depth

**Definition.** Block size is the size of each operation; queue depth is the number of operations waiting or in progress at once.

**Purpose.** Together they decide which limit, IOPS or throughput, a workload reaches first.

**What it includes.** Small blocks, such as 8 kilobytes, hit the IOPS limit. Large blocks, such as 1 megabyte, hit the throughput limit. Higher queue depth uses parallel devices better, until latency rises. Databases have their own page sizes. Benchmarks must use the block size and queue depth of the real workload, or they measure something else.

**Why it is needed.** A vendor quotes a million IOPS at 4-kilobyte blocks and a queue depth of 256. A database with 16-kilobyte pages and a queue depth of four sees a fraction of that. Matching the test to the workload avoids buying the wrong storage.

<a id="sec_4_2_5"></a>

### 4.2.5 Storage Media

**Definition.** Storage media are the physical devices that hold data: hard disk drives, solid-state drives, NVMe drives, tape and others.

**Purpose.** The medium sets the base for latency, IOPS, throughput, durability and cost per terabyte.

**What it includes.** Hard disks are cheap per terabyte and slow for random access. Solid-state drives are fast and wear with writes. NVMe drives connect solid-state media directly to the processor bus. Tape is the cheapest per terabyte and the slowest to access. Archive tiers in clouds use hard disks or tape. The table compares typical figures by order of magnitude.

<a id="tbl-4-3"></a>



Table 4.3: Storage media by latency, use and cost

| Medium | Random read latency | Typical use | Relative cost per TB |
|:---|:---|:---|:---|
| NVMe solid-state | Tens of microseconds | Databases, hot data | Highest |
| SATA or SAS solid-state | Around 100 microseconds | General purpose | High |
| Hard disk drive | Several milliseconds | Warm data, large files | Low |
| Tape | Seconds to minutes | Archive, offline copies | Lowest |



**Why it is needed.** Putting all data on the fastest medium wastes money. Putting a database on the cheapest makes it slow. The medium follows the access pattern and the age of the data.

**Example.** The retailer’s order database on the old platform had periodic slowdowns every evening at 22:00. The database looked idle. The block volume had a burst limit, and the nightly export used up its credits within 20 minutes. For the next two hours, every order waited for storage. Moving the export to a read replica removed the problem without changing the volume.

> [!WARNING]
>
> ### Common Pitfall
>
> Sizing for capacity only. A team chooses a volume by the terabytes needed. The volume’s IOPS scale with its size, and the small volume reaches its limit at a fraction of the load. Size block storage by latency, IOPS and throughput, then check capacity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to provision block storage for a production database.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Size-based performance | Small, steady workloads | Simple; IOPS grow only with capacity |
> | Provisioned IOPS and throughput | Predictable heavy workloads | Predictable; pay for capacity even when idle |
> | Local NVMe with replication | Highest performance needed | Fastest; data lost with the host unless replicated |

<a id="sec-storage-tiers-lifecycle"></a>

## 4.3 Storage Tiers and Lifecycle Rules

Most data is read often when new and rarely when old. Tiers and lifecycle rules follow that pattern. This section describes them and the costs they hide (<a href="#fig-4-3">Figure 4.3</a>).



<a id="fig-4-3"></a>

![Data moves down the tiers by access pattern and retention class; the ages are examples](../../assets/diagrams/rendered/ch04-tiers.png)

*Figure 4.3: Data moves down the tiers by access pattern and retention class; the ages are examples*



<a id="sec_4_3_1"></a>

### 4.3.1 Storage Tiers

**Definition.** Storage tiers are classes of storage with different cost, performance and retrieval terms.

**Purpose.** They let each data set pay for the access it actually needs.

**What it includes.** Hot tiers store data that is read often, at the highest price per gigabyte and no retrieval charge. Warm or infrequent-access tiers cost less to store and charge per retrieval. Cold tiers cost less again, with higher retrieval charges and minimum storage periods. Archive tiers are cheapest and may take hours to restore. Some services move objects between tiers automatically based on access.

<a id="tbl-4-4"></a>



Table 4.4: Storage tiers by price, retrieval and minimum period

| Tier | Storage price | Retrieval | Minimum period | Typical data |
|:---|:---|:---|:---|:---|
| Hot | Highest | No charge | None | Current lake tables, active documents |
| Warm | Lower | Per gigabyte | About 30 days | Last year’s data |
| Cold | Low | Higher per gigabyte | About 90 days | Older history, completed projects |
| Archive | Lowest | Highest, hours to restore | 180 days or more | Retained for legal reasons |



**Why it is needed.** Without tiers, ten-year-old data costs as much as today’s. With tiers chosen badly, retrieval charges exceed the savings. The tier must match how often the data is read, not how old it is alone.

<a id="sec_4_3_2"></a>

### 4.3.2 Lifecycle Rules

**Definition.** Lifecycle rules are policies that move or delete stored data automatically based on age, access or tags.

**Purpose.** They apply retention and tiering consistently without manual work.

**What it includes.** Rules by prefix, bucket or tag: “move to warm after 30 days, to archive after two years, delete after ten”. Rules for old versions and incomplete uploads. Rules tied to the retention classes decided by governance. The *Data Governance Handbook*, [Chapter 16 (Retention Schedules and Legal Hold)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold) sets retention; lifecycle rules enforce it in storage. Legal holds must stop deletion where needed, and the rules must respect them.

**Why it is needed.** Manual cleanup never happens. Lifecycle rules make deletion and tiering a property of the storage. Without them, retention policies remain words.

<a id="sec_4_3_3"></a>

### 4.3.3 Retrieval Costs and Times

**Definition.** Retrieval costs and times are the charges and delays for reading data from cheaper tiers.

**Purpose.** They decide whether a tier is cheap in practice or only on paper.

**What it includes.** Charges per gigabyte retrieved and per request. Minimum storage periods, charged even when data is deleted earlier. Restore times from archive, from minutes to twelve hours or more. Transfer charges when data leaves a region or provider. A scan by an analytics engine over a cold tier can cost more in retrieval than a year of storage.

**Why it is needed.** Archive is the right tier for data nobody reads. It is the wrong tier for a table that a monthly report scans. Tiering decisions need access logs, not just ages.

<a id="sec_4_3_4"></a>

### 4.3.4 Data Reduction

**Definition.** Data reduction lowers the bytes stored through compression, deduplication and efficient redundancy.

**Purpose.** It cuts storage cost without deleting data.

**What it includes.** Compression shrinks data, often by three to ten times for columnar analytical formats. Deduplication stores identical blocks once, which works well for backups and virtual machine images. Erasure coding stores data with parity, using <a href="ch01-data-architecture-foundations.md#sec-operational-analytical-ai-workloads">1.2</a> to 1.5 times the raw size instead of three times for triple replication. Encryption before reduction defeats compression and deduplication, so the order of operations matters.

**Why it is needed.** Triple replication was the norm of early big data clusters. Moving the same data to erasure-coded object storage cuts raw storage by half or more. Reduction often saves more than tiering.

<a id="sec_4_3_5"></a>

### 4.3.5 Tiering inside Databases

**Definition.** Tiering inside databases moves old partitions or segments of a database to cheaper storage while keeping them queryable.

**Purpose.** It keeps long histories in one store without paying hot prices for them.

**What it includes.** Partitioning by time so that old partitions can be moved, compressed or detached. Engines that offload cold segments to object storage, such as tiered storage in streaming platforms and some time-series and search engines. Archive tables in a cheaper engine with a view over both. <a href="ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">Chapter 8</a> shows the pattern for time series.

**Why it is needed.** A database that keeps ten years on its fastest volumes pays for speed nobody uses. Tiering inside the store keeps queries simple and the bill low.

<a id="sec_4_3_6"></a>

### 4.3.6 Propagating Deletion and Legal Holds

**Definition.** Propagating deletion and legal holds means making an erasure, an end of retention or a hold reach every store that holds a copy.

**Purpose.** It makes retention and erasure decisions true in every copy, not only in the system of record.

**What it includes.** A deletion request names a person, a data set or a retention class. Lineage and the catalog list every copy: replicas, lake tables, indexes, caches, extracts and backups. Each kind of store deletes in its own way and at its own speed. A legal hold works in the opposite direction. It suspends deletion and lifecycle rules for the data it names, in every copy, until it is lifted. The design records, per store, how deletion works, how long it takes and how a hold stops it. A deletion log keeps the proof, without the deleted values.

<a id="tbl-4-5"></a>



Table 4.5: How deletion and legal holds work in each kind of store

| Store | How deletion works | Delay to keep in mind | How a hold stops it |
|:---|:---|:---|:---|
| Operational database and replicas | Delete or anonymize rows; replicas follow | Seconds to minutes | Flag on the record; deletion jobs skip it |
| Lakehouse tables | Delete, then expire old snapshots and clean files | Until snapshot expiry runs (<a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>) | Retain snapshots and tag the table |
| Event streams and logs | Retention by time; compaction with tombstones | Until the segment expires | Extend topic retention or copy to a held store |
| Search and vector indexes | Delete documents and vectors; rebuild where needed | Until the index refresh or rebuild (Chapters <a href="ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes">9</a> and <a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a>) | Keep the source; suspend index cleanup |
| Backups and vault copies | Expire with retention or crypto-shred (Chapters <a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">17</a> and <a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">18</a>) | Up to the backup retention | Object lock in legal-hold mode; skip expiry |



**Why it is needed.** Erasure that stops at the system of record leaves the person in the lake, the index and the backups. A hold that stops only one lifecycle rule lets other copies vanish. Both need one list of copies and one rule per store. The *Data Governance Handbook*, Chapters <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">10</a> (Privacy Governance) and 16 (Retention Schedules and Legal Hold) sets the obligations. The *Data Engineering Handbook*, [Chapter 16 (Privacy Engineering in Pipelines)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines) builds the deletion jobs.

**Example.** The retailer’s lake had no lifecycle rules. Every table version, every temporary file and every failed upload stayed in the hot tier. An analysis of access logs showed that 61 % of bytes had not been read for a year. Rules for old versions and incomplete uploads alone removed 90 terabytes in the first week.

> [!WARNING]
>
> ### Common Pitfall
>
> Tiering by age without access data. A team moves all data older than 90 days to an archive tier. The finance team’s year-end report reads twelve months of data. It now takes eight hours to restore and costs more in retrieval than the storage saved. Base rules on access logs and the reports that run.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how data moves between tiers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed rules by age | Access patterns are known and stable | Predictable cost; wrong for unexpected reads |
> | Automatic tiering by access | Access is unpredictable | Adapts; monitoring fee per object, less predictable |
> | Rules by retention class and tag | Governance classes are in place | Follows policy; depends on correct tags |

<a id="sec-distributed-file-systems-hdfs"></a>

## 4.4 Distributed File Systems and HDFS

Before object storage dominated, big data rested on distributed file systems. Many still run, and their ideas live on. This section explains how they work and why most are being replaced (<a href="#fig-4-4">Figure 4.4</a>).



<a id="fig-4-4"></a>

![HDFS separates metadata from data blocks spread over nodes](../../assets/diagrams/rendered/ch04-hdfs.png)

*Figure 4.4: HDFS separates metadata from data blocks spread over nodes*



<a id="sec_4_4_1"></a>

### 4.4.1 Distributed File Systems

**Definition.** A distributed file system stores files across many servers and presents them as one namespace.

**Purpose.** It scales capacity and throughput beyond one server.

**What it includes.** Metadata servers keep the namespace and the location of data. Data servers hold the contents, split into blocks or chunks. Replication or erasure coding protects against server failure. Clients read from data servers in parallel. The Google File System paper of 2003 described the design that many systems followed.

**Why it is needed.** Large analytics needed more storage and throughput than any single server could provide. Distributed file systems made that possible on cheap hardware. Their limits now shape migrations.

<a id="sec_4_4_2"></a>

### 4.4.2 The Hadoop Distributed File System

**Definition.** The Hadoop Distributed File System, HDFS, is the open-source distributed file system of the Hadoop ecosystem.

**Purpose.** It stores large files across a cluster, close to the processing that reads them.

**What it includes.** A NameNode keeps all metadata in memory. DataNodes store blocks, typically 128 megabytes, replicated three times by default. Processing runs on the same nodes as the data, to avoid network transfer. High availability uses a standby NameNode. Federation splits the namespace across several NameNodes. Since Hadoop 3, erasure coding can replace replication for cold data. <a href="ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a> covers the Hadoop ecosystem.

**Why it is needed.** HDFS shaped a decade of big data architecture. Its design couples storage and compute: to add storage, one adds servers with processors, and to add processing, one adds disks. That coupling is the main reason it is being replaced.

<a id="sec_4_4_3"></a>

### 4.4.3 Replication and Erasure Coding

**Definition.** Replication stores full copies of each block on several nodes; erasure coding stores data fragments with parity fragments from which lost pieces can be rebuilt.

**Purpose.** Both protect against failures; they differ in storage overhead and repair cost.

**What it includes.** Triple replication uses three times the raw storage and tolerates the loss of two copies. Erasure coding with six data and three parity fragments uses 1.5 times and tolerates three losses. Reed-Solomon codes are the common basis. Erasure coding needs more processing and network traffic for repairs and is slower for small files. Object services use erasure coding across zones by default.

<a id="tbl-4-6"></a>



Table 4.6: Replication and erasure coding compared

| Scheme | Raw storage per byte | Failures tolerated | Repair cost | Fits |
|:---|:---|:---|:---|:---|
| Triple replication | 3.0 | 2 | Low | Hot data, small files |
| Erasure coding 6+3 | 1.5 | 3 | High | Cold and large data |
| Erasure coding 10+4 | 1.4 | 4 | Higher | Very large archives |



**Why it is needed.** A cluster of one petabyte raw with triple replication holds about 330 terabytes. The same raw capacity with erasure coding holds about 670. For data that is rarely read, the difference pays for the migration.

<a id="sec_4_4_4"></a>

### 4.4.4 Parallel File Systems

**Definition.** Parallel file systems stripe files across many storage servers for very high throughput to many clients at once.

**Purpose.** They serve high-performance computing and the training of large models.

**What it includes.** Clients read and write stripes of a file from many servers in parallel. Metadata and data servers are separate. Throughput reaches hundreds of gigabytes per second. Training clusters use them, or object storage with fast caches, to keep accelerators busy. They are complex to operate and expensive per terabyte.

<a id="tbl-4-7"></a>



Table 4.7: Market examples of parallel file systems (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source parallel file systems | <span data-product="beegfs">BeeGFS</span>, <span data-product="lustre">Lustre</span> | Widely used in research and training clusters |
| Commercial parallel file systems | <span data-product="ddn-exascaler">DDN EXAScaler</span>, <span data-product="ibm-storage-scale">IBM Storage Scale</span>, <span data-product="weka">WEKA</span> | Support, management tools, object interfaces |
| Cloud-managed parallel file systems | <span data-product="amazon-fsx-for-lustre">Amazon FSx for Lustre</span>, <span data-product="azure-managed-lustre">Azure Managed Lustre</span>, <span data-product="google-cloud-managed-lustre">Google Cloud Managed Lustre</span> | No hardware; linked to object storage |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Accelerators that wait for data waste their cost. For training at scale, storage throughput becomes a first-order design question (<a href="ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">Chapter 20</a>). For most analytics, object storage is enough.

<a id="sec_4_4_5"></a>

### 4.4.5 From HDFS to Object Storage

**Definition.** Moving from HDFS to object storage replaces the cluster’s file system with object storage and separates storage from compute.

**Purpose.** It lets storage and processing scale and be paid for independently.

**What it includes.** Engines read object storage through connectors. Data is copied with parallel tools and checked by counts and checksums. Directory renames, small files and listing performance need attention. Open table formats replace the folder conventions that Hadoop jobs relied on. <a href="ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">Chapter 12</a> describes leaving Hadoop as a whole.

**Why it is needed.** A Hadoop cluster that must grow for storage buys processors it does not need. On object storage, data grows at storage prices, and compute is started only when queries run.

**Example.** The retailer’s Hadoop cluster of 46 nodes held about 1.1 petabytes raw. With triple replication, that meant about 370 terabytes of data. About 40 % of it had not been read in 18 months. Moved to erasure-coded object storage, the data that was kept needed far less raw capacity, and the 46 servers could be retired.

> [!WARNING]
>
> ### Common Pitfall
>
> Small files. A team copies a Hadoop directory of 30 million small files to object storage. Listing and reading them costs a fortune in requests and takes hours. Compact small files into larger ones before or during the move.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to keep data from an existing HDFS cluster.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep HDFS and grow the cluster | Short remaining life, heavy local processing | No migration; coupled growth and ageing hardware |
> | Move to object storage | Most cases | Separate scaling, lower cost; migration and job changes |
> | Archive cold data, move the rest | Large share never read | Smallest footprint; needs access analysis |

<a id="sec-storage-containers-vms"></a>

## 4.5 Storage for Containers and Virtual Machines

Databases increasingly run in containers and on virtual machines. Their storage must be persistent, fast and recoverable. This section describes the building blocks (<a href="#fig-4-5">Figure 4.5</a>).



<a id="fig-4-5"></a>

![Container storage is requested by claims and provided by classes; below: the shops’ replicated volume with a cloud witness](../../assets/diagrams/rendered/ch04-containers.png)

*Figure 4.5: Container storage is requested by claims and provided by classes; below: the shops’ replicated volume with a cloud witness*



<a id="sec_4_5_1"></a>

### 4.5.1 Virtual Machine Disks

**Definition.** Virtual machine disks are block volumes presented to virtual machines by a hypervisor or a cloud.

**Purpose.** They give each virtual machine its own persistent storage.

**What it includes.** Disks are backed by local drives, shared arrays or cloud block services. Snapshots capture a disk’s state. Disks can be detached and attached to another machine. Performance follows the rules of <a href="#sec-storage-performance">Section 4.2</a>. Ephemeral disks are fast and lost when the machine stops. Hypervisor platforms are a target for ransomware that encrypts virtual disks directly, which the *Security Architecture Handbook* covers in its resilience chapter ([Section 21.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-ransomware-resilient-design)).

**Why it is needed.** Databases on virtual machines inherit the limits of their disks. A database on an ephemeral disk loses its data when the host is replaced, unless replication and backups are in place.

<a id="sec_4_5_2"></a>

### 4.5.2 Persistent Volumes and the Container Storage Interface

**Definition.** A persistent volume is storage that outlives the container that uses it; the Container Storage Interface, CSI, is the standard by which container platforms attach storage.

**Purpose.** They let stateful workloads such as databases run on container platforms.

**What it includes.** A pod requests storage through a persistent volume claim. The platform provisions a volume through a CSI driver for the chosen storage. Stateful sets give each replica of a database its own volume and stable identity. When a pod moves to another node, its volume follows, if the storage allows it.

**Why it is needed.** Containers were designed for stateless work. Running databases in them works when storage, identity and failover are designed together. Without that, a node failure loses data or blocks recovery.

<a id="sec_4_5_3"></a>

### 4.5.3 Storage Classes

**Definition.** A storage class describes a kind of storage that can be requested, with its performance, replication, encryption and snapshot features.

**Purpose.** It lets platform teams offer a small menu of storage options with known properties.

**What it includes.** Examples: “fast-replicated” on NVMe with synchronous replication, “standard” on network block storage, “shared-file” on a file service. Each class states its expected latency, IOPS, durability, encryption and backup support. Applications choose a class by name. The platform team maps classes to providers.

**Why it is needed.** Without classes, each team configures storage by hand, and nobody knows which databases sit on unreplicated volumes. Classes make the choice explicit and reviewable.

<a id="sec_4_5_4"></a>

### 4.5.4 Snapshots and Clones

**Definition.** A snapshot captures the state of a volume at a moment; a clone is a writable copy created from a snapshot.

**Purpose.** They allow fast backups, test copies and rollbacks.

**What it includes.** Snapshots are often incremental and copy-on-write, so they are fast and small. Crash-consistent snapshots capture what was on disk. Application-consistent snapshots first pause or flush the database. Snapshots on the same storage system do not protect against its loss, so they must be copied elsewhere. Clones give testers a full-size copy in minutes, which raises questions of masking personal data (<a href="ch16-data-security-architecture.md#sec-data-security-architecture">Chapter 16</a>).

**Why it is needed.** Snapshots are the fastest way to restore a volume. They are also the first thing ransomware and careless administrators delete. Without copies elsewhere, they are convenience, not protection (<a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a>).

<a id="sec_4_5_5"></a>

### 4.5.5 Software-Defined Storage

**Definition.** Software-defined storage pools the disks of ordinary servers into block, file or object storage managed by software.

**Purpose.** It provides shared, replicated storage without dedicated arrays, in data centres and on container platforms.

**What it includes.** Software replicates or erasure-codes data across nodes, handles failures and rebalances. Operators run it on container platforms as well as on dedicated servers. It powers many private clouds and edge sites.

<a id="tbl-4-8"></a>



Table 4.8: Market examples of software-defined storage for containers (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source storage for containers | <span data-product="ceph">Ceph</span> with Rook, <span data-product="longhorn">Longhorn</span>, <span data-product="openebs">OpenEBS</span> | Free; operated by the enterprise |
| Commercial storage for containers | <span data-product="netapp-ontap">NetApp ONTAP with Trident</span> (Trident is open source), <span data-product="portworx">Portworx</span>, <span data-product="red-hat-openshift">Red Hat OpenShift</span> Data Foundation | Support, data services, disaster recovery features |
| Cloud-native block for clusters | <span data-product="amazon-ebs-csi-driver">Amazon EBS CSI driver</span>, <span data-product="azure-disk-csi-driver">Azure Disk CSI driver</span>, <span data-product="google-persistent-disk-csi-driver">Google Persistent Disk CSI driver</span> | Managed volumes; bound to one provider |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Stores at the edge, such as the retailer’s shops, cannot use cloud volumes. Software-defined storage gives them replicated storage on a few servers. It also needs skills that small sites lack, which favours managed or simple options.

**Example.** The retailer’s shops each run two small servers with a local database for point of sale and stock. When one server failed, the other kept running, but the local database lived on the failed server’s disk. Software-defined storage across both servers now replicates the database volume, with a small witness in the cloud to avoid split brain. A failed server no longer stops the tills.

> [!WARNING]
>
> ### Common Pitfall
>
> Snapshots in the same place. A team relies on volume snapshots for its database backups. A storage failure, or an attacker with administrator rights, removes the volumes and their snapshots together. Copy snapshots to separate storage, account and region.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where databases run on a container platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed database outside the platform | Standard engines, cloud available | Least operation; network hop, separate tooling |
> | Database on the platform with replicated storage | Edge sites or strong platform team | One platform; storage and failover must be designed well |
> | Database on dedicated virtual machines | Legacy engines, licence constraints | Familiar; separate operation from the platform |

<a id="sec-placing-two-petabytes"></a>

## 4.6 Worked Example — Placing Two Petabytes

**Context and constraints.** The retailer stored about 2.1 petabytes of logical data, before replication: the analytical platforms with their copies, staging areas and sandboxes 0.9, backups and the recovery vault 0.7, file shares and collaboration 0.3, databases 0.2. The storage bill, including on-premises hardware, was about 1.9 million euros a year. The chief data officer had set a target in the governance programme: one third less over two years, without breaking any retention rule. The data architecture group had to design where each kind of data would live.

**Alternatives considered.** The group compared three approaches.

<a id="tbl-4-9"></a>



Table 4.9: Options considered for placing two petabytes

| Approach | Savings potential | Risk |
|:---|:---|:---|
| Negotiate prices, change nothing | 5 to 10 % | Growth eats the savings in a year |
| Lifecycle rules by age everywhere | 15 to 25 % | Retrieval charges for data still read |
| Rules from access logs and retention classes | 20 to 25 % | Needs access data and tags |



**Decision.** Rules from access logs and retention classes. The group collected access logs for 90 days. Governance supplied retention classes for the 60 critical data sets and a default for the rest.

**Outcome.** The rules ran for six months. Then about 12 % of bytes sat in hot tiers, 30 % in warm and 58 % in cold or archive tiers.

<a id="tbl-4-10"></a>



Table 4.10: Changes in the placement of the retailer’s storage and their annual effect

| Area | Main change | Annual effect |
|:---|:---|:---|
| Lake and warehouse | Old versions removed, cold partitions moved | Largest share of savings |
| Backups | Deduplication, copies of retired stores deleted after review | About 90 TB freed |
| File shares | Inactive project folders moved to cold object storage | Shares 40 % smaller |
| Databases | Old partitions moved to cheaper volumes | Faster backups |
| Total from lifecycle rules |  | About 420,000 EUR a year |





<a id="fig-4-6"></a>

![Placement rules from access logs and retention, and the archive restore that cost 6,000 euros. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch04-placement.png)

*Figure 4.6: Placement rules from access logs and retention, and the archive restore that cost 6,000 euros. Dashed arrows: the failure path*



**Costs and measures.** The work took four months for two architects and one storage engineer. The lifecycle rules saved about 420,000 euros a year, about 22 % of the bill. The one-third target was about 630,000 euros. By the second year the programme reached about 550,000 euros, about 29 %. Aligned backup retention added about 80,000 euros and deletion of duplicates about 50,000. The *Data Governance Handbook* records this in <a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a> (Storage Strategy and Cost Governance). See <a href="#fig-4-6">Figure 4.6</a>.

**Failure scenario.** In the second quarter, the tax office asked for seven-year-old sales records for one country. The data was in an archive tier, as planned. The restore request was made on a Friday. It completed on Saturday, but the restore created hot copies of 14 terabytes instead of the 200 gigabytes needed. The archive held whole yearly files, not files per country. The expedited retrieval and the temporary copies cost about 6,000 euros. The copies stayed in the hot tier for three months because nobody deleted them.

The group changed two things. Archived data is now written in files partitioned by country and month, so that a request reads only what it needs. Restored copies get a tag with an expiry of 30 days, and a lifecycle rule deletes them. Archive retrieval became an access pattern in the data set’s record, with its expected frequency.

> [!NOTE]
>
> ### Review Checklist — Storage Architecture
>
> - □ Each data set uses block, file or object storage according to its access pattern.
> - □ Block storage is sized by latency, IOPS and throughput, with sustained limits known.
> - □ Restore throughput is calculated for the largest data sets.
> - □ Lifecycle rules follow access logs and retention classes, not age alone.
> - □ Retrieval charges and times of cold tiers are known before data is moved.
> - □ Compression, deduplication and erasure coding are used where they pay.
> - □ Data on HDFS has a plan to move, archive or delete it.
> - □ Container databases use storage classes with stated replication and snapshot support.
> - □ Snapshots are copied to separate storage, account and region.
> - □ Archived data is partitioned so that a request reads only what it needs.

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- Block storage serves databases, file storage serves shared folders, object storage serves lakes, backups and archives.
- Latency, IOPS and throughput are separate limits; size for all three.
- Restore time is usually limited by throughput.
- Tiers save money only when they follow how data is read.
- Lifecycle rules turn retention policy into storage behaviour.
- Erasure coding halves the raw storage of triple replication for cold data.
- Snapshots on the same system are convenience, not protection.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  Why does object storage suit lakes and backups but not database logs (<a href="#sec-block-file-object-storage">Section 4.1</a>)?
2.  How long does a restore of ten terabytes take at 200 megabytes per second, and what limits it (<a href="#sec-storage-performance">Section 4.2</a>)?
3.  Why can moving data to an archive tier by age alone increase costs (<a href="#sec-storage-tiers-lifecycle">Section 4.3</a>)?
4.  How much data can a petabyte of raw capacity hold with triple replication and with erasure coding 6+3 (<a href="#sec-distributed-file-systems-hdfs">Section 4.4</a>)?
5.  What did the tax office’s request reveal about how archived data was written (<a href="#sec-placing-two-petabytes">Section 4.6</a>)?

<a id="sec_4_8"></a>

## 4.8 Further Reading

<!-- library:further-reading ch04 -->

- Ghemawat, S., Gobioff, H. and Leung, S.-T. “The Google File System”. *SOSP*, 2003.
- Shvachko, K. et al. “The Hadoop Distributed File System”. *IEEE MSST*, 2010.
- Apache Software Foundation. HDFS Architecture and HDFS Erasure Coding. Apache Hadoop documentation.
- Reed, I. S. and Solomon, G. “Polynomial Codes over Certain Finite Fields”. *Journal of SIAM*,
  1960. 
- ISO/IEC 27040:2024. *Information technology — Security techniques — Storage security*. ISO, 2024.
- SNIA. *SNIA Dictionary*. Storage Networking Industry Association.
- Weil, S. A. et al. “Ceph: A Scalable, High-Performance Distributed File System”. *OSDI*, 2006.
- Kubernetes Documentation. Persistent Volumes, Storage Classes and Container Storage Interface. kubernetes.io.
- Amazon Web Services. Amazon S3 User Guide: storage classes, lifecycle and Object Lock.

<!-- /library -->

---

← [3. Choosing Data Stores](ch03-choosing-data-stores.md) · [Contents](../../README.md) · [5. Relational and Distributed SQL Databases](ch05-relational-and-distributed-sql-databases.md) →
