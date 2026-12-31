# 8–14. Vendor milestones, verification, CI/CD and handover

## 8. Milestone roadmap

Indicative 18–24 weeks for experienced team: principal architect/lead 1, senior Android 2, backend/sync 1, QA 1, UX 0.5–1, security and DevOps part-time. Estimates require product/contract approval. Encryption is mandatory from MVP; never postpone to later security hardening.

~~~mermaid
gantt
    title Proposed Daybook roadmap (relative duration)
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Foundation
    M0 architecture spike :m0, 2027-01-04, 14d
    section Offline
    M1 encrypted offline MVP :m1, after m0, 35d
    M2 security and recovery :m2, after m1, 21d
    section Optional capabilities
    M3 E2EE sync :m3, after m2, 35d
    M4 local suggestions :m4, after m3, 28d
    section Release
    M5 hardening and release :m5, after m4, 35d
~~~

Dates illustrate sequence only, not approved commitments.

### M0 — foundation and compatibility (2 weeks)

SDD/ADRs, module/build/Hilt/CI, design system, real-device SQLCipher+Room+FTS5 spike, biometric root unwrap, Tink streaming AEAD, encrypted migration fixture.

| ID | Acceptance evidence |
|---|---|
| M0-AC-001 | Clean repository build, documented commands |
| M0-AC-002 | Module dependency enforcement |
| M0-AC-003 | encrypted DB opens with correct secret |
| M0-AC-004 | wrong secret fails safely |
| M0-AC-005 | actual MATCH query on encrypted SQLCipher FTS5 |
| M0-AC-006 | Arabic/English fixtures search |
| M0-AC-007 | biometric CryptoObject unwrap verified |
| M0-AC-008 | media encryption/decryption integrity |
| M0-AC-009 | ABI/16KB native packaging |
| M0-AC-010 | DB/WAL inspection shows no plaintext fixture |

Exit: no unencrypted substitute or weakened key protection; resolve incompatibility by approved ADR.

### M1 — encrypted offline MVP (5 weeks)

Onboarding, local vault, rich editor, photos/video/audio, tags, mood, favorite, timeline, details, FTS, encrypted drafts, trash, basic local export.

| ID | Acceptance evidence |
|---|---|
| M1-AC-001 | launch in airplane mode |
| M1-AC-002 | create/edit/search/delete offline |
| M1-AC-003 | committed content survives process termination |
| M1-AC-004 | successfully persisted draft restored |
| M1-AC-005 | media accessible after original URI expires |
| M1-AC-006 | interrupted import no visible corrupt entry |
| M1-AC-007 | encrypted object/thumbnail inspection |
| M1-AC-008 | tags/mood consistent with heads |
| M1-AC-009 | deleted entry hidden from timeline/search |
| M1-AC-010 | FTS after create/edit/delete/restore |
| M1-AC-011 | Arabic RTL, font scale and screen reader |
| M1-AC-012 | local-only build no unauthorized network |

Exit: offline demonstration and persistence-integrity evidence.

### M2 — security and recovery (3 weeks)

Final Keystore, biometric and approved credential fallback, locking lifecycle, secure display, recovery code, portable backup/restore, rotation/invalidation, threat review.

| ID | Acceptance evidence |
|---|---|
| M2-AC-001 | Lock closes SQLCipher access |
| M2-AC-002 | Workers cannot acquire locked session |
| M2-AC-003 | private routes cannot bypass lock |
| M2-AC-004 | auth cancellation remains locked |
| M2-AC-005 | enrollment change recovery behavior |
| M2-AC-006 | valid recovery restores correct root |
| M2-AC-007 | wrong/tampered recovery rejected |
| M2-AC-008 | backup restores clean installation |
| M2-AC-009 | Android cloud/device-transfer backup exclusions |
| M2-AC-010 | no plaintext in logcat saved state WorkManager input |
| M2-AC-011 | interruption-safe key rotation |
| M2-AC-012 | independent cryptographic review approval |

Exit: zero unresolved critical/high security findings.

### M3 — optional E2EE synchronization (5 weeks)

Cloud identity, protocol/adapter, transactional outbox, WorkManager, media transfer, causal revisions, conflict UI, enrollment/revocation, sync settings, cloud/account deletion.

~~~mermaid
sequenceDiagram
    participant A as Device A
    participant S as Opaque server
    participant B as Device B
    A->>S: Upload R1 encrypted
    B->>S: Fetch R1
    Note over A,B: Both offline
    A->>A: Create R2
    B->>B: Create concurrent R3
    Note over A,B: Connectivity returns
    A->>S: Upload R2
    B->>S: Upload R3
    S-->>A: Deliver R3
    S-->>B: Deliver R2
    A->>A: Preserve heads R2 R3
    B->>B: Preserve heads R2 R3
    A->>A: Explicit resolution R4
    A->>S: Upload R4
    S-->>B: Apply dominating R4
