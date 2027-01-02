← [16. Data Security Architecture](ch16-data-security-architecture.md) · [Contents](../../README.md) · [18. Backup, Restore and Disaster Recovery](ch18-backup-restore-disaster-recovery.md) →

<a id="sec-encryption-key-management-data"></a>

# 17. Encryption and Key Management for Data

Encryption is the control that every audit asks about and few designs explain. A platform can be “encrypted at rest” and still give its data to anyone who can query it. A backup can be encrypted with a key that disappears in the same incident that destroyed the original. Encryption protects data only against the threats its layer addresses, and only as well as its keys are managed. The *Security Architecture Handbook* covers encryption and key management for the whole enterprise ([Section 14.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-encryption-architecture), [Section 15.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture)). This chapter applies them to data stores and platforms. It covers encryption at rest layer by layer and encryption in transit inside data platforms. It then covers customer-managed keys and hardware security modules, encryption in use and confidential computing, and the deletion of data by destroying keys. The chapter closes with a retailer that designed the key hierarchy of its lakehouse and found a missing key during a restore test.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You must decide at which layers data stores and the lakehouse are encrypted, and why.
> - Governance requires customer-managed keys or hardware security modules for some data classes.
> - Data must be processed in a cloud while remaining protected from the provider’s operators.
> - You plan to delete data by destroying its keys, for erasure or at the end of retention.
> - Key rotation, escrow and recovery must work across regions and backups.

> [!TIP]
>
> ### Key Takeaway
>
> Each encryption layer protects against specific threats; none protects against an authorized reader. Design keys in a hierarchy, with ownership, rotation, escrow and recovery tested like data restores. Losing a key loses the data; exposing a key exposes it.

<a id="sec-encryption-at-rest-layer-by-layer"></a>

## 17.1 Encryption at Rest, Layer by Layer

Data at rest can be encrypted at several layers, from the disk to the individual field. This section describes the layers, what each protects against and how they combine (<a href="#fig-17-1">Figure 17.1</a>).



<a id="fig-17-1"></a>

![Encryption layers from disk to field protect against different threats](../../assets/diagrams/rendered/ch17-layers.png)

*Figure 17.1: Encryption layers from disk to field protect against different threats*



<a id="sec_17_1_1"></a>

### 17.1.1 Encryption at Rest

**Definition.** Encryption at rest transforms stored data with a key so that it cannot be read without that key.

**Purpose.** It protects data on media, in storage services and in copies against readers who lack the key.

**What it includes.** Encryption at rest can happen in the disk hardware or the operating system. It can also happen in the storage service, the database engine or the application. Each layer encrypts what passes through it and decrypts for whoever it serves. A query through the database sees clear data, whatever the disk does. The question for each layer is which reader it keeps out. The *Security Architecture Handbook* lists encryption layers and threats in general ([Section 14.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-encryption-architecture)); this section applies them to data stores.

**Why it is needed.** “Encrypted at rest” is often treated as a complete answer. It answers only the threat of someone reading the media or the storage directly. Knowing what each layer protects avoids false comfort and wrong priorities.

<a id="sec_17_1_2"></a>

### 17.1.2 Disk and Volume Encryption

**Definition.** Disk and volume encryption encrypts whole devices or virtual volumes beneath the file system.

**Purpose.** It protects against theft or disposal of physical media and snapshots read outside the system.

**What it includes.** Self-encrypting drives encrypt in hardware. Volume encryption in the operating system or hypervisor covers virtual disks. Cloud block storage usually encrypts volumes by default with provider-managed or customer-managed keys. Snapshots of encrypted volumes stay encrypted. The data is clear to every process on the running host. At the end of life, media can be sanitized by destroying the volume key. Guidance from the National Institute of Standards and Technology allows this.

**Why it is needed.** Disks leave data centres for repair and disposal. Volume encryption makes a lost disk worthless to a finder. It does nothing against an attacker who logs into the database host.

<a id="sec_17_1_3"></a>

### 17.1.3 Storage Service Encryption

**Definition.** Storage service encryption encrypts objects or files inside a storage service before writing them to media.

**Purpose.** It protects stored objects against direct access to the service’s media and supports key control by the customer.

**What it includes.** Object storage encrypts each object, usually with a data key per object or per block. A key in a key management service wraps that data key. The customer can choose provider-managed keys, customer-managed keys in the provider’s key service or keys supplied with each request. Bucket policies can reject unencrypted writes or writes with the wrong key. Access to the key becomes a second gate: a reader needs both the storage permission and the key permission.

<a id="tbl-17-1"></a>



Table 17.1: Key options for storage service encryption

| Key option | Who controls the key | Protects against | Main risk |
|:---|:---|:---|:---|
| Provider-managed key | Provider | Lost media | No customer control or separate audit |
| Customer-managed key in provider’s service | Customer, in provider’s service | Lost media, unauthorized roles without key rights | Key deletion makes data unreadable |
| Customer-supplied key per request | Customer, outside the service | Provider staff with access to stored data, not to the key in use | Customer must keep and supply every key |
| External key manager | Customer, outside the provider | Provider-side access without customer approval | Availability depends on external service |



**Why it is needed.** A second gate through the key service helps when storage permissions are too broad. A role that can list a bucket but has no rights on its key reads nothing. This separation limits the damage of a misconfigured bucket.

<a id="sec_17_1_4"></a>

### 17.1.4 Database and Table Encryption

**Definition.** Database and table encryption encrypts the files, logs and backups of a database, or the tables of a lakehouse, inside the engine.

**Purpose.** It protects database files and their copies even when the storage layer is shared or exposed.

