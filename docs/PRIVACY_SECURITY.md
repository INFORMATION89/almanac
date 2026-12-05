# Privacy and security requirements — Block 11

Status: decisions made under owner-delegated technical planning authority, 2026-12-05; implementation and release scope not frozen.

## Data handling
- No Almanac account, independently hosted server, advertising, analytics, or automatic telemetry/crash reporting. Local redacted diagnostics; only user-initiated, previewable report sharing. Never include tokens, event contents, participant details, account identifiers or private URLs in diagnostics or test fixtures.
- Direct provider synchronization and authentication; optional artwork downloads isolated from calendar/account/location data. No third-party calendar-data processing or generative AI. Maintain a network/data inventory naming destination, purpose, fields, trigger and retention. No silent additional services.
- Request minimum provider scopes and OS permissions in context. Support denial and revocation without unsafe workarounds. Publish accurate privacy policy and Google Limited Use disclosure before distribution; verify OAuth consent, scope classification and verification requirements, applicable deletion obligations and quotas/billing before release.

## Storage and credentials
- App-private credential-encrypted storage and additional encryption at rest for sensitive database/queued changes/drafts, using established authenticated encryption/storage implementations and native protected key management. No custom cryptography. Exact encrypted SQLite approach, key lifecycle, migrations, failure recovery and cross-platform interoperability to be specified and validated in architecture/dependency blocks. Android Keystore protects keys, not arbitrary plaintext tokens; use provider/platform credential APIs or encrypted token storage as applicable.
- Exclude credentials, calendar data, mutation queues and sensitive preferences from cloud backup and device transfer. Allow only explicitly non-sensitive preferences where supported, verify actual backup/restore behavior. Explain that unsynced changes can be lost on uninstall/device loss; no implied remote backup of local drafts.
- Optional biometric/device-credential application lock and sensitive-preview controls for notifications, widgets and recent-app previews. App lock is UI access control, not a guarantee against a compromised device. Specify compatibility with background reminders/sync and lock-screen redaction; detailed release allocation to be decided in release scope.
- Retain authorized cached history with configurable storage controls; separate calendar and artwork caches. Never clear pending mutations/drafts through ordinary cache cleanup. Remove sensitive temporary files and invalidate affected widget/notification outputs.

## Account lifecycle and exports
- Distinguish transient expiry, explicit disconnect and confirmed revoked access. Expiry: retain eligible data and edits, request reconnection. Disconnect: show unsynced changes, offer sync/retry or explicit discard (cancel remains available); revoke authorization where supported and appropriate, cancel pending operations and notifications, remove account data/credentials and invalidate rendered views. Do not delete remote events merely by disconnecting. If offline, explain revocation may require provider-side action; remove local access safely. Confirmed loss of access: stop affected requests, purge inaccessible provider data and derived caches according to provider terms, reconcile pending edits without leaking revoked data or retrying unauthorized writes; provider deletion obligations override retention. Exact failure recovery and cross-account token/grant scope remain to be specified.
- Support permitted user-initiated event export (ICS per earlier approval) and non-sensitive preferences export; no credential export or bulk provider data transfer beyond authorized use. Review permission/ownership and provider policy; warn about sensitive exports.
- Public responsible vulnerability reporting policy, private channel for sensitive reports, dependency/asset audits, verified fixes and disclosure process. No secrets committed. Test access isolation, deletion/revocation, backup exclusions, redaction, app lock, key loss, offline recovery and network inventory.

## References and unresolved gates
- Google Workspace user data/developer policy: https://developers.google.com/workspace/workspace-api-user-data-developer-policy
- Google API Services User Data Policy: https://developers.google.com/terms/api-services-user-data-policy
- Android Keystore: https://developer.android.com/privacy-and-security/keystore
- Android backup guidance: https://developer.android.com/privacy-and-security/risks/backup-best-practices
- Google Workspace quota and usage tiers (review before release; no paid enrollment authorized): https://developers.google.com/workspace/guides/quota-usage-tiers

Exact OAuth flows, provider policy compliance, storage library, key management, lock behavior, deletion semantics, data retention budgets and any costs require research/verification; these are requirements, not claims of completed implementation. Escalate material tradeoffs with a short plain-language explanation.

## Storage key lifecycle (delegated decision, 2026-12-05; empirical proof M1-03)
- One random 256-bit database key per installation, generated with the platform CSPRNG on first store creation. It is wrapped with an AES-GCM key held in Android Keystore (non-exportable, StrongBox when available, no user-authentication requirement so reminders and sync work while the screen is locked; app lock is UI-only, see above). The wrapped blob and IV live in app-private no-backup storage. Jetpack `security-crypto` is not used (deprecated).
- Open: native unwraps, passes key bytes once to Rust for `PRAGMA key` (raw-key form), Rust clears its copy; native clears its buffer. No key in logs, exceptions, FFI debug output or diagnostics.
- Failure: Keystore key missing/invalidated or decryption failure → store reports `key unavailable`; no plaintext fallback, no silent reset. User-facing recovery offers "reset local data and resync" with an explicit warning listing unsynced edits that will be lost (count only). This is the only path that deletes the database and it requires confirmation.
- Before first unlock after reboot the app is not direct-boot aware: no store access, so reminders resume after unlock (PLATFORM_INTEGRATIONS.md states the user-visible consequence).
- `PRAGMA temp_store=MEMORY`; WAL and journal are encrypted by SQLCipher (verify at M1-03); no other sensitive files except cached rendered artwork (not personal) and transient share/export files deleted after the share intent completes.

## Backup decision (delegated)
`android:allowBackup`-style cloud backup and device-to-device transfer exclude everything (data extraction rules exclude all domains). All preferences live in the encrypted store, so no non-sensitive subset is backed up; settings export (M4-07) is the supported transfer path. This satisfies D127 (backup of non-sensitive preferences was permitted, not required).

## Network and data inventory (initial; must match observed traffic at M6-01)
| Destination | Purpose | Data sent | Trigger | Retention on device |
|---|---|---|---|---|
| Google Play services (on-device API) | OAuth authorization, access tokens | Requested scopes, chosen account (by Play services) | Connect account, token renewal | Tokens not persisted by Almanac |
| `openidconnect.googleapis.com` userinfo (exact endpoint verified at M2-04) | Verify account subject | Bearer token | After each new authorization | Subject ID + email in encrypted store |
| `www.googleapis.com/calendar/v3` | Calendar list, events, mutations | Bearer token, calendar/event IDs, edited fields, sync tokens | Open, edits, refresh, background sync | Encrypted store until purge/disconnect |
| `oauth2.googleapis.com/revoke` (or Play services revoke API) | Revoke on disconnect | Token | Explicit disconnect | — |
| Optional artwork catalog host (TBD at M5-01) | Curated optional downloads | Catalog/asset IDs only; no account, calendar, location or device identifiers beyond what HTTPS inherently exposes | User opts into downloads | Artwork cache with storage controls |
| Map/meeting/browser apps (local intents, not network) | Directions, join links | Location text or meeting URL | Explicit user tap | — |
No other destination is permitted without a decision-log entry and an update of this table.
