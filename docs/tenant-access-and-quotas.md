# Tenant access and quotas

## Reported scope and design intent

The self-hosted MinIO Community integration addressed authenticated S3 operations for multiple tenants alongside public content delivery. Tenant-specific permissions and capacity management were requirements. The intended boundary is that authenticated storage operations remain subject to storage access policies, while only objects designated for public delivery are exposed through the CDN.

The retained records do not establish the actual tenant-to-bucket mapping, identity provisioning, policy statements or configured quota values. This document does not claim that cross-tenant isolation or private-object protection was verified.

## Quota investigation

Historical engineering notes describe a discrepancy involving quota representation in the management console. Configuration, enforcement and display are separate concerns:

| Concern | Meaning | Evidence status |
| --- | --- | --- |
| Configuration | The quota reported by the storage CLI/API | Exact configured values and original output unavailable |
| Enforcement | Behavior of writes that would exceed the quota | Not established |
| Display | How the console represents the configured limit | Previously unresolved |

Decimal GB and binary GiB can represent the same byte count differently; comparing units and refresh behavior was a proposed diagnostic step, not a confirmed root cause. No console patch or successful resolution is established by the retained records.

## Proposed verification — not test results

In an isolated test environment, use synthetic tenant identities and objects to check authorized access, denied cross-tenant access, public/private object separation, reported quota values and over-quota write behavior. Compare CLI/API and console representations using the same units.

See [validation and evidence status](validation.md) for the outstanding checks. No credentials, actual policies or client details are published.
