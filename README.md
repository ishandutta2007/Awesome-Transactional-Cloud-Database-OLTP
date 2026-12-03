![Awesome Transactional Cloud Database (OLTP)](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Transactional-Cloud-Database-OLTP

## ⚡ Top Transactional Cloud Database (OLTP) Tools Ecosystem



**Curated List of SaaS/Managed Platforms & Open-Source GitHub Projects**  

*Focused on Cloud-Native OLTP, Distributed SQL, NewSQL, ACID Transactions, Horizontal Sharding & High Availability*  

**Last updated: December 2026**



This repository tracks notable **SaaS/managed platforms** and **open-source projects** for **Transactional Cloud Databases (OLTP)**. These systems power high-concurrency transactional workloads, financial ledgers, and SaaS applications with strong ACID guarantees, horizontal scalability, automated failover, and cloud-native Kubernetes orchestration.



**Examples** include Oracle Autonomous Transaction Processing, Amazon Aurora, Google Cloud Spanner, CockroachDB, Azure SQL Database, TiDB Cloud, YugabyteDB, PlanetScale, SingleStore, and IBM Db2 on Cloud (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for distributed SQL databases, cloud-native PostgreSQL/MySQL operators, horizontal sharding middleware, serverless Postgres engines, and transactional key-value/document backends — ideal for database architects, SREs, and backend engineers building resilient, scalable OLTP infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Cloud Database & DBaaS market (dominated by relational OLTP workloads at ~58–60% share) is valued at **$27.1B–$29.5B in 2026**, growing at ~15–17% CAGR. The sector is **heavily concentrated** at the top hyperscaler layer (AWS, Microsoft, Google, Oracle, IBM control >80% of managed DBaaS spend), while remaining **moderately fragmented** in the developer and distributed SQL tier where specialized platforms compete on serverless scaling and multi-region resilience.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Aurora](https://amazon.com)** | MySQL- and PostgreSQL-compatible cloud-native relational database engineered for high throughput, distributed storage replication, and serverless auto-scaling. | **$0.12/ACU-hour** (Serverless v2 Standard, min 0.5 ACU) | **12-month AWS Free Tier** ($100–$200 promotional credits for new accounts; Aurora DSQL offers 100,000 DPUs & 1 GB/month free) | **~$638B** annual revenue (Amazon) |
| **[Google Cloud Spanner](https://google.com)** | Fully managed, globally distributed relational database combining unlimited horizontal scale with strongly consistent ACID transactions and 99.999% availability. | **$0.09/hour per 100 Processing Units** (~$65/month) | **90-day Free Trial** with **10 GB storage** (plus $300 new-customer GCP credit for 90 days) | **~$350B** annual revenue (Alphabet / Google) |
| **[Azure SQL Database](https://microsoft.com)** | Intelligent, fully managed cloud relational database service built on SQL Server with serverless compute, hyperscale storage, and AI-assisted performance tuning. | **$4.90/month** (Basic DTU tier) or **$0.000145/vCore-second** (Serverless) | **Free forever:** **100,000 vCore-seconds/month**, **32 GB data**, and **32 GB backup** (up to 10 databases per subscription) | **~$245B** annual revenue (Microsoft) |
| **[IBM Db2 on Cloud](https://ibm.com)** | Fully managed enterprise cloud SQL database delivering high availability, independent compute/storage scaling, and native AI/vector capabilities. | **$99/month** (Standard tier, billed hourly) | **Free forever (Lite Plan):** **200 MB storage**, shared vCPUs, 1 schema, and limited connections | **~$62.8B** annual revenue (IBM) |
| **[Oracle Autonomous Transaction Processing (ATP)](https://oracle.com)** | Self-driving, self-securing cloud OLTP database service delivering automated tuning, scaling, patching, and multi-model transactional workloads. | **$0.336/ECPU-hour** (min 2 ECPUs) + **$0.1156/GB-month** storage | **Always Free forever:** Up to **2 instances**, **1 OCPU** and **20 GB storage** each (max 20–30 concurrent sessions) | **~$53B** annual revenue (Oracle) |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | Cloud-native distributed SQL database offering multi-region survival goals, serializable ACID transactions, and PostgreSQL wire compatibility. | **$0.18/hour** (Standard 2-vCPU, ~$203/month) | **Free forever (Basic):** **50M Request Units (RUs)/month** and **10 GiB storage** (plus $400 trial credits for Standard) | **~$5B** valuation (Cockroach Labs) |
| **[TiDB Cloud](https://pingcap.com)** | Managed distributed SQL database providing MySQL compatibility, horizontal elasticity, and hybrid transactional/analytical processing (HTAP). | **$0.098/hour** (Dedicated tier) or pay-as-you-go Starter | **Free forever (Starter):** **50M RUs/month**, **5 GiB OLTP** + **5 GiB OLAP** storage per instance (up to 5 free instances) | **~$3B** valuation (PingCAP) |
| **[YugabyteDB Managed](https://yugabyte.com)** | Distributed PostgreSQL-compatible cloud database built for multi-region OLTP applications requiring ultra-low latency and high resilience. | **$0.25/vCPU-hour** (Dedicated clusters) | **Free forever (Sandbox):** **1 single-node cluster** with **2 vCPUs**, **4 GB RAM**, **10 GB storage**, and 15 connections | **~$1.3B** valuation (Yugabyte) |
| **[PlanetScale](https://planetscale.com)** | Serverless MySQL-compatible database platform powered by Vitess featuring non-blocking schema changes, database branching, and horizontal sharding. | **$5/month** (Postgres PS-5 single node) or **$39/month** (Vitess MySQL) | **No free tier or free trial** (billing starts immediately upon database creation) | **~$1B** valuation (PlanetScale) |
| **[SingleStore Helios](https://singlestore.com)** | Unified cloud database platform engineered for real-time transactional and analytical workloads with ultra-fast ingest and low-latency SQL. | **$0.99/hour** (S-00: 2 vCPU, 16 GB RAM) + **$0.023/GB-month** storage | **Free Shared Tier** (~1 GB compressed storage) + **$500–$600** promotional trial credits for dedicated clusters | **~$500M** buyout valuation / **~$123M ARR** (SingleStore) |





## 🛠️ Open-Source GitHub Projects

- **[TiDB](https://github.com/pingcap/tidb)** [![GitHub_Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Open-source, MySQL-compatible distributed SQL database separating stateless SQL compute from TiKV transactional storage for elastic OLTP scaling.

- **[SurrealDB](https://github.com/surrealdb/surrealdb)** [![GitHub_Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers)  
  Open-source multi-model cloud database supporting ACID transactions across relational, document, and graph data models with real-time queries.

- **[CockroachDB](https://github.com/cockroachdb/cockroach)** [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  Cloud-native, open-source distributed SQL database built for survivable, multi-region OLTP workloads with PostgreSQL compatibility and Raft consensus.

- **[SpacetimeDB](https://github.com/clockworklabs/SpacetimeDB)** [![GitHub_Stars](https://img.shields.io/github/stars/clockworklabs/SpacetimeDB?style=social&color=white)](https://github.com/clockworklabs/SpacetimeDB/stargazers)  
  Open-source relational database and server runtime combining in-memory speed with write-ahead-log durability for ultra-low-latency transactional state.

- **[Dolt](https://github.com/dolthub/dolt)** [![GitHub_Stars](https://img.shields.io/github/stars/dolthub/dolt?style=social&color=white)](https://github.com/dolthub/dolt/stargazers)  
  Open-source, Git-versioned SQL database (MySQL-compatible) enabling branching, merging, diffing, and full ACID transactions.

- **[Neon](https://github.com/neondatabase/neon)** [![GitHub_Stars](https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white)](https://github.com/neondatabase/neon/stargazers)  
  Open-source serverless PostgreSQL architecture separating compute and storage with copy-on-write branching, scale-to-zero, and instant point-in-time recovery.

- **[PostgreSQL](https://github.com/postgres/postgres)** [![GitHub_Stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  The world's most advanced open-source relational database, renowned for rock-solid ACID compliance, MVCC concurrency, extensibility, and rich transactional features.

- **[Vitess](https://github.com/vitessio/vitess)** [![GitHub_Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated database clustering system for horizontal sharding of MySQL/MariaDB, powering massive cloud-native OLTP deployments at scale.

- **[Apache ShardingSphere](https://github.com/apache/shardingsphere)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/shardingsphere?style=social&color=white)](https://github.com/apache/shardingsphere/stargazers)  
  Open-source distributed database ecosystem transforming any database into a distributed SQL system with sharding, read/write splitting, and distributed transactions.

- **[rqlite](https://github.com/rqlite/rqlite)** [![GitHub_Stars](https://img.shields.io/github/stars/rqlite/rqlite?style=social&color=white)](https://github.com/rqlite/rqlite/stargazers)  
  Lightweight, open-source distributed relational database built on SQLite and Raft consensus for fault-tolerant, zero-dependency transactional clusters.

- **[libSQL](https://github.com/tursodatabase/libsql)** [![GitHub_Stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white)](https://github.com/tursodatabase/libsql/stargazers)  
  Open-source, open-contribution fork of SQLite designed for edge and cloud-native OLTP workloads with embedded replicas and HTTP/WebSocket transport.

- **[TiKV](https://github.com/tikv/tikv)** [![GitHub_Stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  CNCF graduated distributed transactional key-value database written in Rust providing multi-Raft replication and ACID transactions for cloud-native systems.

- **[FoundationDB](https://github.com/apple/foundationdb)** [![GitHub_Stars](https://img.shields.io/github/stars/apple/foundationdb?style=social&color=white)](https://github.com/apple/foundationdb/stargazers)  
  Open-source, distributed, multi-key ACID transactional key-value store designed for extreme reliability and strict serializability at cloud scale.

- **[Citus](https://github.com/citusdata/citus)** [![GitHub_Stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers)  
  Open-source PostgreSQL extension that transforms Postgres into a distributed database via horizontal sharding, distributed transactions, and parallel query execution.

- **[MySQL Server](https://github.com/mysql/mysql-server)** [![GitHub_Stars](https://img.shields.io/github/stars/mysql/mysql-server?style=social&color=white)](https://github.com/mysql/mysql-server/stargazers)  
  The world's most popular open-source relational database, featuring InnoDB ACID transactions, row-level locking, and replication for high-volume OLTP.

- **[FerretDB](https://github.com/FerretDB/FerretDB)** [![GitHub_Stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white)](https://github.com/FerretDB/FerretDB/stargazers)  
  Open-source MongoDB-compatible document database proxy backed by transactional PostgreSQL.

- **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** [![GitHub_Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  Open-source, high-performance distributed SQL database reusing the PostgreSQL query layer atop a Raft-replicated, RocksDB-based transactional storage engine.

- **[CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers)  
  CNCF Kubernetes operator managing the full lifecycle of highly available PostgreSQL OLTP clusters with automated failover, backups, and rolling updates.

- **[Patroni](https://github.com/patroni/patroni)** [![GitHub_Stars](https://img.shields.io/github/stars/patroni/patroni?style=social&color=white)](https://github.com/patroni/patroni/stargazers)  
  Industry-standard open-source template for high-availability PostgreSQL clusters using distributed consensus stores (etcd, Consul, Kubernetes) for automatic failover.

- **[MariaDB Server (with Galera Cluster)](https://github.com/MariaDB/server)** [![GitHub_Stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers)  
  Open-source relational database offering synchronous multi-master replication (Galera), pluggable transactional engines, and enterprise SQL compatibility.

- **[ProxySQL](https://github.com/sysown/proxysql)** [![GitHub_Stars](https://img.shields.io/github/stars/sysown/proxysql?style=social&color=white)](https://github.com/sysown/proxysql/stargazers)  
  High-performance, protocol-aware open-source SQL proxy for MySQL/MariaDB offering connection pooling, read/write splitting, and transparent failover.

- **[PgBouncer](https://github.com/pgbouncer/pgbouncer)** [![GitHub_Stars](https://img.shields.io/github/stars/pgbouncer/pgbouncer?style=social&color=white)](https://github.com/pgbouncer/pgbouncer/stargazers)  
  Lightweight, high-performance connection pooler for PostgreSQL essential for handling tens of thousands of concurrent cloud OLTP connections.

- **[dqlite](https://github.com/canonical/dqlite)** [![GitHub_Stars](https://img.shields.io/github/stars/canonical/dqlite?style=social&color=white)](https://github.com/canonical/dqlite/stargazers)  
  Fast, embedded, persistent SQLite engine with Raft consensus developed by Canonical for high-availability edge and cloud-native microservices.

- **[OrioleDB](https://github.com/orioledb/orioledb)** [![GitHub_Stars](https://img.shields.io/github/stars/orioledb/orioledb?style=social&color=white)](https://github.com/orioledb/orioledb/stargazers)  
  Modern open-source storage engine extension for PostgreSQL eliminating transaction ID wraparound and bloat while optimizing for cloud object storage and SSDs.

- **[PgCat](https://github.com/postgresml/pgcat)** [![GitHub_Stars](https://img.shields.io/github/stars/postgresml/pgcat?style=social&color=white)](https://github.com/postgresml/pgcat/stargazers)  
  Next-generation Rust-based PostgreSQL pooler and proxy supporting sharding, load balancing, and failover.

- **[Odyssey](https://github.com/yandex/odyssey)** [![GitHub_Stars](https://img.shields.io/github/stars/yandex/odyssey?style=social&color=white)](https://github.com/yandex/odyssey/stargazers)  
  Scalable, multi-threaded PostgreSQL connection pooler and request router built for high-throughput OLTP.

- **[KubeBlocks](https://github.com/apecloud/kubeblocks)** [![GitHub_Stars](https://img.shields.io/github/stars/apecloud/kubeblocks?style=social&color=white)](https://github.com/apecloud/kubeblocks/stargazers)  
  Open-source Kubernetes database operator managing PostgreSQL, MySQL, Redis, and distributed OLTP clusters uniformly.

- **[StackGres](https://github.com/ongres/stackgres)** [![GitHub_Stars](https://img.shields.io/github/stars/ongres/stackgres?style=social&color=white)](https://github.com/ongres/stackgres/stargazers)  
  Full-stack PostgreSQL distribution on Kubernetes integrating Patroni, Envoy, PgBouncer, and automated backups.

- **[Percona XtraDB Cluster](https://github.com/percona/percona-xtradb-cluster)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-xtradb-cluster?style=social&color=white)](https://github.com/percona/percona-xtradb-cluster/stargazers)  
  Open-source, high-availability clustering solution for MySQL based on Percona Server and Galera with virtually synchronous transactional replication.

**Frameworks for building custom systems**: Combine **PostgreSQL + Citus** or **CockroachDB / YugabyteDB** (distributed ACID SQL), **CloudNativePG** (Kubernetes lifecycle & HA), **PgBouncer / PgCat** (connection pooling), and **Prometheus + Grafana** (OLTP latency & lock monitoring) for a complete open-source Transactional Cloud Database platform.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Transactional-Cloud-Database-OLTP&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Transactional-Cloud-Database-OLTP&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Transactional-Cloud-Database-OLTP**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** it to customize or contribute
- 📢 **Sharing** it with your network

You can also support my work by buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)** ☕.

## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Transactional OLTP databases store critical financial, operational, and customer PII records; deployments must comply with GDPR, PCI-DSS, HIPAA, SOC 2, and regional data residency laws.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Transactional-Cloud-Database-OLTP&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Transactional-Cloud-Database-OLTP_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Transactional-Cloud-Database-OLTP_growth.svg">
  </picture>
</a>
