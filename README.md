# IP-009: Self-Hosted Multi-Tenant S3 Object Storage & NGINX CDN

An anonymized infrastructure case study using MinIO Community and NGINX.

## Problem

A self-hosted object storage service needed to support authenticated S3 operations for multiple tenants while also delivering content intended for public access. Storage operations and public delivery have different access-control and caching requirements.

## My contribution

I worked on integrating MinIO S3-compatible object storage with NGINX-based content delivery. The design separated two request paths:

- Authenticated storage operations: S3 client → S3 API → MinIO.
- Public content delivery: HTTP client → NGINX CDN → objects designated for public delivery in MinIO.

Keeping these paths separate lets the design apply access controls to storage operations and caching rules to public delivery independently. This was self-hosted MinIO, not AWS S3.

## Evidence and scope

This write-up documents the integration and its design rationale. It does not claim verified tenant isolation, quota enforcement, cache hit rates, or performance gains. Client identifiers, endpoints, credentials, and deployment-specific access rules are omitted.

## How this differs from IP-001

[IP-001](https://github.com/minnthuwinn/multi-site-video-streaming-infrastructure) covers NFS-backed live streaming and video delivery. IP-009 focuses on S3-compatible object storage and the boundary between authenticated storage operations and public HTTP delivery.
