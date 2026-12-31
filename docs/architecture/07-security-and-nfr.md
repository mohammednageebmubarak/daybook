# 7. Security, privacy, protocol and nonfunctional requirements

## Security baseline and STRIDE threat model

| ID / threat | Mitigation | Residual risk |
|---|---|---|
| SEC-001 Disclosure local | SQLCipher, media AEAD, Keystore, no auto backup | Unlocked or rooted/compromised device |
| SEC-002 Disclosure cloud/network | TLS, E2EE, ciphertext-only operations/objects | Traffic sizes, timing, account/device IDs |
| SEC-003 Lock bypass | CryptoObject and scoped vault leases, deny worker while locked | Compromised OS |
| SEC-004 Unauthorized cloud | Opt-in, no requests while disabled, local-only build | Previously uploaded ciphertext remains until deleted |
| SEC-005 Excess OS permissions | Consent and actual runtime check, source revocation | External platform data quality |
| SEC-006 Logs/screens | Redacted diagnostics, secure display, state exclusions | External cameras, malicious keyboards/accessibility |
| SEC-007 Tampering | AEAD, signatures, validated schemas, hashes | Denial of service |
| SEC-008 Key loss | High-entropy recovery envelope, tested portable backup | All keys/recovery lost = unrecoverable |
| SEC-009 Device spoofing/elevation | Owner-signed membership, proof of possession, verified pairing and scoped API | Previously authorized compromised device |
| SEC-010 UI disclosure | Auth graph disposed on lock, no sensitive deep links | Malicious OS |
| SEC-011 Replay/rollback | Durable operation receipts, signed author, vector clocks, checkpoints | Server withholding; fresh-device rollback not fully detectable |
| SEC-012 Deletion | Explicit local/cloud deletion, retention, key destruction | Flash/backups, copied plaintext |
| Supply chain | SBOM, lockfiles, pinned dependencies, scans | Unknown upstream compromise |
| Resource DoS | Bounded media/inputs, quotas, retries, lease expiry | deliberate storage/network exhaustion |

Threats outside absolute guarantees: kernel compromise/root instrumentation, malicious keyboard or accessibility services, external camera, explicit plaintext export, prior-authorized-device copies. Server is untrusted for plaintext; zero-knowledge does not imply perfect traffic privacy, availability or rollback protection. No support master key.

## Envelope cryptography

~~~mermaid
flowchart TB
    KEK[Non-exportable Android Keystore AES-256 KEK] -->|wraps| LR[Random local vault root 256-bit]
    LR -->|HKDF| DB[SQLCipher secret]
    LR -->|HKDF| LW[Local media KEK]
    LR -->|HKDF| HF[Suggestion HMAC key]
    LR -->|protects local copy| SH[Independent shared epoch root]
    SH -->|HKDF| OW[Operation wrapping key]
    SH -->|HKDF| MW[Media wrapping key]
    OW -->|wraps| OD[Random operation DEK]
    MW -->|wraps| MD[Random per-media keyset]
    LW -->|local wrapper| MD
    OD --> CT[AEAD operation ciphertext]
    MD --> ST[Streaming AEAD media ciphertext]
~~~

Keystore AES/GCM/NoPadding for device root wrapping; random 256-bit LR independent of shared sync epoch root; HKDF-SHA256 with random vault salt and unique versioned labels: journal/local/database/v1, journal/local/media-wrap/v1, journal/local/suggestion-hmac/v1, journal/local/cache/v1. Independent sync operation/media wrap labels with epoch context. 32-byte output. AES-256-GCM/Tink AEAD for operations, Tink AES256_GCM_HKDF_1MB Streaming AEAD media and independent encrypted thumbnails, SHA256 ciphertext digest, HMAC-SHA256 local dedup, ECDSA P-256 SHA256 device signatures, HPKE X25519/HKDF-SHA256/AES256-GCM (Tink) for pairing. Verify exact Tink templates and crypto serialization in M0. Use audited primitives; no static IV, nonce reuse, ECB, homemade crypto, keys in logs/work input/saved state, plaintext persistent cache, sensitive AAD. Canonical AAD purpose, format version, opaque vault/object/epoch; stable cross-device object context for media and local wrapper-specific context. Keysets wrapped, not transmitted plaintext. Root/session memory best-effort wiped after closing; no claim JVM guarantees erasure.

### Android Keystore

