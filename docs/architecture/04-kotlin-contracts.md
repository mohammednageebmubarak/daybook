# 4. UML and Kotlin contracts

Illustrative code contracts assume imports for Kotlinx Serialization/Coroutines, java.time and javax.inject. No Android dependency in domain. Collections immutable or defensively owned. No domain error contains private content or raw exception.

## Domain UML

~~~mermaid
classDiagram
    class JournalEntry {
        +EntryId id
        +RevisionId revisionId
        +String title
        +RichDocument document
        +Instant journalAt
    }
    class EntryId
    class RichDocument
    class ContentBlock {
        <<interface>>
    }
    class MediaAttachment
    class Tag
    class Mood
    class LocationSnapshot
    class JournalRevision
    class VectorClock
    class JournalRepository {
        <<interface>>
        +observeEntries(filter)
        +observeEntry(id)
        +save(command)
        +delete(id, heads)
        +resolveConflict(command)
    }
    class SearchRepository {
        <<interface>>
        +search(query)
    }
    class SuggestionRepository {
        <<interface>>
        +observeSuggestions()
        +refresh()
        +dismiss(id)
    }
    class SaveEntryUseCase
    class ObserveEntriesUseCase
    class DeleteEntryUseCase
    class SearchEntriesUseCase
    class ObserveSuggestionsUseCase
    JournalEntry *-- EntryId
    JournalEntry *-- RichDocument
    RichDocument *-- ContentBlock
    JournalEntry o-- MediaAttachment
    JournalEntry o-- Tag
    JournalEntry o-- Mood
    JournalEntry o-- LocationSnapshot
    JournalEntry "1" --> "*" JournalRevision
    JournalRevision *-- VectorClock
    SaveEntryUseCase --> JournalRepository
    ObserveEntriesUseCase --> JournalRepository
    DeleteEntryUseCase --> JournalRepository
    SearchEntriesUseCase --> SearchRepository
    ObserveSuggestionsUseCase --> SuggestionRepository
~~~

~~~kotlin
@JvmInline value class EntryId(val value: String)
@JvmInline value class AttachmentId(val value: String)
@JvmInline value class DraftId(val value: String)
@JvmInline value class RevisionId(val value: String)
@JvmInline value class SuggestionId(val value: String)
@JvmInline value class TagId(val value: String)
@JvmInline value class DeviceId(val value: String)

data class VectorClock(val counters: Map<DeviceId, Long>)
enum class CausalRelation { EQUAL, BEFORE, AFTER, CONCURRENT }
interface VectorClockPolicy {
    fun compare(left: VectorClock, right: VectorClock): CausalRelation
    fun merge(left: VectorClock, right: VectorClock): VectorClock
    fun assignAuthorCounter(clock: VectorClock, device: DeviceId, counter: Long): VectorClock
}
data class JournalRevision(
    val id: RevisionId, val entryId: EntryId, val author: DeviceId,
    val clock: VectorClock, val tombstone: Boolean,
    val snapshot: EntrySnapshot, val authoredAt: Instant
)
@Serializable data class RichDocument(val schemaVersion: Int = 1, val blocks: List<ContentBlock>)
@Serializable sealed interface ContentBlock {
    @Serializable @SerialName("paragraph") data class Paragraph(val text: String) : ContentBlock
    @Serializable @SerialName("heading") data class Heading(val text: String, val level: Int) : ContentBlock
    @Serializable @SerialName("quote") data class Quote(val text: String) : ContentBlock
    @Serializable @SerialName("checklist") data class Checklist(val items: List<ChecklistItem>) : ContentBlock
    @Serializable @SerialName("attachment") data class Attachment(val attachmentId: String, val caption: String? = null) : ContentBlock
}
@Serializable data class ChecklistItem(val id: String, val text: String, val checked: Boolean)
enum class MediaType { IMAGE, VIDEO, AUDIO }
enum class MediaAvailability { LOCAL_READY, REMOTE_ONLY, DOWNLOADING, UNAVAILABLE, CORRUPT }
data class MediaAttachment(val id: AttachmentId, val type: MediaType, val mimeType: String,
    val byteSize: Long, val duration: Duration?, val availability: MediaAvailability)
