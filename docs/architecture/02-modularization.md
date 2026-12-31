# 2. Multi-module Gradle architecture

## Module tree

~~~text
daybook/
├── app/
├── build-logic/convention/
├── gradle/{libs.versions.toml,verification-metadata.xml,wrapper/}
├── core/
│   ├── common/          # dispatchers, clock, Outcome, utilities
│   ├── model/           # immutable domain types, value objects
│   ├── domain/          # use cases, ports, validation, causal policies
│   ├── database/        # Room, SQLCipher, FTS5, schema, migrations
│   ├── datastore/       # non-sensitive bootstrap preferences
│   ├── security/        # Keystore, keys, authentication, vault lifecycle
│   ├── media/           # encrypted streaming ingest/playback/export
│   ├── network/         # HTTP transport, DTOs, remote API
│   ├── signals/         # OS-specific signal providers
│   ├── sync/            # workers, transport orchestration, reconciliation
│   ├── data/            # repositories, mappings, transactions
│   ├── navigation/      # serializable routes
│   ├── designsystem/    # Material 3 components, theme, tokens
│   ├── ui/              # shared presentation utilities
│   └── testing/         # fixtures, fakes, test rules
├── feature/
│   ├── onboarding/
│   ├── lock/
│   ├── journal/
│   ├── editor/
│   ├── entrydetail/
│   ├── search/
│   ├── suggestions/
│   ├── insights/
│   ├── tags/
│   ├── conflicts/
│   └── settings/
├── benchmark/
├── baselineprofile/
├── docs/{architecture,adr,security,protocol,database,test-plans}/
├── .github/workflows/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── detekt.yml
~~~

## Compile-time dependencies

~~~mermaid
flowchart TD
    APP[app] --> FE[feature:*]
    APP --> DATA[core:data]
    APP --> SY[core:sync]
    APP --> SEC[core:security]
    APP --> NAV[core:navigation]
    APP --> DS[core:datastore]
    FE --> DOM[core:domain]
    FE --> MOD[core:model]
    FE --> UI[core:ui]
    FE --> NAV
    FE --> DESIGN[core:designsystem]
    UI --> MOD
    UI --> DESIGN
    DOM --> MOD
    DOM --> COM[core:common]
    MOD --> COM
    DATA --> DOM
    DATA --> DB[core:database]
    DATA --> SEC
    DATA --> MED[core:media]
    DATA --> SIG[core:signals]
    DATA --> DS
    SY --> DOM
    SY --> DB
    SY --> SEC
    SY --> MED
    SY --> NET[core:network]
    DB --> SEC
    DB --> MOD
    MED --> SEC
    SEC --> DOM
    SIG --> DOM
    NET --> COM
    DS --> COM
~~~

- DEP-001: Features cannot depend on another feature or directly on database/network/signal implementations/sync.
- DEP-002: Pure JVM model/domain/common/navigation/network with no Android framework dependency; domain never imports Compose, Room, or HTTP SDKs.
- DEP-003: Infrastructure cannot import feature or ViewModel classes.
- DEP-004: app composition root contains no business logic.
- DEP-005: sync cannot depend on data; share narrow local ports/transaction machinery, not domain repository implementations.
- DEP-006: No cyclic dependencies. Use implementation, not api unless public ABI genuinely requires it.
- DEP-007: Hilt binds implementation to domain interface; singleton means session manager singleton, not an indefinitely unlocked DB.
- DEP-008: core:testing never in production dependency graph. Enforce via Gradle dependency graph checks.

## Internal packages

Namespace is proposed as com.example.daybook, replace with approved reverse-domain identifier before publishing.

~~~text
core/domain/.../domain/
  repository/{JournalRepository,SearchRepository,SuggestionRepository,
              PreferencesRepository,VaultRepository,SyncController}.kt
  usecase/{journal,editor,search,suggestions,insights,security,sync}/
  policy/{EntryValidationPolicy,VectorClockPolicy,ConflictResolutionPolicy,
          SuggestionRankingPolicy}.kt
  signal/{SignalProvider,SignalBatch,SignalContext}.kt