**What it includes.** Transparent data encryption in relational engines encrypts data and log files with a database key, wrapped by a master key. Applications see no difference. Backups produced by the engine stay encrypted. In a lakehouse, data files can be encrypted per table with data keys wrapped by key-encryption keys. The *Data Engineering Handbook*, [Chapter 17 (Encryption and Secrets in Data Code)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code) shows this in code. Some columnar file formats, such as Parquet with modular encryption, encrypt individual columns, which allows different keys per column.

**Why it is needed.** Database files copied off a server, a misplaced backup or a log shipped to the wrong place are common leaks. Encryption in the engine keeps them unreadable. It still gives clear data to anyone the engine authorizes.

<a id="sec_17_1_5"></a>

### 17.1.5 Field and Application-Level Encryption

**Definition.** Field-level encryption encrypts individual values before they reach the store, so that the store holds only ciphertext.

**Purpose.** It protects the most sensitive values even from database administrators and authorized queries without the key.

**What it includes.** The application or a proxy encrypts selected fields, such as a national identifier, with keys the database never sees. Queries cannot filter or sort encrypted values unless the scheme supports it. Deterministic encryption allows equality searches but reveals equal values. Searchable and order-preserving schemes leak more information and need careful review. Client-side encryption in object storage applies the same idea to whole files.

**Example.** The retailer encrypts the few fields that hold national identifiers for employees in the payroll export with application keys. The lakehouse stores only ciphertext. Payroll analysts decrypt through a service that checks their purpose and logs each call.

**Why it is needed.** The layers below protect against people outside the system. Field encryption protects against people inside it, including administrators and attackers with valid accounts. It costs functionality, so it is kept for few, very sensitive fields.

> [!WARNING]
>
> ### Common Pitfall
>
> Encrypted, therefore protected. A team reports to auditors that all data is encrypted at rest and stops there. An attacker uses a stolen analyst account to export the customer table through the query engine, which decrypts it obligingly. Encryption at rest is a control against media and storage access, not against authorized queries.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the encryption layer for a sensitive data set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Storage or volume encryption only | Internal data, strong access controls | Simple; no protection from authorized paths |
> | Engine or table encryption with customer-managed keys | Confidential data, shared storage | Separate key gate; key management effort |
> | Field-level encryption for selected fields | Restricted identifiers, administrators must not see them | Strong; queries on those fields limited |

<a id="sec-encryption-in-transit-data-platforms"></a>

## 17.2 Encryption in Transit inside Data Platforms

Data moves constantly inside a platform: between engines and storage, between nodes of a cluster, between replicas. This section covers protection of these internal paths, which designs often leave open (<a href="#fig-17-2">Figure 17.2</a>).



<a id="fig-17-2"></a>

![Internal data paths need encryption as much as external ones](../../assets/diagrams/rendered/ch17-transit.png)

*Figure 17.2: Internal data paths need encryption as much as external ones*



<a id="sec_17_2_1"></a>

### 17.2.1 Encryption in Transit

**Definition.** Encryption in transit protects data moving over networks against interception and tampering.

**Purpose.** It prevents readers on the network path from seeing or changing data.

**What it includes.** Transport Layer Security protects connections between clients and servers. Mutual authentication lets both sides prove their identity with certificates. Inside data platforms, transit covers client connections, traffic between engine nodes, connections to storage, replication streams and connections to streaming platforms. Each path has its own configuration and its own defaults, which differ between products.

**Why it is needed.** Internal networks were long treated as trusted. Attackers who gain a foothold inside read clear traffic between database replicas or engine nodes. Zero-trust designs, which the *Security Architecture Handbook* describes, assume no network is trusted.

<a id="sec_17_2_2"></a>

### 17.2.2 Client Connections

**Definition.** Client connections are the network sessions between users, applications or tools and data stores.

**Purpose.** They carry queries and results, including sensitive data, across many networks.

**What it includes.** Database drivers and reporting tools support encrypted connections, but often allow unencrypted fallback. The server should refuse unencrypted connections. Certificates should be verified by clients, not only accepted. Old protocol versions and weak ciphers are disabled according to the enterprise’s cryptographic profile. Connection strings in configuration should not disable verification.

**Why it is needed.** Many drivers default to “encrypt if available, but do not verify”. An attacker in the middle presents its own certificate and reads every result. Enforcement on the server and verification on the client close this gap.

<a id="sec_17_2_3"></a>

### 17.2.3 Cluster and Replication Traffic

**Definition.** Cluster and replication traffic is data exchanged between nodes of a distributed database, engine or streaming platform, and between replicas.

**Purpose.** It often carries whole tables or logs, so interception exposes everything.

**What it includes.** Distributed engines shuffle data between nodes during joins and aggregations. Databases send logs to replicas. Streaming platforms replicate partitions between brokers. Each needs encryption and authentication between nodes, which products often disable by default for performance. Replication between regions crosses networks the enterprise does not own. Cost of encryption is usually small on current hardware.

<a id="tbl-17-2"></a>



Table 17.2: Encryption of cluster and replication traffic

| Path | Typical default | Required setting |
|:---|:---|:---|
| Client to database | Optional encryption | Required, with certificate verification |
| Engine node to node | Often clear | Encrypted, authenticated |
| Database to replica | Varies by product | Encrypted replication channel |
| Broker to broker | Often clear inside the cluster | Encrypted, mutual authentication |
| Engine to object storage | Encrypted interface | Private endpoints, no public path |



**Why it is needed.** Inter-node traffic is invisible to most reviews. A database with encrypted client connections and clear replication still sends every change in clear across the network.