data class Tag(val id: TagId, val label: String)
data class Mood(val score: Int) { init { require(score in 1..5) } }
data class LocationSnapshot(val latitude: Double, val longitude: Double, val accuracyMeters: Double?,
    val label: String?, val capturedAt: Instant) {
    init {
        require(latitude in -90.0..90.0 && longitude in -180.0..180.0)
        require(accuracyMeters == null || (accuracyMeters.isFinite() && accuracyMeters >= 0))
    }
}
data class EntryMetadata(val title: String, val journalAt: Instant, val zoneId: String,
    val tags: Set<Tag>, val mood: Mood?, val location: LocationSnapshot?, val isFavorite: Boolean)
data class EntrySnapshot(val metadata: EntryMetadata, val document: RichDocument,
    val attachments: List<AttachmentId>)
data class JournalEntry(val id: EntryId, val revisionId: RevisionId, val title: String,
    val document: RichDocument, val createdAt: Instant, val updatedAt: Instant, val journalAt: Instant,
    val zoneId: String, val attachments: List<MediaAttachment>, val tags: Set<Tag>,
    val mood: Mood?, val location: LocationSnapshot?, val isFavorite: Boolean, val isConflicted: Boolean)
data class JournalEntrySummary(val id: EntryId, val title: String, val excerpt: String,
    val journalAt: Instant, val mood: Mood?, val thumbnailId: AttachmentId?,
    val isFavorite: Boolean, val isConflicted: Boolean)
data class EntryDraft(val id: DraftId, val entryId: EntryId, val baseHeads: Set<RevisionId>,
    val snapshot: EntrySnapshot, val updatedAt: Instant)
data class EntryFilter(val favoriteOnly: Boolean = false, val tags: Set<TagId> = emptySet(),
    val from: Instant? = null, val until: Instant? = null)
data class SaveEntryCommand(val draftId: DraftId, val entryId: EntryId, val expectedHeads: Set<RevisionId>)
data class SavedEntry(val entryId: EntryId, val revisionId: RevisionId, val syncPending: Boolean)
data class ResolveConflictCommand(val entryId: EntryId, val expectedHeads: Set<RevisionId>,
    val resolvedDocument: RichDocument, val resolvedMetadata: EntryMetadata,
    val selectedAttachments: List<AttachmentId>)
~~~

Structured document avoids unrestricted HTML and scripts; versioned inline formatting MAY be added. Validate imported ID syntax and bounds. Proposed limits: title 200 chars; body 100k code points; 20 attachments; 30 tags, 60 chars/tag; image 30 MiB, video 250 MiB, audio 100 MiB (hard streaming limits).

~~~kotlin
sealed interface Outcome<out T> {
    data class Success<T>(val value: T) : Outcome<T>
    data class Failure(val error: DomainError) : Outcome<Nothing>
}
sealed interface DomainError {
    data object VaultLocked : DomainError
    data object EntryNotFound : DomainError
    data object PermissionDenied : DomainError
    data object DeviceStorageFull : DomainError
    data object AuthenticationRequired : DomainError
    data object KeyInvalidated : DomainError
    data object NetworkUnavailable : DomainError
    data object UnsupportedVersion : DomainError
    data object IntegrityViolation : DomainError
    data class InvalidInput(val field: String, val reason: ValidationReason) : DomainError
    data class Conflict(val entryId: EntryId, val revisionIds: Set<RevisionId>) : DomainError
    data class Unexpected(val diagnosticCode: String) : DomainError
}
enum class ValidationReason { REQUIRED, TOO_LONG, INVALID_FORMAT, OUT_OF_RANGE, UNSUPPORTED_TYPE, SIZE_LIMIT_EXCEEDED }
suspend inline fun <T> domainCall(crossinline block: suspend () -> T): Outcome<T> =
    try { Outcome.Success(block()) }
    catch (e: CancellationException) { throw e }
    catch (e: Exception) { Outcome.Failure(mapExceptionToDomainError(e)) }

