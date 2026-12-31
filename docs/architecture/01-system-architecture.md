# 1. System architecture and C4

## Goals and boundaries

Daybook SHALL create, edit, browse, search and recover journals offline with encrypted rich media, tags, mood and optional location; derive suggestions on-device; optionally synchronize E2EE; and lock actual cryptographic access via Android authentication. No cloud account is required. No advertising, remote inference or third-party behavioral tracking. UI is original Material 3, not a copy of another product.

### ADR register (proposed)

| ADR | Decision |
|---|---|
| 001 | Native Kotlin, Coroutines, Flow, Compose, Material 3 |
| 002 | Clean Architecture + UDF/MVI |
| 003 | Gradle modules and Hilt |
| 004 | Room/SQLCipher sole local authority |
| 005 | Explicit FTS5 virtual table in encrypted DB |
| 006 | Transactional outbox + WorkManager |
| 007 | Vector clocks + multi-value revision heads; remove-wins visibility |
| 008 | Provider-independent optional E2EE REST sync |
| 009 | Keystore and Tink, not deprecated Security Crypto |
| 010 | Local-only suggestions; bounded minimal signals |
| 011 | Photo Picker; foreground location; least privilege |
| 012 | No automatic requests while cloud disabled |
| 013 | Locked state denies DB/key access even to workers |
| 014 | No remote AI or behavioral analytics |

### Critical compatibility decisions

Room 2.x has stable FTS3/4 annotations; Room 3 introduced driver-dependent FTS5 support in alpha. Use validated stable Room + maintained net.zetetic:sqlcipher-android SupportOpenHelperFactory; create FTS5 via SQL and verify runtime MATCH on the encrypted driver. Do not substitute an unencrypted bundled driver or downgrade to FTS4 without approval. AndroidX Security Crypto 1.1.0 deprecated its APIs: use Keystore directly and Tink. Biometric per-operation key access is not indefinitely available to a worker: locked-state sync is deferred until successful unlock. Min API 30 proposed; target/compile at release must meet current stable Android and Play rules.

## C4 context

~~~mermaid
flowchart LR
    U[Journal user] --> A[Daybook Android application]
    subgraph D[Device trust boundary]
        A --> OS[Android OS and approved signals]
        A --> K[Android Keystore]
        A --> V[(Encrypted vault)]
    end
    subgraph C[Optional cloud - untrusted for content]
        AU[Account service]
        S[Opaque operation API]
        B[(Ciphertext object storage)]
    end
    A -. optional authentication .-> AU
    A -. TLS and E2EE .-> S
    S --> B
~~~

## C4 containers

~~~mermaid
flowchart TB
    U[User] --> UI[Compose presentation]
    subgraph Android[Android application]
        UI --> APP[Domain and application logic]
        APP --> SIG[On-device signal integrations]
        APP --> SEC[Vault security]
        APP --> WM[WorkManager]
        WM --> SYN[Sync engine]
        SYN --> SEC
    end
    SEC --> K[Keystore]
    SEC --> DB[(Room plus SQLCipher)]
    APP --> DB
    APP --> F[(Encrypted attachment store)]
    SEC --> F
    SEC --> BOOT[(Wrapped-key bootstrap)]
    SIG --> P[Photo Picker and MediaStore]
    SIG --> L[Foreground location]
    SIG --> H[Health Connect]
    SIG --> C[CalendarContract]
    SYN --> DB
    SYN --> F
    SYN -. E2EE .-> API[Versioned sync REST API]
    API --> LOG[(Opaque operation log)]
    API --> OBJ[(Encrypted object storage)]
~~~

## C4 components

~~~mermaid
flowchart TB
    subgraph P[Presentation]
        NAV[Typed Navigation] --> UI[Compose screens]
        UI -->|Intent| VM[ViewModels and StateHolders]
        VM --> ST[Immutable UiState]
        ST --> UI
    end
    subgraph D[Pure Kotlin domain]
        UC[Use cases] --> RP[Repository ports]
        UC --> M[Models and validation]
        CP[Conflict policy]
        RK[Suggestion ranker]
    end
    VM --> UC
    subgraph I[Data and infrastructure]
        R[Repository implementations] -. implements .-> RP
        R --> L[Local data source]
        R --> MAP[Entity and DTO mappers]
        L --> DAO[Room DAOs]
        L --> FTS[FTS5 adapter]
        R --> AG[Suggestion aggregator]
        AG --> RK
        AG --> SP[OS signal providers]
        R --> O[Transactional outbox]
        O --> WM[WorkManager]
        WM --> SY[Sync engine]
        SY --> CP
        SY --> L
        SY --> REM[Remote data source]
    end
    DAO --> DB[(Encrypted database)]
    FTS --> DB
    O --> DB
    L --> MEDIA[(Encrypted objects)]
    L --> VS[Vault session manager]
    VS --> ENC[Encryption manager]
    VS --> BIO[Biometric adapter]
    ENC --> KP[Keystore provider]
    KP --> KS[Android Keystore]
    SY --> ENC
    REM --> API[Optional opaque API]