<a id="sec_17_2_4"></a>

### 17.2.4 Private Connectivity

**Definition.** Private connectivity keeps traffic between platforms and data services on private network paths instead of the public internet.

**Purpose.** It reduces exposure and supports rules that block data from reaching unknown destinations.

**What it includes.** Private endpoints give storage and database services addresses inside the enterprise’s network. Peered networks connect regions and accounts privately. Service perimeters around data services block copies to accounts outside the organization, even with valid credentials. Private paths complement encryption; they do not replace it.

**Why it is needed.** Encrypted traffic over public endpoints still exposes services to scanning and to misconfigured access from anywhere. Private paths remove the public door. Perimeters stop an attacker who holds a valid key from copying data to their own account.

<a id="sec_17_2_5"></a>

### 17.2.5 Certificates for Data Services

**Definition.** Certificates for data services are the digital certificates that prove the identity of databases, engines and brokers in encrypted connections.

**Purpose.** They make authentication between services possible and must be managed through their lifecycle.

**What it includes.** Each data service needs certificates issued by a trusted authority, usually an internal certificate authority. Lifetimes are shortening, so renewal must be automated. Expired certificates stop replication and client connections, often at night. Inventory of certificates per service, with expiry monitoring, prevents outages. Workload identity systems can issue short-lived certificates automatically.

<a id="tbl-17-3"></a>