interface JournalRepository {
    // Bounded views only; real timeline uses paging port.
    fun observeEntries(filter: EntryFilter): Flow<List<JournalEntrySummary>>
    fun observeEntry(entryId: EntryId): Flow<Outcome<JournalEntry>>
    suspend fun loadDraft(draftId: DraftId): Outcome<EntryDraft>
    suspend fun saveDraft(draft: EntryDraft): Outcome<Unit>
    suspend fun save(command: SaveEntryCommand): Outcome<SavedEntry>
    suspend fun delete(entryId: EntryId, expectedHeads: Set<RevisionId>): Outcome<Unit>
    suspend fun restore(entryId: EntryId, revisionId: RevisionId): Outcome<SavedEntry>
    suspend fun getConflicts(entryId: EntryId): Outcome<List<JournalRevision>>
    suspend fun resolveConflict(command: ResolveConflictCommand): Outcome<SavedEntry>
}
data class SearchQuery(val text: String, val maxResults: Int = 50)
data class SearchResult(val entryId: EntryId, val title: String, val excerpt: String,
    val relevance: Double, val journalAt: Instant)
interface SearchRepository { fun search(query: SearchQuery): Flow<Outcome<List<SearchResult>>> }
interface SuggestionRepository {
    fun observeSuggestions(): Flow<List<Suggestion>>
    suspend fun refresh(): Outcome<Unit>
    suspend fun dismiss(id: SuggestionId): Outcome<Unit>
    suspend fun accept(id: SuggestionId): Outcome<DraftId>
}
interface VaultRepository {
    val state: StateFlow<VaultState>
    suspend fun lock()
    suspend fun openWith(proof: UnlockProof): Outcome<Unit>
}
interface SyncController {
    val state: StateFlow<SyncState>
    suspend fun enable(enrollment: SyncEnrollment): Outcome<Unit>
    suspend fun disable(): Outcome<Unit>
    suspend fun requestSync(): Outcome<Unit>
}
class SaveEntryUseCase @Inject constructor(private val repository: JournalRepository) {
    suspend operator fun invoke(command: SaveEntryCommand): Outcome<SavedEntry> = repository.save(command)
}
class ObserveEntriesUseCase @Inject constructor(private val repository: JournalRepository) {
    operator fun invoke(filter: EntryFilter) = repository.observeEntries(filter)
}
class SearchEntriesUseCase @Inject constructor(private val repository: SearchRepository) {
    operator fun invoke(query: SearchQuery) = repository.search(query.copy(maxResults=query.maxResults.coerceIn(1,100)))
}
~~~

UnlockProof is a single-use opaque crypto capability, not a Boolean. Validate domain constraints in use cases and repository transaction; pure trivial wrappers may be consolidated. Explicit stale expected heads return Conflict.

## Data UML and local contracts

~~~mermaid
classDiagram
    class JournalRepository {
      <<interface>>
    }
    class OfflineFirstJournalRepository
    class JournalLocalDataSource {
      <<interface>>
    }
    class RoomJournalDataSource
    class JournalDao {
      <<interface>>
    }
    class RevisionDao {
      <<interface>>
    }
    class SyncQueueDao {
      <<interface>>
    }
    class MediaLocalDataSource {
      <<interface>>
    }
    class EntryTransactionCoordinator
    class RemoteSyncDataSource {
      <<interface>>
    }
    class JournalEntityMapper
    class SyncDtoMapper
    class SyncEngine
    JournalRepository <|.. OfflineFirstJournalRepository
    JournalLocalDataSource <|.. RoomJournalDataSource
    OfflineFirstJournalRepository --> JournalLocalDataSource
    OfflineFirstJournalRepository --> EntryTransactionCoordinator
    OfflineFirstJournalRepository --> MediaLocalDataSource
    OfflineFirstJournalRepository --> JournalEntityMapper
    RoomJournalDataSource --> JournalDao
    RoomJournalDataSource --> RevisionDao
    RoomJournalDataSource --> SyncQueueDao
    SyncEngine --> RemoteSyncDataSource
    SyncEngine --> EntryTransactionCoordinator
    SyncEngine --> SyncDtoMapper
