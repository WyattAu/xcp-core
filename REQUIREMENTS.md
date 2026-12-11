# Requirements: xcp-core

Contract-level requirements. Measurement requirements follow the estate
measurement standard (MS-1..MS-12): every crate declares its blast-radius
tier, and "not measured" is only allowed when documented here.

## Measurement tier (MS-1)

| Crate | Tier | Why | N/A items |
|-------|------|-----|-----------|
| xcp-core | T2 | protocol library: XCP commands, responses, DAQ lists | MS-5, MS-6, MS-7: no hot path, service or binary |