~~~

| ID | Acceptance evidence |
|---|---|
| M3-AC-001 | local save despite backend outage |
| M3-AC-002 | sync resumes after connection + unlock |
| M3-AC-003 | repeated upload no duplicate |
| M3-AC-004 | lost server ack no loss/duplication |
| M3-AC-005 | concurrent edits retain both |
| M3-AC-006 | deletion conflict remove-wins visibility |
| M3-AC-007 | replica convergence after resolution |
| M3-AC-008 | resumable media transfer |
| M3-AC-009 | tampered ciphertext/invalid signature rejected |
| M3-AC-010 | server inspection no journal plaintext/raw DEK |
| M3-AC-011 | unauthorized device cannot get vault key |
| M3-AC-012 | revoked device cannot receive new epoch |
| M3-AC-013 | disable sync prevents new automatic requests |
| M3-AC-014 | re-enable preserves offline changes |
| M3-AC-015 | cross-account access denied |
| M3-AC-016 | cloud-data/account deletion path |

Controlled healthy network, unlocked vault, <=20 text ops: >=95% within 5s from worker start, excluded OS scheduling. Exit: independently reviewed E2EE protocol, failure injection and multi-device convergence.

### M4 — smart suggestion engine (4 weeks)

Strategy providers (approved photo, foreground location, Health Connect, calendar, reflection), ranking/normalization/dedup, privacy settings, mood and writing insights.

| ID | Acceptance evidence |
|---|---|
| M4-AC-001 | local generation without network |
| M4-AC-002 | disabled providers never collect |
| M4-AC-003 | permission denial does not crash |
| M4-AC-004 | independent provider failure isolated |
| M4-AC-005 | expired candidates excluded |
| M4-AC-006 | accepted/dismissed suppression |
| M4-AC-007 | deterministic ranking |
| M4-AC-008 | revocation purges derived cache |
| M4-AC-009 | no raw health/location histories persisted |
| M4-AC-010 | lock cancels acquisition |
| M4-AC-011 | missing Health Connect no journal degradation |
| M4-AC-012 | no unapproved broad media/background location in release |
| M4-AC-013 | accept creates valid encrypted draft |

Exit: local, permission-aware, no remote AI, no raw source payloads synced.

### M5 — release (5 weeks)

Regression, Baseline Profiles, physical benchmark, accessibility and localization, migration, dependency/license/SBOM, independent security tests, release AAB, Play declarations, operational and engineering transfer.

| ID | Acceptance evidence |
|---|---|
| M5-AC-001 | mandatory acceptance tests |
| M5-AC-002 | performance NFRs physical device |
| M5-AC-003 | zero unresolved critical/high findings |
| M5-AC-004 | merged manifests minimal permissions |
| M5-AC-005 | signed AAB and packaging |
| M5-AC-006 | 16 KB compatibility |
| M5-AC-007 | migration paths supported historical versions |
| M5-AC-008 | SBOM delivered |
| M5-AC-009 | privacy and permission declarations reviewed |
| M5-AC-010 | customer owns source/build/deployment |

Play review approval external; vendor responsible for compliant submission and attributable remediation, cannot guarantee third-party approval.

## 9. Testing strategy

JUnit5 pure Kotlin unit/property tests; kotlinx-coroutines-test and Turbine; hand-written fakes or MockK; Robolectric for selected JVM Android components; AndroidX instrumentation (JUnit4 where required), Compose UI tests, Room migration fixtures, WorkManager testing, MockWebServer, Macrobenchmark/BaselineProfile. No JVM/emulator-only claim for real SQLCipher/Keystore/biometric/native perf. 

| Scope | Line coverage target |
|---|---|
| Domain | >=90% plus critical branches |
| Conflict policy | >=95% property permutations |
| Ranking | >=90% |
| Reducer | >=85% |
| Repository orchestration | >=85% |
| Security orchestration | >=90% plus physical tests |
| Overall eligible Kotlin | >=80% excluding approved generated code |