~~~

## Trust and dependency principles

UI sees only immutable state; domain is independent of Android, Room, Retrofit, Compose. Data implements domain ports. DB is the single source of truth; cloud is durable opaque transport, not a second authority. Only authenticated session may see plaintext. Server may observe account/device routing, ciphertext lengths and timing but never journal text, mood, coordinates, tags, queries, media bytes or decryption keys. Network is untrusted.

### Offline-first flow

1. Compose intent → ViewModel → use case → validation.
2. Import attachments by bounded streaming encryption before transaction.
3. One SQLCipher transaction validates expected heads, allocates durable counter, inserts immutable revision, updates projections/metadata and FTS, conditionally inserts outbox and consumes draft.
4. Commit confirms local save immediately. Room invalidates queries, repository Flow drives UI; server responses never drive authoritative UI directly.
5. Schedule WorkManager after commit; failure to schedule does not fail a committed save. Unlock/startup/periodic reconciliation covers lost wakeups.
6. Remote ciphertext → validate header/signature/AEAD/causality → transactional application and durable receipt → local Flow. Advance cursor after commit only.

### Synchronization invariants (see protocol in section 7)

At least once network delivery; logical idempotency; durable operation ID and encrypted envelope reused on retry. One-off expedited sync for short user requests only, periodic six-hour best effort, network constraints, optional unmetered, quota fallback, lease/mutex prevent overlap. Locked or disabled workers exit without opening DB/requesting network. Resume at unlock. Cloud disabled: retain local revisions; pause outbox. First/re-enabled sync seeds required heads, dependencies and tombstones, reconciles remote operations without discarding local edits; counter gaps legal.

~~~mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> InFlight: claim lease
    InFlight --> Acknowledged: durable append acknowledgment
    InFlight --> Pending: expired lease or interruption
    InFlight --> RetryScheduled: transient failure
    InFlight --> Blocked: auth or protocol failure
    RetryScheduled --> Pending: backoff elapsed
    Blocked --> Pending: resolved
    Acknowledged --> [*]
~~~

## Causal policy

Use immutable entry snapshots, vector clock per revision, persistent global author counter and set of non-dominated heads. Missing component is zero. A BEFORE B iff all components A<=B and at least one <; AFTER inverse; CONCURRENT if neither dominates nor equal. Equal vectors with different valid operation identity are a protocol violation (investigate rather than overwrite). Allocate globally increasing author counter transactionally; take component-wise maximum of parent clocks, assign allocated counter for author (not merely +1 on entry clock). New installation unable to restore counter safely gets new device identity.

| Event | Semantics |
|---|---|
| Duplicate operation | Apply once; reject different payload for reused ID |
| Dominated revision | Retain if required for history; no visible replacement |
| Dominating revision | Replace dominated heads |
| Concurrent live edits | Preserve both; deterministic display head via canonical revision-ID ordering |
| Concurrent edit/deletion | Remove-wins visibility; retain live conflicting content for explicit recovery |
| Concurrent deletions | Keep tombstone heads until safe compaction |
| User resolves | New revision dominates all selected/expected current heads; stale expectation fails |

Example R1={A:1}; R2={A:2}; R3={A:1,B:1}; R2/R3 concurrent. Resolution R4={A:3,B:1}. Never use wall clock as source of causal order. No automatic text-level merge initially. Entry snapshot includes title, document, attachment associations, tags, mood, journal date/time zone, favorite and consented location. A visible projection is derived, not authoritative historical content.

Convergence: permutations of the same authorized set of operations yield the same non-dominated heads (commutativity, associativity, idempotency). Explicit current-head comparison prevents stale draft overwrites. Tombstones and blobs cannot be purged before safe acknowledged checkpoint/retention criteria; expired devices must rebootstrap signed encrypted snapshot. Permanent deletion cannot promise immediate physical erasure.

## State and recovery

- Local saves independent of network and account.
- All work scoped to valid vault lease. Lock denies new leases, cancels sensitive flows/work, closes databases/media and removes authenticated navigation.
- Raw OS signals memory-only; derived encrypted suggestions local-only; accepted prompt starts a normal draft.
- No plaintext saved state, cache, notifications, logs, backups or external media copies.
- Retryable errors vs blocked security failures are explicit; corrupt/unauthorized operations quarantined without advancing cursor.
