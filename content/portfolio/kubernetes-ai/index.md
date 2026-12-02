---
title: "Kubernetes Platform for ML/AI"
date: 2026-11-29
draft: false
categories:
  - kubernetes
tags:
  - ai
  - kubernetes
keywords:
  - ai
summary: "On-Premise Kubernetes Platform for ML/AI with Ambient Service Mesh and External Observability"
comments: false
showMeta: false
showActions: false
---

On-premise Kubernetes architecture designed to serve AI models (LLMs) with GPU isolation, a sidecar-less service mesh, and full observability decoupled from the cluster.

![k8s-inference-platform](assets/kubernetes-platform-ai-on-premise_2026-11-29_15-32-22.png)

---

## Ingress and Networking

- **Edge**: external HTTPS traffic enters through a **Gateway API** (GatewayClass `istio`) and is routed via `HTTPRoute` / `GRPCRoute` to applications and inference endpoints.
- **Platform**: `kube-apiserver` + etcd quorum, **Calico CNI** (Pod CIDR, BGP, eBPF), and deployments via **Helm / Kustomize / YAML**.
- **Service Mesh (Istio Ambient Mode)**: per-node L4 mTLS through **ztunnel** and per-namespace L7 policies via **waypoint proxy**, with no sidecars. East-west traffic is encrypted with mTLS.

## ML/AI (KServe Standard)

- **KServe 0.17** (`InferenceService` / `LLMInferenceService`) reconciles the **predictor pods** running **vLLM / HF Transformers**.
- **HAMi** provides the vGPU device plugin (`nvidia.com/gpu`) with memory and SM isolation.
- **KEDA** scales from 0 to N based on `queue_depth` and TTFT metrics.
- **TLS**: **cert-manager** issues wildcard certificates via ACME / Let's Encrypt.
- **Models**: pulled from **HuggingFace** (public) or **Nexus** (private) and cached on persistent volumes.

## External Services

- **PostgreSQL**: **PgBouncer** as connection pooler, **PostgreSQL** primary/replicas, and backups with **pgBackRest**.
- **Ceph 20.2**: RBD (RWO), CephFS (RWX), and RGW storage, provisioned through PVCs via **ceph-csi v3.16**.
- **Monitoring**:
  - **Prometheus** (metrics, scraping the cluster, Ceph, PostgreSQL, and the mesh) with **AlertManager** for alerting.
  - **Loki** for logs and **Tempo** for traces.
  - **OTel Collector** (OTLP:4318) receives telemetry from applications and the mesh.
  - **Grafana** unifies metrics, logs, and traces.