~~~kotlin
class VectorClockPolicyTest {
    private val a=DeviceId("a")
    private val b=DeviceId("b")
    private val policy=DefaultVectorClockPolicy()
    @Test fun before() {
        assertEquals(CausalRelation.BEFORE,
            policy.compare(VectorClock(mapOf(a to 1L)),VectorClock(mapOf(a to 2L))))
    }
    @Test fun concurrent() {
        assertEquals(CausalRelation.CONCURRENT,
            policy.compare(VectorClock(mapOf(a to 2L)),VectorClock(mapOf(a to 1L,b to 1L))))
    }
    @Test fun mergeDominatesInputs() {
        val x=VectorClock(mapOf(a to 2L)); val y=VectorClock(mapOf(b to 3L))
        val z=policy.merge(x,y)
        assertEquals(CausalRelation.AFTER,policy.compare(z,x))
        assertEquals(CausalRelation.AFTER,policy.compare(z,y))
    }
}
class SuggestionRankerTest {
    private val ranker=HeuristicSuggestionRanker()
    @Test fun maxScore() {
        assertEquals(1.0,ranker.score(RankingFeatures(1.0,1.0,1.0,1.0,1.0)),0.000001)
    }
    @Test fun minScore() {
        assertEquals(0.0,ranker.score(RankingFeatures(0.0,0.0,0.0,0.0,0.0)),0.000001)
    }
}
@Test fun repositoryEmitsSavedEntry()=runTest {
    repository.observeEntries(EntryFilter()).test {
        assertTrue(awaitItem().isEmpty())
        assertTrue(repository.save(testSaveCommand) is Outcome.Success)
        assertEquals(1,awaitItem().size)
        cancelAndIgnoreRemainingEvents()
    }
}
class JournalScreenTest {
    @get:Rule val composeRule=createComposeRule()
    @Test fun createEntryEmitsIntent() {
        var intent: JournalIntent?=null
        composeRule.setContent {
            JournalTheme { JournalScreen(JournalUiState(loading=LoadStatus.READY,
                isEmpty=true),onIntent={intent=it}) }
        }
        composeRule.onNodeWithTag("create_entry").performClick()
        assertEquals(JournalIntent.CreateEntry,intent)
    }
}
~~~

Property tests merge commutative/associative/idempotent, random permutation of same authorized revisions yields same heads; duplicate, stale, concurrent delete, conflicting edit, checkpoint and compaction; non-finite ranking inputs, expiry and suppression. Flow initial/update/error/cancellation/lifecycle and no stale plaintext after lock. UI: first onboarding, empty, create edit media cancel, autosave/navigation, search/filter, deletion, conflicts, lock, permission denial, landscape/dark/large font/RTL/TalkBack.

### Security integration matrix

| ID | Verification |
|---|---|
| ST-001 | wrong DB key fails |
| ST-002 | DB no recognizable fixture plaintext |
| ST-003 | WAL/temp no plaintext |
| ST-004 | tampered AEAD ciphertext rejected |
| ST-005 | wrong AAD fails |
| ST-006 | truncated stream fails |
| ST-007 | substituted/reordered segment fails |
| ST-008 | lock denies/drains leases |
| ST-009 | biometric key invalidation recovery |
| ST-010 | wrong recovery material fails |
| ST-011 | process death doesn't restore unlocked authorization |
| ST-012 | deep link cannot bypass lock |
| ST-013 | account auth alone doesn't decrypt |
| ST-014 | revoked membership rejected |
| ST-015 | signature and operation ID verified |
| ST-016 | export URI only authorized scope |
| ST-017 | logcat sanitized |
| ST-018 | backup and restore verified |

Failure injection: before/after transaction vs before WorkManager enqueue, process kill during import, disk full, expired URI, lost connectivity, HTTP 401/403/409/429/5xx, expired auth, ack loss, corrupt blob, out-of-order/replay, incorrect clocks, reboot, permission revoke, enrollment change, interrupted migration/rotation. No loss committed data or insecure fallback. Real physical API30, 34, 36/latest plus 16KB.

## 10. CI/CD and code quality

Protected main, short-lived feature/fix branches, required PR+CI+review, security-reviewer approval for crypto/permissions/sync, no high findings. Signed/controlled release tags and signing credentials. No service admin secret embedded in APK or repository. SBOM CycloneDX/SPDX, dependency/secret/license/vulnerability scanning, lockfiles, native provenance, pinned actions full commit hashes. 

~~~mermaid
flowchart LR
    PR[Pull request] --> ARCH[Architecture and manifest checks]
    ARCH --> STATIC[Detekt ktlint lint] --> B[Build] --> U[Unit]
    U --> IT[Integration] --> UI[Instrumentation and Compose]
    UI --> SEC[Security scan] --> PERF[Physical performance gate]
    PERF --> R[Approval] --> AAB[Signed AAB] --> P[Play internal testing]
~~~

Reference GitHub Actions (documentation, not an active workflow; replace version tags with reviewed immutable commit SHAs and exact variant tasks once project exists):

