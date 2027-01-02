← [17. Encryption and Key Management for Data](ch17-encryption-key-management-data.md) · [Contents](../../README.md) · [19. Performance, Scale and Cost](ch19-performance-scale-cost.md) →

<a id="sec-backup-restore-disaster-recovery"></a>

# 18. Backup, Restore and Disaster Recovery

Every data store will one day need to be restored. A disk fails, an engineer deletes the wrong table, a release corrupts a million records, ransomware encrypts a file server, or a region goes dark. Replication handles some of these events and makes others worse, because it copies the mistake to every replica within seconds. Backup and disaster recovery are the designs that bring data back to a known good state within agreed times. This chapter describes them from the point of view of data stores. It starts with recovery objectives per data class, then covers backup types and topologies and immutable backups against ransomware. It continues with consistent recovery across stores and point-in-time restore, and ends with disaster recovery patterns. The *Security Architecture Handbook* describes cyber recovery vaults and the minimum viable company ([Section 21.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery), [Section 21.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company)); this chapter goes into the stores themselves. It closes with a retailer that restored a file server from immutable snapshots and learned how long nine terabytes can take.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Recovery objectives exist on paper, but nobody knows whether the stores can meet them.
> - You must choose backup types, frequencies, retention and locations for a set of stores.
> - Ransomware is a credible threat, and backups must survive an attacker with administrator rights.
> - Several stores must be recovered to a consistent point, not each to its own.
> - You must choose a disaster recovery pattern for a critical data set or platform.

> [!TIP]
>
> ### Key Takeaway
>
> Recovery is designed backwards from objectives that governance sets per data class. Replicas protect against hardware loss; independent, immutable backups protect against mistakes and attacks. A restore that has not been tested at full scale is a hope, not a capability.

<a id="sec-recovery-objectives-data-classes"></a>

## 18.1 Recovery Objectives and Data Classes

Backup design starts with what must be recovered, how much data may be lost and how fast service must return. This section turns these questions into objectives per data set and recovery tiers (<a href="#fig-18-1">Figure 18.1</a>).



<a id="fig-18-1"></a>

![Objectives per data class drive backup and recovery design](../../assets/diagrams/rendered/ch18-objectives.png)

*Figure 18.1: Objectives per data class drive backup and recovery design*



<a id="sec_18_1_1"></a>

### 18.1.1 Recovery Point Objective

**Definition.** The recovery point objective, RPO, is the maximum amount of data, measured in time, that may be lost after a disruption.

**Purpose.** It decides how often copies must be made and how quickly they must leave the source.

**What it includes.** An RPO of 24 hours allows a nightly backup. An RPO of five minutes needs continuous log shipping or replication with frequent backups. An RPO of zero needs synchronous replication, which costs latency and availability. RPOs differ by scenario. A hardware failure may lose seconds, while recovery from ransomware may go back to the last clean copy, hours or days earlier. Governance sets the RPO; architecture designs the means, as <a href="ch01-data-architecture-foundations.md#sec-data-architecture-foundations">Chapter 1</a> described.

**Why it is needed.** Without an RPO, teams back up when it is convenient. After an incident, the business discovers that a day of orders is gone. The RPO turns a vague hope into a measurable design target.

<a id="sec_18_1_2"></a>

### 18.1.2 Recovery Time Objective

**Definition.** The recovery time objective, RTO, is the maximum time allowed to restore a service and its data after a disruption.

**Purpose.** It decides the recovery method: failover, restore from backup or rebuild.

**What it includes.** An RTO of minutes requires a standby that can take over: a replica or a second region. An RTO of hours allows a restore from backup, if restore throughput is sufficient. An RTO of days allows a rebuild from sources. The RTO includes detection, decision, restore, validation and reconnection of applications, not only copying data. Like the RPO, it differs by scenario.

<a id="tbl-18-1"></a>



Table 18.1: Recovery objectives by scenario

| Scenario | Typical RPO | Typical RTO | Usual method |
|:---|:---|:---|:---|
| Node or disk failure | Seconds | Minutes | Replica failover |
| Zone failure | Seconds | Minutes to an hour | Multi-zone replicas |
| Logical corruption or deletion | Minutes to hours | Hours | Point-in-time restore |
| Ransomware | Hours to a day | A day or more | Restore from immutable copies, clean environment |
| Region loss | Minutes | Hours | Cross-region replica or restore |



**Why it is needed.** An RTO without a method is a wish. Teams that promise one hour and plan to restore two terabytes from object storage discover the gap during the incident. Naming the method per scenario shows whether the promise holds.

<a id="sec_18_1_3"></a>

### 18.1.3 Data Classes and Recovery Tiers

**Definition.** Recovery tiers group data sets with similar objectives, so that each tier gets a standard design.

**Purpose.** They avoid designing recovery for every store from scratch and make priorities clear in a crisis.

**What it includes.** Tier 1 holds data without which the enterprise cannot operate, such as orders, stock, payments and customer data. Tier 2 holds data needed within a day. Tier 3 and below tolerate longer outages. Each tier has standard RPO, RTO, backup frequency, retention and test frequency. The *Data Governance Handbook*, [Chapter 17 (Backup, Recovery and Continuity Policy)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy) assigns data sets to tiers; the retailer set objectives for 40 data sets in four tiers. The tier also gives the restore order in a large incident.

<a id="tbl-18-2"></a>



Table 18.2: Data classes and recovery tiers

