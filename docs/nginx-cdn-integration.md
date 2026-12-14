# NGINX CDN integration

## Reported work

The case documents work integrating self-hosted MinIO S3-compatible storage with NGINX-based content delivery. The documented design separates authenticated S3 API operations from public HTTP delivery. Historical notes reference investigation of API/object paths and cache behavior, but the final deployed configuration and original command outputs are unavailable.

## Design intent

| Request path | Intended handling |
| --- | --- |
| Authenticated S3 API | Preserve signed request semantics and apply storage permissions; do not treat authenticated responses as shared public cache content. |
| Public HTTP delivery | Serve only objects deliberately designated for public access, with separate cache eligibility and request handling. |

Caching is not an authorization mechanism. Public access must be established at the appropriate access boundary, independently of cache behavior. Exact production routing, cache keys, retention settings and invalidation behavior are not established by the retained records.

## Sanitized illustration

See the existing [illustrative NGINX configuration](../examples/nginx-public-delivery.conf). It is a synthetic, public-only delivery example, not recovered production configuration and not runtime-tested. It assumes a public-only upstream and rejects requests containing authorization headers, cookies or query strings. It must not be connected to an unrestricted private S3 endpoint.

## Validation status

Historical cache evidence is referenced, but exact MISS/HIT output is unavailable. No cache hit rate, performance gain, private-object protection or successful runtime test is claimed.

Proposed checks include authorized S3 upload/download, public object retrieval, repeat eligible public requests with cache-status inspection and negative access tests for private objects. See [validation and evidence status](validation.md) for the evidence register and [logical architecture](architecture.md) for the request paths.
