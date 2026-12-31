# 6. Compose navigation and immutable UDF contracts

Original Material 3 design. Four main destinations Journal, Suggestions, Insights, Settings. Contextual create and search. Responsive, accessible RTL/dark mode; no content in task previews by default.

~~~mermaid
flowchart TD
    START[Startup] --> EXISTS{Vault exists?}
    EXISTS -->|No| ONB[Onboarding]
    EXISTS -->|Yes| LOCK[Lock]
    ONB --> LOCK
    LOCK --> REC[Recovery]
    REC --> LOCK
    LOCK -->|Unlocked| J[Journal timeline]
    subgraph MAIN[Authenticated graph]
        J
        S[Suggestions]
        I[Insights]
        SET[Settings]
        J --> E[Editor]
        J --> D[Entry detail]
        J --> SE[Search]
        J --> T[Tags]
        J --> TR[Trash]
        D --> E
        D --> M[Media viewer]
        D --> C[Conflict resolution]
        SE --> D
        T --> J
        TR --> D
        S --> SD[Suggestion preview]
        SD --> E
        I --> MH[Mood history]
        MH --> D
        SET --> SEC[Security settings]
        SET --> P[Signal privacy]
        SET --> SY[Sync settings]
        SET --> EX[Export and backup]
        SET --> A[About and licenses]
        SEC --> RS[Recovery setup]
        SY --> DEV[Authorized devices]
    end
    MAIN -->|Lock| LOCK
~~~

## Type-safe routing

~~~kotlin
@Serializable data object OnboardingRoute
@Serializable data object LockRoute
@Serializable data object RecoveryRoute
@Serializable data object MainGraphRoute
@Serializable data class JournalRoute(val tagId: String? = null)
@Serializable data object SuggestionsRoute
@Serializable data object InsightsRoute
@Serializable data object SettingsRoute
@Serializable data class EditorRoute(val draftId: String)
@Serializable data class EntryDetailRoute(val entryId: String)
@Serializable data class MediaViewerRoute(val entryId: String, val attachmentId: String)
@Serializable data object SearchRoute
@Serializable data object TagsRoute
@Serializable data object TrashRoute
@Serializable data class SuggestionDetailRoute(val suggestionId: String)
@Serializable data object MoodHistoryRoute
@Serializable data class ConflictRoute(val entryId: String)
@Serializable data object SecuritySettingsRoute
@Serializable data object SignalPrivacyRoute
@Serializable data object SyncSettingsRoute
@Serializable data object DevicesRoute
@Serializable data object ExportBackupRoute
@Serializable data object RecoverySetupRoute
@Serializable data object AboutRoute
~~~

Screen and ViewModel convention for every route: OnboardingScreen/OnboardingViewModel, LockScreen/LockViewModel, RecoveryScreen/RecoveryViewModel, JournalScreen/JournalViewModel, EditorScreen/EditorViewModel, EntryDetailScreen/EntryDetailViewModel, MediaViewerScreen/MediaViewerViewModel, SearchScreen/SearchViewModel, TagsScreen/TagsViewModel, TrashScreen/TrashViewModel, SuggestionsScreen/SuggestionsViewModel, SuggestionDetailScreen/SuggestionDetailViewModel, InsightsScreen/InsightsViewModel, MoodHistoryScreen/MoodHistoryViewModel, ConflictScreen/ConflictViewModel, SettingsScreen/SettingsViewModel, SecuritySettingsScreen/SecuritySettingsViewModel, SignalPrivacyScreen/SignalPrivacyViewModel, SyncSettingsScreen/SyncSettingsViewModel, DevicesScreen/DevicesViewModel, ExportBackupScreen/ExportBackupViewModel, RecoverySetupScreen/RecoverySetupViewModel, AboutScreen stateless.

~~~kotlin
@Composable fun AuthenticatedNavHost(nav: NavHostController) {
    NavHost(navController = nav, startDestination = JournalRoute()) {
        composable<JournalRoute> {
            JournalScreenRoute(onEntryClick = { nav.navigate(EntryDetailRoute(it.value)) },
                onDraftReady = { nav.navigate(EditorRoute(it.value)) }, onSearch = { nav.navigate(SearchRoute) })
        }
        composable<EditorRoute> { EditorScreenRoute(onSaved = { nav.popBackStack() }) }
        composable<EntryDetailRoute> { EntryDetailScreenRoute() }
        composable<SuggestionsRoute> { SuggestionsScreenRoute() }
        // Each remaining typed destination registered via feature-owned extensions.
    }
}
~~~