| Tier | Example data sets | RPO | RTO for operational recovery | Test |
|:---|:---|:---|:---|:---|
| 1 | Orders, available stock, payments, customer, product and price, payroll export (pay-run days) | 5 min | 1 h after corruption; 4 h after loss of a region or from backup | Quarterly, full restore |
| 2 | Promotions, supplier deliveries | 1 h | 8 h | Half-yearly |
| 3 | Reporting marts, collaboration files | 24 h | 3 days | Yearly sample |
| 4 | Archives, sandboxes | 7 days | Best effort | Yearly sample |



**Why it is needed.** In a large incident, everything seems urgent. Without tiers, teams restore what they know or what they can, not what matters. Tiers set the order before the crisis.

<a id="sec_18_1_4"></a>

### 18.1.4 Retention of Backups

**Definition.** Backup retention is the period for which each backup copy is kept before it expires.

**Purpose.** It decides how far back recovery can reach and how long backups hold data that should be deleted.

**What it includes.** Short retention, such as 35 days, covers most mistakes and attacks discovered within a month. Monthly or yearly copies extend reach for rare cases. Long retention conflicts with deletion duties: backups keep personal data of customers who asked for erasure. Governance balances these needs. Expiry by retention, or crypto-shredding of backup keys as <a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a> described, is usually accepted as deletion of backup copies.

**Why it is needed.** Retention that is too short loses the last clean copy when an attack is discovered late. Retention that is too long keeps data the enterprise promised to delete and multiplies storage cost. The period is a decision with both risks in view.

<a id="sec_18_1_5"></a>

### 18.1.5 Dependencies of Recovery

**Definition.** Dependencies of recovery are the systems and data that must be available before a store can be restored or used.

**Purpose.** They decide the real recovery order and expose hidden single points of failure.

**What it includes.** A database restore needs its keys, its backup catalog, credentials, network, a compute environment and the identity provider. An application needs its database, its configuration, its secrets and its upstream data. A lakehouse table needs its catalog. Dependency maps list these and their own recovery objectives. A dependency with a longer RTO than the store it serves sets the true RTO.

**Example.** The retailer mapped dependencies of its six tier-1 data sets. The map showed that all of them needed the identity provider and the key service, and that the backup catalog itself had no tested recovery. The backup catalog became a tier-1 dependency, with a copy in the recovery vault; the six tier-1 data sets did not change.

**Why it is needed.** Many recovery plans fail on a dependency nobody listed. The restore runs, but nobody can log in, or the key is missing. Dependency maps find these gaps on paper instead of in an incident.

> [!WARNING]
>
> ### Common Pitfall
>
> One RPO for everything. A team sets “RPO 24 hours” for the whole estate because the backup tool runs nightly. The order database loses a day of orders in the first incident. Objectives come from business impact per data set, and the backup design follows them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how recovery objectives are set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One standard for all stores | Small estate, low dependency on data | Simple; overprotects some, underprotects others |
> | Tiers with standard designs | Most enterprises | Clear priorities; assignment needs business input |
> | Objectives per data set, designs per store | Few, very critical stores | Precise; effort and variety grow |

<a id="sec-backup-types-and-topologies"></a>

## 18.2 Backup Types and Topologies

Backups differ in what they copy, how often and where they keep it. This section describes backup types, the special needs of databases, and topologies that keep copies independent (<a href="#fig-18-2">Figure 18.2</a>).



<a id="fig-18-2"></a>

![Copies in independent locations protect against independent failures](../../assets/diagrams/rendered/ch18-topology.png)

*Figure 18.2: Copies in independent locations protect against independent failures*



<a id="sec_18_2_1"></a>

### 18.2.1 Backup

**Definition.** A backup is a copy of data, taken at a point in time and kept independently of the original, for restoring it.

**Purpose.** It provides a way back from loss, corruption and attacks that affect the original and its replicas.

**What it includes.** A backup has a time, a scope, a format, a location, a retention and a restore procedure. It is independent if a failure or an attacker that destroys the original cannot destroy the backup too. A replica is not a backup, because it mirrors every change, including deletions and encryption by ransomware. A snapshot on the same storage system protects against mistakes but not against loss of that system.

**Why it is needed.** Enterprises often count replicas and snapshots as backups. When the storage system fails or an administrator account is compromised, all of them disappear together. Independence is what makes a copy a backup.

<a id="sec_18_2_2"></a>

### 18.2.2 Full, Incremental and Differential Backups

**Definition.** A full backup copies all data; an incremental backup copies changes since the last backup; a differential backup copies changes since the last full backup.

**Purpose.** Combining them balances backup time, storage and restore time.

**What it includes.** Full backups are simple to restore but slow to take and large to keep. Incrementals are small and fast to take; a restore needs the full plus all incrementals in order. Differentials sit between. Modern backup systems keep deduplicated blocks and present every backup as a synthetic full, which removes most of the trade-off. Snapshots of storage volumes and object versions are a form of incremental at the storage layer.

<a id="tbl-18-3"></a>



Table 18.3: Full, incremental and differential backups compared

| Type | Backup time | Storage | Restore |
|:---|:---|:---|:---|
| Full | Long | Large | One set, fast to assemble |
| Incremental | Short | Small | Full plus every incremental |
| Differential | Medium, grows until next full | Medium | Full plus last differential |
| Synthetic full from deduplicated blocks | Short | Small after deduplication | One logical set |



