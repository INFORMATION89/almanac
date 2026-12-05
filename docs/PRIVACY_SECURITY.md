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