Root only composes authenticated graph when vault unlocked. Clear authenticated graph and associated state stores on lock; deep link IDs never bypass auth. Routes/SavedStateHandle contain opaque IDs and non-sensitive flags only, no body, title, query, health, file path, recovery words or tokens.

## UDF

~~~mermaid
flowchart LR
    UI[Compose screen] --> I[Typed Intent] --> VM[ViewModel]
    VM --> UC[Use case] --> R[Repository] --> DB[(SQLCipher)]
    DB --> F[Flow] --> VM
    VM --> RED[Reducer] --> ST[Immutable UiState] --> UI
    VM --> E[Transient Platform Effect] --> UI
~~~

~~~kotlin
interface MviState
interface MviIntent
interface MviEffect
interface StateHolder<S : MviState,I : MviIntent,E : MviEffect> {
    val state: StateFlow<S>
    val effects: Flow<E>
    fun onIntent(intent: I)
}
enum class LoadStatus { IDLE, LOADING, READY, ERROR }
enum class SaveStatus { CLEAN, DIRTY, SAVING, SAVED, FAILED }
enum class SyncUiStatus { DISABLED, OFFLINE, PENDING, SYNCING, UP_TO_DATE, AUTH_REQUIRED, BLOCKED }
data class UiNotice(val id: String, val messageCode: String)
enum class InsightPeriod { WEEK, MONTH, YEAR }
enum class ThemeMode { SYSTEM, LIGHT, DARK }
enum class ExportFormat { ENCRYPTED, PLAINTEXT }
enum class SettingsSection { SECURITY, PRIVACY, SYNC, EXPORT, ABOUT }
~~~

Use immutable snapshots and persistent collections; annotation @Immutable is a contract, not an automatic safety guarantee. Define immutable presentation models derived from domain (EntryUiModel, AttachmentUiModel, ImmutableRichDocument, ConflictUiModel, RevisionUiModel, SuggestionUiModel, TagUiModel, DeletedEntryUiModel, DeviceUiModel, MoodCount, DailyEntryCount, MoodHistoryItem). For large timeline use separate PagingData stream cached within vault-bound ViewModel, not state containing all entries.

### Core contracts

~~~kotlin
@Immutable data class JournalUiState(
    val loading: LoadStatus = LoadStatus.LOADING, val filter: EntryFilter = EntryFilter(),
    val entryCount: Int = 0, val isEmpty: Boolean = false, val syncStatus: SyncUiStatus = SyncUiStatus.DISABLED,
    val creatingDraft: Boolean = false, val pendingDraftId: DraftId? = null, val notice: UiNotice? = null
) : MviState
sealed interface JournalIntent : MviIntent {
    data object CreateEntry : JournalIntent
    data class OpenEntry(val id: EntryId) : JournalIntent
    data class ChangeFilter(val filter: EntryFilter) : JournalIntent
    data class ToggleFavorite(val entryId: EntryId) : JournalIntent
    data object RequestSync : JournalIntent
    data class AcknowledgeNotice(val id: String) : JournalIntent
}
sealed interface JournalEffect : MviEffect { data object ScrollToTop : JournalEffect }

