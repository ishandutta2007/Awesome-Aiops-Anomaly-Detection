# Awesome-Aiops-Anomaly-Detection

# Awesome AIOps & Anomaly Detection [![Awesome](https://awesome.re)](https://awesome.re)

Top Aiops Anomaly Detection (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source AIOps & anomaly detection software, alert correlation & noise reduction platforms, autonomous AI incident investigation & RCA agents, time-series & log anomaly detection libraries, infrastructure & Kubernetes monitoring suites with built-in ML, data observability & drift detection tools, and commercial SaaS AIOps platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [AIOps Alert Correlation, Event Management & Autonomous RCA Agents](#aiops-alert-correlation-event-management--autonomous-rca-agents)
  - [Time-Series & Multivariate Anomaly Detection Libraries](#time-series--multivariate-anomaly-detection-libraries)
  - [Log Anomaly Detection, Parsing & Template Mining Engines](#log-anomaly-detection-parsing--template-mining-engines)
  - [Infrastructure, APM & Observability Platforms with Built-In Anomaly Detection](#infrastructure-apm--observability-platforms-with-built-in-anomaly-detection)
  - [Data Observability, Quality & Pipeline Anomaly Detection (Monte Carlo Alternatives)](#data-observability-quality--pipeline-anomaly-detection-monte-carlo-alternatives)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### AIOps Alert Correlation, Event Management & Autonomous RCA Agents

* [Keep](https://keephq.dev) - Open-source AIOps and alert management platform featuring AI-driven alert correlation, deduplication, topology mapping, and automated incident workflows. ([Source Code](https://github.com))
* [HolmesGPT (Robusta)](https://holmesgpt.dev) - Open-source AI agent for alert investigation and root-cause analysis connecting to Prometheus, Kubernetes, Loki, and Tempo to diagnose anomalies automatically. ([Source Code](https://github.com))
* [IncidentFox](https://github.com) - Open-source AI SRE agent designed to triage production anomalies, correlate metrics/logs/deployments, and draft incident postmortems.
* [AIOpsLab (Microsoft)](https://github.com) - Open-source framework and benchmark suite by Microsoft for building, testing, and evaluating autonomous AIOps and anomaly detection agents.
* [RCAgent](https://github.com) - Open-source tool-augmented LLM autonomous agent framework from Alibaba engineered for cloud root-cause analysis and log anomaly diagnostics.
* [K8sGPT](https://k8sgpt.ai) - CNCF open-source tool for scanning Kubernetes clusters, detecting pod/node/network anomalies, and explaining issues in plain English. ([Source Code](https://github.com))

### Time-Series & Multivariate Anomaly Detection Libraries

* [PyOD (Python Outlier Detection)](https://readthedocs.io) - Comprehensive open-source Python toolkit featuring 45+ algorithms (Isolation Forest, Autoencoders, ECOD, COPOD) for detecting multivariate outliers and anomalies. ([Source Code](https://github.com))
* [Merlion (Salesforce)](https://github.com) - Open-source machine learning framework for time-series intelligence providing end-to-end anomaly detection, forecasting, and ensemble models.
* [ADTK (Anomaly Detection Toolkit)](https://readthedocs.io) - Open-source Python package for unsupervised and rule-based time-series anomaly detection in operational metrics. ([Source Code](https://github.com))
* [River](https://riverml.xyz) - Open-source Python library for online/streaming machine learning, ideal for detecting real-time metric anomalies and adapting to concept drift. ([Source Code](https://github.com))
* [Alibi Detect](https://github.com) - Open-source Python library focused on outlier, adversarial, and drift detection for time-series, tabular, image, and text data.
* [STUMPY](https://readthedocs.io) - Powerful and scalable open-source Python library computing Matrix Profiles for time-series anomaly (discord) and motif discovery. ([Source Code](https://github.com))
* [Prophet (Meta)](https://github.io) - Widely adopted open-source forecasting tool used to establish seasonal baselines and flag upper/lower bound metric anomalies. ([Source Code](https://github.com))

### Log Anomaly Detection, Parsing & Template Mining Engines

* [LogAI (Salesforce)](https://github.com) - Open-source library for log analytics and intelligence supporting deep-learning log anomaly detection, clustering, and summarization.
* [Drain3 (IBM)](https://github.com) - Open-source online log template mining and streaming log parser used in AIOps pipelines to cluster millions of raw logs into structured events.
* [Loglizer (LogPAI)](https://github.com) - Open-source machine learning toolkit for automated log-based anomaly detection featuring PCA, Invariants Mining, and DeepLog implementations.

### Infrastructure, APM & Observability Platforms with Built-In Anomaly Detection

* [Netdata](https://netdata.cloud) - Real-time, high-resolution infrastructure monitoring engine featuring built-in unsupervised machine learning anomaly detection across every collected metric out of the box. ([Source Code](https://github.com))
* [OpenSearch (Anomaly Detection Plugin)](https://opensearch.org) - Community-driven open-source search and log analytics suite featuring real-time Random Cut Forest (RCF) anomaly detection on streaming logs and metrics. ([Source Code](https://github.com))
* [SigNoz](https://signoz.io) - Open-source APM, logs, and distributed tracing platform built on OpenTelemetry and ClickHouse for detecting latency spikes and error anomalies. ([Source Code](https://github.com))
* [Zabbix](https://zabbix.com) - Enterprise open-source monitoring platform supporting baseline anomaly detection functions (`trendavg`, `baselinewma`) and predictive trigger thresholds. ([Source Code](https://github.com))
* [Grafana + Prometheus](https://grafana.com) - Industry-standard open-source observability stack supporting Holt-Winters forecasting, z-score anomaly queries, and AI-assisted alert investigation. ([Source Code](https://github.com))

### Data Observability, Quality & Pipeline Anomaly Detection (Monte Carlo Alternatives)

* [Elementary Data](https://elementary-data.com) - Open-source data observability and dbt-native anomaly detection platform monitoring volume, freshness, schema changes, and distribution drift. ([Source Code](https://github.com))
* [Soda Core](https://soda.io) - Open-source data reliability and testing framework featuring automated anomaly detection checks for data pipelines and warehouses. ([Source Code](https://github.com))
* [Great Expectations](https://greatexpectations.io) - Leading open-source Python framework for validating, documenting, and profiling data to catch pipeline anomalies before they reach production. ([Source Code](https://github.com))
* [Evidently AI](https://evidentlyai.com) - Open-source ML and data monitoring framework for detecting data drift, target drift, and statistical anomalies in production pipelines. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Datadog Machine Learning Insights & Watchdog](https://datadoghq.com) - Cloud-scale observability platform offering algorithmic anomaly detection, outlier detection, forecasting, and Watchdog automated root-cause analysis.
* [Anodot](https://anodot.com) - Autonomous AI-driven business and operational monitoring platform specializing in real-time multivariate time-series anomaly detection and revenue/cost protection.
* [BigPanda](https://bigpanda.io) - AI-powered IT operations and event correlation platform turning noisy infrastructure alerts into actionable incidents with probable root-cause insights.
* [Moogsoft (Dell Technologies)](https://moogsoft.com) - Enterprise AI-driven observability and AIOps platform specializing in alert noise reduction, algorithmic correlation, and early anomaly detection.
* [Dynatrace Davis AI](https://dynatrace.com) - Hypermodal AI engine combining causal, predictive, and generative AI with Smartscape topology to detect anomalies without manual thresholds.
* [New Relic AI](https://newrelic.com) - Full-stack observability platform offering proactive anomaly detection, alert correlation, and generative AI incident diagnostics.
* [Splunk IT Service Intelligence (ITSI)](https://splunk.com) - AIOps and service monitoring solution leveraging machine learning for adaptive thresholding, predictive health scores, and event analytics.
* [Sumo Logic](https://sumologic.com) - Cloud-native log management and observability platform featuring LogReduce, LogCompare, and outlier detection for rapid anomaly isolation.
* [Chronosphere](https://chronosphere.io) - Cloud-native observability platform leveraging AI-assisted root-cause isolation, change-event correlation, and telemetry optimization.
* [Monte Carlo](https://montecarlodata.com) - End-to-end Data Observability platform using machine learning to automatically detect data downtime, freshness, volume, and schema anomalies across warehouses.
* [LogicMonitor Edwin AI](https://logicmonitor.com) - Enterprise AIOps agent that correlates alerts, detects dynamic threshold anomalies, and predicts infrastructure outages.