~~~

~~~kotlin
@Dao interface JournalDao {
    @Query("SELECT * FROM journal_entry WHERE lifecycle='PUBLISHED' AND is_deleted=0 ORDER BY journal_at DESC,local_id DESC")
    fun timelinePagingSource(): PagingSource<Int, JournalEntryEntity>
    @Query("SELECT * FROM journal_entry WHERE entry_id=:entryId LIMIT 1")
    suspend fun findById(entryId: String): JournalEntryEntity?
    @Upsert suspend fun upsert(entity: JournalEntryEntity)
}
interface EntryTransactionCoordinator {
    suspend fun commitDraft(draftId: DraftId, expectedHeads: Set<RevisionId>): Outcome<SavedEntry>
    suspend fun applyRemoteRevision(revision: VerifiedRemoteRevision): Outcome<Unit>
}
interface MediaImporter {
    suspend fun import(source: MediaImportSource, targetDraft: DraftId): Outcome<StagedAttachment>
}
data class StagedAttachment(val id: AttachmentId, val mimeType: String, val byteSize: Long)
interface JournalEntityMapper {
    fun toDomain(entity: JournalProjection): JournalEntry
    fun toProjection(revision: JournalRevision): JournalEntryEntity
}
interface RemoteSyncDataSource {
    suspend fun append(batch: List<EncryptedOperationDto>): AppendAcknowledgment
    suspend fun fetch(cursor: String?): OperationPage
    suspend fun uploadBlob(blob: EncryptedBlob): BlobReceipt
}
~~~

Repository save path: commitDraft; if committed and syncPending, request scheduling best effort; return committed result even if scheduler fails. In transaction read expected heads, validate draft and media reachability, allocate author counter, insert revision/association, update heads/projection/metadata/FTS, outbox if enabled, accept suggestion, delete committed draft. No network/media encoding in transaction. DAO stable local_id on updates. Remote application uses same transaction components, not UI mutation.

## Suggestion engine strategy

~~~mermaid
classDiagram
    class SignalProvider {
        <<interface>>
        +availability(context)
        +collect(context)
    }
    class PhotoSignalProvider
    class LocationSignalProvider
    class HealthConnectSignalProvider
    class CalendarSignalProvider
    class ReflectionSignalProvider
    class SuggestionAggregator
    class SuggestionRanker {
        <<interface>>
        +score(features)
    }
    class HeuristicSuggestionRanker
    class SuggestionDeduplicator
    class SuggestionRepository
    SignalProvider <|.. PhotoSignalProvider
    SignalProvider <|.. LocationSignalProvider
    SignalProvider <|.. HealthConnectSignalProvider
    SignalProvider <|.. CalendarSignalProvider
    SignalProvider <|.. ReflectionSignalProvider
    SuggestionRanker <|.. HeuristicSuggestionRanker
    SuggestionAggregator o-- SignalProvider
    SuggestionAggregator --> SuggestionRanker
    SuggestionAggregator --> SuggestionDeduplicator
    SuggestionRepository --> SuggestionAggregator
~~~

~~~kotlin
enum class SignalSource { PHOTO, LOCATION, HEALTH, CALENDAR, REFLECTION }
data class SignalContext(val windowStart: Instant, val windowEnd: Instant, val zoneId: String,
    val consentedSources: Set<SignalSource>, val maxCandidatesPerSource: Int = 30)
