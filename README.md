# Awesome-Real-Time-Operational-Dashboards 🚀

![Awesome-Real-Time-Operational-Dashboards Banner](assets/banner.svg)

<a href="https://github.com/ishandutta2007/Awesome-Real-Time-Operational-Dashboards"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Real-Time-Operational-Dashboards/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Real-Time-Operational-Dashboards?style=social" alt="Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Real-Time-Operational-Dashboards/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Real-Time-Operational-Dashboards?style=social" alt="Forks" /></a>
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Real-Time-Operational-Dashboards?style=flat-square" alt="License" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Real-Time-Operational-Dashboards?style=flat-square" alt="Last Commit" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

---

## 📊 Sector Overview & Market Dynamics

The **Real-Time Operational Dashboards & Observability** market is estimated at **$45–55B ARR (2026)**, spanning infrastructure monitoring, APM, log management, and business KPI dashboards. The sector is **moderately concentrated** at the enterprise tier (Datadog, Dynatrace, New Relic, Splunk dominate ~60% of enterprise spend) but **highly fragmented** in the mid-market and self-hosted segments where Grafana, OpenObserve, SigNoz, and Netdata compete vigorously. No single vendor achieves "winner-take-all" dynamics due to multi-cloud heterogeneity, OpenTelemetry standardization, and strong open-source alternatives.

---

