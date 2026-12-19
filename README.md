![Awesome Observability Integration Hub Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔭 Awesome-Observability-Integration-Hub

## 🌐 Top Observability Integration Hub Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Integration Catalogs, Telemetry Pipelines & Self-Hosted Routing Engines*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Integration Hubs**. These tools serve as the connective tissue of observability stacks—cataloging pre-built integrations for data ingestion, routing telemetry between backends, and orchestrating actions across monitoring, ticketing, and communication systems without building every connector from scratch.



**Examples** include Dynatrace Hub, Datadog Developer Hub, New Relic Instant Observability, Grafana Marketplace, Workato, Tray.io, Cribl Stream, Vector, OpenTelemetry Collector, Zapier, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **strong open-source presence at the pipeline and framework layer**, though the integration catalogs themselves are commercial distribution channels. **OpenTelemetry Collector** is the vendor-neutral standard for receiving, processing, and exporting telemetry—with **100+ open-source receivers** covering databases, cloud services, and infrastructure . **Vector** provides a Rust-based pipeline with VRL transforms and sinks to Datadog, Splunk, Dynatrace, and Zerobus Ingest . **Cribl Stream** demonstrates the architectural pattern of one pipeline serving multiple destinations—routing security logs to SIEM and performance logs to Elastic from the same stream . **Keep** is an open-source AIOps alert hub aggregating and orchestrating alerts across monitoring tools . The gap versus SaaS is **curated catalog liquidity and commercial support guarantees**—Dynatrace Hub's 700+ integrations and New Relic's 799 quickstarts represent ecosystem effects that open-source frameworks provide the building blocks for, not the marketplace.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

- [🤝 How to Contribute](#-how-to-contribute)

- [⭐ Star History](#-star-history)

- [☕ Support](#-support)

- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global observability and telemetry integration market is estimated at **$25B–$35B+ annually** (spanning APM, log management, and integration/pipeline tooling) and continues to grow at a double-digit CAGR as cloud-native and AI workloads multiply. The sector is **moderately fragmented** rather than winner-take-all: while hyperscale SaaS leaders (Datadog, Dynatrace, New Relic) command large enterprise footprints with curated marketplaces, open-source standards like OpenTelemetry and independent pipeline engines (Cribl, Vector, Fluent Bit) prevent vendor lock-in and enable multi-vendor routing.



## ☁️ SaaS/Hosted Platforms

| Platform | Description & Best For | Starting Price | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Developer Hub](https://docs.datadoghq.com/)** | Centralized resource for Agent integrations, Core integrations, API/DogStatsD libraries, and sample apps. **Best for:** Developers extending Datadog Agent or building custom integrations. | **$15/host/month** (Infrastructure, annual) or **$18/host/month** (on-demand); APM starts at **$31+/host/month** | **Free forever:** Up to **5 hosts** with **1-day (24h)** metric retention; **14-day free trial** for full platform | **~$60B–$75B** market cap (~$4.28B TTM revenue) |
| **[Dynatrace Hub](https://www.dynatrace.com/hub/)** | 700+ ready-made apps & integrations (900+ advanced) with OneAgent, OpenTelemetry, FluentD, and Prometheus support. **Best for:** Dynatrace customers wanting a single entry point to discover and activate monitoring. | **$0.01/hour/host** (Foundation & Discovery, ~$7/mo); **$0.04/hour/host** (Infrastructure); **$0.01/GiB-hour** (Full-Stack, 4 GiB min) | **15-day free trial** with full SaaS platform access on your own data; permanent **Dynatrace Playground** sandbox with sample data | **~$13.2B** market cap ($2.02B FY26 revenue) |
| **[Grafana Marketplace](https://grafana.com/plugins)** | 300+ plugins (30+ partner-backed) with cryptographic signing and SLA guarantees. **Best for:** Teams extending Grafana with free or commercial data sources. | **$19/month** base (Pro plan) + usage (~$6.50/1k active series, ~$0.05/GB logs processed + $0.40/GB written) | **Free forever:** Up to **10,000 active metrics series**, **50 GB logs**, **50 GB traces/profiles**, **3 active users**, **14-day retention** | **$9B** valuation ($600M+ ARR) |
| **[New Relic Instant Observability](https://newrelic.com/instant-observability)** | 799 open-source quickstarts (dashboards & alerts) with guided environment discovery. **Best for:** Teams wanting same-day instrumentation with prebuilt dashboards and alerts. | **$0.40/GB** (Original Data) or **$0.60/GB** (Data Plus) beyond free ingest; paid editions add per-user fees | **Free forever:** **100 GB/month** data ingest, **1 full-platform user**, unlimited basic users | **$6.5B** acquisition valuation (~$925M revenue at acquisition) |
| **[Workato](https://www.workato.com/)** | Native OpenTelemetry tracing across API recipes, MCP tool calls, and AI agents. **Best for:** Enterprise teams wanting end-to-end visibility into integration latency and AI agent tool calls. | **$75/month** (Workato Pro self-service, scales by credit volume) | **Free forever:** One-time grant of **50,000 credits** in self-service sandbox (no credit card required) | **$5.7B** peak valuation (~$150M est. ARR) |
| **[Zapier](https://zapier.com/)** | No-code integration platform connecting thousands of apps, plus Zapier MCP and SDK. **Best for:** Teams wanting no-code automation connecting observability signals to business tools. | **$19.99/month** (Professional, billed annually; $29.99/mo monthly) for **750 tasks/month** | **Free forever:** **100 tasks/month**, two-step Zaps only, 15-minute polling, single user | **$5B** valuation ($300M–$400M+ est. ARR) |
| **[Cribl Stream](https://cribl.io/)** | Observability pipeline routing, filtering, and transforming telemetry across destinations to cut TCO. **Best for:** Organizations with sprawling log pipelines wanting central control and cost reduction. | **$0.27/GB** ingest (Standard Cloud Workers) or **$0.32/GB** (Enterprise Cloud Workers) + worker infra fee | **Free forever (Cribl.Cloud):** Up to **1 TB/day** data ingest, 1 worker group, 100 Edge nodes, 50 GB Cribl Lake storage | **$3.5B** valuation (~$390M est. ARR) |
| **[Tray.io](https://tray.ai/)** | Low-code automation with log streaming to Datadog, Sentry, Redshift, New Relic, or Kibana. **Best for:** Enterprise customers wanting external log analysis and audit trails across workflows. | **$500/month** (Pro plan, includes $100 usage); **$2,000/month** (Team plan, includes $250 usage) | **Free forever:** **$0/month** with a **one-time $100 starter credit** and no time limit | **$600M+** valuation (~$70M–$71M est. ARR) |



## 🛠️ Open-Source GitHub Projects



- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  

  **CNCF-graduated metrics collection and alerting toolkit**—scrapes instrumented jobs, stores time-series data, and pairs with OpenTelemetry Collector and Grafana for metrics pipelines. **Best for**: metrics collection and alerting as part of an observability stack.



- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  

  **Rust-based observability pipeline** with VRL transforms and sinks to multiple backends. **Zerobus Ingest sink** (beta): writes log events into Unity Catalog Delta tables without a message bus or staging storage—transforms run before the sink, so you parse, filter, and reshape events with VRL and store only the fields you want. **OTLP source**: receives data from OpenTelemetry-instrumented apps, shapes records to match Delta table schema, sends to Zerobus Ingest. **Best for**: teams wanting a high-performance pipeline with programmable transforms and direct lakehouse ingestion.



- **[Telegraf](https://github.com/influxdata/telegraf)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers)  

  **Plugin-driven server agent** for collecting, processing, aggregating, and writing metrics and events with 300+ input, processor, aggregator, and output plugins. **Best for**: lightweight host, container, and database telemetry collection with minimal configuration.



- **[Logstash](https://github.com/elastic/logstash)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers)  

  **Server-side data processing pipeline** that ingests data from multiple sources simultaneously, transforms it, and sends it to Elasticsearch or other destinations. **Best for**: teams standardized on the Elastic Stack needing rich filter plugins.



- **[Keep](https://github.com/keephq/keep)** [![GitHub_Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  

  **Open-source AIOps alert management platform**—aggregates, deduplicates, and orchestrates the lifecycle of alerts from multiple monitoring tools. **Distinguishing capabilities**: declarative workflow engine for multi-step operational sequences; LLM integration to summarize event data and correlate technical logs for faster incident resolution. **Best for**: teams wanting open-source alert orchestration across heterogeneous monitoring tools.



- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  

  **CNCF-graduated, lightweight telemetry processor and forwarder** for logs, metrics, and traces with ~100 plugins and low memory footprint. **Best for**: edge/Kubernetes log and metric collection and forwarding.



- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  

  **Vendor-neutral telemetry pipeline**—receivers, processors, and exporters for traces, metrics, and logs. **100+ receivers** covering databases, cloud services, and infrastructure. **OTLP native**: HTTP on port 4318, gRPC on 4317. **Maintenance caveat**: components marked ⚠️ are unmaintained—no active codeowners. **Best for**: teams building custom observability pipelines wanting open-source receivers and exporters with no vendor lock-in.



- **[Grafana Alloy](https://github.com/grafana/alloy)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers)  

  **OpenTelemetry Collector distribution with built-in Prometheus pipelines**—supports OTLP, Prometheus, Pyroscope, and Loki telemetry collection in a single binary. **Best for**: teams running Grafana Stack + OpenTelemetry who want unified agent configuration.



**Frameworks for building custom systems**: For a **vendor-neutral telemetry pipeline with 100+ receivers**, **OpenTelemetry Collector** is the standard—OTLP native, with exporters to Jaeger, Tempo, Mimir, Loki, OpenSearch, and Kafka . For **programmable transforms with direct lakehouse ingestion**, **Vector** provides VRL and a Zerobus Ingest sink for Delta tables . For **one pipeline serving multiple destinations**, **Cribl Stream** demonstrates routing security logs to SIEM and performance logs to Elastic from the same stream . For **alert orchestration across monitoring tools**, **Keep** aggregates and deduplicates alerts with a declarative workflow engine . **No open-source project matches Dynatrace Hub's 700+ curated integrations** or **New Relic's 799 quickstarts**—those are ecosystem effects built through partner programs and commercial distribution .



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Observability-Integration-Hub&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Observability-Integration-Hub&type=date&legend=top-left)



## ☕ Support

Thank you for exploring **Awesome-Observability-Integration-Hub**! 🙏 If you found this curated list helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** this repository with your team and community.

If you'd like to support ongoing maintenance and curation, you can buy me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**! ☕



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Integration catalogs vs. pipelines vs. frameworks are distinct**: Dynatrace Hub, Datadog Developer Hub, New Relic Instant Observability, and Grafana Marketplace are **curated catalogs**—they list integrations with varying support guarantees . Cribl Stream, Vector, and OpenTelemetry Collector are **pipelines/frameworks**—they route, transform, and export telemetry but do not provide a marketplace of pre-built integrations . Workato and Tray.io are **integration platforms**—they connect apps and now stream their own observability data to external backends . These solve different problems and are often combined.

- **New Relic quickstarts vary in content**: Some include dashboards and alerts, others only one—NGINX quickstart includes one dashboard and no alerts . Verify what each quickstart ships with before assuming alerting is configured.

- **Grafana Marketplace guarantees are contractual**: Partners must remediate critical vulnerabilities within **7 days** and high-severity within **30 days**; plugins must be cryptographically signed and encrypt sensitive data . Community plugins remain free—Marketplace adds a commercial path, not a replacement .

- **Workato tracing is Enterprise-only**: Native OpenTelemetry tracing is GA for Enterprise plans and above; 100% of traces are streamed, and you configure sampling on your observability platform . Spans contain metadata such as connector actions and step durations—no input/output data is sent .

- **OpenTelemetry Collector receivers have maintenance gaps**: Components marked ⚠️ are unmaintained—no active codeowners; may not receive updates or bug fixes . Verify maintenance status before relying on a receiver for production telemetry.



---



**Made for platform engineers, observability architects, and developers evaluating integration catalogs and telemetry pipeline infrastructure.**  

Let's make integration hub choices more open, pipeline-aware, and honestly scoped.