sealed interface SignalAvailability {
    data object Available : SignalAvailability
    data object PermissionRequired : SignalAvailability
    data object DisabledByUser : SignalAvailability
    data object UnsupportedDevice : SignalAvailability
    data object TemporarilyUnavailable : SignalAvailability
}
interface SignalProvider {
    val source: SignalSource
    suspend fun availability(context: SignalContext): SignalAvailability
    suspend fun collect(context: SignalContext): Outcome<List<JournalSignal>>
}
sealed interface JournalSignal {
    val occurredAt: Instant
    val source: SignalSource
    data class PhotoCluster(val count: Int, override val occurredAt: Instant, val fingerprint: String) : JournalSignal {
        override val source = SignalSource.PHOTO
    }
    data class LocationMoment(val approximateLabel: String?, override val occurredAt: Instant, val fingerprint: String) : JournalSignal {
        override val source = SignalSource.LOCATION
    }
    data class Workout(val activityType: String, val durationMinutes: Int, override val occurredAt: Instant) : JournalSignal {
        override val source = SignalSource.HEALTH
    }
    data class DailyMovement(val steps: Long, override val occurredAt: Instant) : JournalSignal {
        override val source = SignalSource.HEALTH
    }
    data class CalendarMoment(val fingerprint: String, override val occurredAt: Instant) : JournalSignal {
        override val source = SignalSource.CALENDAR
    }
    data class Reflection(val promptId: String, override val occurredAt: Instant) : JournalSignal {
        override val source = SignalSource.REFLECTION
    }
}
data class RankingFeatures(val recency: Double, val significance: Double,
    val novelty: Double, val confidence: Double, val diversity: Double)
interface SuggestionRanker { fun score(features: RankingFeatures): Double }
class HeuristicSuggestionRanker : SuggestionRanker {
    override fun score(features: RankingFeatures): Double {
        require(listOf(features.recency, features.significance, features.novelty,
            features.confidence, features.diversity).all { it.isFinite() && it in 0.0..1.0 })
        return (0.35*features.recency + 0.25*features.significance + 0.15*features.novelty +
            0.15*features.confidence + 0.10*features.diversity).coerceIn(0.0,1.0)
    }
}
~~~

Pipeline: unlocked lease → consent and actual permission check → bounded supervised collection → normalize time/category → cluster related events → HMAC(local key, canonical source identity/time bucket) → suppress accepted/dismissed → rank → filter/diversify → revalidate consent/session → encrypted cache transaction → Room Flow. Recency exp(-ln2*ageHours/48), feature normalization documented. Eligible >=0.55; 7-day window and expiry; 30 candidates/provider, 10 displayed, max 3/category; dismissed suppression 30 days. Raw provider records never retained. Revocation purges affected derived cache, not authored entries. Bounded parallelism, provider timeout 4s, cancel parent; isolated provider failures reported sanitized. No runtime permission prompts from worker.

~~~kotlin
suspend fun collect(context: SignalContext): List<JournalSignal> = supervisorScope {
    providers.filter { it.source in context.consentedSources }.map { provider ->
        async(dispatcher) {
            try {
                if (provider.availability(context) != SignalAvailability.Available) emptyList()
                else when (val result = withTimeout(4_000) { provider.collect(context) }) {
                    is Outcome.Success -> result.value.take(context.maxCandidatesPerSource)
                    is Outcome.Failure -> emptyList()
                }
            } catch (e: TimeoutCancellationException) { emptyList() }
              catch (e: CancellationException) { throw e }
              catch (e: Exception) { emptyList() }
        }
    }.awaitAll().flatten()
}
~~~

## Security UML

