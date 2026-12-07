# Release preflight — P09
2026-12-05. Documentation of what must exist before testers and before public release, who owns each step, and the evidence format. Nothing has been registered, signed, purchased or published. Owner decisions are marked **OD** and summarized with recommendations in FREEZE_REVIEW.md.

## 1. Owner-controlled prerequisites
| ID | Item | Needed before | Recommendation |
|---|---|---|---|
| O-01 | Apache-2.0 `LICENSE` (verbatim text from apache.org) and `NOTICE` naming the copyright holder (**OD-02**) | First code merge (M1-01) | Add both in one commit once the holder is confirmed. Confirmed attribution: Marco García. LICENSE and NOTICE added during M0. No contributor license agreement; inbound=outbound under Apache-2.0 section 5. |
| O-02 | Permanent application ID and release signing key (**OD-03**) | Registering OAuth clients (M2-04) | Owner confirmed `app.almanac.calendar` and one securely backed-up owner-held release key (D161); not registered, no key generated. Prefer a controlled namespace where feasible; domain ownership is not an Android ID syntax requirement. Changing the application ID after installation creates a different app rather than a normal update. One owner-held release key (RSA 3072+ or EC P-256), generated offline, stored in two offline backups, never in the repository or CI during alpha/beta; same key for private alpha, beta and 1.0 so testers upgrade without data loss. Debug builds use application ID suffix `.debug` and the debug key. APK signature schemes v2+v3 (v3 allows future key rotation). Key loss means no further updates for existing installs: backups are mandatory. |
| O-03 | Google Cloud development project, Calendar API enabled, OAuth consent screen (External, Testing), Android OAuth clients for debug and release SHA-256/SHA-1 fingerprints, named test users, two test Google accounts (and a Workspace test tenant if available) | M2-04 live proof, M2-09 | Free Standard Tier only; record scope sensitivity labels shown by the console; no billing account linked. |
| O-04 | Private tester distribution channel (**OD-04**) | Private alpha (M4-08) | Confirmed: Firebase App Distribution without SDK. See §4. |
| O-05 | Homepage and privacy policy on a domain the owner verifies in Search Console (**OD-05**) | Submitting OAuth verification (target: after M4-08 when scopes are final; required before 1.0 and before >100 users) | See §5. |
| O-06 | Security contact: enable GitHub private vulnerability reporting on the repository and add `SECURITY.md` | First tester build | Free; no email address published unless owner wants one. |
| O-07 | Name clearance decision (**OD-06**) | Public 1.0 (M6-03) | See §3. |

## 2. Licensing and notices
- Repository: Apache-2.0 (D001). Source headers: SPDX identifier line per file (`SPDX-License-Identifier: Apache-2.0`) — decided now to avoid churn later; enforced by lint at M1-04.
- Third-party notices: generate from the resolved graph at M1-04 (Rust and Gradle), ship an in-app "Open-source licenses" screen and `THIRD_PARTY_NOTICES` in release artifacts, include font OFL texts and per-artwork credits (artwork is CC0/public domain, credit given anyway). Tool selection is an M1-04 dependency decision (prefer maintained generators; no hand-maintained lists).
- Preliminary compatibility in TOOLCHAIN_CANDIDATE.md; final audit is a release blocker (M6-03).

## 3. Name clearance plan
Desk search (free, by owner or agent with owner approval), recorded with date and query: USPTO trademark search, IMPI (Mexico) MARCia, EUIPO eSearch, WIPO Global Brand Database — classes 9 and 42; Google Play and Apple App Store; GitHub and F-Droid; domain availability. Initial web search (2026-12-05) found two iOS apps in the same category: "Almanac: Events Countdown" and "Paws Almanac" (calendar extras). Android/GitHub collisions not found in that search; this is not a clearance. "Almanac" is a common dictionary word, which tends to make exclusive rights narrower but descriptive conflicts likelier.
Outcomes: (a) keep "Almanac" with a distinguishing store/display name if needed (e.g. "Almanac Calendar"); (b) rename before public release. A professional search is optional recurring/one-off cost → owner decision (OD-06). The application ID is independent of the display name, so renaming later does not break updates.

