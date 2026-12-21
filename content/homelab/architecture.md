+++
title = "Architecture at Home "
date = "2026-12-21"
summary = "Traefik Gateway API on Kubernetes (k3s): public apps through Cloudflare Tunnel, lab apps over LAN, NFS storage, external PostgreSQL and observability."
tags = ["homelab","kubernetes","cloudflare","traefik","gateway-api","observability","grafana","prometheus","loki"]
+++

Public traffic arrives at the Cloudflare edge, travels down the shared tunnel and reaches the home network through the UDM Pro. The entry point into Kubernetes is the Gateway API; the `cloudflared` replicas are ordinary Kubernetes services (namespace `cloudflared`) behind it. Lab traffic also passes through the UDM Pro and stays on the LAN.

![architecture](assets/architecture_2026-12-21_09-32-52.png)

The diagram is read top to bottom: users, the two entry paths, edge routing, workloads, and finally storage, database and observability.

## Ingress paths

| Scope       | Hostnames                     | Path                                                                                   | TLS                                      |
| ----------- | ----------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------- |
| Public apps | `<app>.albertogalvez.com`     | Internet -> Cloudflare edge -> tunnel -> UDM Pro -> Gateway `websecure` (entry point) -> cloudflared x2 (Kubernetes services) -> pods | Cloudflare edge certificate              |
| Lab apps    | `<app>.lab.albertogalvez.com` | LAN -> UDM Pro -> `192.168.1.71` -> Gateway `websecure` -> pods                        | Let's Encrypt wildcard from cert-manager |

### Public apps

- **Cloudflare edge** terminates TLS for `*.albertogalvez.com`; the DNS zone lives only on Cloudflare and no ports are opened at home.
- A single **Cloudflare Tunnel** is initiated outbound from inside the cluster by two **cloudflared** replicas (`cloudflared #1`, `cloudflared #2`), deployed as Kubernetes services in namespace `cloudflared`.
- Tunnel traffic reaches the home network through the **UDM Pro** (NAT/firewall) and enters Kubernetes through the Gateway's `websecure` listener — the cluster entry point.
- Behind the Gateway sit the **cloudflared** services, which forward public hostnames to the app Services; a few hostnames are pointed directly at their cluster Services.

### Lab apps

- **UDM Pro** handles NAT, firewall and DNS for the LAN. Clients reach the Gateway at `192.168.1.71` over HTTPS; public tunnel traffic also passes through it.
- **CoreDNS** (running in Docker on the Asustor NAS) serves the `*.lab.albertogalvez.com` zone; the UDM Pro forwards those queries to it and it resolves them to `192.168.1.71`.

## Edge: Gateway API + TLS

There is a single **Gateway** (`traefik-gateway` in namespace `default`) implemented by **Traefik** (`GatewayClass: traefik`):

- `web` — HTTP port `80`, redirects to HTTPS with `308`.
- `websecure` — HTTPS port `443`, TLS mode `Terminate` using the Secret `wildcard-albertogalvez` (`allowedRoutes` from all namespaces).
- `HTTPRoute` resources attach to `websecure` and split traffic by hostname: public hostnames (`*.albertogalvez.com`) and lab hostnames (`*.lab.albertogalvez.com`).

**TLS** is issued by **cert-manager** through the `ClusterIssuer` `letsencrypt-dns01` (DNS-01 challenge via Cloudflare, no inbound access required). One wildcard certificate covers `albertogalvez.com`, `*.albertogalvez.com` and `*.lab.albertogalvez.com`; using one certificate and one listener avoids Traefik's SNI/TLS-options election returning `421 Misdirected Request` across overlapping listeners.

## Workloads & Services

- The Kubernetes (k3s) cluster runs on three nodes at `192.168.1.71`, `192.168.1.72` and `192.168.1.73`; `192.168.1.71` is the Traefik load-balancer IP reachable from the LAN.
- The **Gateway API** (`traefik-gateway`, namespace `default`) is the entry point into the cluster; the **cloudflared** replicas (namespace `cloudflared`) are Kubernetes services behind it.
- Gateway `HTTPRoute`s route to Kubernetes **Services**, which fan out to application **pods** (public and lab apps deployed with Helm, Kustomize or plain YAML).
- **Nexus** acts as the private registry feeding the workloads.

## Storage

- Application pods mount **PVCs** provisioned by `nfs-subdir-external-provisioner` from the **Asustor NAS** (`192.168.1.100`) over NFS.

## External PostgreSQL stack

- Pods connect through **PgBouncer** (`192.168.1.100`) as connection pooler to **PostgreSQL** (`192.168.1.100`).
- Backups are written by **pgBackRest** to its repository at `192.168.1.54`.
- PostgreSQL exposes metrics to Prometheus (dotted line in the diagram).

## Observability

- **Prometheus** scrapes metrics from the cluster and PostgreSQL and sends alerts to **AlertManager**.
- **Loki** collects logs.
- Applications send traces over **OTLP** (`4318`) to the **OpenTelemetry Collector**, which forwards them to **Tempo**.
- **Grafana** unifies metrics, logs and traces as the single dashboard.

Dotted lines in the diagram represent passive or scraped flows (metrics, logs, OTLP), while solid lines are request paths.