@Immutable data class EditorUiState(
    val loading: LoadStatus = LoadStatus.LOADING, val draftId: DraftId? = null,
    val entryId: EntryId? = null, val title: String = "",
    val document: ImmutableRichDocument = ImmutableRichDocument.empty(),
    val attachments: PersistentList<AttachmentUiModel> = persistentListOf(),
    val selectedTags: PersistentSet<TagId> = persistentSetOf(),
    val mood: Mood? = null, val location: LocationSnapshot? = null,
    val saveStatus: SaveStatus = SaveStatus.CLEAN, val importingAttachments: Int = 0,
    val pendingConflict: ConflictUiModel? = null, val savedEntryId: EntryId? = null,
    val notice: UiNotice? = null
) : MviState
sealed interface EditorIntent : MviIntent {
    data class TitleChanged(val title: String) : EditorIntent
    data class DocumentChanged(val document: ImmutableRichDocument) : EditorIntent
    data object AddPhotoOrVideo : EditorIntent
    data object AddAudio : EditorIntent
    data class MediaSelected(val importHandles: List<String>) : EditorIntent
    data class RemoveAttachment(val attachmentId: AttachmentId) : EditorIntent
    data class SetMood(val mood: Mood?) : EditorIntent
    data class SetTags(val tags: Set<TagId>) : EditorIntent
    data class SetLocation(val location: LocationSnapshot?) : EditorIntent
    data object Save : EditorIntent
    data object DiscardDraft : EditorIntent
    data object Back : EditorIntent
    data class NoticeAcknowledged(val id: String) : EditorIntent
}
sealed interface EditorEffect : MviEffect {
    data object LaunchPhotoPicker : EditorEffect
    data object LaunchAudioPicker : EditorEffect
    data object RequestAudioPermission : EditorEffect
    data object RequestForegroundLocation : EditorEffect
    data object HideKeyboard : EditorEffect
}

@Immutable data class EntryDetailUiState(val loading: LoadStatus = LoadStatus.LOADING,
    val entry: EntryUiModel? = null, val isDeleted: Boolean = false,
    val showDeleteConfirmation: Boolean = false, val working: Boolean = false, val notice: UiNotice? = null) : MviState
sealed interface EntryDetailIntent : MviIntent {
    data object Edit : EntryDetailIntent
    data object ToggleFavorite : EntryDetailIntent
    data object DeleteRequested : EntryDetailIntent
    data object ConfirmDelete : EntryDetailIntent
    data object CancelDelete : EntryDetailIntent
    data object Restore : EntryDetailIntent
    data object ResolveConflict : EntryDetailIntent
    data class OpenAttachment(val id: AttachmentId) : EntryDetailIntent
    data object Export : EntryDetailIntent
}

@Immutable data class SearchUiState(val query: String = "", val results: PersistentList<SearchResult> = persistentListOf(),
    val searching: Boolean = false, val notice: UiNotice? = null) : MviState
sealed interface SearchIntent : MviIntent {
    data class QueryChanged(val query: String) : SearchIntent
    data class ResultSelected(val entryId: EntryId) : SearchIntent
    data object Clear : SearchIntent
}

@Immutable data class SuggestionsUiState(val loading: LoadStatus = LoadStatus.LOADING,
    val enabled: Boolean = false, val suggestions: PersistentList<SuggestionUiModel> = persistentListOf(),
    val sourceAvailability: PersistentMap<SignalSource,SignalAvailability> = persistentMapOf(),
    val refreshing: Boolean = false, val notice: UiNotice? = null) : MviState
sealed interface SuggestionsIntent : MviIntent {
    data object Refresh : SuggestionsIntent
    data class OpenSuggestion(val id: SuggestionId) : SuggestionsIntent
    data class AcceptSuggestion(val id: SuggestionId) : SuggestionsIntent
    data class DismissSuggestion(val id: SuggestionId) : SuggestionsIntent
    data object ConfigureSources : SuggestionsIntent
}

@Immutable data class InsightsUiState(val loading: LoadStatus = LoadStatus.LOADING,
    val selectedPeriod: InsightPeriod = InsightPeriod.MONTH, val entryCount: Int = 0,
    val currentWritingStreak: Int = 0, val favoriteCount: Int = 0,
    val moodDistribution: PersistentList<MoodCount> = persistentListOf(),
    val writingActivity: PersistentList<DailyEntryCount> = persistentListOf(), val notice: UiNotice? = null) : MviState
sealed interface InsightsIntent : MviIntent {
    data class PeriodChanged(val period: InsightPeriod) : InsightsIntent
    data object OpenMoodHistory : InsightsIntent
    data object Refresh : InsightsIntent
}

@Immutable data class LockUiState(val status: VaultState = VaultState.Locked,
    val biometricAvailable: Boolean = false, val credentialFallbackAvailable: Boolean = false,
    val recoveryAvailable: Boolean = false, val notice: UiNotice? = null) : MviState
