+++
title = "LLM App Observability Pipeline"
date = "2026-11-29"
tags = ["observability","otel","llm"]
summary = "Trace prompts, latencies, and outcomes across services."
+++

Lorem ipsum dolor sit amet, consectetur adipiscing elit.  
Highlights:
- OpenTelemetry SDKs emit traces/metrics from gateway, orchestrator, and tools
- Collector routes to Tempo/Jaeger (traces) and Prometheus (metrics)
- Redaction at source for PII; dashboards surface quality and cost KPIs
