+++
title = "Event-driven Analytics on AWS"
date = "2026-11-29"
tags = ["aws","serverless","architecture"]
summary = "Streaming ingestion to near-real-time dashboards with durable storage."
+++

Lorem ipsum dolor sit amet, consectetur adipiscing elit.  
Highlights:
- Ingestion: API Gateway → Lambda → Kinesis Data Streams  
- Processing: Lambda consumers → S3 data lake (parquet)  
- Query: Athena/Glue → QuickSight dashboards  

Notes: Secure by default (KMS, least-privileged IAM), IaC with OpenTofu, end-to-end metrics and traces.
