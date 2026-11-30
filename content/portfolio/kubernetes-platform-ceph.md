---
title: "Kubernetes HA with Ceph Storage"
date: 2026-11-29
draft: false
categories:
  - kubernetes
tags:
  - ai
  - kubernetes
keywords:
  - ai
summary: ""
comments: false
showMeta: false
showActions: false
---

This diagram shows a Kubernetes cluster with co-located Ceph storage (deployed via cephadm and ceph-csi v3.16.2), exposed to clients through Keepalived VIPs and HAProxy.

![k8s-ha](assets/kubernetes-platform-ceph_2026-11-30_15-58-09.png)

## Clients

- **kubectl** (cluster admin) accesses the Kubernetes API on port `8444`.
- **Dashboard browser** accesses the Ceph Dashboard on port `8444`.
- **S3 client** (`s3admin`) accesses object storage on port `8444`.

## Keepalived VIPs + HAProxy (`enp1s0f0`)

| VIP            | Address              | VRID           | Backend                                    |
| -------------- | -------------------- | -------------- | ------------------------------------------ |
| VIP K8s API    | `192.168.90.74:8443` | VI_1 · VRID 51 | kube-apiserver `:6443`                     |
| VIP Ceph / RGW | `192.168.90.75:8444` | VI_2 · VRID 52 | Ceph Dashboard (`:8444`) and RGW (`:7443`) |

## Kubernetes Infrastructure

- **Masters x3** (control plane + MON + MGR + OSD, co-located):
  - `kubepro01` 192.168.90.71
  - `kubepro02` 192.168.90.69
  - `kubepro03` 192.168.90.70
- **Control plane components:** kube-apiserver `:6443` plus etcd x3 (raft quorum).
- **Workers x2** (workloads + OSD):
  - `kubepro04` 192.168.90.72
  - `kubepro05` 192.168.90.73
- Masters and workers communicate via kubelet, with pod networking handled by the CNI.

## Workloads + Red (Network)

- **Calico CNI:** `10.244.0.0/16`, eBPF dataplane, BGP.
- **MetalLB:** LoadBalancer pool `192.168.90.200-250`.
- **App pod (RWO):** PVC bound to the `ceph-rbd` StorageClass.
- **App pod (RWX):** PVC bound to the `ceph-fs` StorageClass.

## Ceph Services (cephadm + ceph-csi v3.16.2)

- **StorageClass `ceph-rbd`** (RWO, default): provisioner `rbd.csi.ceph.com`, pool `kubernetes`.
- **StorageClass `cephfs`** (RWX): provisioner `cephfs.csi.ceph.com`, filesystem `ceph-filesystem`.
- **MGRs x2** (`:8080`): active on `kubepro01`, standby on `kubepro02`. Handle the PG balancer and the dashboard.
- **MONs x3** (`:6789`): `kubepro01-02-03`, paxos quorum, maintain the cluster map.
- **Dashboard:** `ceph01-vip.dev.sigmacognition.ai:8444`.
- **RGW x2** (`:7443` SSL): realm `sigma`, zone `omega`.

## Ceph Data Plane

| Pool               | Configuration      | Purpose              |
| ------------------ | ------------------ | -------------------- |
| `kubernetes`       | 3-replica · 32 PGs | K8s RWO PVs (RBD)    |
| `cephfs-data`      | EC 3+2 · 32 PGs    | K8s RWX PVs (CephFS) |
| `rgw.buckets.data` | EC 3+2             | S3 object storage    |

- **OSDs x5** (`:6800-6810`): 1x `nvme0n1` per node (`kubepro01-05`), 8.5 TB raw, 5.1 TB usable with EC 3+2.

## Data Flows

- **RBD I/O:** `ceph-rbd` StorageClass → `kubernetes` pool.
- **CephFS I/O:** `cephfs` StorageClass → `cephfs-data` pool.
- **Bucket I/O:** RGW → `rgw.buckets.data` pool.
- **PG balancer:** MGRs balance placement groups across the pools.
- **Cluster map:** MONs distribute the cluster map to the MGRs and OSDs.
- **PVC bind:** application pods claim volumes through the StorageClasses.