~~~kotlin
fun generateBiometricWrappingKey(alias: String): SecretKey {
    val generator = KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES,"AndroidKeyStore")
    val spec = KeyGenParameterSpec.Builder(alias,
        KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
        .setKeySize(256)
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setRandomizedEncryptionRequired(true)
        .setUserAuthenticationRequired(true)
        .setUserAuthenticationParameters(0,KeyProperties.AUTH_BIOMETRIC_STRONG)
        .setInvalidatedByBiometricEnrollment(true)
        .build()
    generator.init(spec)
    return generator.generateKey()
}
fun prepareUnwrapCipher(key: SecretKey, iv: ByteArray, aad: ByteArray): Cipher =
    Cipher.getInstance("AES/GCM/NoPadding").apply {
        init(Cipher.DECRYPT_MODE,key,GCMParameterSpec(128,iv))
        updateAAD(aad)
    }
val promptInfo = BiometricPrompt.PromptInfo.Builder()
    .setTitle("Unlock Daybook")
    .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_STRONG)
    .setNegativeButtonText("Cancel")
    .build()
// screen bridge launches prompt, security component owns cipher and one-time challenge
biometricPrompt.authenticate(promptInfo,BiometricPrompt.CryptoObject(unwrapCipher))
// only security component executes authenticated cipher.doFinal(wrappedRootCiphertext)
~~~

Enrollment also requires authorized wrapping operation; generate root once, never from biometric. StrongBox where available, tested hardware-backed fallback and capability disclosure. Device credential uses separately supported cryptographic policy, not auth success Boolean. If no suitable auth, explicitly labeled device-bound encryption without biometric-lock guarantee. Lock immediate proposed, configurable; key policy authoritative, not DB preference.

Recovery: generate random 256-bit recovery code; derive recovery KEK with audited KDF; AEAD local root envelope; verify user possession, wipe temporary secrets. Human password alternative requires approved Argon2id with benchmarked parameters. Recover after key invalidation/create new wrapper; portable encrypted backup restores app reinstall/new device. Loss of all keys and recovery material unrecoverable; no server escrow. Rotation atomic/versioned and crash-recoverable; encrypt/verify new object before switching pointer; don't delete old key prematurely; independent DB migration/rekey tests.

## Optional synchronization RFC

Recommended custom versioned REST + PostgreSQL-compatible log + opaque object storage. Supabase or Firebase acceptable infrastructure/auth if server is not crypto authority. Auth transport separate from decryption membership. Account auth alone must never enroll a device. Authenticate, per-vault/device authorization, quotas, bounded batch/size, opaque IDs, idempotent object PUT/multipart, durable append acknowledgment. Server never plaintext indexes.

| REST endpoint | Contract |
|---|---|
| POST /v1/vaults | Initialize sync vault |
| GET /v1/vaults/{id}/devices | Signed roster |
| POST /v1/vaults/{id}/devices | Owner-signed enrollment |
| DELETE /v1/vaults/{id}/devices/{deviceId} | Signed revoke + epoch rotation |
| POST /v1/vaults/{id}/operations | Append batch, unique vault+op ID |
| GET /v1/vaults/{id}/operations?cursor=... | Opaque operation page/checkpoint |
| PUT/GET /v1/vaults/{id}/objects/{objectId} | Immutable encrypted blob, resumable |
| POST /v1/vaults/{id}/checkpoints | Durable applied checkpoint |
| DELETE /v1/vaults/{id} | Authenticated cloud deletion |

~~~kotlin
@Serializable data class EncryptedOperationDto(
    val protocolVersion: Int, val vaultId: String, val operationId: String,
    val authorDeviceId: String, val keyEpoch: Int, val cryptoSuite: String,
    val wrappedOperationKey: String, val ciphertext: String, val signature: String
)
@Serializable data class OperationPayload(
    val revisionId: String, val entryId: String, val authorCounter: Long,
    val vectorClock: Map<String,Long>, val schemaVersion: Int, val tombstone: Boolean,
    val snapshot: RevisionSnapshot, val attachments: List<EncryptedAttachmentManifest>
)
~~~

Binary fields Base64URL for JSON wire transport. Signed canonical header, wrapped DEK and ciphertext; AEAD binds canonical non-sensitive context (vault ID, opaque operation ID, purpose, version, epoch), independently verify authorized sender. Payload contains entry ID, clock and user content encrypted. Object routing metadata and device IDs visible only as necessary. Same operationId and envelope retry; server rejects different ciphertext for same ID. Receive: bounds/version → membership/signature → AEAD → verify IDs/author/clock/schema → receipt/idempotency → transactional reconcile → cursor advance only on commit. Quarantine invalid operations and block checkpoint, no silent skip. Older client handles unsupported version as blocked; no silent loss.

### WorkManager scheduler contract