sealed interface LockIntent : MviIntent {
    data object Unlock : LockIntent
    data object UseDeviceCredential : LockIntent
    data object CancelAuthentication : LockIntent
    data object RecoverVault : LockIntent
    data class AuthenticationCompleted(val challengeId: String) : LockIntent
}
sealed interface LockEffect : MviEffect {
    data class ShowBiometricPrompt(val oneTimeChallengeId: String) : LockEffect
    data class ShowCredentialPrompt(val oneTimeChallengeId: String) : LockEffect
}

@Immutable data class ConflictUiState(val loading: LoadStatus = LoadStatus.LOADING,
    val entryId: EntryId? = null, val revisions: PersistentList<RevisionUiModel> = persistentListOf(),
    val selectedRevisionIds: PersistentSet<RevisionId> = persistentSetOf(),
    val mergedDocument: ImmutableRichDocument? = null, val resolving: Boolean = false,
    val notice: UiNotice? = null) : MviState
sealed interface ConflictIntent : MviIntent {
    data class KeepRevision(val revisionId: RevisionId) : ConflictIntent
    data class MergeManually(val document: ImmutableRichDocument) : ConflictIntent
    data object KeepDeletion : ConflictIntent
    data object RestoreEntry : ConflictIntent
    data object ConfirmResolution : ConflictIntent
}
~~~

### Supporting contracts

~~~kotlin
@Immutable data class OnboardingUiState(val step: Int = 0, val creatingVault: Boolean = false,
    val recoveryConfigured: Boolean = false, val notice: UiNotice? = null) : MviState
@Immutable data class RecoveryUiState(val recovering: Boolean = false, val recoveryAvailable: Boolean = false,
    val notice: UiNotice? = null) : MviState
@Immutable data class MediaViewerUiState(val attachmentId: AttachmentId? = null,
    val availability: MediaAvailability = MediaAvailability.UNAVAILABLE, val positionMs: Long = 0,
    val durationMs: Long = 0, val playing: Boolean = false, val notice: UiNotice? = null) : MviState
@Immutable data class TagsUiState(val tags: PersistentList<TagUiModel> = persistentListOf(),
    val working: Boolean = false, val notice: UiNotice? = null) : MviState
@Immutable data class TrashUiState(val entries: PersistentList<DeletedEntryUiModel> = persistentListOf(),
    val working: Boolean = false, val notice: UiNotice? = null) : MviState
@Immutable data class SuggestionDetailUiState(val suggestion: SuggestionUiModel? = null,
    val accepting: Boolean = false, val pendingDraftId: DraftId? = null, val notice: UiNotice? = null) : MviState
@Immutable data class MoodHistoryUiState(val period: InsightPeriod = InsightPeriod.MONTH,
    val records: PersistentList<MoodHistoryItem> = persistentListOf(), val loading: LoadStatus = LoadStatus.LOADING) : MviState
@Immutable data class SettingsUiState(val theme: ThemeMode = ThemeMode.SYSTEM,
    val syncEnabled: Boolean = false, val suggestionsEnabled: Boolean = false, val appVersion: String = "") : MviState
@Immutable data class SecuritySettingsUiState(val biometricEnabled: Boolean = false,
    val autoLockSeconds: Int = 0, val secureDisplayEnabled: Boolean = true,
    val recoveryConfigured: Boolean = false, val notice: UiNotice? = null) : MviState
@Immutable data class SignalPrivacyUiState(val enabledSources: PersistentSet<SignalSource> = persistentSetOf(),
    val availability: PersistentMap<SignalSource,SignalAvailability> = persistentMapOf(), val notice: UiNotice? = null) : MviState
@Immutable data class SyncSettingsUiState(val enabled: Boolean = false,
    val status: SyncUiStatus = SyncUiStatus.DISABLED, val pendingOperations: Int = 0,
    val lastSuccessfulSync: Instant? = null, val unmeteredOnly: Boolean = false, val notice: UiNotice? = null) : MviState
@Immutable data class DevicesUiState(val devices: PersistentList<DeviceUiModel> = persistentListOf(),
    val loading: LoadStatus = LoadStatus.LOADING, val notice: UiNotice? = null) : MviState
@Immutable data class ExportBackupUiState(val format: ExportFormat = ExportFormat.ENCRYPTED,
    val exporting: Boolean = false, val progress: Float = 0f, val notice: UiNotice? = null) : MviState
