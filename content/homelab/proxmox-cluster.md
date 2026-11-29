+++
title = "Proxmox Cluster – HA and Storage"
date = "2026-11-29"
summary = "3-node cluster, Ceph-backed storage, and HA VMs."
tags = ["homelab","proxmox","ceph"]
+++

Lorem ipsum dolor sit amet. Notes:
- 3x mini‑PC nodes, VLAN trunking, bonded uplinks
- Ceph pool for VMs/CTs, per‑service backups (restic)
- Observability: node_exporter + Prometheus + Grafana