~~~yaml
name: Android CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: android-ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  quality-and-unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
      - uses: gradle/actions/wrapper-validation@v4
      - run: ./gradlew ktlintCheck detekt
      - run: ./gradlew test testDebugUnitTest
      - run: ./gradlew lint assembleDebug
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-reports
          path: |
            **/build/reports/**
            **/build/test-results/**
  instrumentation:
    needs: quality-and-unit-tests
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        api-level: [30, 34, 36]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
      - uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: ${{ matrix.api-level }}
          arch: x86_64
          script: ./gradlew connectedDebugAndroidTest
~~~

External device lab for biometric/SQLCipher physical and performance. No credentials available in fork PR runs. Release job uses protected environment approval, signs AAB with managed credential, publishes internal track only after explicit approval.

Quality gates: zero unapproved Detekt/ktlint violations, zero lint errors/no new unapproved warnings, compiler warnings treated as errors where practical, prohibited GlobalScope/runBlocking UI/main-thread SQL, no sensitive log or exception swallowing, no unapproved experimental APIs; architecture Gradle task validates module dependencies; coverage meets thresholds. Example Detekt config (validate exact keys against pinned release):

~~~yaml
build:
  maxIssues: 0
complexity:
  active: true
  CyclomaticComplexMethod:
    active: true
    allowedComplexity: 15
  LongMethod:
    active: true
    allowedLines: 80
coroutines:
  active: true
  GlobalCoroutineUsage:
    active: true
exceptions:
  active: true
~~~

## 11. Definition of Done — per feature

- [ ] Approved functional requirements implemented.
- [ ] Clean Architecture dependency boundaries enforced.
- [ ] No feature-to-database/network direct access.
- [ ] Structured cancellation/error behavior and offline requirements verified.
- [ ] Sensitive persistence encrypted, permission minimization and redacted logs checked.
- [ ] No unauthorized network disclosure; threat model addressed.
- [ ] Unit, integration, applicable Compose/instrumentation tests pass.
- [ ] Failure and process-death tests pass.
- [ ] Coverage thresholds met.
- [ ] Detekt, ktlint, lint, architecture and build checks pass.
- [ ] Dependency/license/security review completed.
- [ ] Applicable benchmark thresholds verified.
- [ ] ADRs, documentation, migration and test evidence updated.
- [ ] Reviewed and explicitly accepted.

P0 critical (data loss/encryption failure/unauthorized access) and P1 high (core unavailable, corruption, lock bypass) block release. P2 recoverable requires explicit acceptance; P3 cosmetic backlog possible. Proposed vendor warranty 90 days after acceptance. Milestone evidence: source commit, requirements trace, ADRs, test reports, security findings, CI run, performance data, known defects, demo build, runbook, written acceptance request. Screenshots not sufficient.

## 12. Handover package

- Architecture: SDD, editable Mermaid, ADR, threat model.
- Android: complete Gradle source, catalog, schema exports, migrations, Baseline Profiles and reproducible build instructions.
- Backend: complete service source, OpenAPI, migrations, sync/enrollment RFC, infrastructure config.
- Security: independent audit, crypto design, key and recovery runbooks, privacy data map, SBOM.
- QA: test plan, unit/integration/instrumented reports, benchmarks, acceptance matrix.
- Release: signed AAB, release notes, Play checklist, deployment runbook.
- Operations: incident response, dependency updates, deletion, backup-restore and limitations.
- Ownership: source/admin/hosting/signing delegated securely, not via plaintext credential files. Product owner controls releases.

## 13. Risk register

| Risk | Likelihood/impact | Mitigation |
|---|---|---|
| FTS5 SQLCipher Room compatibility | M/high | M0 real-device spike |
| Native 16KB issue | L-M/high | ABI checks |
| Biometric key loss | M/high | verified recovery |
| Causal conflict error | M/critical | property tests, review |
| Broad media denial | M-high/medium | picker baseline |
| Background location denial | high if introduced/medium | excluded baseline |
| Crypto low-end perf | M/medium | physical benchmark |
| Import process death | high/medium | encrypted staging reachability |
| Enrollment cryptographic flaw | M/critical | verified pairing independent audit |
| Server withholding/rollback | L-M/high | checkpoints, documented threat limits |
| Media growth | high/medium | quotas and GC |
| OEM biometrics | M/high | supported physical devices |
| SDK data leakage | M/high | minimal dependency review |

## 14. Proposed decisions needing explicit approval

API30 minimum; REST backend; sync off by default; immediate configurable lock, biometric recommended; locked-state sync deferred; trash 30d; media quotas (image 30MB video 250MB audio 100MB); broad photo conditional; background location/geofence, notification listener/usage stats excluded; Health Connect selected summaries local; deterministic suggestion ranking no remote AI; proposed SLA/18–24 week delivery. 

Before implementation, reconcile physical schema/Room metadata and FTS triggers; finalize canonical serialization/AAD/signatures, immutable membership versions, epochs, checkpoint compaction, attachment references, key recovery and delete semantics under independent review. No code was compiled or benchmarked by this documentation change. This is a design baseline, not a working Android app.