@Immutable data class RecoverySetupUiState(val configured: Boolean = false,
    val confirmationRequired: Boolean = false, val notice: UiNotice? = null) : MviState

sealed interface OnboardingIntent : MviIntent {
    data object Next : OnboardingIntent
    data object Back : OnboardingIntent
    data object CreateVault : OnboardingIntent
    data object ConfigureRecovery : OnboardingIntent
    data object Complete : OnboardingIntent
}
sealed interface RecoveryIntent : MviIntent {
    data class SubmitMaterial(val secretHandle: String) : RecoveryIntent
    data object Cancel : RecoveryIntent
    data object Retry : RecoveryIntent
}
sealed interface MediaViewerIntent : MviIntent {
    data object Play : MediaViewerIntent
    data object Pause : MediaViewerIntent
    data class Seek(val positionMs: Long) : MediaViewerIntent
    data object RetryDownload : MediaViewerIntent
    data object Close : MediaViewerIntent
}
sealed interface TagsIntent : MviIntent {
    data class Create(val label: String) : TagsIntent
    data class ReplaceLabel(val id: TagId,val newLabel: String) : TagsIntent
    data class RemoveAssociations(val id: TagId) : TagsIntent
    data class Select(val id: TagId) : TagsIntent
}
sealed interface TrashIntent : MviIntent {
    data class Restore(val entryId: EntryId) : TrashIntent
    data object EmptyTrashRequested : TrashIntent
    data object ConfirmPurge : TrashIntent
}
sealed interface SuggestionDetailIntent : MviIntent {
    data object Accept : SuggestionDetailIntent
    data object Dismiss : SuggestionDetailIntent
    data object Back : SuggestionDetailIntent
}
sealed interface MoodHistoryIntent : MviIntent {
    data class ChangePeriod(val period: InsightPeriod) : MoodHistoryIntent
    data class OpenEntry(val entryId: EntryId) : MoodHistoryIntent
}
sealed interface SettingsIntent : MviIntent {
    data class ChangeTheme(val theme: ThemeMode) : SettingsIntent
    data class OpenSection(val section: SettingsSection) : SettingsIntent
    data object LockNow : SettingsIntent
}
sealed interface SecuritySettingsIntent : MviIntent {
    data class SetBiometric(val enabled: Boolean) : SecuritySettingsIntent
    data class SetAutoLock(val seconds: Int) : SecuritySettingsIntent
    data class SetSecureDisplay(val enabled: Boolean) : SecuritySettingsIntent
    data object SetupRecovery : SecuritySettingsIntent
}
sealed interface SignalPrivacyIntent : MviIntent {
    data class EnableSource(val source: SignalSource) : SignalPrivacyIntent
    data class DisableSource(val source: SignalSource) : SignalPrivacyIntent
    data class RequestPermission(val source: SignalSource) : SignalPrivacyIntent
    data object PurgeSuggestionCache : SignalPrivacyIntent
}
sealed interface SyncSettingsIntent : MviIntent {
    data object Enable : SyncSettingsIntent
    data object Disable : SyncSettingsIntent
    data object SyncNow : SyncSettingsIntent
    data class SetUnmeteredOnly(val enabled: Boolean) : SyncSettingsIntent
    data object DeleteCloudData : SyncSettingsIntent
}
sealed interface DevicesIntent : MviIntent {
    data object AddDevice : DevicesIntent
    data class RevokeDevice(val deviceId: String) : DevicesIntent
    data class ConfirmRevocation(val deviceId: String) : DevicesIntent
    data object Refresh : DevicesIntent
}
sealed interface ExportBackupIntent : MviIntent {
    data class ChangeFormat(val format: ExportFormat) : ExportBackupIntent
    data object StartExport : ExportBackupIntent
    data object ImportBackup : ExportBackupIntent
    data object Cancel : ExportBackupIntent
}
sealed interface RecoverySetupIntent : MviIntent {
    data object GenerateSecret : RecoverySetupIntent
    data class ConfirmSecret(val secretHandle: String) : RecoverySetupIntent
    data object RotateSecret : RecoverySetupIntent
}
sealed interface PlatformEffect : MviEffect {
    data class Authenticate(val challengeId: String) : PlatformEffect
    data class CreateDocument(val mimeType: String) : PlatformEffect
    data class OpenDocument(val mimeTypes: List<String>) : PlatformEffect
    data class LaunchPermissionRequest(val source: SignalSource) : PlatformEffect
    data class OpenSystemSettings(val source: SignalSource) : PlatformEffect
    data object OpenPairingScanner : PlatformEffect
    data object OpenAccountAuthentication : PlatformEffect
}
~~~