**Why it is needed.** A design that takes only incrementals for months makes restores long and fragile. A design that takes only fulls costs too much storage. The choice decides both the nightly window and the restore time.

<a id="sec_18_2_3"></a>

### 18.2.3 Database Backups

**Definition.** Database backups copy a database in a way that guarantees a consistent, restorable state, usually combining base backups and transaction logs.

**Purpose.** They make point-in-time restore possible and avoid copies of half-written files.

**What it includes.** Copying database files while the engine runs produces inconsistent copies unless the engine coordinates. Engines offer native backup tools, consistent snapshots and continuous archiving of transaction logs. A base backup plus archived logs allows restore to any moment between backups. Managed database services provide automated backups with point-in-time restore inside a retention window. Distributed databases need coordinated backups across nodes and shards.

**Why it is needed.** File copies of running databases often restore into corrupt databases. Teams learn this during the restore. Database-aware backups are the only reliable form for transactional stores.

<a id="sec_18_2_4"></a>

### 18.2.4 Backups of Object Storage, Files and the Lakehouse

**Definition.** Backups of object storage, files and the lakehouse protect unstructured data and open tables, which database tools do not cover.

**Purpose.** These stores now hold most of the data volume and much of the value.

**What it includes.** Object versioning keeps previous versions of objects and protects against overwrites and deletes. Replication to another bucket or region copies objects; whether it also copies deletions differs by service and setting, and must be checked. Backup services can copy buckets to separate accounts with their own retention. File shares need snapshots and backups that preserve permissions. Lakehouse tables need both data files and metadata, plus the catalog, or the restored files cannot be found. Time travel in table formats, described in <a href="ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats">Chapter 13</a>, is not a backup: it lives in the same storage and expires.

**Why it is needed.** Data in object storage is often assumed to be safe because the service is durable. Durability protects against hardware loss, not against an administrator deleting a bucket. A lakehouse without backups of files, metadata and catalog has no way back from such a deletion.

<a id="sec_18_2_5"></a>

### 18.2.5 Backing Up SaaS and Streaming Data

**Definition.** Backup of SaaS and streaming data copies data held in software services and event platforms into storage the enterprise controls.

**Purpose.** It covers data that the usual database and file backups miss.

**What it includes.** Providers of collaboration suites and business applications protect their platform, not each customer’s deletions or corruptions; that is the shared responsibility model. Their recycle bins and version histories are short and can be emptied by an attacker. Third-party or native backup services copy mailboxes, sites, drives and records to separate storage. Streaming platforms need their topics, schemas, consumer offsets and configurations backed up or mirrored, and replayable sources documented.

**Why it is needed.** The procedures library of <a href="ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">Chapter 21</a> lives in a collaboration suite. Without its own backup, a malicious deletion there would outlast every retention bin. Each SaaS service with critical data needs a recovery tier like any store.

<a id="sec_18_2_6"></a>

### 18.2.6 Topologies and the Rule of Independent Copies

**Definition.** A backup topology defines how many copies exist, on which media and systems, in which locations and under which administrative control.

**Purpose.** It ensures that no single failure, location or credential can destroy every copy.

**What it includes.** The well-known 3-2-1 rule asks for three copies, on two different media, with one off-site. Variants add one immutable or offline copy and zero errors in restore tests. In cloud designs, “different media” becomes different services, accounts and regions. Administrative separation matters as much as location. A copy in another region under the same administrator account falls with that account.

<a id="tbl-18-4"></a>



