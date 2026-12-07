# Toolchain candidate and dependency audit — P03
Revised 2026-12-05 (supersedes the earlier AGP 9.1.1 baseline in this file). Documentary assessment only: no downloads into a project, builds, lockfiles or dependency changes. "Verified" below means read from a primary source on 2026-12-05 (registry metadata, crate source archive, official release page); it never means compiled, linked or run. Every pin is rechecked at M1-01 and an exact lockfile is produced there.

## Selection policy (delegated)
1. Latest stable line that is inside every published compatibility table of the set; never alpha/beta/RC unless an approved feature has no stable API.
2. At M1-01 prefer the newest patch of the chosen line that has been public for at least 14 days, unless a security fix requires newer. A release younger than that is a candidate, not a default.
3. Pre-1.0 crates (UniFFI) are pinned exactly (`=x.y.z`); upgrades are their own reviewed change.
4. One library per job. Do not add a second date/time, HTTP, JSON, database or navigation library to fill a convenience gap.
5. Record version, source URL, license expression chosen, transitive notices and advisories in the M1-01 decision record. No dependency enters without that row.

## Android build set (candidate)
| Component | Candidate | Evidence (2026-12-05) | Remaining gate |
|---|---|---|---|
| Android Gradle plugin | 9.4.x (latest patch) | AGP release pages list 9.5.x as newest; Kotlin's KGP 2.5.0 table states tested AGP range 8.8.2–9.4.1, so 9.4 is the newest AGP inside both tables. 9.5 is acceptable only after Kotlin publishes a compatible range. | M1-01 build |
| Gradle wrapper | 9.6.0 | AGP 9.4 and 9.5 minimum/default 9.6.0; KGP 2.5.0 Gradle range 8.14–9.8.1 | Wrapper checksum verification |
| JDK (build) | 17 | AGP 9.x minimum and default 17 | Pin distribution/patch at M1 |
| Kotlin (KGP, Compose compiler) | 2.5.0 (released 2026-12-02); fallback 2.4.21 with AGP 9.3.x | kotlinlang.org release and compatibility tables. Compose compiler ships with Kotlin since 2.0; use the matching `org.jetbrains.kotlin.plugin.compose` version, never a separate compiler artifact | Built-in Kotlin vs `kotlin-android` plugin decided by the AGP 9.4 docs at M1; do not apply both |
| NDK | 28.2.13676358 (AGP default) | AGP default NDK; r28+ aligns ELF to 16 KB by default (page-sizes guide) | ELF/zip alignment + 4 KB/16 KB runtime at M1-02 |
| Build tools | 36.0.0 | AGP default | — |
| SDK levels | minSdk 34; compileSdk 37; targetSdk 37 if the stable API 37 SDK is installed, else 36 | AGP 9.4/9.5 support up to API 37 | Verify stable SDK and behaviour changes of the chosen target |
| Compose BOM | 2026.12.00 (foundation/animation/ui/runtime 1.13.1; material3 1.5.0) | BOM mapping page lists 2026.12.00 first; Compose release page lists 1.13.1 and material3 1.5.0 stable | 14-day rule: 2026.11.01 acceptable fallback |
| Material 3 Expressive | material3 1.5.0 | Release notes: MotionScheme, toolbars and expressive theme reported stable; `MaterialShapes` (+ `toShape`/`toPath`) and `LoadingIndicator` remain experimental (summary-level reading; confirm verbatim at M1) | Using an experimental API needs a recorded justification and isolation behind the design-token layer |
| Navigation | Navigation 3 1.2.2 | Stable since 1.2.0 (2026-09-23); predictive back (`NavigationBackHandler`), deep link API, shared elements between scenes (an incoming-scene rendering fix is still alpha in 1.3) | M3-02/M3-04: verify card→detail shared element + predictive back on device; fall back to non-shared transition, never a custom navigator |
| Lifecycle/ViewModel, Activity | current stable at M1 (activity 1.13.0) | release pages | — |
| WorkManager | 2.12.0 | release page | Background sync only (see PLATFORM_INTEGRATIONS.md) |
| Glance (widgets) | 1.2.0 | release page (2026-08-26) | Font/shape/chronometer limits, see PLATFORM_INTEGRATIONS.md |
| Biometric (app lock, 1.0) | 1.4.0 | release page | M4-07 |
| Macrobenchmark | 1.5.0 | release page | M3-07/M6-01 |
| Google authorization | `play-services-auth` 22.0.0 candidate, AuthorizationClient | Official Google setup table and Aug 26 2026 release notes list 22.0.0; legacy Google Sign-In removed | M1-01 verify Maven artifact and actual authorization API/build |
| HTTP | OkHttp 5.5.1 (Apache-2.0) | Maven Central metadata 2026-10-22 | See ARCHITECTURE.md §Boundary execution model |
| Coroutines | kotlinx-coroutines 1.11.0 | Maven Central | Match Kotlin 2.5 requirement at M1 |