~~~kotlin
interface SyncScheduler {
    fun requestSync(expedited: Boolean = false)
    fun schedulePeriodicSync()
    fun cancelSync()
}
class WorkManagerSyncScheduler @Inject constructor(private val wm: WorkManager) : SyncScheduler {
    override fun requestSync(expedited: Boolean) {
        val builder=OneTimeWorkRequestBuilder<SyncWorker>()
          .setConstraints(Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build())
          .setBackoffCriteria(BackoffPolicy.EXPONENTIAL,30,TimeUnit.SECONDS)
        if(expedited) builder.setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
        wm.enqueueUniqueWork("daybook.sync.onetime",ExistingWorkPolicy.APPEND_OR_REPLACE,builder.build())
    }
    override fun schedulePeriodicSync() {
        val work=PeriodicWorkRequestBuilder<SyncWorker>(6,TimeUnit.HOURS)
            .setConstraints(Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED)
                .setRequiresBatteryNotLow(true).build()).build()
        wm.enqueueUniquePeriodicWork("daybook.sync.periodic",ExistingPeriodicWorkPolicy.UPDATE,work)
    }
    override fun cancelSync() {
        wm.cancelUniqueWork("daybook.sync.onetime"); wm.cancelUniqueWork("daybook.sync.periodic")
    }
}
sealed interface SyncRunResult {
    data object Completed : SyncRunResult
    data object VaultLocked : SyncRunResult
    data object Disabled : SyncRunResult
    data object RetryableFailure : SyncRunResult
    data object AuthenticationRequired : SyncRunResult
    data object ProtocolBlocked : SyncRunResult
}
@HiltWorker class SyncWorker @AssistedInject constructor(
    @Assisted context: Context, @Assisted parameters: WorkerParameters,
    private val engine: SyncEngine
) : CoroutineWorker(context,parameters) {
    override suspend fun doWork(): Result = when(engine.runAvailableWork()) {
        SyncRunResult.Completed,SyncRunResult.VaultLocked,SyncRunResult.Disabled,
        SyncRunResult.AuthenticationRequired -> Result.success()
        SyncRunResult.RetryableFailure -> Result.retry()
        SyncRunResult.ProtocolBlocked -> Result.failure()
    }
}
~~~

Reference scheduler must add settings-aware unmetered constraint, coalescing, durable outbox claim lease and global mutex for periodic + immediate workers, bounded batch, per-op backoff (429 Retry-After), expiry recovery and pre-Android12 getForegroundInfo for expedited jobs. Job input contains no private content/keys; short expedited only, quota fallback; periodic not exact; do not force background unwrapping. Local-only build no Internet permission. Re-enable same vault verifies remote history and seeds durable local heads/tombstones made while offline or disabled; don't assume contiguous global counter. Abandoned device compaction needs authenticated snapshot/checkpoint. On locked, no network journal calls; return success preserving outbox. 

### E2EE enrollment and revocation

~~~mermaid
sequenceDiagram
    actor U as User
    participant A as Existing authorized device
    participant S as Sync service
    participant B as New device
    U->>B: Enroll
    B->>B: Generate signing and pairing keys
    B->>S: Publish pending public keys
    B-->>A: Out-of-band verified key fingerprint
    U->>A: Confirm recipient
    A->>A: Owner signs roster update
    A->>A: HPKE encrypt epoch roots to B
    A->>S: Signed membership and encrypted key package
    S-->>B: Deliver encrypted package
    B->>B: Verify pinned owner and approved sender
    B->>B: Unwrap and protect under local vault root
    B->>S: Fetch encrypted history
~~~

Owner-level signing identity protected in vault; pin authenticity through pairing/recovery; monotonic signed membership version, public keys per device, prove possession; owner recovery material separately encrypted. Revocation reauthenticate, sign membership update, revoke server access, generate new shared epoch root, distribute only to active authorized devices, future ops under new epoch. Revoked device cannot receive future keys but history already copied cannot be revoked. Legitimate offline old-epoch operations must be reviewed/rebased/re-encrypted without losing local content. Define epoch acceptance cutoff, signed roster, canonical serialization, operation signature, encrypted snapshot protocol and key rotation before production; independent security review mandatory.

### Media

Immutable ciphertext streams, independent random media DEK/keyset and wrapper under local KEK and cloud epoch media KEK, remote download verifies authentication and wraps under receiving device's local root. Media3 custom encrypted DataSource backed by authenticated seekable stream; no plaintext file copy; verify consumed ciphertext segment, truncation and termination. Encrypted thumbnails. GC only when no retained revisions, drafts, active import, upload or checkpoint references. Source MIME and hard byte limits. User-authorized plaintext exports explicitly disclosed via SAF; otherwise encrypted portable backup contains version, logical snapshots/history, media, authenticated manifest and recovery wrapper. Never export live DB/WAL plaintext.

