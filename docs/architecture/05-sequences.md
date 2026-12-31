# 5. Critical interaction flows

## 5.1 Encrypted rich media save

~~~mermaid
sequenceDiagram
    actor U as User
    participant UI as Compose Editor
    participant VM as EditorViewModel
    participant PICK as Photo Picker
    participant MI as Media Ingestor
    participant CR as Encryption Manager
    participant FS as Encrypted File Store
    participant UC as SaveEntryUseCase
    participant TX as Transaction Coordinator
    participant DB as Room SQLCipher
    participant WM as WorkManager
    participant SE as Sync Engine
    U->>UI: Select attachment
    UI->>PICK: Launch picker
    PICK-->>UI: Authorized content URI
    UI->>VM: MediaSelected opaque handle
    VM->>MI: Import
    MI->>MI: Validate MIME and hard size limit
    MI->>CR: Random media DEK and stream encryption
    CR->>FS: Write ciphertext staging file
    FS->>FS: Flush and atomically finalize
    FS-->>MI: Object reference
    MI->>DB: Durable staged draft reference
    MI-->>VM: Staged attachment
    VM-->>UI: Editor state
    U->>UI: Save
    UI->>VM: Save intent
    VM->>UC: SaveEntryCommand
    UC->>TX: Commit draft
    TX->>DB: Begin transaction
    TX->>DB: Validate current heads and media
    TX->>DB: Allocate counter and insert immutable revision
    TX->>DB: Update heads, projection, metadata
    DB->>DB: FTS triggers update
    opt Cloud enabled
        TX->>DB: Insert durable outbox
    end
    TX->>DB: Consume suggestion and delete draft
    TX->>DB: Commit
    DB-->>VM: Flow emits
    TX-->>UC: SavedEntry
    UC-->>VM: Success
    VM-->>UI: Local save confirmed
    opt Cloud enabled
        UC->>WM: Schedule post-commit
        WM->>SE: Run if constraints and vault lease permit
    end
~~~

Filesystem and SQL transactions are different atomic boundaries. Stream encrypted data from scoped ContentResolver; validate file signature, size while reading, decode limits; opaque file name; fsync staged file and atomically move within same filesystem. Persist encrypted staged object metadata and draft association. Commit entry only if every reference valid. Never hold transaction across media encoding/network. Orphan reconciliation considers active imports, drafts, retained revisions and pending uploads. File paths must not be built from external input.

| Failure | Behavior |
|---|---|
| Picker canceled or URI permission revoked | Return unchanged/preserve draft |
| MIME invalid/size exceeds limit | Reject and clean stage |
| Disk full | Delete incomplete ciphertext only |
| Crash during staging | Recover valid finalized objects; clean incomplete files |
| Finalized file without DB reference | Reachability-based orphan cleanup |
| Save transaction rollback | Previous entry and draft remain |
| Commit then scheduling failure | Committed result and durable outbox remain; reconcile on unlock/startup |
| Transfer interrupted | Resume authenticated ciphertext |
| Corrupt object | Quarantine and report unavailable, never display plaintext |

Scoped media grant may be persisted where supported for long-running import, but normal mechanism copies promptly to encrypted private storage. No retained dependency on original URI.

## 5.2 On-device suggestion pipeline

