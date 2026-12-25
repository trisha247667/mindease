# MindEase — Database Design (Task 9b) — DRAFT v0.1

PostgreSQL via SQLAlchemy; migrations with Alembic. Design only: no tables exist yet. `🔒` = encrypted at application level (D8, pending approval).

## 1. Entity overview
```
users 1─1 user_preferences
users 1─* sessions
users 1─* consent_records
users 1─* conversations 1─* messages
users 1─* memories 1─* memory_events
conversations 1─* conversation_summaries
messages 1─* feedback        users 1─* feedback
users 1─* safety_events      (conversation_id, message_id references nullable)
users 1─* provider_calls     (no message text)
resources (independent, reviewed content)
audit_log (append-only, no content)
```

## 2. Tables

### users
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | random, never exposed in third-party calls |
| email | citext unique not null | lower-cased |
| password_hash | text not null | argon2id |
| created_at, updated_at | timestamptz | |
| email_verified_at | timestamptz null | optional in prototype |
| deleted_at | timestamptz null | soft-delete marker; hard delete after grace period (see §4) |

### user_preferences (1:1)
user_id PK/FK→users ON DELETE CASCADE · style (`companion`/`guide`) · default_mode · response_length (`short`/`medium`/`longer`) · advice_preference (`listen_first`/`ask_first`/`suggestions_ok`) · history_enabled bool default **false** · retention_days int default 30 · memory_enabled bool default true · created_at/updated_at.

### sessions
id uuid PK · user_id FK CASCADE · token_hash (sha-256 of cookie value) · created_at · last_seen_at · expires_at · user_agent_summary (coarse) · revoked_at. No raw IP stored (data minimisation); rate limiting uses in-memory counters.

### consent_records (append-only)
id · user_id FK · type (`terms`, `privacy`, `age_18_plus`, `llm_processing`, `history`, `memory`) · version (policy version string) · granted bool · created_at. Withdrawal is a new row with granted=false. Never updated.

### conversations
id uuid PK · user_id FK CASCADE · title 🔒 null · mode · created_at · updated_at · expires_at (from retention) · ended_at null.
Only created when history is enabled; otherwise conversations exist in memory/ephemeral storage only **[Decision]** (see §5).

### messages
id uuid PK · conversation_id FK CASCADE · role (`user`/`assistant`/`system_notice`) · content 🔒 (bytea) · created_at · status (`sent`/`failed`/`stopped`) · strategy (nullable, e.g. `listen`) · intent_label null · intent_confidence null · pipeline_version.
Storing intent/strategy labels (not emotion scores) helps evaluation and debugging. Emotion-signal scores are **not** stored by default (**[Decision]**: avoids building an emotional profile of users).

### conversation_summaries
id · conversation_id FK CASCADE · content 🔒 · covers_up_to_message_id · created_at. Deleted with the conversation.

### memories
id uuid PK · user_id FK CASCADE · content 🔒 · reason 🔒 (why it was proposed, shown to user) · status (`proposed`/`approved`/`rejected`/`deleted`) · source_message_id FK null ON DELETE SET NULL · created_at · approved_at · updated_at.
**Rule (enforced in code and by test):** a memory with status `approved` must have a matching `memory_events` row of type `approved` created by the user.

### memory_events (append-only)
id · memory_id (no FK cascade delete so history survives? see §4) · user_id FK · type (`proposed`,`approved`,`edited`,`rejected`,`deleted`,`memory_disabled`) · created_at · actor (`user`/`system`). **No memory text stored here**, only the event type.

### safety_events
id · user_id FK CASCADE · conversation_id null · message_id null · level (`ambiguous`/`high`) · rule_ids (array of which rules fired) · classifier_version · created_at · user_action (`viewed_support`,`dismissed`,`continued`) null.
**No message text.** Purpose: measure false positives/negatives later; strictly minimal. Retention: short (e.g. 90 days) **[Decision]**. Not used to contact anyone.

### feedback
id · user_id FK CASCADE · message_id FK null SET NULL · category (`felt_understood`,`too_generic`,`unwanted_advice`,`misunderstood`,`too_long`,`different_style`) · note 🔒 null (optional) · created_at.

### provider_calls
id · user_id FK CASCADE (or null after deletion) · provider · model · prompt_tokens · completion_tokens · latency_ms · context_categories (array: `recent_messages`,`summary`,`memories`) · status · created_at. **No text.** Feeds the Privacy page and cost monitoring.

### resources
id · title · type (`helpline`,`counselling`,`organisation`,`guidance`) · region (country/state) · description · contact_json · languages · source_url · verified_at (date, required) · verified_by (text) · reviewed_by_clinician bool default false · status (`active`/`retired`). **Rows only enter this table with a source and verification date. No placeholder phone numbers, ever.**

### audit_log (append-only)
id · actor_user_id null · action (`login`,`logout`,`password_changed`,`export_requested`,`account_deleted`,`retention_purge`, ...) · created_at · metadata_json (no personal content). Used for security review, not analytics.

## 3. Indexes and constraints (essentials)
- `users.email` unique; `sessions.token_hash` unique; `messages (conversation_id, created_at)`; `conversations (user_id, updated_at)`; `memories (user_id, status)`; `consent_records (user_id, type, created_at)`.
- CHECK constraints on enums; NOT NULL on foreign keys; every user-owned table has `user_id` directly or via a parent.

## 4. Deletion and retention behaviour
| Data | Behaviour |
|---|---|
| Single conversation delete | Hard delete messages, summaries (CASCADE). Related `feedback.message_id` set to NULL |
| Memory delete | Content wiped immediately (row kept as `deleted` with empty content, or removed); event row stays with no content |
| History retention | Nightly job deletes conversations past `expires_at`; verified by a test with a fake clock |
| Account deletion | User confirms → account locked immediately → hard delete of all user-owned rows after a short grace period (proposed 7 days) → `audit_log` keeps only "account_deleted" with no identifiers beyond a hashed id |
| Backups | Provider backups may hold deleted data for a limited time. **The policy must state the real number once hosting is chosen; I won't invent one.** |
| Logs | No personal content in logs; rotated |
| Safety events | Short retention (e.g. 90 days), then purged |
| Provider-side copies | Governed by the provider's terms; shown in Privacy; part of the D3 decision |

## 5. Access control
- All queries go through repositories that **require `user_id`**; no repository method returns rows without a user filter (except `resources`). Tested with a two-user isolation test.
- The LLM has no database access. The context builder reads via the same repositories and returns plain text only.
- Admin access to production data: none in the MVP. Developer debugging uses synthetic data.
- Optional later: PostgreSQL row-level security as a second layer.

## 6. Encryption detail (D8, pending)
AES-256-GCM, per-field random nonce, a versioned key id stored alongside ciphertext (`v1:` prefix) so keys can rotate. Key from environment, not in the repo or database. Tests: round-trip, tamper detection, wrong key fails.

## 7. Open decisions
| ID | Decision | Recommendation |
|---|---|---|
| D8 | Application-level encryption | Yes |
| D9 | Default retention 30 days when history is on | Yes |
| D11 | When history is off, hold conversation only in the browser/session memory | Yes: minimises stored data |
| D12 | Store emotion-signal scores? | No |
| D13 | Safety events retention (90 days) | Agree with a clinical reviewer later |
| D14 | Account deletion grace period (7 days) | Yes |

## 8. What would make this design wrong
- If history-off conversations are held only client-side, reloading the page loses the conversation. Must be clear in the UI.
- A per-field encryption scheme makes evaluation datasets harder to build from real data. That's intentional: evaluation uses synthetic and public data only.