## Manifest, backup, permissions

~~~xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
  <uses-permission android:name="android.permission.USE_BIOMETRIC"/>
  <application android:name=".DaybookApplication"
      android:allowBackup="false"
      android:fullBackupContent="@xml/backup_rules_legacy"
      android:dataExtractionRules="@xml/data_extraction_rules"
      android:usesCleartextTraffic="false"
      android:networkSecurityConfig="@xml/network_security_config">
    <activity android:name=".MainActivity" android:exported="true">
      <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
      </intent-filter>
    </activity>
  </application>
</manifest>
~~~

Default non-exported components; secure intentional exports/Health Connect rationale; enforce manifest merge audit. Legacy and >=31 data extraction XML exclude root/database/file/sharedpref/external separately for cloud backup and device-transfer (allowBackup alone not sufficient on some OEM). Prefer no_backup for secrets/media. Network security config no cleartext; no custom trust-all manager.

~~~xml
<data-extraction-rules>
  <cloud-backup>
    <exclude domain="root" path="."/><exclude domain="database" path="."/>
    <exclude domain="file" path="."/><exclude domain="sharedpref" path="."/>
    <exclude domain="external" path="."/>
  </cloud-backup>
  <device-transfer>
    <exclude domain="root" path="."/><exclude domain="database" path="."/>
    <exclude domain="file" path="."/><exclude domain="sharedpref" path="."/>
    <exclude domain="external" path="."/>
  </device-transfer>
</data-extraction-rules>
~~~

Legacy full-backup-content same exclude domains. Proposed local/cloud distribution flavors. Cloud default disabled; local release remove Internet permissions introduced by dependencies. 
| Permission | Policy |
|---|---|
| USE_BIOMETRIC | base |
| INTERNET, ACCESS_NETWORK_STATE | cloud-capable flavor |
| READ_MEDIA_IMAGES, READ_MEDIA_VIDEO | excluded unless core use case approved by Play |
| READ_MEDIA_VISUAL_USER_SELECTED | conditional approved gallery scope |
| READ_EXTERNAL_STORAGE | excluded baseline; legacy broad only if approved |
| ACCESS_COARSE_LOCATION | optional foreground |
| ACCESS_FINE_LOCATION | only if explicitly needed for precise snapshot |
| ACCESS_BACKGROUND_LOCATION | excluded |
| READ_CALENDAR | optional |
| android.permission.health.READ_STEPS, READ_EXERCISE | optional |
| RECORD_AUDIO | optional direct recording |
| POST_NOTIFICATIONS | optional generic reminders/approved notifications |
| FOREGROUND_SERVICE | conditional compatible expedited work; validate current OS type/quota |
| NotificationListenerService / PACKAGE_USAGE_STATS | excluded |
| Contacts / SMS / call logs / Accessibility | excluded |

Photo Picker Activity Result API (PickVisualMedia/PickMultipleVisualMedia) provides selected URI grants; copy encrypted promptly. Limited grants handled; no broad MediaStore scanning unless explicit opt-in, approved core use case and policy declaration; baseline photo suggestions from previously authorized/imported media only. Never promise automatic full gallery discovery without permission. Location: getCurrentLocation foreground/coarse bounded, platform fallback if GMS unavailable, user confirms snapshot; no implicit cloud geocoder. Geofencing/background location future separate ADR, privacy impact, core justification, Play declaration/approval, disclosure, battery retention tests; not in MVP. Calendar bounded event timing/minimal summary, no attendees/descriptions/conference links. 
Health Connect availability check, opt-in settings, verify permissions each read, ExerciseSessionRecord + StepsRecord only, no background/history privilege or GPS routes, heart/clinical/sleep/reproductive data. Raw records never persisted/transmitted; accepted health prompt doesn't auto-fill provider records.

~~~kotlin
val healthPermissions=setOf(
    HealthPermission.getReadPermission(StepsRecord::class),
    HealthPermission.getReadPermission(ExerciseSessionRecord::class)
)
suspend fun readDailySteps(client: HealthConnectClient,start: Instant,end: Instant): Long =
    client.aggregate(AggregateRequest(metrics=setOf(StepsRecord.COUNT_TOTAL),
        timeRangeFilter=TimeRangeFilter.between(start,end)))[StepsRecord.COUNT_TOTAL] ?: 0L
~~~

