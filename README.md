# Awesome-Transactional-Cloud-Database-OLTP

# Top Transactional Cloud Database (OLTP) Tools Ecosystem

**Curated List of SaaS/Managed Platforms & Open-Source GitHub Projects**  
*Focused on Cloud-Native OLTP, Distributed SQL, NewSQL, ACID Transactions, Horizontal Sharding & High Availability*  
**Last updated: December 2026**

This repository tracks notable **SaaS/managed platforms** and **open-source projects** for **Transactional Cloud Databases (OLTP)**. These systems power high-concurrency transactional workloads, financial ledgers, and SaaS applications with strong ACID guarantees, horizontal scalability, automated failover, and cloud-native Kubernetes orchestration.

**Examples** include Oracle Autonomous Transaction Processing, Amazon Aurora, Google Cloud Spanner, CockroachDB, Azure SQL Database, TiDB Cloud, YugabyteDB, PlanetScale, SingleStore, and IBM Db2 on Cloud (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for distributed SQL databases, cloud-native PostgreSQL/MySQL operators, horizontal sharding middleware, serverless Postgres engines, and transactional key-value/document backends — ideal for database architects, SREs, and backend engineers building resilient, scalable OLTP infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Autonomous Transaction Processing (ATP)](https://oracle.com)**  
  Self-driving, self-securing cloud OLTP database service delivering automated tuning, scaling, patching, and multi-model transactional workloads.

- **[Amazon Aurora](https://amazon.com)**  
  MySQL- and PostgreSQL-compatible cloud-native relational database engineered for high throughput, distributed storage replication, and serverless auto-scaling.

- **[Google Cloud Spanner](https://google.com)**  
  Fully managed, globally distributed relational database combining unlimited horizontal scale with strongly consistent ACID transactions and 99.999% availability.

- **[CockroachDB Cloud](https://cockroachlabs.com)**  
  Cloud-native distributed SQL database offering multi-region survival goals, serializable ACID transactions, and PostgreSQL wire compatibility.

- **[Azure SQL Database](https://microsoft.com)**  
  Intelligent, fully managed cloud relational database service built on SQL Server with serverless compute, hyperscale storage, and AI-assisted performance tuning.

- **[TiDB Cloud](https://pingcap.com)**  
  Managed distributed SQL database providing MySQL compatibility, horizontal elasticity, and hybrid transactional/analytical processing (HTAP).

- **[YugabyteDB Managed](https://yugabyte.com)**  
  Distributed PostgreSQL-compatible cloud database built for multi-region OLTP applications requiring ultra-low latency and high resilience.

- **[PlanetScale](https://planetscale.com)**  
  Serverless MySQL-compatible database platform powered by Vitess featuring non-blocking schema changes, database branching, and horizontal sharding.

- **[SingleStore Helios](https://singlestore.com)**  
  Unified cloud database platform engineered for real-time transactional and analytical workloads with ultra-fast ingest and low-latency SQL.

- **[IBM Db2 on Cloud](https://ibm.com)**  
  Fully managed enterprise cloud SQL database delivering high availability, independent compute/storage scaling, and native AI/vector capabilities.


## Open-Source GitHub Projects

- **[PostgreSQL](https://github.com)**  
  The world's most advanced open-source relational database, renowned for rock-solid ACID compliance, MVCC concurrency, extensibility, and rich transactional features.

- **[CockroachDB](https://github.com)**  
  Cloud-native, open-source distributed SQL database built for survivable, multi-region OLTP workloads with PostgreSQL compatibility and Raft consensus.

- **[TiDB](https://github.com)**  
  Open-source, MySQL-compatible distributed SQL database separating stateless SQL compute from TiKV transactional storage for elastic OLTP scaling.

- **[YugabyteDB](https://github.com)**  
  Open-source, high-performance distributed SQL database reusing the PostgreSQL query layer atop a Raft-replicated, RocksDB-based transactional storage engine.

- **[Vitess](https://github.com)**  
  CNCF graduated database clustering system for horizontal sharding of MySQL/MariaDB, powering massive cloud-native OLTP deployments at scale.

- **[Citus](https://github.com)**  
  Open-source PostgreSQL extension that transforms Postgres into a distributed database via horizontal sharding, distributed transactions, and parallel query execution.

- **[CloudNativePG](https://github.com)**  
  CNCF Kubernetes operator managing the full lifecycle of highly available PostgreSQL OLTP clusters with automated failover, backups, and rolling updates.

- **[Patroni](https://github.com)**  
  Industry-standard open-source template for high-availability PostgreSQL clusters using distributed consensus stores (etcd, Consul, Kubernetes) for automatic failover.

- **[Neon](https://github.com)**  
  Open-source serverless PostgreSQL architecture separating compute and storage with copy-on-write branching, scale-to-zero, and instant point-in-time recovery.

- **[OrioleDB](https://github.com)**  
  Modern open-source storage engine extension for PostgreSQL eliminating transaction ID wraparound and bloat while optimizing for cloud object storage and SSDs.

- **[MariaDB Server (with Galera Cluster)](https://github.com)**  
  Open-source relational database offering synchronous multi-master replication (Galera), pluggable transactional engines, and enterprise SQL compatibility.

- **[Percona XtraDB Cluster](https://github.com)**  
  Open-source, high-availability clustering solution for MySQL based on Percona Server and Galera with virtually synchronous transactional replication.

- **[rqlite](https://github.com)**  
  Lightweight, open-source distributed relational database built on SQLite and Raft consensus for fault-tolerant, zero-dependency transactional clusters.

- **[dqlite](https://github.com)**  
  Fast, embedded, persistent SQLite engine with Raft consensus developed by Canonical for high-availability edge and cloud-native microservices.

- **[SpacetimeDB](https://github.com)**  
  Open-source relational database and server runtime combining in-memory speed with write-ahead-log durability for ultra-low-latency transactional state.

- **[SurrealDB](https://github.com)**  
  Open-source multi-model cloud database supporting ACID transactions across relational, document, and graph data models with real-time queries.

- **[TiKV](https://github.com)**  
  CNCF graduated distributed transactional key-value database written in Rust providing multi-Raft replication and ACID transactions for cloud-native systems.

- **[FoundationDB](https://github.com)**  
  Open-source, distributed, multi-key ACID transactional key-value store designed for extreme reliability and strict serializability at cloud scale.

- **[PgBouncer](https://github.com)**  
  Lightweight, high-performance connection pooler for PostgreSQL essential for handling tens of thousands of concurrent cloud OLTP connections.

- **[ProxySQL](https://github.com)**  
  High-performance, protocol-aware open-source SQL proxy for MySQL/MariaDB offering connection pooling, read/write splitting, and transparent failover.

### Additional Strong Open-Source Options

- **[PgCat](https://github.com)** for a next-generation Rust-based PostgreSQL pooler and proxy supporting sharding, load balancing, and failover.
- **[Odyssey](https://github.com)** for a scalable, multi-threaded PostgreSQL connection pooler and request router built for high-throughput OLTP.
- **[KubeBlocks](https://github.com)** for an open-source Kubernetes database operator managing PostgreSQL, MySQL, Redis, and distributed OLTP clusters uniformly.
- **[StackGres](https://github.com)** for a full-stack PostgreSQL distribution on Kubernetes integrating Patroni, Envoy, PgBouncer, and automated backups.
- **[FerretDB](https://github.com)** for an open-source MongoDB-compatible document database proxy backed by transactional PostgreSQL.

**Frameworks for building custom systems**: Combine **PostgreSQL + Citus** or **CockroachDB / YugabyteDB** (distributed ACID SQL), **CloudNativePG** (Kubernetes lifecycle & HA), **PgBouncer / PgCat** (connection pooling), and **Prometheus + Grafana** (OLTP latency & lock monitoring) for a complete open-source Transactional Cloud Database platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Transactional OLTP databases store critical financial, operational, and customer PII records; deployments must comply with GDPR, PCI-DSS, HIPAA, SOC 2, and regional data residency laws.
