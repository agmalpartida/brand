---
title: "PostgreSQL Backup Architecture"
date: 2026-11-30
draft: false
categories:
  - postgres
tags:
  - databases
keywords:
  - pgbackrest
summary: ""
comments: false
showMeta: false
showActions: false
---

This diagram shows a PostgreSQL 17 primary node fronted by pgBouncer, with continuous WAL archiving and scheduled backups to two repositories: a primary repository (AWS S3 and NFS) and a secondary backup host over SSH.

![postgres-pgbackrest](assets/postgresql-backup-incremental_2026-11-30_16-03-38.png)

---

## Applications / Clients

- **App clients** connect to pgBouncer on port `:6432` using transaction pool mode.

## Primary Node (`psqldev01` - 192.168.90.184)

| Component                      | Details                                                                                                               |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| **pgBouncer**                  | `:6432`, transaction mode, `max_client_conn` 1000, pool size 25                                                       |
| **PostgreSQL 17 (RW)**         | `:5432`, listening on `127.0.0.1` only, `wal_level=replica`, `archive_mode=on`, `archive_timeout=3600s`               |
| **pgBackRest** (repo1 + repo2) | Stanza `main`, full backup at 02:00, incremental every 6h (systemd), encryption, `zst-3` compression, `process-max=4` |

**Flow:** App clients → pgBouncer (`:6432` pool) → PostgreSQL (`:5432` local) → pgBackRest (`archive-push` WAL).

## Primary Backup Repository (repo1)

### AWS S3

- **Bucket `pgbackrest-backups`:** path `pg-cluster/`, region `eu-west-1`, access via IAM instance role (no credentials stored).
- **S3 Glacier:** archival tier, reached through a lifecycle policy.

### NFS / POSIX

- **NFS share** mounted read-write at `/mnt/pgbackrest`, containing `backup/` and `wal-archive/`.

Both targets receive **full + incremental** backups, encrypted and compressed with zstd.

## Secondary Backup Host (`backupdev01` - 192.168.90.24)

- **pgBackRest (repo2):** stanza `main`, local secondary repository, with restore and info scripts.
- **Local storage:** `/var/lib/pgbackrest`, with `backup-secondary/` and `wal-archive/`.
- Connected from the primary over **SSH (Ed25519)**, carrying full + incremental backups, encrypted and compressed with zstd, written locally on the host.

## Data Flows

- **Client traffic:** `:6432` pool → `:5432` local.
- **WAL archiving:** PostgreSQL → pgBackRest via `archive-push`.
- **repo1 (S3):** full + incremental, encrypted, zstd; lifecycle policy moves older data to Glacier.
- **repo1 (NFS):** full + incremental, encrypted, zstd.
- **repo2:** SSH Ed25519 to the secondary host, full + incremental, encrypted, zstd, local write.