Effect mapping: onboarding/security/recovery setup authenticate; recovery opens file; privacy requests permission/settings; sync account auth; devices pairing; export document create/open; no effects for media, tags, trash, mood history, detail, suggestion preview except explicit export via platform bridge. EmptyFlow for no effect destinations. Secrets retained only in one-time buffer, not StateFlow. Navigation durable in state when save/draft creation occurs; not rely on transient channel for durable outcomes.

### ViewModel and lifecycle

~~~kotlin
@HiltViewModel class EditorViewModel @Inject constructor(
    private val saveEntry: SaveEntryUseCase,
    private val draftRepository: DraftRepository,
    savedStateHandle: SavedStateHandle
) : ViewModel(), StateHolder<EditorUiState,EditorIntent,EditorEffect> {
    private val route = savedStateHandle.toRoute<EditorRoute>()
    private val _state = MutableStateFlow(EditorUiState(draftId = DraftId(route.draftId)))
    override val state = _state.asStateFlow()
    private val channel = Channel<EditorEffect>(Channel.BUFFERED)
    override val effects = channel.receiveAsFlow()
    private val saveMutex = Mutex()
    override fun onIntent(intent: EditorIntent) {
        when (intent) {
            is EditorIntent.TitleChanged -> {
                _state.update { it.copy(title=intent.title,saveStatus=SaveStatus.DIRTY) }
                scheduleEncryptedDraftSave()
            }
            EditorIntent.Save -> viewModelScope.launch {
                if (!saveMutex.tryLock()) return@launch
                try {
                    _state.update { it.copy(saveStatus=SaveStatus.SAVING) }
                    when (val result=saveEntry(flushDraftAndBuildSaveCommand())) {
                        is Outcome.Success -> _state.update { it.copy(saveStatus=SaveStatus.SAVED,savedEntryId=result.value.entryId) }
                        is Outcome.Failure -> applySaveError(result.error)
                    }
                } finally { saveMutex.unlock() }
            }.let { Unit }
            EditorIntent.AddPhotoOrVideo -> { viewModelScope.launch { channel.send(EditorEffect.LaunchPhotoPicker) } }
            else -> handleRemainingIntent(intent) // production reducer exhaustive
        }
    }
}

@Composable fun EditorScreenRoute(onSaved: () -> Unit, vm: EditorViewModel=hiltViewModel()) {
    val state by vm.state.collectAsStateWithLifecycle()
    val lifecycle = LocalLifecycleOwner.current.lifecycle
    val picker = rememberLauncherForActivityResult(
        ActivityResultContracts.PickMultipleVisualMedia(maxItems=20)
    ) { uris -> /* register opaque authorized handles; dispatch MediaSelected */ }
    LaunchedEffect(vm,lifecycle) {
        lifecycle.repeatOnLifecycle(Lifecycle.State.STARTED) {
            vm.effects.collect { effect ->
                when(effect) {
                    EditorEffect.LaunchPhotoPicker -> picker.launch(
                        PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageAndVideo))
                    else -> handlePlatformEffect(effect)
                }
            }
        }
    }
    LaunchedEffect(state.savedEntryId) { if(state.savedEntryId != null) onSaved() }
    EditorScreen(state=state,onIntent=vm::onIntent)
}
~~~

Actions serialized/versioned to avoid stale autosave; 500ms debounced encrypted drafts, flush before save/navigation, restore only after unlock. Process death may lose uncommitted keystrokes, never committed entries or durable drafts. No rememberSaveable of sensitive inputs. Recover staged media after restart; expired picker grants request reselection. collectAsStateWithLifecycle; cancellation on lock; transient effect channel single consumer, not exactly once across death. User-facing strings via resources, no raw exceptions. 