Aggregate steps instead of raw sums (avoid double count). Handle SDK unavailable/update required/work profile; show privacy rationale activity and Android 14+ VIEW_PERMISSION_USAGE alias per Health Connect docs. Feature remains non-essential.
FLAG_SECURE default, wipe task preview, no journal text notifications, optional opt-out secure display warning. IME no personalized-learning hint where supported, explicit clipboard. Privacy dashboard sources/permission, sync pending/status, devices, clear cache, export, revoke, delete account/cloud/local. Play Data Safety accurate, privacy policy, health/photo declarations if applicable, no unapproved background location, SDK inventory, account deletion in-app + web resource if accounts enabled. Verify target API & policies at release (published API 36 for standard new apps/updates since Aug 2026; consult official current requirements); all native libraries 16 KB aligned. 

## Retention and deletion

Published entries until delete; drafts until save/discard; suggestions 7d; dismissed fingerprints 30d; raw source observations memory only; trash proposed 30d; conflicts until resolution/compaction; tombstones safe checkpoint only; orphans reachability verified; sanitized server logs proposed <=30d; backup/provider retention documented. Cloud disable stops future automatic calls, not previously uploaded data deletion. Separate deliberate authenticated delete; local vault delete keys/envelopes/DB/media, physical erasure of flash/remote historical backup cannot be guaranteed. Consent location inclusion in sync snapshots explicit; never upload raw OS source metadata. 

## Performance SLAs (proposed, not measured)

Workload 10k entries, 20k revisions, >=5k tags/associations, 2k images, 100 mixed audio/video; Arabic/English, empty/populated, warm/cold, conflict-heavy. Physical low-end 4GB RAM API30 60Hz, mid 6–8GB 60/90Hz, high 8GB+ 120Hz, latest API + 16KB reference. Release variants; P95 >=30 repeats for startup; reports include dataset, device, build, thermal state, traces. 

| ID | Metric | Target |
|---|---|---|
| PERF-001 | Cold startup lock shell mid P95 | <=1200ms |
| PERF-002 | Cold lock shell low P95 | <=2000ms |
| PERF-003 | Warm mid P95 | <=500ms |
| PERF-004 | Vault ready after authorized crypto (excluding prompt) P95 | <=1500ms |
| PERF-005 | Text-only local commit P95 | <=150ms |
| PERF-006 | Warm FTS5 query first 50 P95 | <=100ms |
| PERF-007 | Cold FTS5 first 50 P95 | <=400ms |
| PERF-008 | First 30 timeline rows after vault ready | <=400ms |
| PERF-009 | 60Hz missed deadlines | <=5% (16.67ms budget) |
| PERF-010 | 120Hz on capable reference | <=5% (8.33ms budget) |
| PERF-011 | Suggestion generation normal responsive providers P95 | <=3s |
| PERF-012 | Editor steady PSS excluding large playback | <=200MiB |
| PERF-013 | Local per-ABI download | <=25MB |
| PERF-014 | Cloud per-ABI download | <=35MB |
| PERF-015 | Universal release AAB | <=60MB |
| PERF-016 | Idle local battery overhead vs baseline 24h | <=1 percentage point |
| PERF-017 | Pilot crash-free sessions | >=99.8% |
| PERF-018 | Pilot user-visible ANR rate | <=0.2% |

LazyColumn Paging3 stable keys/content type, bounded decode, no main thread disk/DB, no sensitive image-loader disk cache, scoped immutable state, no expensive parsing in recomposition. Frame deadlines rather than average FPS. Baseline Profiles cover startup lock, unlocked timeline, scroll, detail, editor typing, search, suggestions. Macrobenchmark StartupTimingMetric and FrameTimingMetric on physical devices compare profile on/off, distinguish TTID/TTFD. OS scheduling latency excluded from local save SLA; foreground controlled sync with 20 text ops healthy network/backend >=95% within 5s from worker start. No invasive telemetry: controlled pilot/consented privacy-compatible metrics.

~~~kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()
    @Test fun coldStartup() {
        rule.measureRepeated(packageName="com.example.daybook",
            metrics=listOf(StartupTimingMetric()),compilationMode=CompilationMode.Partial(),
            startupMode=StartupMode.COLD,iterations=30,setupBlock={pressHome()}) {
            startActivityAndWait()
        }
    }
}
~~~

References: https://developer.android.com/training/data-storage/shared/photo-picker ; https://developer.android.com/health-and-fitness/health-connect/get-started ; https://developer.android.com/health-and-fitness/health-connect/read-data ; https://support.google.com/googleplay/android-developer/answer/9799150 ; https://support.google.com/googleplay/android-developer/answer/13327111 ; https://developer.android.com/guide/practices/page-sizes ; https://developer.android.com/topic/performance/baselineprofiles/measure-baselineprofile