## 4. Private distribution (alpha/beta)
| Option | Cost | Tester experience | Privacy | Notes |
|---|---|---|---|---|
| Firebase App Distribution (no SDK in app) | Free | Email invite, Android "App Tester" app notifies about updates | Google processes tester emails/device info for distribution only | Upload via console by owner; no app code change; Firebase project can be the O-03 development project. **Recommended.** |
| Private GitHub repository releases | Free | Testers need GitHub accounts and access; manual update checks | GitHub only | Simple, but awkward for non-developer testers. |
| Google Play internal/closed testing | One-time Play developer registration fee | Play-managed updates | Google Play | Couples alpha to Play evaluation, which D137 keeps separate. Not recommended now. |
| Direct file sharing (Drive link) | Free | Manual install/update | Link holders | Hard to control redistribution. Fallback only. |
Never attach test APKs to public GitHub releases (RELEASE_PLAN.md). Tester consent note: build is pre-release, data stays on device and with Google, how to report issues privately.

## 5. Google OAuth publishing path
| Stage | Status | Limits/consequences (verified facts in GOOGLE_AUTHORIZATION.md) |
|---|---|---|
| Development, M2 live proof, private alpha | Testing, named test users | Refresh-token-based grants expire in 7 days in Testing; testers may have to re-authorize weekly (actual on-device behaviour recorded at M2-09). |
| Private beta | Testing (if ≤ test-user cap and weekly re-authorization acceptable) or In production after verification | Owner chooses at M6-02 based on tester count and alpha experience. |
| Public 1.0 | In production, verified | Sensitive Calendar scopes require brand verification, demo video and scope justification; no restricted-scope security assessment expected (confirm scope labels in console). Homepage and privacy policy must be on a verified owned domain. |
**OD-05**: whether a `information89.github.io` site satisfies "verified domain you own" is not stated by Google. Options: try GitHub Pages first (free; risk of rejection and delay) or register a domain (small recurring cost, highest certainty). Recommendation: register a domain before submitting verification if the owner accepts the recurring cost; otherwise attempt GitHub Pages and accept possible delay.

## 6. Privacy policy and store-independent disclosures (draft before alpha, final before verification)
Must state: data accessed (Google Calendar scopes and why), on-device storage and encryption, no Almanac servers/analytics/ads/AI processing, Google API Services User Data Policy and Limited Use compliance statement, data deletion (disconnect, uninstall, Google account permissions page), optional artwork downloads (no personal data), contact for privacy questions, and the network inventory (PRIVACY_SECURITY.md).

## 7. Release checklist (1.0; reuse subset for alpha/beta)
Version name/code; changelog; bundled tzdb updated to latest jiff-tzdb and version recorded; dependency/advisory audit clean or waived per rules (no waivers for security/data integrity); notices regenerated; reproducible build instructions and source tag; release APK signed with O-02 key (v2+v3), `apksigner verify` output recorded; SHA-256 checksums published; 16 KB alignment check of the final APK; privacy policy and SECURITY.md links live; OAuth production status and quota rechecked; name clearance outcome recorded; owner approval recorded (M7-01).

## 8. Acceptance matrix (evidence required per gate)
| Gate | Evidence records (templates §9) |
|---|---|
| M1-05 | Toolchain record; build records for both ABIs; 16 KB alignment record; storage/key test record; dependency/license record |
| M2-09 | Synthetic suite record; live provider record (test accounts only, owner-authorized); quota observation |
| M3-07 | MVP acceptance record (airplane-mode journeys), accessibility record, owner design review record |
| M4-08 | Feature scenario records, launcher/widget record, notification/Live Update record, tester consent record |
| M5-03 | Design sign-off record, visual regression record, rights/catalog record |
| M6-01..03 | Device matrix record, performance/battery record, security/privacy record, upgrade/migration record |
| M7-01 | Release record (§7) |

