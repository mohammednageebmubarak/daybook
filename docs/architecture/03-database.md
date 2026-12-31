# 3. Encrypted database, FTS5 and attachment persistence

All tables, indexes, queries and derived caches are within SQLCipher. Files use separate AEAD. No plaintext database backup, persistent temporary plaintext or external media copy. This is the logical/physical design baseline; Room-exported schema JSON and migration scripts become exact build authority during M0.

## Types and storage

| Domain | Kotlin entity | SQLite |
|---|---|---|
| Global ID | String UUID v4 | TEXT |
| Local row ID/counter/time/duration | Long | INTEGER |
| Boolean | Boolean | INTEGER 0/1 |
| Enum | String stable code | TEXT |
| Coordinates and score | Double | REAL |
| Envelopes, clocks, snapshots | ByteArray | BLOB |
| Structured document | String versioned JSON | TEXT |

UTC epoch ms; journal_at distinct from created_at and updated_at; zone_id IANA. No local row ID sync. Fields non-null unless marked ?. Files: databases/journal.db (+ encrypted WAL), no_backup/vault/key-envelope.cbor, no_backup/media/{objects,thumbnails,staging}/opaque-id.enc, no_backup/recovery/, files/datastore/bootstrap.preferences_pb (non-sensitive bootstrap only).