Table 18.4: Market examples of backup platforms and services (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Enterprise backup platforms | <span data-product="bacula">Bacula</span> | <span data-product="cohesity">Cohesity</span>, <span data-product="commvault">Commvault</span>, <span data-product="druva">Druva</span>, <span data-product="rubrik">Rubrik</span>, <span data-product="veeam">Veeam</span> |
| Cloud backup services | — | <span data-product="aws-backup">AWS Backup</span>, <span data-product="azure-backup">Azure Backup</span>, <span data-product="google-backup-and-dr">Google Cloud Backup and DR Service</span> |
| Database and Kubernetes backup tools | <span data-product="barman">Barman</span>, <span data-product="pgbackrest">pgBackRest</span>, <span data-product="restic">restic</span>, <span data-product="velero">Velero</span> | Native backups of managed database services |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s tier-1 databases keep three copies: native backups in the production account, copies in a separate backup account in the second region, and daily pulled copies in the recovery vault. Each sits under different administrators. The lakehouse catalog is copied with the same pattern.

**Why it is needed.** Every major ransomware case includes attempts to delete backups. Copies that share credentials with production fall first. Independent topologies keep at least one copy out of reach.

> [!WARNING]
>
> ### Common Pitfall
>
> Replication as backup. A team replicates its database to a second region and calls it disaster recovery and backup in one. A faulty migration deletes a column; the replica deletes it a second later. Replication is for availability. Backups are for going back in time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the backup topology for a tier-1 store.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Snapshots and backups in the same account | Low tiers, cost pressure | Cheap; one credential can destroy all |
> | Backups in a separate account and region | Most critical stores | Independent of production admins; cross-account design |
> | Additional pulled copy in an isolated vault | Tier 1, ransomware threat | Strongest protection; vault operation and cost |

<a id="sec-immutable-backups-and-ransomware"></a>

## 18.3 Immutable Backups and Ransomware

Ransomware attacks target backups first. This section describes how immutable and isolated backups survive attackers with administrator rights, and what else a restore after ransomware needs (<a href="#fig-18-3">Figure 18.3</a>).



<a id="fig-18-3"></a>

![Immutable and isolated copies survive an attacker in production](../../assets/diagrams/rendered/ch18-ransom.png)

*Figure 18.3: Immutable and isolated copies survive an attacker in production*



<a id="sec_18_3_1"></a>

### 18.3.1 Immutable Backups

**Definition.** An immutable backup is a copy that cannot be changed or deleted before its retention ends, even by administrators.

**Purpose.** It ensures that a clean copy survives an attacker who controls the backup system’s accounts.

**What it includes.** Object storage with retention locks in compliance mode prevents deletion by any user, including the account owner, until the date passes. Governance mode allows deletion by specially privileged users, which is weaker. Backup appliances offer hardened repositories with immutability. Tape and other offline media provide immutability through physical separation. The *Security Architecture Handbook* describes immutable backups among cyber recovery controls ([Section 21.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery)).

<a id="tbl-18-5"></a>



Table 18.5: Mechanisms for immutable backups

| Mechanism | Who can delete early | Strength | Caveat |
|:---|:---|:---|:---|
| Compliance-mode retention lock | Nobody | Strong | Mistaken retention cannot be shortened |
| Governance-mode retention lock | Users with bypass right | Medium | Bypass right becomes a target |
| Hardened backup repository | Local root on appliance only | Medium to strong | Appliance hardening must hold |
| Offline media | Whoever has physical access | Strong | Slow restore, handling risk |



**Why it is needed.** Attackers who reach backup consoles delete backups before encrypting production. Without immutable copies, the enterprise then chooses between paying and losing its data. Immutability removes that choice from the attacker.

<a id="sec_18_3_2"></a>

### 18.3.2 Isolation and the Recovery Vault

**Definition.** A recovery vault is an isolated environment that pulls copies of critical data, keeps them immutable and allows restores separate from production.

**Purpose.** It protects copies against attackers who control production identities and networks.

**What it includes.** The vault lives in a separate cloud organization or site with its own identities. It pulls data from production; production cannot push or log in to it. It holds escrowed keys, as <a href="ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a> described. It may contain a clean room for restore and inspection. The retailer’s vault is described in the *Security Architecture Handbook*. It holds daily copies of the order database, customer data, product, price and stock, payments, finance and payroll exports. Compliance-mode retention keeps them 35 days, with monthly copies for a year ([Section 21.6 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example)). Monthly copies have their own generation keys, destroyed after the year.

**Why it is needed.** Backups in production accounts share the fate of production. The vault adds distance in identity, network and administration. An attacker who owns production still cannot reach it.

<a id="sec_18_3_3"></a>

### 18.3.3 Detecting Attacks in Backups

**Definition.** Detecting attacks in backups means analyzing backup data and metadata for signs of encryption, mass deletion or tampering.

**Purpose.** It warns early and helps find the last clean copy before an attack.

**What it includes.** Backup systems compare change rates, file entropy and file types between backups. A sudden rise in changed files with high entropy suggests encryption. Mass deletions show as shrinking backups. Scans for known malware run on restored copies. Signals feed the security operations team. When an attack is confirmed, the same history shows which copy predates it.

**Why it is needed.** Ransomware often runs quietly for days before it encrypts. Backups record that period. Using them as a sensor can shorten detection and avoids restoring an infected copy.

<a id="sec_18_3_4"></a>

### 18.3.4 Clean Restore Environments

**Definition.** A clean restore environment is an isolated infrastructure where data is restored, checked and cleaned before it returns to production.

**Purpose.** It prevents restored systems from being reinfected by malware or persistence left by the attacker.

**What it includes.** The environment has its own network, identities and tools, built from trusted sources. Data is restored there, scanned and validated. Credentials are reset. Only then are systems promoted to a rebuilt production. Restores in a clean environment take longer than restores in place, which recovery plans must include.

**Why it is needed.** Restoring into the compromised environment invites the attacker back. Restored systems that still carry the attacker’s access are often encrypted again. A clean environment breaks the cycle.

<a id="sec_18_3_5"></a>

### 18.3.5 Exfiltration and Double Extortion

**Definition.** Double extortion combines encryption of data with theft and a threat to publish it.

**Purpose.** It shows the limits of backups: they restore availability, not confidentiality.

**What it includes.** Attackers copy data before encrypting it. Backups bring the data back but cannot undo the theft. Controls against exfiltration include encryption with keys the attacker cannot reach, egress controls, detection of bulk reads and minimization of data kept. Data that was deleted on time cannot be stolen. The *Security Architecture Handbook* discusses exfiltration and crisis decisions ([Section 21.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-ransomware-resilient-design)).

<a id="tbl-18-6"></a>



Table 18.6: Market examples of cyber recovery (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Object retention locks | <span data-product="ceph">Ceph</span> Object Gateway object lock | <span data-product="amazon-s3">Amazon S3</span> Object Lock, Azure immutable Blob storage, Google <span data-product="google-cloud-storage">Cloud Storage</span> bucket lock |
| Cyber recovery vault offerings | — | <span data-product="cohesity">Cohesity</span>, <span data-product="commvault">Commvault</span> Cleanroom Recovery, <span data-product="dell-powerprotect-cyber-recovery">Dell PowerProtect Cyber Recovery</span>, <span data-product="rubrik">Rubrik</span>, <span data-product="veeam">Veeam</span> |
| Backup anomaly detection | — | Built into enterprise backup platforms listed in <a href="#sec-backup-types-and-topologies">Section 18.2</a> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s backup system raised an alert one night when 18 % of files on a store-support share changed with high entropy. It was a legitimate archive job compressing old files. The alert was tuned for that job, not switched off.

**Why it is needed.** An enterprise that plans only for encryption is surprised by publication. Recovery restores operations; minimization, encryption and egress control limit what can be stolen.

> [!WARNING]
>
> ### Common Pitfall
>
> Immutable, but deletable through the side door. A team locks its backup bucket with a retention policy in governance mode. The attacker obtains the role with the bypass right and deletes everything. Use compliance mode, or separate the bypass right so strongly that one compromise cannot use it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to protect backups against ransomware.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Backups in a separate account with governance-mode locks | Moderate threat, need for flexibility | Some protection; bypass right is a target |
> | Compliance-mode immutable copies in a separate account | Most critical data | Strong; mistakes in retention cannot be undone |
> | Isolated vault with pulled, immutable copies and clean room | Tier-1 data, high ransomware risk | Strongest; separate operation and cost |

<a id="sec-consistent-recovery-point-in-time"></a>

## 18.4 Consistent Recovery and Point-in-Time Restore

Restoring one store is rarely enough. Orders refer to customers, stock refers to products and the lakehouse holds copies of all of them. This section covers restores to a chosen moment and consistency across stores (<a href="#fig-18-4">Figure 18.4</a>).



<a id="fig-18-4"></a>

![Point-in-time restore replays logs onto a base backup up to the chosen moment, with the retailer’s example](../../assets/diagrams/rendered/ch18-pitr.png)

*Figure 18.4: Point-in-time restore replays logs onto a base backup up to the chosen moment, with the retailer’s example*



<a id="sec_18_4_1"></a>

### 18.4.1 Point-in-Time Restore

**Definition.** Point-in-time restore brings a database back to its state at a chosen moment by applying logs to a base backup.

**Purpose.** It recovers from logical errors, such as a faulty release or a wrong update, with minimal data loss.

**What it includes.** The restore starts from the latest base backup before the chosen moment. Archived transaction logs are replayed up to that moment. The restored database usually starts as a new instance, so that the damaged one remains for investigation. Data created after the moment must be recovered separately, often by replaying events or by comparing with the damaged database. Managed databases offer point-in-time restore within a retention window.

**Why it is needed.** Most data loss comes from software and people, not from hardware. A faulty release that updates the wrong rows is invisible to replicas and disks. Point-in-time restore is the main tool for these events.

<a id="sec_18_4_2"></a>

### 18.4.2 Restore Throughput

**Definition.** Restore throughput is the rate at which data can be copied back and made usable, measured end to end.

**Purpose.** It decides whether an RTO is achievable and how long a large restore really takes.

**What it includes.** Throughput depends on the backup medium, network, target storage, decompression, decryption, log replay and the number of objects. A restore of millions of small files is limited by metadata operations, not by bandwidth. Log replay of a busy database can take longer than copying the base backup. Measured throughput from tests, not vendor figures, feeds recovery plans. Parallel restores of several stores compete for the same network and storage. The *Data Engineering Handbook*, [Chapter 18 (Backup, Restore and Recovery Drills)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills) measures throughput in recovery drills.

<a id="tbl-18-7"></a>



Table 18.7: Factors in restore throughput

| Factor | Effect on restore time | How to measure |
|:---|:---|:---|
| Data volume | Linear with bandwidth | Bytes per second in a test |
| Number of objects or files | Metadata limits dominate for small files | Files per second in a test |
| Log replay | Grows with change rate since base backup | Replay rate per hour of logs |
| Decryption and decompression | Adds CPU time | Throughput with production settings |
| Parallel restores | Compete for shared resources | Test with several stores at once |



**Why it is needed.** Plans often divide size by bandwidth and promise the result. Real restores take several times longer because of metadata, replay and contention. <a href="#sec-recovering-from-encrypted-storage">Section 18.6</a> shows a factor of five.

<a id="sec_18_4_3"></a>

### 18.4.3 Consistency across Stores

**Definition.** Consistency across stores means restoring related stores to states that agree with each other.

**Purpose.** It avoids orders without customers, stock without products and payments without orders after a restore.

**What it includes.** Each store restored to its own last good point leaves gaps between them. Options include restoring all to a common time, accepting differences and reconciling afterwards, or replaying events from a log that all stores consume. Business keys and reconciliation reports find mismatches. Some differences are resolved by rules, such as “the payment provider’s record wins for payments”. The design states which store is authoritative for which data.

**Why it is needed.** After a large restore, the business often finds inconsistencies weeks later: invoices for orders that no longer exist. Planning consistency avoids this second incident.

<a id="sec_18_4_4"></a>

### 18.4.4 Restoring Analytical Platforms

**Definition.** Restoring analytical platforms means recovering lakehouse tables, warehouses, pipelines and catalogs after loss or corruption.

**Purpose.** Analytical data is often rebuildable, but rebuilding takes time and depends on sources that may have changed.

**What it includes.** Some tables can be rebuilt from sources by rerunning pipelines, if sources still hold the history. Others, such as snapshots of history, cannot be rebuilt and need backups. Table formats allow rollback to earlier snapshots inside their retention window. The catalog must be restored first, because tables cannot be found without it. The *Data Engineering Handbook*, [Chapter 18 (Backup, Restore and Recovery Drills)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills) describes a restore drill that found snapshot expiry shorter than the backup promise.

**Why it is needed.** Teams assume analytical data is rebuildable and back up none of it. When sources have purged old records, history is lost for good. Each table needs a decision: rebuild, roll back or restore.

<a id="sec_18_4_5"></a>

### 18.4.5 Validating a Restore

**Definition.** Validating a restore means checking that restored data is complete, consistent, uncorrupted and usable before it returns to service.

**Purpose.** It prevents a failed restore from being declared a success.

**What it includes.** Checks include row counts against known totals, checksums, referential integrity, recent records present, application smoke tests and reconciliation with other stores. After ransomware, checks include scans for malware and signs of tampering. Before release, the deletion log (<a href="ch04-storage-architecture.md#sec-storage-tiers-lifecycle">Section 4.3</a>) is replayed, so erased records do not return with an old backup. Validation results are recorded as evidence. Automated validation turns restore tests into routine jobs.

**Example.** The retailer’s quarterly restore test of the order database restores the latest backup to a new instance, replays logs and runs 40 checks. These include order counts per day against the finance system and a test checkout through the restored database. The latest test restored the 2.3-terabyte database in 3 hours 10 minutes against a 4-hour objective.

**Why it is needed.** A restore that starts the database is not a restore that works. Many teams find damaged tables or missing logs only when users report errors after a recovery.

> [!WARNING]
>
> ### Common Pitfall
>
> Restore tested on a small copy. A team tests restores each month with a 50-gigabyte sample and reports success. The first real restore of the 2-terabyte database takes eleven hours against a four-hour objective. Test at full scale, at least for tier 1.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how related stores are brought to a consistent state after a restore.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Restore all to a common time | Few stores, low change rate | Consistent; more data lost in some stores |
> | Restore each to its best point, reconcile by rules | Many stores with clear authorities | Less data loss; reconciliation work |
> | Replay events into all stores from a shared log | Event-driven architecture with long retention | Consistent and current; log must be complete |

<a id="sec-disaster-recovery-patterns"></a>

## 18.5 Disaster Recovery Patterns

Disaster recovery restores service after the loss of a site, region or platform. This section describes the main patterns, their costs and how to test them (<a href="#fig-18-5">Figure 18.5</a>).



<a id="fig-18-5"></a>

![Disaster recovery patterns trade cost against recovery point and time; figures are typical](../../assets/diagrams/rendered/ch18-dr.png)

*Figure 18.5: Disaster recovery patterns trade cost against recovery point and time; figures are typical*



<a id="sec_18_5_1"></a>

### 18.5.1 Disaster Recovery

**Definition.** Disaster recovery is the set of designs and procedures that restore data and services after the loss of a site, region or whole platform.

**Purpose.** It keeps the enterprise able to operate when local redundancy is not enough.

**What it includes.** Disasters include regional cloud outages, data centre loss, provider failures, large cyberattacks and loss of key services. Recovery may happen in another region, another site or another provider. Data is the hardest part: compute can be recreated from code, data must be copied in advance. The *Solutions Architecture Handbook* covers availability and recovery topologies for systems ([Section 12.4](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_4)). In the European Union, Article 21(2)(c) of the <span data-source="eu-directive-2022-2555">NIS2 Directive</span>, Directive (EU) 2022/2555, lists backup management and disaster recovery among required measures. It applies to essential and important entities, depending on sector and size. Article 32(1)(c) of the <span data-source="eu-regulation-2016-679">GDPR</span> requires the ability to restore access to personal data in a timely manner after an incident. The *Data Governance Handbook*, [Chapter 17 (Backup, Recovery and Continuity Policy)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy) turns these duties into policy; legal advice decides scope.

**Why it is needed.** Most enterprises have redundancy within a region. Few have tested what happens when the region is unavailable for a day. The data stores decide whether recovery takes hours or weeks.

<a id="sec_18_5_2"></a>

### 18.5.2 Backup and Restore Pattern

**Definition.** The backup and restore pattern recovers by restoring backups into a new location and rebuilding services there.

**Purpose.** It gives the lowest cost, with the longest recovery time.

**What it includes.** Backups are copied to another region or site. In a disaster, infrastructure is created from code and data is restored. Recovery time depends on restore throughput and the size of the estate. Cost is mainly backup storage and transfer. The pattern suits tiers with RTOs of a day or more.

**Why it is needed.** For most data sets, a day of recovery is acceptable. Paying for standby capacity for them wastes money that tier 1 needs.

<a id="sec_18_5_3"></a>

### 18.5.3 Pilot Light and Warm Standby

**Definition.** Pilot light keeps data replicated to a second location with minimal running services; warm standby keeps a scaled-down copy of the full system running.

**Purpose.** They shorten recovery to minutes or hours at moderate cost.

**What it includes.** In a pilot light, databases replicate continuously and compute is off or minimal. In a disaster, compute is started and scaled. In warm standby, the full stack runs at reduced size and can take traffic quickly after scaling. Both need replication with the right RPO, regular failover tests and runbooks. Data replicated asynchronously may lose seconds or minutes at failover.

<a id="tbl-18-8"></a>



Table 18.8: Disaster recovery patterns by objective and cost

| Pattern | RPO | RTO | Relative cost | Fits |
|:---|:---|:---|:---|:---|
| Backup and restore | Hours | Hours to days | Low | Tiers 3 and 4 |
| Pilot light | Minutes | Hours | Medium | Tier 2 |
| Warm standby | Seconds to minutes | Under an hour | Medium to high | Tier 1 |
| Active-active | Near zero | Minutes or none | High | Few critical services |



**Why it is needed.** Restoring a tier-1 database from backup in another region takes hours. Replication keeps the data ready, so recovery time is spent on starting services, not on copying terabytes.

<a id="sec_18_5_4"></a>

### 18.5.4 Active-Active and Multi-Region Data

**Definition.** Active-active disaster recovery serves traffic from two or more regions at the same time, each able to carry the load alone.

**Purpose.** It gives the shortest recovery and protects against regional loss without failover.

**What it includes.** Data must be available and writable in each region. Options include distributed databases with consensus across regions, partitioning by region, or conflict resolution for concurrent writes. <a href="ch10-distributed-data-systems.md#sec-distributed-data-systems">Chapter 10</a> described the consistency trade-offs. Active-active doubles infrastructure and adds complexity in every change. It suits a few services where minutes of outage cost a great deal.

**Why it is needed.** Active-active is often chosen for prestige rather than need. The complexity causes outages of its own. Reserve it for data sets whose objectives truly require it.

<a id="sec_18_5_5"></a>

### 18.5.5 Testing Disaster Recovery

**Definition.** Testing disaster recovery means exercising failover and restore procedures under realistic conditions and measuring the results against objectives.

**Purpose.** It turns recovery designs into proven capabilities and finds the gaps before a real disaster does.

**What it includes.** Tests range from tabletop walkthroughs to component restores, full failovers of one service and region evacuation exercises. Each test has objectives, measurements and findings with owners. Tests rotate through tiers and scenarios. Results feed back into objectives and designs. The *Security Architecture Handbook* describes resilience testing, including restore tests ([Section 21.5](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-testing-resilience)).

<a id="tbl-18-9"></a>



Table 18.9: Market examples of disaster recovery replication (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Replication and failover of servers | — | <span data-product="aws-elastic-disaster-recovery">AWS Elastic Disaster Recovery</span>, <span data-product="azure-site-recovery">Azure Site Recovery</span>, <span data-product="google-backup-and-dr">Google Cloud Backup and DR Service</span>, <span data-product="zerto">Zerto</span> |
| Database replication across regions | <span data-product="mysql">MySQL</span> replication, <span data-product="postgresql">PostgreSQL</span> streaming replication | Cross-region replicas of managed databases, distributed SQL services |
| Kubernetes workload recovery | <span data-product="velero">Velero</span> | <span data-product="veeam-kasten">Kasten</span> (Veeam), <span data-product="portworx">Portworx</span> (Pure Storage) |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer runs one regional failover of the order platform each year, at night. Real traffic moves to the second region for two hours. The first exercise found that the payment provider allowed calls only from the primary region’s addresses. That dependency appeared on no diagram.

**Why it is needed.** Untested recovery designs fail on details: an address allowlist, an expired certificate, a missing key. Only exercises find these details, and they find them each year again because systems change.

> [!WARNING]
>
> ### Common Pitfall
>
> Disaster recovery for compute only. A team builds infrastructure as code to recreate its services in another region within an hour. The databases have nightly backups in the primary region only. In a regional outage, the new services start with no data. Plan data first; it is the part that cannot be recreated.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the disaster recovery pattern for a tier-1 data set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Backup and restore in a second region | Cost pressure, RTO of a day acceptable | Cheap; slow recovery |
> | Warm standby with asynchronous replication | RTO under an hour, small data loss acceptable | Balanced; standby cost and failover tests |
> | Active-active across regions | Outage of minutes is very costly | Shortest recovery; high cost and complexity |

<a id="sec-recovering-from-encrypted-storage"></a>

## 18.6 Worked Example — Recovering from Encrypted Storage

**Context and constraints.** The reference retailer’s acquired chain still ran file servers at its former head office. They held about 9 terabytes in about 4.2 million files: store planning documents, supplier contracts, scanned delivery notes and department shares. They were classed in tier 3, with an RPO of 24 hours and an RTO of three days. They had nightly immutable snapshots in a separate backup account, but were outside the recovery vault’s scope. One Monday morning, ransomware encrypted the file servers through a compromised administrator account of the acquired chain’s old domain. Production stores of the retailer were not affected.

**Alternatives considered.** The incident team compared three ways to recover.

<a id="tbl-18-10"></a>



Table 18.10: Options considered for recovering from encryption

| Option | Data loss | Estimated time | Verdict |
|:---|:---|:---|:---|
| Pay for a decryption key | None, if it works | Unknown | Rejected by policy and by advice from authorities |
| Restore in place on the cleaned servers | Up to 24 h | About 6 h by throughput plan | Rejected: servers not trusted |
| Restore from immutable snapshots into new file services in the cloud | Up to 24 h | About 6 h by throughput plan | Chosen |



**Decision.** The team chose the last clean snapshot from Sunday night, confirmed by the backup system’s entropy signal. The data was restored into new managed file services in a clean network, scanned and opened department by department. Store planning and supplier contracts came first; old department shares came last.

**Outcome.** All 9 terabytes were restored with at most 24 hours of changes lost. Users had their main shares back on Tuesday and all shares on Wednesday morning, within the three-day RTO.

<a id="tbl-18-11"></a>



Table 18.11: Recovery plan and actual times

| Measure                         | Plan              | Actual                |
|:--------------------------------|:------------------|:----------------------|
| Data lost                       | Up to 24 h        | About 14 h of changes |
| Restore time, data only         | About 6 h         | About 31 h            |
| Total time to all shares        | 3 days            | About 2 days          |
| Files restored                  | About 4.2 million | About 4.2 million     |
| Files found infected after scan | —                 | 0 in restored data    |





<a id="fig-18-6"></a>

![File servers came back from immutable snapshots in 31 hours, not the six estimated. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch18-worked.png)

*Figure 18.6: File servers came back from immutable snapshots in 31 hours, not the six estimated. Dashed arrows: the failure path*



**Costs and measures.** The incident took about 2,000 hours of work across the incident team, the platform team and the acquired chain’s IT staff. The managed file services cost slightly more per year than the old servers but removed their administration. The compromised domain was retired three months earlier than planned (<a href="#fig-18-6">Figure 18.6</a>).

**Failure scenario.** The throughput plan had divided 9 terabytes by the measured bandwidth of the backup account and promised about six hours. The real restore took about 31 hours. Bandwidth was never the limit. The restore created 4.2 million files, each with permissions, timestamps and directory entries. Each file needed several metadata operations, and the new file service had a service-wide limit on them. One stream restored about 15 files a second. The team started 24 parallel streams by department on the first afternoon, but the service limit capped the total at about 50 files a second. The average over the whole restore was about 38 files a second. Earlier restore tests had used one large folder of big files, not a realistic sample of millions of small ones.

The retailer changed four things. Restore tests for file data now use a sample with the real distribution of file sizes. Plans state files per second as well as bytes per second. The acquired chain’s file data moved into the recovery vault’s scope, as the *Data Governance Handbook*, [Chapter 17 (Backup, Recovery and Continuity Policy)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy) records. Old shares unread for seven years were reviewed for deletion before the next test, reducing the files to restore. The review noted that the objective of three days had been met by margin, not by design. A tier-2 data set with the same files would have missed its objective.

> [!NOTE]
>
> ### Review Checklist — Backup, Restore and Disaster Recovery
>
> - □ Every critical data set has an RPO, RTO and retention per scenario, set by governance.
> - □ Data sets are assigned to recovery tiers with standard designs and test frequencies.
> - □ Dependencies of recovery, including keys, identity and backup catalogs, are mapped and protected.
> - □ Backups are independent of production in system, account and administrator.
> - □ Tier-1 data has immutable copies in compliance mode and pulled copies in an isolated vault.
> - □ Restore throughput is measured at full scale, including files per second and log replay.
> - □ Related stores have a rule for consistency after restore.
> - □ Every restore is validated with recorded checks before return to service.
> - □ Disaster recovery patterns match tiers and are exercised at least yearly.

*Developed as a case:* [Keys for the lakehouse and a Monday of ransomware](https://cesarcastrocuba.github.io/docforge-data-architecture/site/lakehouse-keys-ransomware/index.html).

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- Recovery is designed backwards from objectives per data set and scenario.
- Replicas protect against hardware loss; independent backups protect against mistakes and attacks.
- Immutable copies in compliance mode and isolated vaults survive attackers with administrator rights.
- Backups restore availability, not confidentiality; minimization and encryption limit theft.
- Point-in-time restore is the main tool against logical corruption.
- Restore time depends on files, logs and contention, not only on bytes and bandwidth.
- Only tests at full scale show whether objectives hold.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  Why can the RPO and RTO of a data set differ between a disk failure and a ransomware attack (<a href="#sec-recovery-objectives-data-classes">Section 18.1</a>)?
2.  What makes a copy independent enough to count as a backup (<a href="#sec-backup-types-and-topologies">Section 18.2</a>)?
3.  How does compliance-mode retention differ from governance mode, and why does it matter (Section 18.3)?
4.  Which factors besides bandwidth decide restore throughput (<a href="#sec-consistent-recovery-point-in-time">Section 18.4</a>)?
5.  Why did the file server restore take five times longer than planned, and what changed in the tests (<a href="#sec-recovering-from-encrypted-storage">Section 18.6</a>)?

<a id="sec_18_8"></a>

## 18.8 Further Reading

<!-- library:further-reading ch18 -->

- Swanson, M. et al. *NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems*. NIST, May 2010.
- ISO 22301:2019. *Security and Resilience — Business Continuity Management Systems — Requirements*, with Amendment 1:2024 (climate action changes).
- Souppaya, M., Barker, W., Fisher, W. and Kent, K. *Ransomware Risk Management: A Cybersecurity Framework 2.0 Community Profile*. NIST Interagency Report 8374 Rev. 1, June 2026.
- Cybersecurity and Infrastructure Security Agency and Multi-State Information Sharing and Analysis Center. *\#StopRansomware Guide*. 2023.
- Jones, C., Wilkes, J., Murphy, N. and Smith, C. “Service Level Objectives.” In Beyer, B., Jones, C., Petoff, J. and Murphy, N. R. (eds.), *Site Reliability Engineering*. O’Reilly, 2016, Chapter
  4.  sre.google.
- Directive (EU) 2022/2555 on measures for a high common level of cybersecurity across the Union (NIS2).
- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 

<!-- /library -->

---

← [17. Encryption and Key Management for Data](ch17-encryption-key-management-data.md) · [Contents](../../README.md) · [19. Performance, Scale and Cost](ch19-performance-scale-cost.md) →