## 9. Evidence templates
Each record is a short markdown entry in the PR or `docs/evidence/<gate>.md` (directory created at M1, not now):
- **Run record**: task ID, commit SHA, command(s) exactly as run, toolchain versions, fixture set/version, environment (host OS / device model, Android version, API level, refresh rate, page size), start/end time, result (pass/fail/blocked) with counts, links to logs (redacted), deviations and follow-up.
- **Device record**: device, OS build, launcher (for widgets), settings changed (battery saver, Doze forced, permission states), observations, screenshots with synthetic data only.
- **Dependency record**: name, version, source, chosen license expression, NOTICE obligations, advisories checked (tool + date), necessity, owner approval if exception.
- **Live provider record**: owner authorization reference, test accounts (aliases only), scopes granted, calls made (counts), quota used, observed behaviours, cleanup performed. Never paste tokens, real event content or emails.
- **Review record**: reviewer, scope, findings, decision, follow-ups.
Rule: a record states only what was actually run; anything skipped is marked "not run" with reason.

## Owner follow-up 2026-12-05
OD-05 confirmed: free GitHub Pages first, paid domain only if necessary with separate owner approval. Google requires domain ownership verification; acceptance of github.io not established. https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification . OD-06 confirmed: keep Almanac as working name, free desk research, clearance before public release. Initial follow-up found Almanac: Events Countdown (https://apps.apple.com/us/app/almanac-events-countdown/id6504696550) and an automatic calendar repo (https://github.com/Almanac-team/almanac/). Official search interfaces identified: https://marcanet2.impi.gob.mx/ , https://tmsearch.uspto.gov/ , https://www.wipo.int/en/web/global-brand-database . Registry query results were not obtained in this pass; no legal clearance or claim of availability. OD-02/03 pending explanation/owner selection; actual rights remain with contributors unless assigned, project label does not create a legal entity. Stable app ID independent of visible name; signing key private, local and backed up, no generation now. OD-04: owner plans friends as private testers; Firebase App Distribution no-SDK/no-cost recommendation (https://firebase.google.com/docs/app-distribution ; https://firebase.google.com/products/app-distribution) vs manual signed APKs; channel not approved. Explicit tester OAuth allowlist remains separate. No registrations, purchase, sharing or signing performed.

## Second owner follow-up — 2026-12-05
OD-02 confirmed Marco García; O-01 repository LICENSE and NOTICE now present on planning branch (Apache-2.0 text from SPDX license-list-data, https://github.com/spdx/license-list-data/blob/main/json/details/Apache-2.0.json ; canonical reference https://www.apache.org/licenses/LICENSE-2.0). Owner copyright attribution applies to owner's contributions, not assignment of contributor rights. Third-party notices remain later gates.
OD-04 confirmed Firebase App Distribution for private friend testing without an SDK; actual project/setup, consent, invitation and upload remain blocked and separately authorized. Google receives tester registration/email data in distribution service; no integrated analytics/telemetry. Keep separate Calendar OAuth allowlist.
OD-03 project-only ID requested; app.almanac.calendar recommended but not chosen. No apparent exact match in initial public web search; this does not establish availability or eligibility. Preserve consistent ID/signing key across tester/public updates once selected. Source: https://developer.android.com/build/configure-app-module .
Android developer verification is a distinct distribution requirement, including outside Play. Google's 2026-11-19 update states global rollout begins January 2027 and expands to all installation sources on certified devices over several months; the limited account now supports up to 50 authorized devices, free, no government ID verification (Google account/other setup requirements still apply). Check latest policy, actual registration eligibility and account limits before private alpha. Free limited account is a candidate for friends; separately assess full distribution requirements/fees before public GitHub 1.0; no automatic enrollment or purchases. Do not use bypass instructions as distribution strategy. Android Developer Console registration ties package name to signing certificate; verify status once an authorized signed APK exists. Sources: https://developer.android.com/blog/posts/android-developer-verification-2027 ; https://developer.android.com/developer-verification/guides/faq ; https://developer.android.com/developer-verification/guides/android-developer-console . Add package registration/eligibility evidence to O-02/O-04 and M6-03 release checklist; no new implementation packages.

## P06/P08 session 1 identity confirmation
OD-03 resolved: app.almanac.calendar, one owner-controlled release key with secure backups, separate debug identity. O-02 remains an execution prerequisite: verify registration/namespace eligibility, generate key locally only after authorization, retain backups and configure signing fingerprints; never commit secrets. Earlier candidate lists and unconfirmed labels are historical. No registration, key generation, Google setup or distribution performed.