~~~mermaid
erDiagram
    JOURNAL_ENTRY ||--o| ENTRY_FTS : indexed_by
    JOURNAL_ENTRY ||--o{ MEDIA_ATTACHMENT : owns
    JOURNAL_ENTRY ||--o{ ENTRY_TAG_CROSS_REF : tagged
    TAG ||--o{ ENTRY_TAG_CROSS_REF : joins
    JOURNAL_ENTRY ||--o| LOCATION_SNAPSHOT : location
    JOURNAL_ENTRY ||--o| MOOD_LOG : mood
    JOURNAL_ENTRY ||--o{ ENTRY_REVISION : revisions
    JOURNAL_ENTRY ||--o{ REVISION_HEAD : heads
    ENTRY_REVISION ||--o| REVISION_HEAD : identifies
    ENTRY_REVISION ||--o{ REVISION_ATTACHMENT : references
    MEDIA_ATTACHMENT ||--o{ REVISION_ATTACHMENT : retained_by
    ENTRY_REVISION ||--o| SYNC_QUEUE : outbox
    JOURNAL_ENTRY ||--o{ DRAFT_ENTRY : drafts
    DRAFT_ENTRY ||--o{ DRAFT_MEDIA : stages
    MEDIA_ATTACHMENT ||--o{ DRAFT_MEDIA : retains
    SUGGESTION_ITEM o|--o{ DRAFT_ENTRY : initiates
    SUGGESTION_ITEM o|--o| JOURNAL_ENTRY : accepted_as
    JOURNAL_ENTRY {
      integer local_id PK
      string entry_id UK
      string lifecycle
      string selected_revision_id
      string title
      string body_json
      string body_plain
      boolean is_deleted
      integer journal_at
    }
    ENTRY_FTS {
      integer rowid PK
      string title
      string body
    }
    MEDIA_ATTACHMENT {
      string attachment_id PK
      string entry_id FK
      string storage_name UK
      blob wrapped_dek
      string availability
    }
    TAG {
      string tag_id PK
      string normalized_name UK
      string display_name
    }
    ENTRY_TAG_CROSS_REF {
      string entry_id PK,FK
      string tag_id PK,FK
    }
    LOCATION_SNAPSHOT {
      string entry_id PK,FK
      float latitude
      float longitude
      string precision
    }
    MOOD_LOG {
      string entry_id PK,FK
      integer mood_score
    }
    ENTRY_REVISION {
      string revision_id PK
      string entry_id FK
      string author_device_id
      integer author_counter
      blob vector_clock
      blob snapshot_payload
      boolean is_tombstone
    }
    REVISION_HEAD {
      string revision_id PK,FK
      string entry_id FK
    }
    REVISION_ATTACHMENT {
      string revision_id PK,FK
      string attachment_id PK,FK
      integer sort_order
    }
    SYNC_QUEUE {
      string operation_id PK
      string revision_id FK
      string status
      integer attempt_count
    }
    DRAFT_ENTRY {
      string draft_id PK
      string entry_id FK
      blob payload
      blob base_heads
    }
    DRAFT_MEDIA {
      string draft_id PK,FK
      string attachment_id PK,FK
    }
    SUGGESTION_ITEM {
      string suggestion_id PK
      string fingerprint UK
      float score
      string status
      blob payload
    }
    USER_PREFERENCES {
      integer singleton_id PK
      boolean sync_enabled
      boolean suggestions_enabled
      integer auto_lock_seconds
    }
    SYNC_STATE {
      integer singleton_id PK
      string remote_cursor
      integer local_device_counter
      integer key_epoch
    }
~~~

FTS rowid relationship is logical; not SQLite foreign key. Entry projection rebuilds from revision heads. Never purge media referenced by any retained revision or draft. FKs enabled; cascade only when physically safe; outbox RESTRICT.

## Exact column inventory

Notation: S=String/TEXT, L=Long/INTEGER, I=Int/INTEGER, B=Boolean/INTEGER, D=Double/REAL, X=ByteArray/BLOB. Optional nullable ?.

| Table | Columns and constraints |
|---|---|
| journal_entry | local_id L PK auto; entry_id S unique; title S default ""; body_json S; body_plain S; created_at L immutable; updated_at L; journal_at L; zone_id S; lifecycle S DRAFT/PUBLISHED/TOMBSTONED; selected_revision_id S? (null only unpublished); is_deleted B; is_favorite B; is_conflicted B derived. Index (lifecycle,is_deleted,journal_at DESC,local_id DESC), (lifecycle,is_deleted,is_favorite,journal_at DESC). |
| entry_fts | rowid L logical journal_entry.local_id; title S; body S; normal FTS5 virtual table, unicode61, prefix 2/3, BM25. |
| media_attachment | attachment_id S PK; entry_id S FK CASCADE; media_type S IMAGE/VIDEO/AUDIO; mime_type S; storage_name S unique; thumbnail_storage_name S?; wrapped_dek X?; byte_size L; ciphertext_size L; width_px I?; height_px I?; duration_ms L?; ciphertext_sha256 X; availability S LOCAL_READY/REMOTE_ONLY/DOWNLOADING/UNAVAILABLE/CORRUPT; crypto_version I; created_at L. Index entry_id. LOCAL_READY requires wrapped key + verified file. Immutable object. |
| suggestion_item | suggestion_id S PK; fingerprint S unique (local HMAC); category S; score D finite [0,1]; payload X; status S ACTIVE/DISMISSED/ACCEPTED/EXPIRED; source_mask L; algorithm_version I; created_at L; event_at L; expires_at L; accepted_entry_id S? FK SET NULL; index (status,expires_at,score), accepted_entry_id. Local-only. |
| tag | tag_id S PK; normalized_name S unique; display_name S. Local deterministic SHA256 of versioned Unicode-normalized case-folded label, never exposed outside ciphertext. Label replacement modifies affected entry revisions. |
| entry_tag_cross_ref | entry_id S FK CASCADE + tag_id S FK CASCADE; composite PK; index tag_id. Derived visible association. |
| location_snapshot | entry_id S PK FK CASCADE; latitude D [-90,90]; longitude D [-180,180]; accuracy_meters D? non-negative finite; label S?; precision S; captured_at L. User-confirmed inclusion. |
| mood_log | entry_id S PK FK CASCADE; mood_score I 1..5; mood_label S; recorded_at L. 1 very unpleasant through 5 very pleasant, not diagnosis. |
| entry_revision | revision_id S PK; entry_id S FK CASCADE; author_device_id S; author_counter L positive; vector_clock X canonical encoding; snapshot_payload X canonical versioned snapshot; schema_version I; is_tombstone B; authored_at L; unique (author_device_id,author_counter); index (entry_id,authored_at). |
| revision_head | revision_id S PK FK CASCADE; entry_id S FK CASCADE; index entry_id; assert same owner as revision. |
| revision_attachment | revision_id S FK CASCADE, attachment_id S FK RESTRICT; composite PK; sort_order I; index attachment_id; assert same entry. |
| sync_queue | operation_id S PK; revision_id S unique FK RESTRICT; status S PENDING/IN_FLIGHT/RETRY_SCHEDULED/BLOCKED/ACKNOWLEDGED; attempt_count I; next_attempt_at L; lease_until L?; last_error_code S?; encrypted_envelope X? (reuse once created); created_at L; index (status,next_attempt_at). |
| draft_entry | draft_id S PK; entry_id S FK CASCADE; suggestion_id S? FK SET NULL; payload X; base_heads X; updated_at L; index entry_id. Allocate unpublished entry shell if new. |
| draft_media | draft_id S FK CASCADE; attachment_id S FK RESTRICT; composite PK; sort_order I; index attachment_id. |
| user_preferences | singleton_id I PK value 1; sync_enabled B; suggestions_enabled B; photo_suggestions_enabled B; location_suggestions_enabled B; health_suggestions_enabled B; calendar_suggestions_enabled B; biometric_lock_enabled B; auto_lock_seconds I; sync_unmetered_only B; secure_display_enabled B; theme S. Sensitive toggles false by default; actual key policy authoritative. |
| sync_state | singleton_id I PK value 1; device_id S; remote_cursor S?; local_device_counter L; key_epoch I; last_successful_sync_at L?; protocol_version I. |
| operation_receipt | operation_id S PK; ciphertext_hash X; author_device_id S; applied_at L. |
| device_membership | device_id S PK; membership_version L; authorized B; signing_public_key X; encryption_public_key X; signed_record X. |
| attachment_transfer | attachment_id S FK PK; direction S; remote_upload_id S?; offset_bytes L; checkpoint X?; updated_at L. |
| key_epoch_transition | epoch I PK; encrypted_state X; status S; updated_at L. |

All derived metadata must match selected revision. Published requires selected head; tombstoned flag and lifecycle must agree. Room annotations, CHECK constraints or equivalent verified triggers/domain checks; index every FK child. Do not change local_id during upsert. Draft attachments have durable metadata before publishing. Never use destructive production migration.

## Room sample

~~~kotlin
@Entity(
    tableName = "journal_entry",
    indices = [
        Index(value = ["entry_id"], unique = true),
        Index(value = ["lifecycle", "is_deleted", "journal_at", "local_id"]),
        Index(value = ["lifecycle", "is_deleted", "is_favorite", "journal_at"])
    ]
)
data class JournalEntryEntity(
    @PrimaryKey(autoGenerate = true) @ColumnInfo(name = "local_id")
    val localId: Long = 0,
    @ColumnInfo(name = "entry_id") val entryId: String,
    val title: String,
    @ColumnInfo(name = "body_json") val bodyJson: String,
    @ColumnInfo(name = "body_plain") val bodyPlain: String,
    @ColumnInfo(name = "created_at") val createdAt: Long,
    @ColumnInfo(name = "updated_at") val updatedAt: Long,
    @ColumnInfo(name = "journal_at") val journalAt: Long,
    @ColumnInfo(name = "zone_id") val zoneId: String,
    val lifecycle: String,
    @ColumnInfo(name = "selected_revision_id") val selectedRevisionId: String?,
    @ColumnInfo(name = "is_deleted") val isDeleted: Boolean,
    @ColumnInfo(name = "is_favorite") val isFavorite: Boolean,
    @ColumnInfo(name = "is_conflicted") val isConflicted: Boolean
)

@Entity(
    tableName = "entry_tag_cross_ref",
    primaryKeys = ["entry_id", "tag_id"],
    foreignKeys = [
        ForeignKey(entity = JournalEntryEntity::class,
            parentColumns = ["entry_id"], childColumns = ["entry_id"],
            onDelete = ForeignKey.CASCADE),
        ForeignKey(entity = TagEntity::class,
            parentColumns = ["tag_id"], childColumns = ["tag_id"],
            onDelete = ForeignKey.CASCADE)
    ],
    indices = [Index(value = ["tag_id"])]
)
data class EntryTagCrossRefEntity(
    @ColumnInfo(name = "entry_id") val entryId: String,
    @ColumnInfo(name = "tag_id") val tagId: String
)
~~~

## FTS5 exact DDL and access

Room validates ordinary entities; install unmanaged normal-content virtual table and exact triggers on new creation and explicit migrations. Rebuild from published projections when tokenizer/index changes. This is not external-content or contentless FTS.

~~~sql
CREATE VIRTUAL TABLE IF NOT EXISTS entry_fts
USING fts5(title, body, tokenize='unicode61 remove_diacritics 2', prefix='2 3');

CREATE TRIGGER IF NOT EXISTS journal_entry_fts_ai
AFTER INSERT ON journal_entry
WHEN new.is_deleted=0 AND new.lifecycle='PUBLISHED'
BEGIN
  INSERT INTO entry_fts(rowid,title,body) VALUES(new.local_id,new.title,new.body_plain);
END;

CREATE TRIGGER IF NOT EXISTS journal_entry_fts_au
AFTER UPDATE OF title,body_plain,is_deleted,lifecycle ON journal_entry
BEGIN
  DELETE FROM entry_fts WHERE rowid=old.local_id;
  INSERT INTO entry_fts(rowid,title,body)
  SELECT new.local_id,new.title,new.body_plain
  WHERE new.is_deleted=0 AND new.lifecycle='PUBLISHED';
END;

CREATE TRIGGER IF NOT EXISTS journal_entry_fts_ad
AFTER DELETE ON journal_entry
BEGIN
  DELETE FROM entry_fts WHERE rowid=old.local_id;
END;

SELECT e.local_id, e.entry_id, e.title, e.journal_at,
       bm25(entry_fts,4.0,1.0) AS rank
FROM entry_fts JOIN journal_entry e ON e.local_id=entry_fts.rowid
WHERE entry_fts MATCH ? AND e.is_deleted=0 AND e.lifecycle='PUBLISHED'
ORDER BY rank ASC,e.journal_at DESC LIMIT ?;
~~~

~~~kotlin
@Dao
interface EntrySearchDao {
    @RawQuery(observedEntities = [JournalEntryEntity::class])
    fun observeSearchResults(query: SupportSQLiteQuery): Flow<List<SearchRow>>
}
object FtsQueryBuilder {
    fun build(raw: String): String? {
        val words = Regex("[\\p{L}\\p{N}][\\p{L}\\p{N}\\p{M}]*")
            .findAll(raw.take(256)).map { it.value }.take(12).toList()
        return words.takeIf { it.isNotEmpty() }?.joinToString(" AND ") { "\"$it\"*" }
    }
}
~~~

Bind MATCH and LIMIT arguments; limit 1..100; debounce 250ms and flatMapLatest; do not log search. Unicode normalization for Arabic diacritics and mixed RTL needs documented fixtures, not claim full Arabic stemming. Test triggers on all writes incl remote reconciliation, undo/restore and migrations.

## SQLCipher

~~~kotlin
class EncryptedDatabaseFactory(
    private val context: Context,
    private val migrations: Array<Migration>
) {
    fun create(secret: ByteArray): JournalDatabase {
        System.loadLibrary("sqlcipher")
        val factory = SupportOpenHelperFactory(secret.copyOf())
        return Room.databaseBuilder(context, JournalDatabase::class.java, "journal.db")
            .openHelperFactory(factory)
            .addMigrations(*migrations)
            .setJournalMode(RoomDatabase.JournalMode.WRITE_AHEAD_LOGGING)
            .addCallback(Fts5DatabaseCallback())
            .build()
    }
}
~~~

Use net.zetetic.database.sqlcipher.SupportOpenHelperFactory, check ownership and wiping of passphrase copies with pinned driver. Vault-scoped DB lifetime, no allowMainThreadQueries. AES-256, integrity protection on, plaintext header disabled, verify encrypted WAL/temp, temp_store memory where supported, cipher_memory_security on where supported after benchmarking, foreign keys on, no automatic backup. Native ABI/16KB validation. High-entropy derived DB secret, not user text. Test PRAGMA cipher_version, compile_options, foreign_keys, integrity_check, foreign_key_check and real FTS5 MATCH encrypted on supported devices.

## Migration

Increase schema version; export schema JSON and test every historical supported version on real encrypted fixture; explicit non-destructive migration; preserve data if migration fails; rebuild FTS; never plaintext export. Example legacy change:

~~~kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE journal_entry ADD COLUMN is_favorite INTEGER NOT NULL DEFAULT 0")
        // install index defined by the target Room schema
        db.execSQL("CREATE INDEX IF NOT EXISTS index_journal_entry_favorite ON journal_entry(is_favorite)")
    }
}
~~~

This example is illustrative and must match actual released schema, not the initial schema in this proposal. Failed migration leaves source intact; key rotation and DB migration tested separately with interruption. Never fallbackToDestructiveMigration in production.