core/database/.../database/
  JournalDatabase.kt
  DatabaseSessionProvider.kt
  DatabaseFactory.kt
  entity/ dao/ relation/ converter/ transaction/ migration/
  search/{Fts5Installer,Fts5SearchAdapter,FtsQueryBuilder}.kt
  di/
core/database/schemas/

core/data/.../data/
  repository/ datasource/ mapper/ transaction/ di/
core/sync/.../sync/
  worker/ engine/ remote/ checkpoint/ queue/ protocol/ di/
core/signals/.../signals/
  photo/ location/ health/ calendar/ reflection/ permissions/ di/

core/security/.../security/
  crypto/{EncryptionManager,TinkEncryptionManager,CryptoContext,EncryptedEnvelope}.kt
  keystore/{KeystoreKeyProvider,AndroidKeystoreKeyProvider}.kt
  biometric/{BiometricAuthManager,AndroidBiometricAuthManager}.kt
  session/{VaultSessionManager,VaultSession,VaultState}.kt
  recovery/ rotation/ di/
core/media/.../media/
  ingest/ crypto/ thumbnail/ playback/ gc/ export/ di/

feature/editor/.../editor/
  navigation/EditorNavigation.kt
  presentation/{EditorRoute,EditorScreen,EditorViewModel,EditorContract,EditorReducer}.kt
  presentation/component/{JournalTextEditor,AttachmentPicker,AttachmentPreview,
                          MoodSelector,TagSelector}.kt
  di/
~~~

Other features use same navigation/presentation/component structure. All public APIs explicit; no shared mega-utils.

## Convention plugins

| Plugin | Responsibility |
|---|---|
| journal.android.application | SDK, build types, packaging, release |
| journal.android.library | SDK and library defaults |
| journal.kotlin.jvm | JVM toolchain, warnings, compiler |
| journal.compose | Compose compiler/BOM |
| journal.android.feature | Feature dependencies and UI test defaults |
| journal.android.hilt | Hilt/KSP wiring |
| journal.room | KSP and schema export/migration test setup |
| journal.quality | Detekt/ktlint/lint |
| journal.testing | Test and coverage defaults |

~~~kotlin
// feature/editor/build.gradle.kts
plugins {
    id("journal.android.feature")
    id("journal.android.compose")
    id("journal.android.hilt")
    id("journal.quality")
}
android { namespace = "com.example.daybook.editor" }
dependencies {
    implementation(project(":core:model"))
    implementation(project(":core:domain"))
    implementation(project(":core:navigation"))
    implementation(project(":core:designsystem"))
    implementation(project(":core:ui"))
    testImplementation(project(":core:testing"))
}
~~~

~~~kotlin
// core/domain/build.gradle.kts
plugins {
    id("journal.kotlin.jvm")
    id("journal.quality")
}
dependencies {
    implementation(project(":core:model"))
    implementation(project(":core:common"))
    implementation(libs.kotlinx.coroutines.core)
    testImplementation(libs.junit.jupiter)
    testImplementation(libs.kotlinx.coroutines.test)
    testImplementation(libs.turbine)
}
tasks.withType<Test>().configureEach { useJUnitPlatform() }
~~~

Pinned catalog: Kotlin, AGP, Compose BOM, Lifecycle, Navigation, Hilt/KSP, Room/SQLCipher, WorkManager, Biometric, Tink, Health Connect, Media3, Paging, Serialization, Immutable Collections, Coroutines, JUnit, Turbine, Robolectric, Detekt, ktlint. No dynamic versions. Verify catalog/toolchain during M0. minSdk 30; target SDK current Play rules (36 at time of proposal). Java 17 minimum proposed; verify AGP. Lock dependencies and verification metadata; R8 and resource shrinking; native 16 KB alignment.

~~~kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepoBindings {
    @Binds abstract fun journal(impl: OfflineFirstJournalRepository): JournalRepository
    @Binds abstract fun search(impl: LocalSearchRepository): SearchRepository
    @Binds abstract fun suggestions(impl: OnDeviceSuggestionRepository): SuggestionRepository
}
~~~

Vault session leases provide scoped DB and crypto state. Do not eagerly inject DAO/Room instances into application singletons that can outlive a lock. Dispatch IO and Default computation via qualified injectables. ViewModels use viewModelScope and structured cancellation. Hilt WorkerFactory used by WorkManager. 