Table 17.3: Market examples of certificate and secrets automation (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Certificate automation | <span data-product="cert-manager">cert-manager</span>, <span data-product="step-ca">step-ca</span> | <span data-product="aws-private-ca">AWS Private Certificate Authority</span>, <span data-product="azure-key-vault">Azure Key Vault</span> certificates, <span data-product="google-cloud-certificate-authority-service">Google Cloud Certificate Authority Service</span> |
| Secrets and dynamic credentials | <span data-product="hashicorp-vault">HashiCorp Vault</span> (community edition), <span data-product="openbao">OpenBao</span> | <span data-product="aws-secrets-manager">AWS Secrets Manager</span>, Azure Key Vault secrets, Google Cloud <span data-product="google-secret-manager">Secret Manager</span>, HashiCorp Vault Enterprise |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s streaming platform stopped replicating to the second region one Saturday because a broker certificate had expired. Renewal had been manual and calendar-based. All broker and database certificates are now issued by automation with 30-day lifetimes, and expiry within seven days raises an alert.

**Why it is needed.** Encryption that depends on manual renewals turns into outages. Automation keeps certificates valid and makes short lifetimes practical.

> [!WARNING]
>
> ### Common Pitfall
>
> Verification disabled to make it work. A team cannot connect a reporting tool to a database with encryption, so it sets “trust any certificate” and moves on. The connection is encrypted to whoever answers. Fix the certificate chain instead; disabled verification is open traffic in disguise.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how data services obtain certificates.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual issuance with calendar reminders | Very few services | Cheap; outages at expiry |
> | Automated issuance from an internal authority | Most estates | Reliable renewal; authority must be protected |
> | Short-lived workload certificates from the platform | Container platforms, service mesh | Minimal exposure; depends on platform identity |

<a id="sec-customer-managed-keys-hsms"></a>

## 17.3 Customer-Managed Keys and Hardware Security Modules

Who controls the keys decides who can really read the data. This section describes key hierarchies, customer-managed keys, hardware security modules and the trade-offs between control and availability (<a href="#fig-17-3">Figure 17.3</a>).



<a id="fig-17-3"></a>

![A key hierarchy wraps many data keys under few protected root keys](../../assets/diagrams/rendered/ch17-hierarchy.png)

*Figure 17.3: A key hierarchy wraps many data keys under few protected root keys*



<a id="sec_17_3_1"></a>

### 17.3.1 Key Hierarchy

**Definition.** A key hierarchy arranges keys in levels, where keys at each level encrypt the keys below, down to the data keys.

**Purpose.** It lets few well-protected keys control many data keys and makes rotation and revocation cheap.

**What it includes.** Data keys encrypt data and are stored next to it, wrapped. Key-encryption keys wrap data keys and live in a key management service. Root keys protect key-encryption keys and live in hardware security modules. This pattern, called envelope encryption, means that rotating a key-encryption key only rewraps data keys, not data. The *Security Architecture Handbook* describes key hierarchies in general ([Section 15.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture)).

**Why it is needed.** Encrypting all data with one key makes rotation impossible and compromise total. Encrypting each item with its own unmanaged key makes recovery impossible. A hierarchy balances control and scale.

<a id="sec_17_3_2"></a>

### 17.3.2 Customer-Managed Keys

**Definition.** Customer-managed keys are keys that the customer creates and controls in a key service. A provider’s data service uses them for the customer’s data.

**Purpose.** They give the customer control over use, rotation and deletion of keys, and a separate audit trail.

**What it includes.** The customer grants the data service permission to use the key. The customer can disable the key. New reads fail within minutes, though services that cache data keys may keep working until restart or cache expiry. Every use is logged in the customer’s key service. Rotation is set by policy. Separation of duties is possible: key administrators are not data administrators. The provider’s service still sees clear data while it processes it.

**Why it is needed.** Regulations and contracts often require that the customer can revoke a provider’s access to data. Customer-managed keys provide that control. They also bring the risk that a key disabled by mistake stops a production service.

<a id="sec_17_3_3"></a>

### 17.3.3 Hardware Security Modules

**Definition.** A hardware security module is a tamper-resistant device that generates, stores and uses keys without exposing them outside its boundary.

**Purpose.** It protects the most important keys against extraction, even by administrators.

**What it includes.** Modules are certified against standards such as the Federal Information Processing Standard 140-3. They hold root keys and keys for restricted classes. Cloud providers offer single-tenant modules and key services backed by modules. Partitions separate keys for different purposes, such as the escrowed keys of a recovery vault. Modules need clustering for availability and backup of their key material under strict ceremony.

<a id="tbl-17-4"></a>



Table 17.4: Options for hardware security modules

| Option | Key location | Control | Operational burden |
|:---|:---|:---|:---|
| Provider key service, software-protected | Provider’s service | Customer policies | Low |
| Provider key service backed by modules | Provider’s modules, shared | Customer policies, certified hardware | Low |
| Single-tenant cloud module | Dedicated module in the cloud | Customer controls module | Medium |
| On-premises modules, external key manager | Customer’s site | Full customer control | High |



**Why it is needed.** Keys in software can be copied by anyone with enough access to the host. Keys in a module cannot leave it. For root keys and recovery keys, this difference decides whether a compromise of the platform also compromises the data.

<a id="sec_17_3_4"></a>

### 17.3.4 External Key Management

**Definition.** External key management keeps keys outside the cloud provider, in the customer’s own system, and makes the provider ask for each use.

**Purpose.** It gives the strongest control over provider access, at the cost of availability and latency.

**What it includes.** The provider’s data service calls the external key manager to unwrap data keys. The customer can refuse calls, for example in response to a legal request in another country. If the external manager is unavailable, the data is unavailable. Designs need redundant key managers, low latency to the provider and clear runbooks. The *Security Architecture Handbook* covers hold-your-own-key models ([Section 14.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-encryption-architecture)).

**Why it is needed.** Some regulators and customers require that a provider cannot be compelled to decrypt data alone. External keys meet that requirement. They make the enterprise’s key manager part of every query path, which few enterprises can run at that level.

<a id="sec_17_3_5"></a>

### 17.3.5 Key Ownership and Separation of Duties

**Definition.** Key ownership assigns each key to an accountable owner; separation of duties keeps key administration apart from data administration.

**Purpose.** Together they ensure that no single person can both reach data and release its keys.

**What it includes.** Key owners decide who may use keys and approve changes. Key administrators create and rotate keys but cannot read data. Data administrators run stores but cannot change key policies. Destruction of keys needs approval from more than one person. Key policies are defined as code and reviewed like other changes.

<a id="tbl-17-5"></a>



Table 17.5: Market examples of key management (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Cloud key services | — | <span data-product="aws-kms">AWS Key Management Service</span>, <span data-product="azure-key-vault">Azure Key Vault</span> and Managed HSM, <span data-product="google-cloud-kms">Google Cloud Key Management Service</span> |
| Single-tenant cloud modules | — | <span data-product="aws-cloudhsm">AWS CloudHSM</span>, <span data-product="azure-cloud-hsm">Azure Cloud HSM</span>, <span data-product="google-cloud-single-tenant-hsm">Google Cloud Single-tenant HSM</span> |
| Hardware security modules | — | <span data-product="entrust-nshield">Entrust nShield</span>, <span data-product="thales-luna">Thales Luna</span>, <span data-product="utimaco">Utimaco</span> |
| Key managers and external key managers | <span data-product="openbao">OpenBao</span> | <span data-product="fortanix-dsm">Fortanix Data Security Manager</span>, <span data-product="hashicorp-vault">HashiCorp Vault</span> Enterprise, <span data-product="thales-ciphertrust-manager">Thales CipherTrust Manager</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s key owners are the four domain data owners and the privacy office for restricted classes. The platform team administers keys but has no rights to read restricted tables. Disabling or destroying a key-encryption key needs two approvals.

**Why it is needed.** When the same team holds keys and data, encryption adds no barrier against that team or its stolen credentials. Separation makes a single compromised account insufficient.

> [!WARNING]
>
> ### Common Pitfall
>
> The key as a forgotten dependency. A team enables customer-managed keys for a database and never records the key in its recovery plan. A cleanup script deletes unused-looking keys. The database becomes unreadable at the next restart. Every key that protects data is part of that data’s recovery.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where keys for confidential data live.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider-managed keys | Internal data, low regulatory demand | No effort; no customer control |
> | Customer-managed keys in the provider’s key service | Most confidential data | Control and audit; deletion risk managed by policy |
> | External key manager under customer control | Regulatory need to deny provider access | Strongest control; availability and latency risks |

<a id="sec-encryption-in-use-confidential-computing"></a>

## 17.4 Encryption in Use and Confidential Computing

Data at rest and in transit can be encrypted; data being processed traditionally cannot. This section describes techniques that protect data while it is used: confidential computing and computation on encrypted data (<a href="#fig-17-4">Figure 17.4</a>).



<a id="fig-17-4"></a>

![Encryption in use protects data during processing](../../assets/diagrams/rendered/ch17-inuse.png)

*Figure 17.4: Encryption in use protects data during processing*



<a id="sec_17_4_1"></a>

### 17.4.1 Encryption in Use

**Definition.** Encryption in use protects data while it is being processed, so that the host’s operators and software cannot read it.

**Purpose.** It closes the last gap, where data is clear in memory during computation.

**What it includes.** Two families exist. Confidential computing runs code in hardware-protected environments with encrypted memory. Cryptographic techniques compute on encrypted data: homomorphic encryption, secure multi-party computation and related methods. Confidential computing is practical for many workloads today. Cryptographic methods remain slow and are used for narrow cases.

**Why it is needed.** Some data cannot be processed in a public cloud under normal conditions because of law, contract or risk. Encryption in use can make such processing acceptable. It also protects against compromised hosts and hypervisors.

<a id="sec_17_4_2"></a>

### 17.4.2 Trusted Execution Environments

**Definition.** A trusted execution environment is a hardware-isolated area of a processor in which code and data are protected from the rest of the system.

**Purpose.** It lets sensitive processing run on infrastructure the data owner does not fully trust.

**What it includes.** Processor features create enclaves or confidential virtual machines with encrypted memory. The operating system, hypervisor and cloud operators cannot read memory inside them. Confidential virtual machines run whole workloads without code changes. Enclaves protect small pieces of code and need adaptation. Graphics processors with confidential modes extend protection to AI workloads.

**Why it is needed.** A host administrator or a compromised hypervisor can read memory of a normal virtual machine. Inside a trusted environment, they see only ciphertext. For workloads such as clean rooms, this changes who must be trusted.

<a id="sec_17_4_3"></a>

### 17.4.3 Attestation and Key Release

**Definition.** Attestation is the proof, signed by hardware, that a trusted environment runs expected code on genuine hardware; key release gives keys only after successful attestation.

**Purpose.** They tie access to data to the integrity of the code that processes it.

**What it includes.** The environment produces an attestation report with measurements of its code and configuration. An attestation service verifies the report. The key service releases the data key only if the measurements match a policy. If someone changes the code, the measurements change and the key stays locked. This links key management, described in <a href="#sec-customer-managed-keys-hsms">Section 17.3</a>, with the processing environment.

<a id="tbl-17-6"></a>



Table 17.6: Steps of attestation and key release

| Step | What happens | Failure if skipped |
|:---|:---|:---|
| Measure | Hardware measures code and configuration | No evidence of what runs |
| Attest | Signed report sent to verifier | Fake environment can request keys |
| Verify | Report checked against policy | Changed code accepted |
| Release | Key service gives key to environment | Keys exposed to untrusted code |



**Why it is needed.** Encrypted memory alone does not prove that the right code runs inside. Without attestation, an attacker could run modified code in a genuine environment. Key release on attestation makes the protection end to end.

<a id="sec_17_4_4"></a>

### 17.4.4 Computing on Encrypted Data

**Definition.** Computing on encrypted data uses cryptographic methods that allow calculations on ciphertext without decrypting it.

**Purpose.** It allows processing by parties that must never see the data, even in principle.

**What it includes.** Homomorphic encryption allows additions and multiplications on ciphertext, with a large cost in time and size. Secure multi-party computation lets several parties compute a joint result without revealing inputs to each other. Private set intersection lets two parties find common customers without exchanging lists. These methods suit narrow tasks with high privacy needs, such as matching customer lists with a partner.

**Why it is needed.** Some collaborations fail because no party may see the other’s data. Cryptographic methods allow the joint result anyway. Their cost limits them to small, valuable computations.

<a id="sec_17_4_5"></a>

### 17.4.5 Use Cases and Limits

**Definition.** The use cases and limits of encryption in use describe where it adds value and where its cost, complexity or residual risk outweigh it.

**Purpose.** They help decide whether to adopt it for a workload.

**What it includes.** Typical uses include clean rooms with partners and processing of restricted classes in a public cloud. Others are AI inference on sensitive data and key management services themselves. Limits include performance overhead, limited product support, side-channel attacks and the complexity of attestation. Encryption in use does not stop authorized code from leaking data through its outputs.

<a id="tbl-17-7"></a>



Table 17.7: Market examples of confidential computing and encryption in use (December 2026)

| Kind | Open source | Managed or commercial |
|:---|:---|:---|
| Confidential virtual machines and containers | <span data-product="confidential-containers">Confidential Containers</span>, <span data-product="gramine">Gramine</span>, <span data-product="open-enclave-sdk">Open Enclave SDK</span> | <span data-product="amazon-ec2">Amazon EC2</span> with AMD SEV-SNP, <span data-product="aws-nitro-enclaves">AWS Nitro Enclaves</span>, <span data-product="azure-confidential-computing">Azure confidential computing</span>, <span data-product="google-cloud-confidential-vms">Google Cloud Confidential VMs</span> |
| Attestation services | <span data-product="veraison">Veraison</span> | <span data-product="azure-attestation">Azure Attestation</span>, <span data-product="google-cloud-attestation">Google Cloud Attestation</span>, <span data-product="intel-trust-authority">Intel Trust Authority</span> |
| Homomorphic encryption and multi-party computation libraries | <span data-product="microsoft-seal">Microsoft SEAL</span>, <span data-product="openfhe">OpenFHE</span> | Commercial privacy-enhancing computation platforms |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer evaluated confidential computing for its supplier clean room in the second year. The clean room service already offered confidential virtual machines with attestation. The privacy office accepted the design for joint promotion analyses, because neither party’s operators could read the other’s data.

**Why it is needed.** Adopted without a clear threat, encryption in use adds cost and complexity for no benefit. Adopted for a defined case, it enables processing that would otherwise be forbidden.

> [!WARNING]
>
> ### Common Pitfall
>
> Confidential computing as a privacy guarantee. A team runs an analysis in a trusted environment and claims that no personal data can leak. The code writes detailed results to an unprotected table. Encryption in use protects processing, not outputs. Outputs still need aggregation, review and access control.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to process a restricted data set with an external party.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Share data under contract and audit | Trusted partner, low sensitivity | Simple; relies on the partner’s controls |
> | Clean room with confidential computing and attestation | Sensitive data, joint analysis | Strong technical protection; service dependency |
> | Cryptographic computation, such as private set intersection | Narrow task, very high sensitivity | Strongest; slow and specialized |

<a id="sec-crypto-shredding-key-rotation"></a>

## 17.5 Crypto-Shredding and Key Rotation

Keys have a lifecycle. They are rotated to limit exposure, escrowed to allow recovery and destroyed to make data unreadable for good. This section covers rotation, escrow and the use of key destruction as a deletion method (<a href="#fig-17-5">Figure 17.5</a>).



<a id="fig-17-5"></a>

![Destroying a key makes all data encrypted with it unreadable](../../assets/diagrams/rendered/ch17-shred.png)

*Figure 17.5: Destroying a key makes all data encrypted with it unreadable*



<a id="sec_17_5_1"></a>

### 17.5.1 Key Rotation

**Definition.** Key rotation replaces a key with a new version on a schedule or after an event, so that new data uses the new key.

**Purpose.** It limits the amount of data exposed by one key and the time an exposed key remains useful.

**What it includes.** In envelope encryption, rotating a key-encryption key creates a new version. New data keys are wrapped with it. Existing data keys can be rewrapped without touching data. Rotating data keys means re-encrypting data and is done rarely or when a key is suspected compromised. Cryptoperiods come from policy, informed by guidance such as that of the National Institute of Standards and Technology on key management. Rotation must cover every copy: replicas, caches and services that hold keys in memory.

**Why it is needed.** A key used for ten years protects ten years of data with one secret. If it leaks, all of it is exposed. Rotation shortens that window and practices the mechanisms that an emergency rotation needs.

<a id="sec_17_5_2"></a>

### 17.5.2 Key Escrow and Recovery

**Definition.** Key escrow keeps protected copies of keys that are needed to recover data; key recovery is the tested procedure for using them.

**Purpose.** They ensure that data can be decrypted after the loss of the primary key service.

**What it includes.** Keys that protect backups, vault copies and critical stores are copied to a separate, protected location. Keys generated inside a cloud key service usually cannot be exported. Escrowed keys are therefore generated in the enterprise’s own hardware modules and imported into each regional key service, while the originals stay escrowed. Where a key must be born in the service, provider replica keys or an external key manager take the role of escrow. Recovery vaults hold escrowed keys in a dedicated partition of a hardware module, as the *Security Architecture Handbook* describes for the retailer ([Section 21.6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example)). Escrow covers every region and every key version still protecting data. Recovery is tested with real restores, because an untested escrow may hold the wrong versions. <a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a> describes the restores themselves.

**Why it is needed.** In the retailer’s first recovery exercise, the order database’s key had not been escrowed. Recovery was blocked for about nine hours. A backup without its key is not a backup. Escrow and its test belong to recovery design.

<a id="sec_17_5_3"></a>

### 17.5.3 Crypto-Shredding

**Definition.** Crypto-shredding deletes data by destroying the keys that encrypt it, leaving only unreadable ciphertext.

**Purpose.** It deletes data in places where removing records is impractical, such as backups, replicas and immutable stores.

**What it includes.** Data is encrypted with keys whose scope matches what must be deleted together: a data set, a tenant, a backup generation, sometimes a person. When the retention period ends or erasure is requested, the key is destroyed. All copies encrypted with it become unreadable at once. The design depends on key scope. One key per person allows individual erasure but creates millions of keys to manage. One key per data set allows only collective deletion.

<a id="tbl-17-8"></a>



Table 17.8: Key scopes for crypto-shredding

| Key scope | Deletes | Number of keys | Fits |
|:---|:---|:---|:---|
| Per backup generation | One backup set at the end of retention | Tens to hundreds | Backups, vault copies |
| Per data set or table | A whole data set at end of life | Thousands | Retiring stores, end of retention |
| Per tenant or partner | One tenant’s data | Hundreds to thousands | Multi-tenant platforms |
| Per person | One person’s records | Millions | Rarely justified; very high key management load |



**Why it is needed.** Personal data in immutable backups cannot be removed record by record. Waiting for backup retention to expire is often acceptable, as the *Data Governance Handbook*, [Chapter 16 (Retention Schedules and Legal Hold)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold) discusses. When it is not, crypto-shredding gives a defensible deletion that reaches every copy. Incremental and deduplicated backups share blocks across generations. A generation key can then be destroyed only when the whole chain that depends on it expires.

<a id="sec_17_5_4"></a>

### 17.5.4 Destruction and Evidence

**Definition.** Key destruction is the irreversible removal of key material; evidence of destruction is the record that proves it happened as approved.

**Purpose.** Destruction makes deletion final; evidence makes it demonstrable to auditors and data subjects.

**What it includes.** Key services schedule destruction after a waiting period, which allows recovery from mistakes. Destruction requires approvals under separation of duties. Escrowed copies must be destroyed too, or the shredding is incomplete. The key service’s logs and destruction certificates serve as evidence. Media sanitization records complement them for physical devices.

**Why it is needed.** A key destroyed in one service and kept in escrow is not destroyed. A destruction without records cannot prove that data was deleted. Both gaps weaken the legal value of crypto-shredding.

<a id="sec_17_5_5"></a>

### 17.5.5 Crypto-Agility and Post-Quantum Migration

**Definition.** Crypto-agility is the ability to change algorithms, key sizes and libraries in data systems without redesigning them.

**Purpose.** It prepares data that must stay confidential for many years for the move to post-quantum cryptography.

**What it includes.** An inventory lists where each algorithm is used: connections, key wrapping, backups, signatures and tokens. Traffic recorded today could be decrypted later by an attacker with a future quantum computer, if its key exchange used RSA or elliptic curves. Keys wrapped or transferred with RSA or elliptic curves share that risk. Data encrypted at rest with 256-bit symmetric keys is considered adequate. Key exchange moves to ML-KEM (<span data-source="fips-203">FIPS 203</span>), often in hybrid form in TLS 1.3. Signatures move to ML-DSA (<span data-source="fips-204">FIPS 204</span>) and SLH-DSA (<span data-source="fips-205">FIPS 205</span>). <span data-source="nist-ir-8547">NIST IR 8547</span>, finalized in 2026, deprecates quantum-vulnerable algorithms at 112-bit security strength, such as RSA-2048, after 2030, and disallows quantum-vulnerable algorithms after 2035. Validated modules matter for procurement: FIPS 140-2 certificates moved to the historical list in September 2026.

**Why it is needed.** Algorithms are often fixed deep in drivers, backup tools and file formats. An inventory and libraries that allow configuration turn a future migration into a change of settings. Most exposed are long-lived data sent over the network today and keys wrapped with RSA, such as keys imported into a provider’s key service.

<a id="sec_17_5_6"></a>

### 17.5.6 Designing the Key Lifecycle

**Definition.** Designing the key lifecycle means deciding, for each key, its scope, owner, rotation, escrow, recovery test and destruction rule.

**Purpose.** It turns keys from configuration details into managed assets of the data architecture.

**What it includes.** A key inventory lists every key that protects data, with its scope, protected stores, regions, versions, owner and escrow location. Rotation and destruction follow policy per class. Every new store or replica adds rows to the inventory before it goes live. Recovery tests check that escrowed keys open real backups in every region. Article 21(2)(h) of the <span data-source="eu-directive-2022-2555">NIS2 Directive</span> asks in-scope entities for policies and procedures on cryptography and, where appropriate, encryption. Article 32(1)(a) of the <span data-source="eu-regulation-2016-679">GDPR</span> names encryption and pseudonymisation as security measures. The *Data Governance Handbook*, [Chapter 12 (Protection and Encryption Policy)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy) sets that policy; the inventory shows it is applied.

<a id="tbl-17-9"></a>



Table 17.9: Fields of a key lifecycle record

| Field | Example | Why it matters |
|:---|:---|:---|
| Scope | Customer domain, class confidential | What is lost if the key is lost or shredded |
| Protected stores | Lakehouse tables, backups, second-region replica | Where the key is needed for recovery |
| Rotation | Annual rewrap of data keys | Exposure window |
| Escrow | Recovery vault partition, both regions | Recovery after loss of key service |
| Destruction | Per backup generation at 35 days | Deletion evidence |



**Example.** The retailer’s key inventory started from the key services’ own lists. It added protected stores from the catalog and backup topologies from <a href="ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery">Chapter 18</a>. About one key in eight had no recorded protected store when the inventory began; owners traced or retired them within two months.

**Why it is needed.** Keys created ad hoc by teams and services multiply. Without an inventory, nobody knows which keys can be destroyed safely and which are needed for a restore. Both mistakes are costly: one exposes data, the other loses it.

> [!WARNING]
>
> ### Common Pitfall
>
> Crypto-shredding with keys in escrow. A team destroys a data set’s key to complete an erasure and reports the data deleted. A copy of the key remains in the escrow partition of the recovery vault. The data is still recoverable. Destruction must cover every copy of the key.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the key scope for deletion by crypto-shredding.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Per backup generation and data set | Deletion at end of retention, collective | Few keys; individual erasure waits for expiry |
> | Per tenant or partner | Multi-tenant platform, contracts end per tenant | Clean tenant exit; more keys |
> | Per person for selected data | Strong individual erasure need, small population | Immediate erasure; heavy key management |

<a id="sec-keys-for-the-lakehouse"></a>

## 17.6 Worked Example — Keys for the Lakehouse

**Context and constraints.** With its new event streams loaded, the retailer’s lakehouse held about 0.9 petabytes. It had about 2,400 tables across four domains and two cloud regions. Storage service encryption with provider-managed keys was on by default. Governance now required customer-managed keys for confidential data and keys in hardware modules for restricted classes. It also asked that deleted data be unreadable in daily backups within their retention of 35 days. The recovery vault of the *Security Architecture Handbook* already held escrowed keys for critical stores ([Section 21.6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example)). The design had to be in place within four months.

**Alternatives considered.** The architects compared three key designs.

<a id="tbl-17-10"></a>



Table 17.10: Options considered for the lakehouse keys

| Option | Control | Keys to manage | Verdict |
|:---|:---|:---|:---|
| One customer-managed key for the whole lakehouse | Low granularity | 1 | Rejected: one key exposes or loses everything |
| Keys per domain and class, data keys per table and backup generation | Matches ownership and classes | About 30 key-encryption keys | Chosen |
| Keys per customer for crypto-shredding | Individual erasure in all copies | About 7.2 million | Rejected: key management load too high |



**Decision.** Each domain and class received a customer-managed key-encryption key in the cloud key service. Restricted classes used a key ring backed by hardware modules. Each table had its own data keys, wrapped by its domain key. The *Data Engineering Handbook*, [Chapter 17 (Encryption and Secrets in Data Code)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code), describes this. Backup generations had their own keys, destroyed at the end of their 35-day retention. Domain data owners owned keys; the platform team administered them without rights to read restricted data. Individual erasure removed rows from tables, with snapshot expiry, and relied on backup key destruction for copies.

**Outcome.** The lakehouse ran with about 30 key-encryption keys in two regions. Annual rotation rewrapped about 2,400 table keys in about three hours, including rewriting table metadata and validation reads of every table.

<a id="tbl-17-11"></a>



Table 17.11: Lakehouse keys before and after the change

| Measure | Before | After |
|:---|:---|:---|
| Key control | Provider-managed | Customer-managed, per domain and class |
| Restricted classes in hardware modules | No | Yes |
| Keys with a recorded owner | — | All |
| Deleted data unreadable in backups | Not guaranteed | 35 days in daily backups; one year in monthly vault copies, by key destruction |
| Escrowed lakehouse keys | Some | All, both regions, after the test below |





<a id="fig-17-6"></a>

![Domain keys wrap table and backup keys; a regional key outside escrow failed the restore test. Dashed arrows: the failure path](../../assets/diagrams/rendered/ch17-worked.png)

*Figure 17.6: Domain keys wrap table and backup keys; a regional key outside escrow failed the restore test. Dashed arrows: the failure path*



**Costs and measures.** The design and migration took about three months with two platform engineers and one security architect. Key service costs were small compared with storage. Compaction re-encrypted most active files under the new keys. A one-off rewrite covered the remaining cold files, about a fifth of the data. The key inventory listed every key with its stores, regions and escrow location (<a href="#fig-17-6">Figure 17.6</a>).

**Failure scenario.** Six weeks after go-live, the quarterly restore test restored a Finance table from the second region into the recovery vault’s clean environment. The restore failed: the table’s data keys could not be unwrapped. The second region’s replica used a regional Finance key, created inside the regional key service when replication was set up. It had a different identifier and no imported, escrowed original. The escrow procedure listed keys from the primary region only, so the regional key was not in the vault.

Nothing had been lost; the primary region was healthy. In a regional disaster, though, the Finance tables in the second region would have been readable only while the regional key service lived. Once the vault was needed, they would have been locked. The team replaced the regional key with one generated in the retailer’s hardware module, imported into both regions and escrowed, and re-wrapped the table keys. The escrow job now reconciles the key inventories of both regions against the escrowed originals, not against a list. The restore test now picks a table from each region at random. The review linked the finding to the retailer’s first vault exercise, blocked by a missing key: the lesson had been learned for one database and not for the platform.

> [!NOTE]
>
> ### Review Checklist — Encryption and Key Management for Data
>
> - □ Each encryption layer is chosen for named threats, and authorized paths are protected by access control.
> - □ Client, cluster, replication and storage traffic are encrypted and authenticated.
> - □ Certificates for data services are issued and renewed automatically.
> - □ Keys form a hierarchy, with root and restricted keys in hardware modules.
> - □ Confidential data uses customer-managed keys with owners and separation of duties.
> - □ Every key protecting data is in an inventory with stores, regions, rotation, escrow and destruction rule.
> - □ Escrow covers all regions and versions and is proven by real restores.
> - □ Crypto-shredding destroys every copy of a key, with evidence.
> - □ Encryption in use is adopted only for defined threats, with attestation-based key release.

*Developed as a case:* [Keys for the lakehouse and a Monday of ransomware](https://cesarcastrocuba.github.io/docforge-data-architecture/site/lakehouse-keys-ransomware/index.html).

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- Each encryption layer stops specific readers; none stops an authorized query.
- Internal data paths need encryption and authentication like external ones.
- Envelope encryption lets few protected keys control many data keys and makes rotation cheap.
- Customer-managed keys give control and audit, and the risk of locking out your own data.
- Encryption in use protects processing on untrusted hosts, but not the outputs.
- A backup without its key is not a backup; escrow belongs to recovery design.
- Crypto-shredding deletes all copies at once, if every copy of the key is destroyed.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  Which threats does storage service encryption address, and which does it not (<a href="#sec-encryption-at-rest-layer-by-layer">Section 17.1</a>)?
2.  Why is cluster and replication traffic a common gap in encryption designs (<a href="#sec-encryption-in-transit-data-platforms">Section 17.2</a>)?
3.  How does envelope encryption make key rotation cheap (<a href="#sec-customer-managed-keys-hsms">Section 17.3</a>)?
4.  What does attestation add to encrypted memory in confidential computing (<a href="#sec-encryption-in-use-confidential-computing">Section 17.4</a>)?
5.  Why was the regional key missing from escrow, and how was the escrow job changed (<a href="#sec-keys-for-the-lakehouse">Section 17.6</a>)?

<a id="sec_17_8"></a>

## 17.8 Further Reading

<!-- library:further-reading ch17 -->

- Barker, E. *NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management: Part 1 – General*. NIST, May 2020.
- National Institute of Standards and Technology. *Guidelines for Media Sanitization*. NIST Special Publication 800-88 Revision 2, 2025.
- National Institute of Standards and Technology. *Transition to Post-Quantum Cryptography Standards*. NIST IR 8547, 2026.
- National Institute of Standards and Technology. *Security Requirements for Cryptographic Modules*. FIPS 140-3, 2019.
- National Institute of Standards and Technology. *Module-Lattice-Based Key-Encapsulation Mechanism Standard*. FIPS 203, 2024.
- OASIS. *Key Management Interoperability Protocol Specification*, version 2.1, 2020.
- Rescorla, E. *The Transport Layer Security (TLS) Protocol Version 1.3*. RFC 8446. IETF, 2018.
- Gentry, C. “Fully Homomorphic Encryption Using Ideal Lattices”. *Proceedings of the ACM Symposium on Theory of Computing*, 2009.

<!-- /library -->

---

← [16. Data Security Architecture](ch16-data-security-architecture.md) · [Contents](../../README.md) · [18. Backup, Restore and Disaster Recovery](ch18-backup-restore-disaster-recovery.md) →
