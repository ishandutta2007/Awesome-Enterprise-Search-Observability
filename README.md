# Awesome-Enterprise-Search-Observability

## Top Enterprise Search & Observability Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Unified Search & Telemetry, Log Analytics, Enterprise Knowledge Discovery, APM & Distributed Tracing*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Enterprise Search & Observability**. These tools unify full-text/semantic search engines with full-stack observability (logs, metrics, traces, and workplace knowledge) so organizations can index massive unstructured datasets, correlate system performance with business telemetry, and investigate incidents in real time.



**Examples** include Elastic Cloud Enterprise (ECE), Splunk Enterprise, Datadog, Dynatrace, Coveo, Glean, Sinequa, Lucidworks, New Relic, and Sumo Logic (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, distributed search and log platforms, OpenTelemetry-native observability stacks, workplace search connectors, and high-speed telemetry engines — ideal for SREs, search architects, and platform engineers building unified search and observability platforms.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global enterprise search and observability market exceeds **$35 billion** annually and is growing rapidly as organizations unify AI-powered workplace knowledge discovery with full-stack telemetry (logs, metrics, and traces). The sector is **moderately fragmented**: hyperscale observability leaders (Splunk, Datadog, Dynatrace, Elastic) command significant enterprise share, while specialized AI search platforms (Glean, Coveo, Sinequa) and OpenTelemetry-native challengers compete vigorously on cost, vector retrieval, and open-source extensibility.

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Splunk Enterprise / Splunk Cloud Platform](https://splunk.com)** | Industry-leading data-to-everything search and observability platform enabling real-time machine data indexing, SPL log search, IT monitoring, and security analytics. | `$150/GB/day` (Cloud entry) | 14-day free trial (Cloud) or 60-day trial (500 MB/day Enterprise) | $28B Cisco acquisition / ~$4.2B ARR |
| **[Datadog](https://datadoghq.com)** | Cloud-scale observability and security platform integrating infrastructure metrics, APM traces, log management, and real-time search across dynamic cloud environments. | `$15/host/mo` (Infra Pro) | Up to 5 hosts, 1-day metric retention | ~$45B+ market cap / ~$2.7B ARR |
| **[Dynatrace](https://dynatrace.com)** | AI-powered full-stack observability and analytics platform offering Davis causal AI, Grail data lakehouse log search, distributed tracing, and digital experience monitoring. | `$29/host/mo` (`$0.04/hr` Infra) | 15-day free trial, full platform access | ~$16B market cap / ~$1.7B ARR |
| **[Elastic Cloud Enterprise (ECE) / Elastic Observability](https://elastic.co)** | Unified enterprise search and observability platform built on Elasticsearch and Kibana combining full-text/vector search, log analytics, APM, and infrastructure monitoring. | `$99/mo` (Standard Hosted) | 14-day free trial, full Elastic Cloud access | ~$10B+ market cap / ~$1.5B ARR |
| **[Glean](https://glean.com)** | Enterprise AI work assistant and workplace search platform indexing 100+ SaaS applications with permission-aware knowledge graphs and usage observability. | `$45/user/mo` (est. base) | Guided enterprise POC trial | $7.2B valuation / ~$380M ARR |
| **[New Relic](https://newrelic.com)** | All-in-one cloud observability platform uniting logs, metrics, traces, browser/mobile telemetry, and NRQL search queries in a single telemetry data platform. | `$49/user/mo` (Core) + `$0.40/GB` | 100 GB/mo data ingest, 1 full user, unlimited basic users | $6.5B acquisition / ~$900M ARR |
| **[Sumo Logic](https://sumologic.com)** | Cloud-native machine data analytics and log observability service providing real-time log search, operational dashboards, and cloud SIEM capabilities. | `$0.15/credit` (Essentials) | Up to 3 users, 500 MB–1 GB/day, 7-day retention | $1.7B acquisition / ~$300M ARR |
| **[Coveo](https://coveo.com)** | AI-powered enterprise search, relevance, and generative answering platform unifying workplace knowledge, customer support, and e-commerce discovery with search analytics. | `$600/mo` (Pro+ entry) | 30-day free trial (sandbox) | ~$1.1B market cap / ~$130M ARR |
| **[Lucidworks (Fusion)](https://lucidworks.com)** | Enterprise search and AI discovery platform built on Apache Solr featuring signal-driven relevance, query analytics, and workplace/commerce search pipelines. | `$50,000/yr` (est. entry) | Guided enterprise POC trial | $370M valuation / ~$50M est. rev |
| **[Sinequa](https://sinequa.com)** | Enterprise search and neural information retrieval platform combining NLP, deep learning, and 200+ connectors for complex enterprise knowledge discovery. | `$100,000/yr` (est. entry) | Guided enterprise POC trial | ~$40M est. rev (ChapsVision) |



## Open-Source GitHub Projects



- **[OpenSearch](https://github.com)**  

  Community-driven, Apache 2.0-licensed distributed search and observability suite supporting full-text search, k-NN vector retrieval, log analytics, and OpenTelemetry trace/metric ingestion.



- **[OpenSearch Dashboards](https://github.com)**  

  Open-source visualization and exploration UI for OpenSearch featuring Discover log search, Trace Analytics, Observability notebooks, and anomaly detection panels.



- **[Elasticsearch (Source Available / AGPL)](https://github.com)**  

  Flagship distributed, RESTful search and analytics engine powering large-scale enterprise search, log observability, and vector retrieval workloads.



- **[OpenObserve](https://github.com)**  

  High-performance open-source observability and log search platform written in Rust storing logs, metrics, and traces in S3/Parquet with sub-second full-text search.



- **[SigNoz](https://github.com)**  

  OpenTelemetry-native open-source APM and observability platform backed by ClickHouse uniting logs, metrics, and distributed traces in a single UI.



- **[Grafana Loki](https://github.com)**  

  Horizontally scalable, cloud-native open-source log aggregation system inspired by Prometheus, designed for cost-effective log indexing and LogQL search.



- **[Grafana Tempo](https://github.com)**  

  High-scale, open-source distributed tracing backend requiring only object storage and tightly integrated with Grafana, Prometheus, and Loki.



- **[VictoriaLogs](https://github.com)**  

  Fast, resource-efficient open-source log database capable of high-ratio compression and rapid full-text search across terabytes of telemetry data.



- **[Quickwit](https://github.com)**  

  Cloud-native, stateless open-source search engine built in Rust executing sub-second full-text and trace queries directly on Amazon S3 and object storage.



- **[ClickHouse](https://github.com)**  

  Blazing-fast open-source columnar OLAP database widely used as the high-throughput storage and search backend for modern observability and log analytics stacks.



- **[Onyx (formerly Danswer)](https://github.com)**  

  Leading open-source enterprise workplace search and AI assistant connecting across 40+ apps (Slack, Google Drive, Confluence, Jira, GitHub) with hybrid semantic + keyword retrieval.



- **[Apache Solr](https://github.com)**  

  Enterprise-grade open-source search platform built on Apache Lucene featuring distributed SolrCloud indexing, faceted search, and dense vector retrieval.



- **[Vespa](https://github.com)**  

  High-performance open-source distributed search and vector database engine built for real-time hybrid lexical/dense ranking and billion-scale data serving.



- **[Graylog (Open Core)](https://github.com)**  

  Scalable open-source log management and search platform offering fast Lucene-backed queries, stream routing, alerting, and operational dashboards.



- **[OpenTelemetry Collector](https://github.com)**  

  CNCF vendor-neutral open-source telemetry pipeline for receiving, processing, and exporting traces, metrics, and logs to any search or observability backend.



- **[Vector](https://github.com)**  

  High-performance open-source observability data pipeline written in Rust for collecting, transforming, and routing logs and metrics into search and analytics stores.



- **[Jaeger](https://github.com)**  

  CNCF-graduated open-source distributed tracing platform for monitoring, troubleshooting, and searching microservice transactions across complex architectures.



- **[Uptrace](https://github.com)**  

  Open-source OpenTelemetry APM tool powered by ClickHouse providing distributed tracing, metrics, logs, and SQL-like query filtering.



### Additional Strong Open-Source Options



- **[HyperDX](https://github.com)** for an open-source, developer-friendly observability platform built on ClickHouse and OpenTelemetry combining logs, traces, metrics, and session replay.

- **[Apache SkyWalking](https://github.com)** for open-source APM, service mesh telemetry analysis, and distributed tracing in cloud-native environments.

- **[Fluent Bit](https://github.com)** for ultra-lightweight, high-throughput open-source log and metrics processor and forwarder.

- **[Fess](https://github.com)** for open-source enterprise document and intranet search crawling built on OpenSearch/Elasticsearch.

- Many community **OpenTelemetry + ClickHouse / OpenSearch Helm stacks** and **Grafana Observability dashboards**.



**Frameworks for building custom systems**: Combine **OpenSearch + OpenSearch Dashboards** (enterprise search & log analytics) with **OpenTelemetry Collector + Vector** (telemetry ingestion), **SigNoz** or **Grafana + Loki + Tempo** (APM & traces), and **Onyx** (workplace knowledge search) for a unified open-source search and observability ecosystem.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Enterprise search and observability systems ingest application logs, traces, and internal workplace documents that may contain PII, secrets, or sensitive business records; always configure log scrubbing/redaction pipelines, TLS encryption, and granular RBAC/ACL controls.

- High-cardinality trace attributes, unindexed log fields, and dense vector embeddings can rapidly consume CPU, RAM, and storage; enforce sampling policies, index lifecycle management (ILM/ISM), and retention tiers.



---
