# Daybook — Android Software Design Description (SDD)

**Document:** SDD-AND-JRN-001 | **Version:** 1.0.0 | **Status:** Proposed / engineering review  
**Date:** 2027-01-01 | **Reference:** IEEE 1016-2009 design-viewpoint approach and RFC-style normative requirements

This is the complete proposed architectural handoff for an original privacy-first, offline-first Android personal journal. It is a design specification, not an implemented or tested application. Code is illustrative Kotlin/SQL unless explicitly designated a protocol invariant. IEEE 1016-2009 is an inactive-reserved reference; no formal certification is claimed.

## Review order

| Section | Document | IEEE design concerns |
|---|---|---|
| 0–1 | [Architecture, decisions and C4](01-system-architecture.md) | Context, composition, patterns, state dynamics |
| 2 | [Gradle modules and dependency boundaries](02-modularization.md) | Dependency, structure, resources |
| 3 | [Encrypted Room schema and FTS5](03-database.md) | Information, persistence |
| 4 | [UML and Kotlin contracts](04-kotlin-contracts.md) | Logical structure, interface, algorithms |
| 5 | [Critical flow sequence diagrams](05-sequences.md) | Interaction and state dynamics |
| 6 | [Compose navigation and MVI](06-compose-udf.md) | Interface, state dynamics |
| 7 | [Security, privacy, sync protocol and NFRs](07-security-and-nfr.md) | Constraints, resources, security |
| 8–14 | [Delivery, testing, CI and acceptance](08-delivery-and-acceptance.md) | Verification, traceability, governance |

## Review gates

- [ ] Architecture and module boundaries approved.
- [ ] Room + SQLCipher + FTS5 compatibility demonstrated on Android.
- [ ] Physical schema and custom FTS triggers verified.
- [ ] Vault close/key-unwrapping and E2EE cryptographic protocol independently reviewed.
- [ ] Conflict-preserving causal semantics and failure recovery verified.
- [ ] Platform permissions and Play policy reviewed at release.
- [ ] Performance targets, scope and milestone assumptions approved.

No production release is authorized by merging this documentation. Do not weaken cryptographic protection to meet a deadline. Minimum API 30, custom REST adapter, foreground-only location and sync deferred while locked are proposed decisions requiring approval.

## Normative terminology

**SHALL/MUST** mandatory; **SHALL NOT/MUST NOT** forbidden; **SHOULD** expected unless an ADR approves an exception; **MAY** optional. ADR = architecture decision record. DoD = definition of done. NFR = nonfunctional requirement.

## Primary references

- [IEEE 1016-2009](https://ieeexplore.ieee.org/document/5167255)
- [Room releases](https://developer.android.com/jetpack/androidx/releases/room)
- [Room 3 and FTS5](https://developer.android.com/jetpack/androidx/releases/room3)
- [SQLCipher Android](https://github.com/sqlcipher/sqlcipher-android)
- [SQLCipher API](https://www.zetetic.net/sqlcipher/sqlcipher-api/)
- [SQLite FTS5](https://sqlite.org/fts5.html)
- [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work)
- [Navigation type safety](https://developer.android.com/guide/navigation/design/type-safety)
- [Android Keystore / authentication](https://developer.android.com/privacy-and-security/keystore)
- [Tink Streaming AEAD](https://developers.google.com/tink/streaming-aead)
- [Tink Hybrid Encryption](https://developers.google.com/tink/hybrid)
- [Google Play permissions](https://support.google.com/googleplay/android-developer/answer/16558241)
- [Target SDK requirements](https://developer.android.com/google/play/requirements/target-sdk)

Changes to the approved baseline require an ADR, impact assessment and updated acceptance tests.