Removed from the candidate set (reasons in DECISIONS D146): Credential Manager / googleid (not needed: AuthorizationClient performs account choice and authorization; identity is verified with the token, GOOGLE_AUTHORIZATION.md), `androidx.security:security-crypto` (all APIs deprecated since 1.1.0-alpha07/beta01 "in favour of existing platform APIs and direct use of Android Keystore"), DataStore (one encrypted settings store in the Rust database; nothing is backed up). Haze removed at D146 but restored as planned UI dependency by owner D177; see follow-up below.

## Rust set (candidate)
| Crate | Candidate | License (registry, verified) | Purpose / notes |
|---|---|---|---|
| Rust toolchain | stable 1.100.1 (2026-11-25) | MIT OR Apache-2.0 | Pin via `rust-toolchain.toml` at M1; targets aarch64-linux-android, x86_64-linux-android; NDK linkers via the build integration chosen at M1 |
| uniffi | 0.32.2 (0.33.0 released 2026-11-25 is younger than 14 days) | MPL-2.0 | Typed bindings. Kotlin bindings load the library through **JNA** (confirmed in uniffi_bindgen 0.33.0 Kotlin templates). File-level MPL obligations apply to UniFFI's own files only; generated code notice reviewed at M1 |
| JNA (Android aar, transitive via bindings) | ≥5.17.0, candidate 5.19.1 | LGPL-2.1-or-later OR Apache-2.0 (Maven POM lists both) — choose Apache-2.0 | 16 KB page fix landed in 5.16.0 (#1618) and 5.17.0 (#1647). Bundles `libjnidispatch.so`: include in the 16 KB ELF audit and R8 keep rules |
| rusqlite | 0.43.0 (MSRV 1.89) | MIT | Feature `bundled-sqlcipher` |
| libsqlite3-sys | 0.40.0 | MIT | Bundled SQLite 3.54.1; `bundled-sqlcipher` uses crate `sqlcipher-src` |
| sqlcipher-src (transitive) | 421.0.0 = SQLCipher 4.21.0 + SQLite 3.54.1 + libtomcrypt 1.18.2 | MIT AND BSD-3-Clause AND blessing AND WTFPL | **No OpenSSL needed**: built with `SQLCIPHER_CRYPTO_LIBTOMCRYPT`. Third-party packaging crate (single maintainer) with SQLCipher/rusqlite test suites in its CI. Risks: bus factor, libtomcrypt 1.18.2 age; the alternative `bundled-sqlcipher-vendored-openssl` (OpenSSL 4.x via openssl-src, Apache-2.0) remains the fallback if M1 review rejects libtomcrypt. Notices: SQLCipher BSD-3, libtomcrypt public domain/WTFPL, SQLite blessing |
| jiff | 1.x (1.1.0, stable 1.0 on 2026-11-15) | Unlicense OR MIT — choose MIT | Single date/time/zone library for the core: civil dates, zoned instants, explicit DST disambiguation (earlier/later/reject). Bundled tzdb via `jiff-tzdb` 1.0.0 = IANA **2026f**; can also read Android's concatenated system `tzdata` (see ARCHITECTURE.md §Time authority) |
| rrule | 0.14.0 (2025-04-20) | MIT OR Apache-2.0 | RFC 5545 iteration only, used in floating/UTC mode behind one adapter (ARCHITECTURE.md §Recurrence adapter). Depends on chrono 0.4 and chrono-tz 0.10, whose bundled tzdb is **2025b** — therefore never used for zone conversion. Maintenance is dormant (no release for ~20 months): mitigated by corpus tests (M2-02) and containment in one module; candidate fork `rrule2` 0.15.0 has negligible adoption and is not preferred |
| serde, serde_json | serde 1.x, serde_json 1.0.154 | MIT OR Apache-2.0 | Provider payload mapping; unknown fields kept as raw JSON |
| icalendar (1.0, M4) | 0.17.17 | MIT/Apache-2.0 | ICS export only; pulls chrono/rrule already present; review again at M4 |
| zeroize | 1.9.2 | Apache-2.0 OR MIT | Clear unwrapped database key bytes after `PRAGMA key`; adopt only if the M1 key path holds key bytes in Rust memory |

No async runtime (tokio etc.), no Rust HTTP/TLS client, no OpenSSL by default: the boundary model in ARCHITECTURE.md keeps network I/O and credentials native.

## Fonts and assets
Archivo and Roboto Flex: SIL OFL 1.1 expected (upstream repositories). At M3-08 record the exact release tag, files, OFL text, Reserved Font Names, glyph coverage (Spanish), size and whether static instances are needed for widgets. No font is downloaded during M0.

## License compatibility summary (documentary)
All candidates above are permissive (MIT, Apache-2.0, BSD-3-Clause, public domain/blessing, WTFPL, Unlicense/MIT) or file-level copyleft (MPL-2.0 UniFFI) or dual-licensed with an Apache-2.0 option (JNA). None imposes a copyleft obligation on Almanac's Apache-2.0 code when used as candidates are described. This is not a legal opinion and not a substitute for the M1-01 transitive audit (e.g. `cargo-deny`/`cargo-about`-style inventory and the Gradle dependency report), which must enumerate the actual resolved graph, NOTICE files and bundled native code.

## Empirical gates (cannot be closed by documentation)
| Gate | Earliest task |
|---|---|
| AGP 9.4 + Gradle 9.6 + Kotlin 2.5 + Compose BOM resolve and build without forced versions | M1-01 |
| Rust cross-compile for both ABIs, UniFFI/JNA load, R8-minified release build | M1-02 |
| 16 KB: ELF LOAD alignment for `libalmanac_core.so`, `libjnidispatch.so`; zip alignment; runtime on 4 KB and 16 KB images | M1-02 |
| SQLCipher(libtomcrypt) encrypts DB, WAL and temp; wrong key fails closed; migration; performance acceptable | M1-03 |
| jiff reads Android system tzdata on API 34–37 (path availability) or bundled-only fallback chosen | M1-02 |
| rrule floating-mode corpus equals provider instances for supported rules | M2-02 / M2-09 |
| Navigation 3 shared element + predictive back on device | M3-02/M3-04 |
| play-services-auth version, AuthorizationClient multi-account behaviour | M1-01 / M2-04 |

Sources: https://developer.android.com/build/releases/gradle-plugin ; https://developer.android.com/build/releases/about-agp ; https://kotlinlang.org/docs/gradle-configure-project.html ; https://kotlinlang.org/docs/releases.html ; https://developer.android.com/develop/ui/compose/bom/bom-mapping ; https://developer.android.com/jetpack/androidx/releases/compose-material3 ; https://developer.android.com/jetpack/androidx/releases/navigation3 ; https://developer.android.com/jetpack/androidx/releases/glance ; https://developer.android.com/jetpack/androidx/releases/security ; https://developer.android.com/guide/practices/page-sizes ; https://github.com/java-native-access/jna/blob/master/CHANGES.md ; crates.io registry API and crate archives for uniffi, uniffi_bindgen, rusqlite, libsqlite3-sys, sqlcipher-src, jiff, jiff-tzdb, rrule, chrono-tz, icalendar, zeroize ; Maven Central metadata for OkHttp, JNA, kotlinx-coroutines ; https://static.rust-lang.org/dist/channel-rust-stable.toml .

P03 documentary state: complete as a candidate set. Remaining items are the empirical gates above plus the unverified play-services-auth version.

Follow-up references: https://developers.google.com/android/guides/setup ; https://developers.google.com/android/guides/releases . 22.0.0 documented, not resolved/downloaded. Artwork alternative review separate; no new dependencies approved.

## Haze follow-up (D177)
Haze is a planned UI dependency, not an installed/pinned library. Apache-2.0 per official repository. Select compatible stable haze-blur module at M3-01/M3-02 under existing dependency policy; optional Material 3 integration or glass module only when justified and reviewed. No reliance on Android 37.2-only native backdrop; validate Android 14+ source capture/quality/fallback, performance and license graph. See DEPENDENCY_RESEARCH.md.

D179 follow-up: Haze 2.2.0 current documented stable candidate (2026-12-02), less than 14 days old at review; recheck latest stable, maturity, compatible resolved graph and license at adoption. Core + haze-blur same version; optional Material 3/presets only justified; no dynamic versions or forced dependency overrides. Native Android 37.2 experimental route off by default. See TRANSLUCENT_MATERIAL.md.
