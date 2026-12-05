# Toolchain candidate and dependency audit — P03
2026-12-05. Candidate baseline, not lockfile or proven compatible application. Select known documented stable combinations, recheck supported patches and vulnerability status immediately before M1. No downloads/builds/dependency changes.

| Component | Initial candidate | Basis / remaining check |
|---|---|---|
| Android Gradle plugin | 9.1.1 | Published compatibility table; older stable baseline chosen for documented defaults, not claim latest. Compare maintained newer stable AGP before adoption. |
| Gradle wrapper | 9.3.1 | AGP 9.1.1 default; checksum and wrapper verification required |
| Build JDK | 17 | AGP documented default; pin distribution and patch during M1 |
| Kotlin plugin | 2.2.10 built-in baseline | AGP documented default; Compose compiler plugin must match actual Kotlin, verify library metadata; upgrade coherent set if required |
| SDK build tools | 36.0.0 | Documented AGP default |
| NDK | 28.2.13676358 | Documented AGP default, r28; verify native libraries and APK 16 KiB alignment/runtime |
| Android SDK | minSdk 34, compile/target candidate 37 only if stable SDK available and policies permit | AGP supports up to API 37; verify installed stable SDK and target requirement; no premature preview requirement |
| Compose | stable BOM 2026.11.01 candidate | Official BOM exists; compiler/Kotlin/AGP metadata compatibility unproven; choose compatible stable BOM and Material 3 feature availability, avoid alpha defaults |
| Rust | stable pinned toolchain selected at M1 | Check MSRV of resolved crates, Android targets aarch64-linux-android and x86_64-linux-android; use NDK linkers, no custom cross-compiler |
| FFI | UniFFI Kotlin candidate | Validate build integration, async errors, cancellation and R8/minified release; no additional module unless needed |

AGP 9.1.1 documents the Gradle/JDK/NDK/Kotlin defaults above; this does not establish compatibility of the entire chosen candidate set. Use built-in Kotlin rather than duplicate Kotlin Android plugin; pair Compose compiler to actual Kotlin release. Official: https://developer.android.com/build/releases/agp-9-1-0-release-notes ; https://developer.android.com/build/migrate-to-built-in-kotlin ; https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler ; https://developer.android.com/develop/ui/compose/bom/bom-mapping ; https://developer.android.com/guide/practices/page-sizes .

## License and necessity review matrix
Status: preliminary expected licensing, exact release LICENSE/NOTICE and transitive obligations NOT audited. Do not approve dependency adoption from this table. 
| Candidate | Purpose | Expected license family / check |
|---|---|---|
| UniFFI | Typed native bridge | MPL-2.0 candidate; confirm selected release, file-level obligations and distribution notices |
| rusqlite | Shared SQLite interface | MIT candidate; verify selected crate and libsqlite3-sys |
| SQLCipher community | Additional database encryption | BSD-style candidate; verify bundled SQLite/SQLCipher/crypto notices and actual feature selection |
| OpenSSL if bundled | SQLCipher crypto dependency | Apache-2.0 for modern releases; verify exact bundled version and notices |
| serde / serde_json | Provider payload mapping | MIT/Apache-2.0 candidates; exact resolved crates |
| chrono-tz / rrule | Zones/recurrence | Verify exact package and license, tzdb provenance, maintenance, supported recurrence corpus and MSRV; no final adoption |
| AndroidX / Kotlin / Gradle | Native UI/build | Verify Apache-2.0 project notices and third-party components; Google Play services separately review applicable SDK terms |
| Archivo / Roboto Flex | Display/UI typography | SIL OFL 1.1 expected, verify exact assets and reserved names/notices |
| Native crypto, HTTP/TLS and other dependencies | Security/transport | Select only if needed; review trust roots, licenses, transitive security and minimum versions |

Primary candidate repositories for later exact audits: https://github.com/mozilla/uniffi-rs ; https://github.com/rusqlite/rusqlite ; https://github.com/sqlcipher/sqlcipher ; https://github.com/openssl/openssl ; https://github.com/serde-rs/serde ; https://github.com/chronotope/chrono-tz ; https://github.com/googlefonts/roboto-flex ; https://github.com/Omnibus-Type/Archivo . Need actual resolved graph, version-specific manifests/LICENSE/NOTICE and advisories before adoption; no blanket license compatibility claim.

## Verification order after authorization
Pin compatible stable set, lock wrapper/checksum and Rust/Gradle dependencies; obtain reproducible fixture-only Android/Rust builds and inspect packaged native libraries; verify 4/16 KiB runtimes, minified FFI, SQLCipher/WAL/temporary storage and key recovery. Generate dependency inventory/SBOM and review exact transitive notices/security, including native code and fonts. Record named versions and results. If build requires incompatible library metadata or unsafe fallback, adjust the coherent candidate set with evidence; do not guess versions or weaken security. P03 remains partial until documentary exact Rust/native library release review and compatible Compose/Kotlin candidate review; empirical validation is M1 only.