~~~mermaid
sequenceDiagram
    actor U as User
    participant UI as Suggestions Screen
    participant VM as SuggestionsViewModel
    participant UC as RefreshSuggestionsUseCase
    participant AG as SuggestionAggregator
    participant CP as Consent and Permission Gate
    participant P as Photo Provider
    participant L as Location Provider
    participant H as Health Connect Provider
    participant C as Calendar Provider
    participant R as Ranker
    participant DB as SQLCipher
    U->>UI: Refresh
    UI->>VM: Refresh intent
    VM->>UC: Refresh
    UC->>AG: Generate
    AG->>CP: Check vault, consent and permission
    CP-->>AG: Eligible sources
    par Authorized photos
        AG->>P: Collect bounded metadata
        P-->>AG: Summaries
    and Authorized foreground location
        AG->>L: Collect permitted context
        L-->>AG: Summary
    and Authorized activity
        AG->>H: Aggregate steps and sessions
        H-->>AG: Summaries
    and Authorized calendar
        AG->>C: Read bounded window
        C-->>AG: Summaries
    end
    AG->>AG: Normalize cluster and fingerprint
    AG->>DB: Read suppression records
    DB-->>AG: accepted and dismissed
    AG->>R: Rank and diversify
    R-->>AG: candidates
    AG->>CP: Recheck consent and active lease
    alt Still authorized
        AG->>DB: Persist derived suggestions
        DB-->>VM: Flow emits
        VM-->>UI: StateFlow UiState
    else Revoked or locked
        AG->>AG: Discard summaries
        VM-->>UI: Availability state
    end
~~~

Each provider checks actual permission and consent. Timeout/failure independent, bounded parallelism, cancellation propagates. No automatic permission request by background code. Reflection prompts available without signals. Accepted suggestion only initializes draft; source summaries never transmitted automatically.

## 5.3 Biometric unlock and key unwrapping

~~~mermaid
sequenceDiagram
    actor U as User
    participant UI as LockScreen
    participant VM as LockViewModel
    participant VS as VaultSessionManager
    participant KP as KeystoreKeyProvider
    participant BP as BiometricPrompt
    participant KS as Android Keystore
    participant CR as EncryptionManager
    participant DB as SQLCipher
    participant MS as Encrypted Media Store
    U->>UI: Unlock
    UI->>VM: Unlock intent
    VM->>VS: Prepare unlock
    VS->>KP: Prepare authenticated root unwrap
    KP->>KS: Initialize protected key operation
    KS-->>KP: Cipher requires auth
    KP-->>UI: Opaque one-time challenge bridge
    UI->>BP: Authenticate with CryptoObject
    alt Success
        BP-->>UI: Authorized cipher
        UI->>VS: Complete one-time challenge
        VS->>CR: Unwrap local root
        CR->>CR: Derive purpose-separated keys
        CR-->>VS: Session secrets
        VS->>DB: Open and validate database
        DB-->>VS: Valid
        VS->>MS: Enable authenticated media access
        VS-->>VM: Unlocked
        VM-->>UI: Authenticated graph
    else Authentication canceled
        BP-->>UI: Canceled
        VS-->>VM: Locked
    else Key invalidated
        KS-->>KP: Key error
        VS-->>VM: RecoveryRequired
    end
~~~

Biometric data is never used to derive a secret. Authentication authorizes Keystore crypto operation; doFinal unwraps random root; HKDF derives scoped secrets. Separate credential wrapper/policy if supported, not Boolean fallback.

~~~mermaid
stateDiagram-v2
    [*] --> Locked
    Locked --> Authenticating: requested
    Authenticating --> Unlocking: auth success
    Authenticating --> Locked: failure or cancel
    Unlocking --> Unlocked: DB and key verified
    Unlocking --> RecoveryRequired: invalidated
    Unlocking --> Error: integrity failure
    Unlocked --> Locking: manual or timeout
    Locking --> Locked: leases drained
    RecoveryRequired --> Unlocking: verified recovery
    RecoveryRequired --> Locked: cancel
    Error --> Locked: close failed session
~~~

On lock: reject leases immediately; mask UI; cancel signals/sync/media; bounded flush of already authorized drafts, drain operations at safe boundaries; close SQLCipher; clear paging, thumbnail, plaintext and key caches (best-effort wiping); remove authenticated ViewModel/nav stores; publish Locked. No new decrypt requests can start during Locking. Test active operations and process death. Picker returning while locked requires reauthentication before ingest; if URI expired, request reselection. 
