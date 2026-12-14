# Logical architecture and design rationale

The documented integration distinguishes authenticated S3 operations from public HTTP content delivery.

| Path | Purpose | Design consideration |
| --- | --- | --- |
| S3 API | Authenticated storage operations | Preserve request signing and enforce permissions at the storage service. |
| NGINX CDN | Delivery of designated public objects | Limit cache eligibility to public representations; do not use caching as authorization. |

Multi-tenancy and capacity management were project requirements. Exact tenant provisioning, policy configuration, storage topology and quota enforcement are not established by the available records.

The [NGINX example](../examples/nginx-public-delivery.conf) is a newly constructed, synthetic illustration of a separate public-only delivery path, not a copy of production configuration. Its upstream must expose only intentionally public content, and access restrictions must be independently tested before deployment.
