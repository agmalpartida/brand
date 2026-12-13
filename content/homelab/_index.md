+++
title = "Homelab"
date = "2026-12-12"
summary = ""
description = "Self-hosted builds, services and experiments."
tags = ["homelab"]
layout = "list"
+++

A compact 9U rack cabinet (Rackmatic) standing on the floor, running a Kubernetes cluster on Raspberry Pi, NFS-backed storage, and a fully segmented UniFi network.

![rack](assets/_index_2026-12-12_16-56-21.png)

Low energy consumption

![energy](assets/_index_2026-12-13_08-26-59.png)

## Hardware

| Component        | Model                                                         | Role                                       |
| ---------------- | ------------------------------------------------------------- | ------------------------------------------ |
| Router / Gateway | Ubiquiti UniFi Dream Machine Pro (UDM Pro)                    | Routing, firewall, VLANs, UniFi controller |
| Core switch      | Ubiquiti UniFi Switch 24                                      | Main LAN switching (patch panel fed)       |
| Access switch    | Ubiquiti UniFi Switch Mini Flex                               | Uplink for Wi-Fi access points             |
| Wi-Fi            | 2x UniFi Access Points                                        | Indoor Wi-Fi coverage                      |
| Outdoor Wi-Fi    | Ubiquiti LOCOM2                                               | Outdoor coverage                           |
| Compute          | Turing Pi cluster board + 4x Raspberry Pi CM4 (8 GB RAM each) | Kubernetes cluster                         |
| Storage          | Asustor Lockerstor 2 AS6602T (2-bay NAS)                      | NFS storage for the cluster                |
| Power            | APC Back-UPS Pro BR900G-GR                                    | UPS protection                             |
| Monitoring       | Rack temperature/humidity display                             | Environmental awareness                    |

## Kubernetes Cluster

- **Board:** [Turing Pi](https://turingpi.com/) cluster board
- **Nodes:** 4x Raspberry Pi Compute Module 4, 8 GB RAM each
- **Orchestration:** Kubernetes
- **Persistent storage:** NFS shares served by the Asustor NAS

## Network

Managed by the UniFi Dream Machine Pro with VLAN-based segmentation:

| VLAN    | Purpose                         |
| ------- | ------------------------------- |
| Default | Main user network               |
| IoT     | Smart-home / electronic devices |
| Cameras | Video surveillance              |

### Wi-Fi

Two UniFi access points (connected via the Switch Mini Flex) broadcast three SSIDs:

- **Main:** primary user network
- **IoT:** isolated network for IoT devices
- **Guest:** isolated guest access

The Ubiquiti LOCOM2 provides outdoor Wi-Fi, also attached to the Mini Flex switch.

## Topology

```
Internet
   |
UDM Pro ---- UniFi Switch 24 ---- Turing Pi (K8s, 4x CM4)
   |                         \--- Asustor NAS (NFS)
   |
Switch Mini Flex ---- 2x UniFi AP (Main / IoT / Guest)
                 \--- LOCOM2 (outdoor Wi-Fi)

APC Back-UPS Pro powers the rack.
```