## ☁️ SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) | Description |
|---------|------------------------|--------------------------|-----------------------------------|-------------|
| **[Datadog](https://www.datadoghq.com/)** | $15/host/mo (Infrastructure) • $31/host/mo (APM) • $50/host/mo (Logs) | 14-day full-feature trial • Free: 5 hosts, 1M custom metrics, 10GB logs/mo forever | **$2.6B ARR (2024)** • **$38B market cap** | Unified observability platform with real-time dashboards spanning infrastructure, APM, logs, and RUM. The benchmark for correlated operational visibility across the stack. |
| **[Dynatrace](https://www.dynatrace.com/)** | ~$0.08/host/hr (~$58/host/mo) for Full-Stack • $0.04/host/hr for Infra-only | 15-day full trial • Free: 8 GB/day log ingest, 1 host unit forever (Davis AI included) | **$1.5B ARR (2024)** • **$14B market cap** | AI-driven observability with automatic topology discovery and real-time dashboards tied to the Smartscape dependency graph. |
| **[New Relic](https://newrelic.com/)** | $0.30/GB ingest (pay-as-you-go) • $49/user/mo (Pro) • $99/user/mo (Enterprise) | **Free forever**: 100 GB/mo data ingest, 1 full-platform user, unlimited basic users, 30-day retention | **$1.1B ARR (2024)** • **$8.5B market cap** | Full-stack observability with real-time dashboards, APM, and infrastructure monitoring. NRQL query language enables custom operational views. |
| **[Splunk](https://www.splunk.com/)** | $150/GB/day (Cloud) • $65/GB/day (Enterprise on-prem term) | 60-day free trial (5 GB/day) • Free: Splunk Free 500 MB/day forever (no alerting, no auth) | **$4.1B ARR (2024, Cisco)** • **Part of Cisco ($200B+)** | Enterprise log management and operational intelligence platform with real-time dashboards, alerting, and extensive search capabilities. |
| **[Grafana Cloud](https://grafana.com/)** | **Free**: 10k series, 50 GB logs, 50 GB traces, 14-day retention • **Pro**: $49/mo (100k series, 200 GB logs) • **Advanced**: $299/mo | **Generous free forever**: 10k Prometheus series, 50 GB logs/mo, 50 GB traces/mo, 14-day retention, 3 users | **~$300M ARR (2024 est.)** • **$6B valuation (2024)** | Managed observability with dashboards for metrics, logs, and traces via Grafana Alloy/Agent. Combines Prometheus, Loki, and Tempo in a unified interface with alerting. |
| **[Honeycomb](https://www.honeycomb.io/)** | $131/mo per dataset (1M events) • $3.50/M events overage | 30-day trial • Free: 20M events/mo, 1 dataset, 60-day retention, 5 users forever | **~$150M ARR (2024 est.)** • **$1.5B valuation (2023)** | Observability platform with high-cardinality event analysis and real-time dashboards for distributed systems debugging. |
| **[Lightstep (ServiceNow)](https://lightstep.com/)** | Custom enterprise pricing (typically $50K–$200K/yr) | 14-day trial • No free forever tier | **Acquired by ServiceNow (~$1B+)** • Part of **$10B+ Now Platform** | Distributed tracing and observability with real-time service health dashboards. |
| **[Kibana (Elastic Cloud)](https://www.elastic.co/kibana)** | $95/mo (Standard, 8 GB RAM) • $175/mo (Gold) • $325/mo (Platinum) | 14-day trial • Free: Self-hosted only (no managed free tier) | **$1.4B ARR (Elastic, 2024)** • **$11B market cap** | Visualization layer for Elasticsearch with real-time log exploration, dashboards, and alerting. Strong for log-centric operational visibility. |
| **[Klipfolio](https://www.klipfolio.com/)** | $49/mo (Team, 4 users) • $199/mo (Business, 10 users) | 14-day trial • Free: **No free forever plan** | **~$20M ARR (est.)** • **Private** | Business dashboard platform for operational KPIs; cloud-only, not open source. |
| **[Geckoboard](https://www.geckoboard.com/)** | $59/mo (Standard, 3 dashboards) • $149/mo (Pro, 10 dashboards) | 14-day trial • Free: **No free forever plan** | **~$15M ARR (est.)** • **Private** | Real-time KPI dashboard for business metrics; cloud-only, with integrations for common data sources. |

> **Sorting**: By company size (revenue/valuation) descending. Datadog leads by public market cap; Splunk included as Cisco subsidiary.

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[Grafana](https://github.com/grafana/grafana)** | <a href="https://github.com/grafana/grafana/stargazers"><img src="https://img.shields.io/github/stars/grafana/grafana?style=social&color=white" alt="Grafana Stars" /></a> | AGPL-3.0 | The de facto open-source dashboarding platform. Connects to Prometheus, Loki, Elasticsearch, PostgreSQL, and dozens of other sources. Rich panel types, templating, alerting, and a massive community dashboard library. **Best for**: general-purpose operational dashboards when you already have a metrics/logs backend. |
| **[Netdata](https://github.com/netdata/netdata)** | <a href="https://github.com/netdata/netdata/stargazers"><img src="https://img.shields.io/github/stars/netdata/netdata?style=social&color=white" alt="Netdata Stars" /></a> | GPL-3.0 | Real-time infrastructure monitoring with **per-second granularity, zero configuration, and built-in ML anomaly detection**. Auto-discovers services and generates dashboards without manual setup. Uses ~0.5 bytes per sample with tiered retention. **Best for**: instant real-time visibility without dashboard-building effort. |
| **[Apache Superset](https://github.com/apache/superset)** | <a href="https://github.com/apache/superset/stargazers"><img src="https://img.shields.io/github/stars/apache/superset?style=social&color=white" alt="Superset Stars" /></a> | Apache-2.0 | Open-source BI and dashboarding platform with 40+ chart types, SQL Lab, and a semantic layer. Ranked #3 in a 2026 real-time dashboard comparison. **Best for**: business intelligence and analytical dashboards with real-time refresh. |
| **[Metabase](https://github.com/metabase/metabase)** | <a href="https://github.com/metabase/metabase/stargazers"><img src="https://img.shields.io/github/stars/metabase/metabase?style=social&color=white" alt="Metabase Stars" /></a> | AGPL-3.0 | Open-source BI tool with a visual query builder for non-technical users. Ranked #1 in a 2026 real-time dashboard comparison. **Best for**: business users who need self-service dashboards without SQL. |
| **[SigNoz](https://github.com/SigNoz/signoz)** | <a href="https://github.com/SigNoz/signoz/stargazers"><img src="https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white" alt="SigNoz Stars" /></a> | Apache-2.0 | Open-source observability platform with traces, metrics, and logs in one UI, backed by ClickHouse. Native OpenTelemetry support, service maps, dashboards, and alerts. **Best for**: OpenTelemetry-native teams wanting a unified self-hosted observability backend. |
| **[OpenObserve](https://github.com/openobserve/openobserve)** | <a href="https://github.com/openobserve/openobserve/stargazers"><img src="https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white" alt="OpenObserve Stars" /></a> | AGPL-3.0 | Single-binary observability platform for logs, metrics, traces, and RUM. Uses Parquet columnar storage with claimed **up to 140× lower storage cost than ELK**. Includes built-in dashboards, alerts, pipelines, and OTLP/Prometheus/Loki ingest. No external database required in local mode. **Best for**: self-hosted Datadog alternative with minimal operational overhead. |
| **[Nightingale (夜莺)](https://github.com/ccfos/nightingale)** | <a href="https://github.com/ccfos/nightingale/stargazers"><img src="https://img.shields.io/github/stars/ccfos/nightingale?style=social&color=white" alt="Nightingale Stars" /></a> | Apache-2.0 | Open-source monitoring and alerting platform from CCF ODC with 10k+ stars. Connects to Prometheus, VictoriaMetrics, Thanos, Loki, and Elasticsearch; provides alert management, dashboards, and Grafana dashboard import. **Best for**: alert-centric operational monitoring as a complement to Grafana visualization. |
| **[Apache ECharts](https://github.com/apache/echarts)** | <a href="https://github.com/apache/echarts/stargazers"><img src="https://img.shields.io/github/stars/apache/echarts?style=social&color=white" alt="ECharts Stars" /></a> | Apache-2.0 | Powerful, interactive charting and visualization library for browser. 50+ chart types, real-time data streaming, SSR support. **Best for**: building custom real-time dashboard visualizations embedded in your own apps. |
| **[Redash](https://github.com/getredash/redash)** | <a href="https://github.com/getredash/redash/stargazers"><img src="https://img.shields.io/github/stars/getredash/redash?style=social&color=white" alt="Redash Stars" /></a> | BSD-2-Clause | SQL-based BI and dashboarding with query editor, visualizations, and scheduled alerts. Acquired by Databricks, now community-maintained. **Best for**: SQL-first teams needing lightweight dashboards on any database. |
| **[PyAutomation](https://github.com/PyAutomation/PyAutomation)** | <a href="https://github.com/PyAutomation/PyAutomation/stargazers"><img src="https://img.shields.io/github/stars/PyAutomation/PyAutomation?style=social&color=white" alt="PyAutomation Stars" /></a> | MIT | Python framework for industrial IoT/SCADA with a React-based real-time HMI, drag-and-drop dashboards, alarm management (ISA-18.2), and OPC UA connectivity. **Best for**: industrial/OT operational dashboards, not general IT observability. |
| **[Sightglass](https://github.com/sightglass/sightglass)** | <a href="https://github.com/sightglass/sightglass/stargazers"><img src="https://img.shields.io/github/stars/sightglass/sightglass?style=social&color=white" alt="Sightglass Stars" /></a> | MIT | Lightweight live dashboard for running programs, PLCs, or any HTTP source; values appear as they change. **Best for**: quick instrumentation of a single process or device, not full observability. |
| **[Grafonnet](https://github.com/grafana/grafonnet)** | <a href="https://github.com/grafana/grafonnet/stargazers"><img src="https://img.shields.io/github/stars/grafana/grafonnet?style=social&color=white" alt="Grafonnet Stars" /></a> | Apache-2.0 | Jsonnet library for generating Grafana dashboards programmatically. Enables dashboard-as-code, templating, and version control. **Best for**: teams managing many Grafana dashboards via GitOps. |
| **[Perses](https://github.com/perses/perses)** | <a href="https://github.com/perses/perses/stargazers"><img src="https://img.shields.io/github/stars/perses/perses?style=social&color=white" alt="Perses Stars" /></a> | Apache-2.0 | Open-source dashboard specification and UI (CNCF Sandbox). PromQL-first, GitOps-native, with a React-based dashboard builder. **Best for**: cloud-native teams wanting a Prometheus-first, declarative dashboard standard. |
| **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** | <a href="https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers"><img src="https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white" alt="VictoriaMetrics Stars" /></a> | Apache-2.0 | Fast, cost-effective, scalable time-series database with PromQL support. Includes vmui for basic dashboards. **Best for**: long-term Prometheus metrics storage with built-in lightweight visualization. |

> **Sorting**: By GitHub_Stars (descending). GitHub_Stars update in real-time via shields.io badges. Each badge links directly to the project's stargazers page.

### Frameworks for Building Custom Systems

- **Grafana** — Default visualization layer for metrics/logs when you have a backend (Prometheus, Loki, etc.)
- **Netdata** — Zero-config real-time infrastructure visibility with ML anomaly detection
- **OpenObserve** (single binary, Parquet) / **SigNoz** (ClickHouse, OTel-native) — Primary self-hosted Datadog alternatives
- **Metabase / Superset** — Business KPI dashboards (BI use case)
- **Nightingale** — Alert management on top of Prometheus-compatible backends
- **Perses** — Declarative, GitOps-native dashboard spec (CNCF)
- **Apache ECharts** — Embeddable charting library for custom real-time UIs

> None match Datadog's unified platform breadth or Splunk's log processing maturity out of the box. Choose based on whether you need a visualization layer or a full observability stack.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit** entries in `README.md` (follow existing format).
3. **Include**: name, link, 1–2 sentence description, pricing (SaaS), free tier/trial limits, company size, and whether it's SaaS or open-source.
4. **Submit PR** with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Dashboards are not backends**: Grafana, Superset, Metabase, Perses visualize data from other systems. Netdata, OpenObserve, SigNoz, VictoriaMetrics include both collection and visualization. Kibana requires Elasticsearch. Choose based on whether you need a visualization layer or a full observability stack.
- **Real-time semantics vary**: Netdata collects per-second; OpenObserve and SigNoz depend on ingest configuration; Superset/Metabase refresh on schedule. "Real-time" is not a single latency guarantee.
- **Storage economics matter**: OpenObserve's Parquet storage claims 140× lower cost than ELK. SigNoz uses ClickHouse. Netdata uses ~0.5 bytes/sample. VictoriaMetrics achieves 10× compression vs Prometheus. Evaluate retention requirements against storage architecture.
- **Licensing varies**: Grafana (AGPL-3.0), Netdata (GPL-3.0), OpenObserve (AGPL-3.0), SigNoz (Apache-2.0 open core), Superset (Apache-2.0), Metabase (AGPL-3.0), Nightingale (Apache-2.0), ECharts (Apache-2.0), Perses (Apache-2.0), VictoriaMetrics (Apache-2.0). Verify compatibility with your distribution model.

---

## 🎯 Made for SREs, Platform Engineers, and Operations Teams

Evaluating real-time dashboard and observability infrastructure. Let's make operational dashboards more **open**, **cost-predictable**, and **honestly scoped**.

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Real-Time-Operational-Dashboards&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Real-Time-Operational-Dashboards&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Real-Time-Operational-Dashboards&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Real-Time-Operational-Dashboards&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 📢 **Sharing** with your team and network
- 🤝 **Contributing** by adding missing tools or updating information
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support helps keep this list updated and useful for the community!

---

*Last updated: December 2026*