~~~mermaid
classDiagram
    class EncryptionManager {
      <<interface>>
      +encrypt(plaintext, context)
      +decrypt(envelope, context)
      +encryptStream(source,target,context)
    }
    class TinkEncryptionManager
    class KeystoreKeyProvider {
      <<interface>>
      +createWrappingKey(alias, policy)
      +prepareUnwrap(alias, envelope)
      +deleteKey(alias)
    }
    class AndroidKeystoreKeyProvider
    class BiometricAuthManager {
      <<interface>>
      +authenticate(challenge)
      +cancel()
      +capability()
    }
    class AndroidBiometricAuthManager
    class VaultSessionManager
    class VaultSession
    class DatabaseSessionProvider
    EncryptionManager <|.. TinkEncryptionManager
    KeystoreKeyProvider <|.. AndroidKeystoreKeyProvider
    BiometricAuthManager <|.. AndroidBiometricAuthManager
    TinkEncryptionManager --> KeystoreKeyProvider
    AndroidBiometricAuthManager --> KeystoreKeyProvider
    VaultSessionManager --> EncryptionManager
    VaultSessionManager --> BiometricAuthManager
    VaultSessionManager *-- VaultSession
    DatabaseSessionProvider --> VaultSessionManager
~~~

~~~kotlin
enum class CryptoPurpose { OPERATION, OPERATION_KEY_WRAP, ATTACHMENT, ATTACHMENT_KEY_WRAP, THUMBNAIL, RECOVERY_BACKUP }
data class CryptoContext(val vaultId: String, val objectId: String, val purpose: CryptoPurpose,
    val formatVersion: Int, val keyEpoch: Int)
data class EncryptedEnvelope(val formatVersion: Int, val keyEpoch: Int,
    val ciphertext: ByteArray, val wrappedDataKey: ByteArray)
interface EncryptionManager {
    fun encrypt(plaintext: ByteArray, context: CryptoContext): EncryptedEnvelope
    fun decrypt(envelope: EncryptedEnvelope, context: CryptoContext): ByteArray
    suspend fun encryptStream(source: InputStream, target: OutputStream, context: CryptoContext): StreamEncryptionResult
}
enum class KeyProtectionPolicy { DEVICE_BOUND, BIOMETRIC_PER_USE, DEVICE_CREDENTIAL_AUTHENTICATED }
enum class KeyStatus { AVAILABLE, MISSING, INVALIDATED, AUTHENTICATION_REQUIRED }
interface KeystoreKeyProvider {
    fun createWrappingKey(alias: String, policy: KeyProtectionPolicy): Outcome<Unit>
    fun prepareUnwrap(alias: String, wrappedRoot: WrappedVaultRoot): Outcome<UnwrapChallenge>
    fun deleteKey(alias: String): Outcome<Unit>
    fun keyStatus(alias: String): KeyStatus
}
interface BiometricAuthManager {
    suspend fun authenticate(challenge: UnwrapChallenge): Outcome<UnlockProof>
    fun cancel()
    fun capability(): AuthCapability
}
interface VaultSessionManager {
    val state: StateFlow<VaultState>
    suspend fun open(proof: UnlockProof): Outcome<Unit>
    suspend fun lock()
    suspend fun <T> withSession(block: suspend (VaultSession) -> T): Outcome<T>
}
sealed interface VaultState {
    data object Locked : VaultState
    data object Authenticating : VaultState
    data object Unlocking : VaultState
    data class Unlocked(val sessionId: String, val unlockedAt: Instant) : VaultState
    data object Locking : VaultState
    data object RecoveryRequired : VaultState
    data class Error(val reason: VaultFailure) : VaultState
}
enum class VaultFailure { KEY_INVALIDATED, WRONG_RECOVERY_SECRET, DATABASE_CORRUPT, UNSUPPORTED_CRYPTO_VERSION, INTERNAL_ERROR }
~~~

Context canonical encoding used as AAD; never put user content in AAD visible to server. Session and key buffers never in UI state. Platform-only crypto handles remain in security module. 
