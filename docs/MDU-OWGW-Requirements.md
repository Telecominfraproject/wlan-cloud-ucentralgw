# Mango Cloud MDU — OWGW Requirements Specification

**Version:** 0.1  |  **Status:** For engineering review  
**Target repository:** `routerarchitects/ra-wlan-cloud-ucentralgw`  
**Design baseline:** Mango Cloud MDU – Subscriber Lifecycle and Network Activation Design Specification v0.2 (27 November 2026)

## 1. Purpose and scope

Deliver desired OLG configuration from OWPROV and provide reliable, correlated application confirmation. Do not own commercial entitlement, apartment mapping or activation workflow.

This document specifies required behavior, not verified existing functionality. New API paths, schemas and event names are proposed unless identified as existing in the baseline. Implementation details remain subject to contract finalization.

## 2. Functional requirements

### Configuration delivery

- **MDU-GW-01:** Reuse existing uCentral device command path for complete OLG configuration from OWPROV. Maintain command queue, delivery, timeout and retry responsibilities.
- **MDU-GW-02:** Preserve configuration identity and gateway serial correlation across delivery, retry and reconnect; avoid treating queued or delivered command as successful application.
- **MDU-GW-03:** Receive actual OLG configuration application result and publish explicit success/failure semantics. Validate result corresponds to the intended gateway/configuration identity.

### Kafka and reconciliation

- **MDU-GW-04:** Reuse proposed device_event_queue keyed by OLG serial. Publish confirmed application result with serial, configuration identity, timestamp and status; distinguish failure from success.
- **MDU-GW-05:** Support REST reconciliation of missing, ambiguous or failed notifications so MDU/OWPROV can resolve actual applied configuration. Expose sufficient correlation for determining included policy; UUID comparison alone cannot prove apartment policy.
- **MDU-GW-06:** Preserve desired versus applied state correlation with OWPROV; do not overwrite authoritative desired policy or independently determine subscriber entitlement.

### Recovery and compatibility

- **MDU-GW-07:** Handle transient delivery failure, reconnect and timeout without reporting false application. Coordinate retry status so MDU does not duplicate in-flight deployments.
- **MDU-GW-08:** Protect device/control-plane credentials and configuration; use existing authorized service/device communication. Preserve AP/switch and existing gateway configuration behavior.

## 3. Interfaces and communication

| Interface | Requirement |
| --- | --- |
| OWPROV → OWGW | Existing desired configuration delivery path with configuration identity. |
| OWGW ↔ OLG | uCentral configuration and correlated application result. |
| OWGW → Kafka | `device_event_queue`; proposed `unit.configuration_applied` and `unit.configuration_failed`. |
| MDU/OWPROV → reconciliation | Authorized REST lookup for command/application state; exact API TBD. |

Illustrative success event:
```json
{"type":"unit.configuration_applied","timestamp":1795779000,"payload":{"serialNumber":"001122334455","configurationUuid":123456,"status":"SUCCESS"}}
```
Exact failure payload and event contract to be finalized.

## 4. Data ownership and persistence

Retain delivery/application correlation sufficient for recovery; OWPROV owns desired config and MDU owns activation workflow. No new dashboard or billing database.

## 5. Dependencies and implementation boundaries

Depends on OLG truthful application result and OWPROV desired configuration identity. MDU consumes results in its own consumer group. Do not implement bandwidth/expiry enforcement in OWGW.

## 6. Acceptance criteria

| ID | Scenario and expected result |
| --- | --- |
| AC-GW-01 | Queued/delivered but unapplied command never generates success confirmation (P09). |
| AC-GW-02 | Confirmed applied result includes correct serial/config identity; failure clearly reported (P09). |
| AC-GW-03 | Missing/ambiguous notification can be reconciled through authorized lookup. |
| AC-GW-04 | Reconnect, timeout and retry do not falsely complete activation or duplicate unrelated configuration. |
| AC-GW-05 | Concurrent/superseding config results remain distinguishable; MDU can validate required policy (P09–P10). |
| AC-GW-06 | Existing AP/switch/gateway workflows remain compatible. |

## 7. Contract finalization / open items

Verify current OWGW configuration-change event and OLG response semantics; do not assume existing event is application confirmation. Finalize event names/schema, delivery guarantees and REST reconciliation contract.
