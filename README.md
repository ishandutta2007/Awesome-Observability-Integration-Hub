# Awesome-Observability-Integration-Hub

# Top Observability Integration Hub Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Integration Catalogs, Telemetry Pipelines & Self-Hosted Routing Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Integration Hubs**. These tools serve as the connective tissue of observability stacks—cataloging pre-built integrations for data ingestion, routing telemetry between backends, and orchestrating actions across monitoring, ticketing, and communication systems without building every connector from scratch.

**Examples** include Dynatrace Hub, Datadog Developer Hub, New Relic Instant Observability, Grafana Marketplace, Workato, Tray.io, Cribl Stream, Vector, OpenTelemetry Collector, Zapier, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the pipeline and framework layer**, though the integration catalogs themselves are commercial distribution channels. **OpenTelemetry Collector** is the vendor-neutral standard for receiving, processing, and exporting telemetry—with **100+ open-source receivers** covering databases, cloud services, and infrastructure . **Vector** provides a Rust-based pipeline with VRL transforms and sinks to Datadog, Splunk, Dynatrace, and Zerobus Ingest . **Cribl Stream** demonstrates the architectural pattern of one pipeline serving multiple destinations—routing security logs to SIEM and performance logs to Elastic from the same stream . **Keep** is an open-source AIOps alert hub aggregating and orchestrating alerts across monitoring tools . The gap versus SaaS is **curated catalog liquidity and commercial support guarantees**—Dynatrace Hub's 700+ integrations and New Relic's 799 quickstarts represent ecosystem effects that open-source frameworks provide the building blocks for, not the marketplace.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Hub](https://www.dynatrace.com/hub/)**  
  **700+ ready-made apps and integrations** (and **900+ advanced integrations** per Dynatrace's open ecosystem page) . **Discover**: explore technologies supported by OneAgent plus open standards like OpenTelemetry, FluentD, and Prometheus . **Learn**: detail pages with documentation links, similar technologies, customer stories, and "Try in Playground" for many apps . **Activate**: one-click install or setup from your Dynatrace environment; guided onboarding journeys for Kubernetes and log ingestion . **Governance**: IAM user policies restrict installation by default—users without permissions can "Request install" with business justification . **Best for**: Dynatrace customers wanting a single entry point to discover, learn, and activate monitoring across their stack.

- **[Datadog Developer Hub](https://docs.datadoghq.com/)**  
  **Centralized resource for developers** to find components that extend Datadog—replacing resources previously spread across repositories and documentation . **Catalog**: Agent integrations (specify data the Agent ingests and where it sends it); Core integrations (Datadog-maintained for databases, cloud providers, messaging systems); Libraries (API/DogStatsD clients, APM/Continuous Profiler, serverless clients, CLI tools, UI wrappers); Sample apps . **Community**: learning resources on building integrations and how to join Developer Hub contributors . **Best for**: developers wanting to extend Datadog Agent or build custom integrations with official and community-contributed components.

- **[New Relic Instant Observability](https://newrelic.com/instant-observability)**  
  **799 quickstarts**—packaged sets of instructions and building blocks (dashboards and alerts) for specific technologies . **Catalog is open source**: edit an existing quickstart or contribute a new one on GitHub . **Guided install**: discovers applications, infrastructure, and log sources running in your environment, recommends what to instrument, and automates setup . **Content varies**: some quickstarts include dashboards and alerts, others only one—NGINX quickstart includes one dashboard and no alerts . **Pitfall warning**: verify ingestion with NRQL before assuming alerts are configured; prebuilt dashboards are a starting point, not finished . **Best for**: New Relic customers wanting same-day instrumentation with prebuilt dashboards and alerts.

- **[Grafana Marketplace](https://grafana.com/plugins)**  
  **GA October 2026**—extends the existing plugin catalog with a commercial path . **Catalog**: **300+ plugins** from Grafana Labs, partners, and the community . **Marketplace**: **30+ partner-backed plugins** for high-demand data sources—cloud cost (Kubecost), security (Rubrik, Cisco, Zscaler), storage (NetApp ONTAP, Dell PowerScale, VMware vSphere), collaboration (SharePoint, Citrix, Teams, Zoom), industrial (Helin Connect Data Hub) . **Guarantees**: every listing reviewed by Grafana Labs; plugins cryptographically signed and must encrypt sensitive data; partners contractually obligated to remediate critical vulnerabilities within **7 days** and high-severity within **30 days** . **Trial**: **14-day free trial** for any Grafana Cloud user . **Community plugins remain free**—Marketplace adds a path for developers who want to sell . **Best for**: teams wanting to extend Grafana with free or commercial data sources and apps backed by ongoing support.

- **[Workato](https://www.workato.com/)**  
  **Native OpenTelemetry tracing** (GA for Enterprise plans and above)—every API call, recipe step, and AI tool call is recorded as a span with timing, status, and context, then sent to Datadog, Splunk, Dynatrace, or any OTLP/HTTP endpoint . **Coverage**: API recipes, recipe jobs and recipe functions, control flow (loops, conditions, error monitors), MCP server tool calls, decision models, and data tables . **Cross-recipe tracing**: recipe functions called by a process appear in the same trace; async calls link back to the caller . **Caller context**: send trace context in `X-Workato-Customer-Traceparent` header to join Workato spans to your application's own trace . **No performance impact** when enabling tracing; 100% of traces streamed (you configure sampling) . **Best for**: Workato Enterprise customers wanting end-to-end visibility into integration latency and AI agent tool calls.

- **[Tray.io](https://tray.ai/)**  
  **Log streaming** to external endpoints—Datadog, Sentry, Redshift, New Relic, or Kibana—available on Team (add-on) and Enterprise packages . **Log event types**: workflow events (identifiers, step-level identifiers), audit events (user and system actions on workflows, users, authentications), and embedded-specific audit event types . **Cross-workflow analysis**: filter and visualize logs by connector name, step state (`retrying`), or event type (`failed`) to identify patterns across workflows rather than one at a time . **Setup**: open a support ticket; whitelist Tray's sending IPs; filter out the single verification message sent when a destination is first configured . **Best for**: Tray Enterprise customers wanting external log analysis and audit trails across workflows.

- **[Zapier](https://zapier.com/)**  
  **Integration platform** connecting thousands of apps—including observability-adjacent tools like Microsoft Clarity (triggers on dashboard metric changes, updates sent every 6 hours via webhooks) . **AI agent access**: Zapier MCP lets Claude, ChatGPT, Gemini, or Cursor work with connected apps; Zapier SDK lets code use existing connections without managing API tokens . **Best for**: teams wanting no-code automation connecting observability signals to other business tools.

- **[Cribl Stream](https://cribl.io/)**  
  **Observability pipeline** that routes, filters, and transforms data before it reaches destinations—demonstrated by replacing 100+ Logstash nodes across Azure and AWS VPCs . **One pipeline, right destinations**: route security-relevant logs to SIEM while sending app and performance logs to Elastic from the same pipeline, without extra agents or brittle transforms . **TCO reduction**: eliminating double-indexing (security and observability teams paying to index the same events), cutting cross-cloud egress by processing inside each VPC, storing full-fidelity data in low-cost blob storage for compliance . **Best for**: organizations with sprawling log pipelines wanting central control and cost reduction without renegotiating vendor contracts.

## Open-Source GitHub Projects

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector-contrib)**  
  **Vendor-neutral telemetry pipeline**—receivers, processors, and exporters for traces, metrics, and logs . **100+ receivers** covering databases (Oracle DB alpha, SQL Server beta, PostgreSQL beta, MongoDB beta, Redis beta), cloud (AWS Container Insights/ECS/Kinesis/Lambda/S3, Azure Event Hub/Monitor/Blob, Google Pub/Sub/Cloud Spanner), and infrastructure (Apache, HAProxy, Kafka, RabbitMQ, NTP, SSH, Windows Performance Counters) . **OTLP native**: HTTP on port 4318, gRPC on 4317—the standard wire protocol for OpenTelemetry SDKs . **Exporters**: OTLP (Jaeger, Tempo), Prometheus remote write (Mimir, Cortex, Thanos), Loki, OpenSearch, Kafka, File . **Maintenance caveat**: components marked ⚠️ are unmaintained—no active codeowners . **Best for**: teams building custom observability pipelines wanting open-source receivers and exporters with no vendor lock-in.

- **[Vector](https://github.com/vectordotdev/vector)**  
  **Rust-based observability pipeline** with VRL transforms and sinks to multiple backends . **Zerobus Ingest sink** (beta): writes log events into Unity Catalog Delta tables without a message bus or staging storage—transforms run before the sink, so you parse, filter, and reshape events with VRL and store only the fields you want . **Metrics and traces**: each gets its own sink of the same type after Vector turns them into log events . **OTLP source**: receives data from OpenTelemetry-instrumented apps, shapes records to match Delta table schema, sends to Zerobus Ingest . **Best for**: teams wanting a high-performance pipeline with programmable transforms and direct lakehouse ingestion.

- **[Cribl Stream (open-source core)](https://github.com/criblio/cribl)**  
  **Observability pipeline** demonstrating the architectural pattern of one stream serving multiple destinations . **Core capability**: replace sprawling Logstash fleets with a hybrid deployment, route security logs to SIEM and performance logs to Elastic from the same pipeline, process data inside each VPC to cut cross-cloud egress . **Best for**: organizations wanting central control over log routing and cost reduction.

- **[Keep](https://github.com/keephq/keep)**  
  **Open-source AIOps alert management platform**—aggregates, deduplicates, and orchestrates the lifecycle of alerts from multiple monitoring tools . **Multi-provider integration hub**: centralizes the flow of data between observability, ticketing, and communication tools . **Distinguishing capabilities**: declarative workflow engine for multi-step operational sequences; LLM integration to summarize event data and correlate technical logs for faster incident resolution . **Best for**: teams wanting open-source alert orchestration across heterogeneous monitoring tools.

### Additional Strong Open-Source Options

- **Fluent Bit / Fluentd** — Open-source log processors and forwarders with plugin ecosystems; Fluent Bit is CNCF-graduated with ~100 plugins. **Best for**: log collection and forwarding as part of an observability pipeline.
- **Prometheus** — CNCF-graduated metrics collection and alerting toolkit; pairs with OpenTelemetry Collector and Grafana for metrics pipelines. **Best for**: metrics collection as part of an observability stack.
- **OpenTelemetry SDKs** — Vendor-neutral instrumentation libraries for traces, metrics, and logs across programming languages. **Best for**: instrumenting applications to emit OTLP data to any compatible backend.

**Frameworks for building custom systems**: For a **vendor-neutral telemetry pipeline with 100+ receivers**, **OpenTelemetry Collector** is the standard—OTLP native, with exporters to Jaeger, Tempo, Mimir, Loki, OpenSearch, and Kafka . For **programmable transforms with direct lakehouse ingestion**, **Vector** provides VRL and a Zerobus Ingest sink for Delta tables . For **one pipeline serving multiple destinations**, **Cribl Stream** demonstrates routing security logs to SIEM and performance logs to Elastic from the same stream . For **alert orchestration across monitoring tools**, **Keep** aggregates and deduplicates alerts with a declarative workflow engine . **No open-source project matches Dynatrace Hub's 700+ curated integrations** or **New Relic's 799 quickstarts**—those are ecosystem effects built through partner programs and commercial distribution .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Integration catalogs vs. pipelines vs. frameworks are distinct**: Dynatrace Hub, Datadog Developer Hub, New Relic Instant Observability, and Grafana Marketplace are **curated catalogs**—they list integrations with varying support guarantees . Cribl Stream, Vector, and OpenTelemetry Collector are **pipelines/frameworks**—they route, transform, and export telemetry but do not provide a marketplace of pre-built integrations . Workato and Tray.io are **integration platforms**—they connect apps and now stream their own observability data to external backends . These solve different problems and are often combined.
- **New Relic quickstarts vary in content**: Some include dashboards and alerts, others only one—NGINX quickstart includes one dashboard and no alerts . Verify what each quickstart ships with before assuming alerting is configured.
- **Grafana Marketplace guarantees are contractual**: Partners must remediate critical vulnerabilities within **7 days** and high-severity within **30 days**; plugins must be cryptographically signed and encrypt sensitive data . Community plugins remain free—Marketplace adds a commercial path, not a replacement .
- **Workato tracing is Enterprise-only**: Native OpenTelemetry tracing is GA for Enterprise plans and above; 100% of traces are streamed, and you configure sampling on your observability platform . Spans contain metadata such as connector actions and step durations—no input/output data is sent .
- **OpenTelemetry Collector receivers have maintenance gaps**: Components marked ⚠️ are unmaintained—no active codeowners; may not receive updates or bug fixes . Verify maintenance status before relying on a receiver for production telemetry.

---

**Made for platform engineers, observability architects, and developers evaluating integration catalogs and telemetry pipeline infrastructure.**  
Let's make integration hub choices more open, pipeline-aware, and honestly scoped.
