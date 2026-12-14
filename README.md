# IP-009 — Self-Hosted Multi-Tenant S3 Object Storage & NGINX CDN

An anonymized professional infrastructure case study using MinIO Community and NGINX.

## Problem

A self-hosted object storage service needed to support authenticated S3 operations for multiple tenants while also delivering content intended for public access. Storage operations and public delivery have different access-control and caching requirements.

## My contribution and engineering decision

I worked on integrating MinIO S3-compatible object storage with NGINX-based content delivery. The design separated two request paths:

- Authenticated storage operations: S3 client → S3 API → MinIO.
- Public content delivery: HTTP client → NGINX CDN → objects designated for public delivery in MinIO.

Separating these paths allows storage access controls and public caching rules to be managed independently. Authentication and object permissions remain storage concerns; a CDN cache is not an authorization mechanism. This was self-hosted MinIO, not AWS S3.

## Logical architecture

The following diagram illustrates the documented request paths, not the physical deployment or verified tenant isolation.

```mermaid
flowchart LR
    A["Authenticated S3 client"] --> B["S3 API"]
    C["Public HTTP client"] --> D["NGINX CDN"]
    B --> E["MinIO object storage"]
    D -->|"Designated public objects"| E
```

## Testing and evidence

Historical engineering notes reference investigation of API/object delivery paths, caching and bucket quota display. Original command outputs are not available in the retained evidence, so no individual test is represented as passed. Quota configuration, enforcement and console display are distinct concerns; the display issue was unresolved in the retained notes.

See [validation and evidence status](docs/validation.md) for the distinction between reported work, investigation and unverified checks.

## Supporting material

- [Architecture and design rationale](docs/architecture.md)
- [Tenant access and quotas](docs/tenant-access-and-quotas.md)
- [NGINX CDN integration](docs/nginx-cdn-integration.md)
- [Illustrative sanitized NGINX configuration](examples/nginx-public-delivery.conf) — newly constructed example, not recovered production configuration or runtime-tested evidence.
- [Validation and evidence status](docs/validation.md)

## How this differs from IP-001

[IP-001](https://github.com/minnthuwinn/multi-site-video-streaming-infrastructure) covers live streaming, NFS-backed video-on-demand delivery and distributed CDN caching. IP-009 focuses on S3-compatible object storage, multi-tenant requirements and the boundary between authenticated storage operations and public HTTP delivery.

## Scope and confidentiality

Client identifiers, endpoints, credentials and deployment-specific access rules are omitted. This case does not claim verified tenant isolation, quota enforcement, cache hit rates, performance gains or high availability.
