# Repository health report

Date: 2026-12-06
Repository: `bitbybit91/wallet-tethrus` (fork of Mycelium Bitcoin Wallet)
HEAD on `master`: `5a79c74d3` (2026-02-09, “update lib for 16KB page size”)
App version in Gradle: `3.21.0.0` (`versionCode` 3210000)

## STOP — do not build or sign a release from this tree

This pass stops at the report. No Gradle changes, no keystore, no signed APK or AAB, no GitHub Actions release workflow, and no privacy-policy page were added.

The license is not GPL and not AGPL. It is also not a single missing file. It is **unclear as a product license**, and where the text is specific it **does not allow commercial use, modification, or distribution** of the application that would be shipped.

GitHub classifies the repository license as **Other / SPDX `NOASSERTION`**.

### What the license files actually say

| Location | What it grants |
| --- | --- |
| Root `LICENSE` | A component table only. It is not a license grant. It labels `mbw` as MS-RSL and several libraries as Apache 2.0. It does not mention `walletcore`, `mbwlib`, `trezor` (file is Apache 2.0), `LVL`, or the FIO / modularization submodules. |
| `mbw/LICENSE` and `mbw/src/main/res/raw/license_mycelium.txt` | **Microsoft Reference Source License (MS-RSL)**, copyright 2013–2014 Megion Research and Development GmbH. “Reference use” is read-only use inside your company to debug, maintain, or interoperate with *your* products. The grant **excludes distribution outside the company**. There is no right to modify, no right to ship a derivative app, and no trademark license. |
| `bitlib/LICENSE`, `wapi/LICENSE`, `trezor/LICENSE`, `lt-api` source headers | Apache 2.0 (commercial use and modification allowed, with attribution and the usual patent terms). |
| `libs/nordpol/LICENSE` | MIT. |
| Source headers across the tree | 217 files declare MS-RSL, 212 declare Apache 2.0, **1155 have no license header**. `wapi` is labeled Apache in `wapi/LICENSE`, while individual files in that module declare MS-RSL. |

The module that produces the Play artifact is `:mbw`. Its own `LICENSE` is MS-RSL. A signed release APK/AAB, a privacy policy presented as the app’s policy, and CI that publishes that binary would be a modified, distributed derivative. MS-RSL does not allow that.

Apache 2.0 on the libraries does not relicense the application module.

### What would be required before any later production work

1. A written license from the copyright holder (Megion / Mycelium) that permits modification and commercial distribution of `mbw` and of every MS-RSL file still in the tree, **or** replacement of those files with code the owner has rights to ship. MS-RSL itself cannot be “fixed” in Gradle.
2. A decision on the app name and Android application id. Prodnet is **Mycelium Wallet**, application id **`com.mycelium.wallet`**. That id is the official Mycelium Play listing. MS-RSL also withholds trademark rights in the licensor’s name and logo. Publishing this fork under that name and id needs the Play listing owner and a trademark license. Choosing a new name and id is a product decision, not a build fix.
3. Third-party accounts and backends this fork does not own. Credentials for several of them are compiled into the tree (see Security). They are Mycelium project credentials, not this owner’s. Operating a production wallet still needs the owner’s own accounts, listed below. Swapping the Bitcoin/Ethereum sync backends is an architectural change and was not attempted.

## Framework and language

- Android multi-module Gradle project. Application module `:mbw`. Library modules include `bitlib`, `walletcore`, `wapi`, `walletmodel`, `mbwlib`, `lt-api`, `view`, `trezor`, `btchip`, `LVL`, `libs:nordpol`, `wallet-console`, `testhelper`.
- Languages: Java and Kotlin (about 696 `.java` and 887 `.kt` files). UI is Views, ViewBinding, and Data Binding. No Compose.
- Build stack already on current Play SDK levels: Android Gradle Plugin **8.12.1**, Gradle wrapper **8.13**, Kotlin **2.0.21**, KSP, JDK **17**, SQLDelight 2.0.2. `compileSdk` **36**, `targetSdk` **36**, `minSdk` **24**.
- AndroidX is on (`android.useAndroidX=true`) with Jetifier still enabled.
- Product flavors: `prodnet`, `btctestnet`, `huaweiProdnet`.
- Two Git submodules are recorded and **not checked out** (directories are empty):
  - `fiosdk_kotlin` → `https://github.com/mycelium-com/fiosdk_kotlin` @ `7f57fe20ff149248f2621c15bef71d4a6c178c9c`
  - `wallet-android-modularization-tools` → `https://github.com/mycelium-com/wallet-android-modularization-tools` @ `e7a3d58d947d00a7a122e69508d09561c8c07c95`
  Settings include `:fiosdk` and `:androidfioserializationprovider` from the first submodule. A build of `:mbw` cannot configure until those are initialized.

## Activity

- Last commit on `master`: **2026-02-09**. Today is 2026-12-06, so the default branch has had no commits for about ten months.
- GitHub Issues are **disabled**. `open_issues_count` is 5, and all five are open pull requests. No human issue tracker.
- Open PRs (all bot-authored, none merged): #7 (ready, Copilot, TRON/build docs, 2026-04-23), #8 (draft, Copilot, Codemagic/F-Droid), #9 and #10 (draft, Cursor, ETH tx hash), #11 (draft, Cursor, news build break).
- Remote `pushed_at` 2026-07-03 is PR branch activity, not a `master` commit.
- Verdict: the upstream Mycelium project is a long-lived wallet; **this fork’s default branch is stale**. Automated draft PRs exist. No maintainer merge since February 2026. Not archived, not actively maintained.

## Supported vs missing build targets

Present:

- Gradle wrapper (`gradlew`, `gradle/wrapper/gradle-wrapper.properties`).
- Debug and release build types. Flavors `prodnet`, `btctestnet`, `huaweiProdnet`.
- `assembleProdnetRelease` / `assembleBtctestnetRelease` are the documented APK tasks. `bundleProdnetRelease` exists as a stock AGP task (AAB). CI does not build or upload an AAB.
- Unit tests across `bitlib`, `walletcore`, `wapi`, `lt-api`, `mbw`, `mbwlib`, `trezor` (106 `*Test*` sources) plus `mbw` instrumented tests. They were **not run** in this pass.
- `.github/workflows/ci.yml` builds **debug** APKs on `ubuntu-latest`, checks `targetSdk` 36, and diffs a reproducible rebuild. `.github/workflows/rc.yml` builds release APKs on a self-hosted runner `mbw-builder` and does not sign from GitHub Secrets.
- `Dockerfile` is an older reproducible-build image (Ubuntu 18.04, platform android-34, build-tools 34, NDK 21.1.6352462) and does not match `compileSdk` 36.

Missing or not production-ready:

- Release signing reads `keys.properties` (`prodKeyStore`, `prodKeyAlias`, `prodKeyStorePassword`, `prodKeyAliasPassword`) if that file exists. Otherwise release uses the committed `debug.keystore` with the well-known debug alias. Signing is not wired to environment variables only. `logger.info("Signing config is ", signingConfig)` can print signing config during configuration.
- `minifyEnabled false` on the release build type. R8/ProGuard is off, so there is no release shrinker configuration to verify.
- No Play App Signing / AAB upload workflow.
- Submodules not initialized.
- `ndkVersion` pinned to **21.1.6352462** (2020). Play requires 16 KB page alignment for native code on current targets. The newest commit message says a 16 KB library update landed; the NDK pin itself is still r21.
- Manifest gaps that a targetSdk 34+ binary must address before Play review, without being fixed here: `FOREGROUND_SERVICE` has no `foregroundServiceType`; `WRITE_EXTERNAL_STORAGE` has no `maxSdkVersion`; `USE_FINGERPRINT` is the legacy biometric permission (the app also depends on `androidx.biometric`); `POST_NOTIFICATIONS` is absent while Firebase Cloud Messaging is integrated.

`compileSdk` / `targetSdk` 36 already matches Google Play’s rule that **new apps and updates submitted after 31 August 2026 must target Android 16 (API 36)**. An extension to 1 November 2026 can be requested in Play Console. SDK level is not the blocker.

## Dependency audit

Versions are from `gradle/libs.versions.toml` and `mbw/build.gradle`. This is a source review, not an NVD scan of a resolved lockfile (no Gradle resolution was run).

Outdated or abandoned libraries that matter:

| Dependency | Pinned | Note |
| --- | --- | --- |
| Jackson | **2.9.6**, forced in `mbw/build.gradle` | 2018 release. 2.9.x is affected by a long run of deserialization issues (the 2019–2020 polymorphic-typing CVEs, including CVE-2019-14379, CVE-2020-8840, CVE-2020-9548, CVE-2020-11113, CVE-2020-25649, CVE-2020-36518 is later but 2.9.6 never received the 2.12+ fixes). Forcing 2.9.6 also downgrades any newer Jackson a dependency might pull. |
| Protobuf Java | 3.6.1 | 2018. Superseded many times; multiple protobuf CVEs landed in later 3.x. |
| OkHttp | `$okhttpVersion` line plus `logging-interceptor:3.8.1` and a separate `com.squareup.okhttp:okhttp` coordinate | 3.8.1 is from 2017. Current line is OkHttp 4.x. |
| Retrofit | 2.6.1 | Old relative to current 2.11+. |
| RxJava / RxAndroid / RxKotlin | 2.2.12 / 2.1.1 / **2.0.0-RC1** | RxJava 2 is end-of-life. RxKotlin is still a release candidate. |
| `androidx.lifecycle:lifecycle-extensions` | 2.2.0 | Deprecated artifact. |
| ViewPager2 | 1.1.0-beta01 | Beta. |
| Glide | 5.0.0-rc01 | Release candidate. |
| Firebase BOM | 33.10.0 | Behind current 2026 BOMs. `firebase-dynamic-links` is in the Firebase bundle; Google shut Dynamic Links down. |
| commons-codec | 1.10 | Superseded. |
| libphonenumber | 8.12.2 | Years behind. |
| Lottie | 3.4.0 | Superseded by 6.x. |
| BouncyCastle `jdk18on` | 1.79 | Newer 1.8x releases exist. |
| Guava | 32.1.3-android | Reasonable; not the newest. |
| bitcoinj-core | 0.17 | Current major used by this wallet. |
| web3j | 4.12.3 | Current 4.x line at the time it was pinned. |
| SQLDelight | 2.0.2 | Usable; newer 2.x exist. |
| Vendored | `libs/netcipher-2.2.1.jar` | Binary jar, not a version-catalog dependency. |

Deprecated API surface (not migrated): Jetifier still on, `aaptOptions`, legacy `packagingOptions.exclude`, `configurations.compile.exclude`, Otto event bus, FindBugs annotations, Dynamic Links, legacy fingerprint permission.

A Jackson/OkHttp/Protobuf bump is likely to break source and generated clients (Bequant, Giftbox, WAPI). That is a compatibility project, not a lockfile refresh. It was not started.

## Security-sensitive areas

This is a non-custodial multi-asset wallet (BTC HD/BIP39/BIP44, single-key, ETH/ERC-20, FIO, colored coins, hardware wallets Trezor/KeepKey/Ledger). Keys are designed to stay on device unless the user exports them. The build also embeds publisher secrets and talks to Mycelium-operated services.

Key storage:

- `walletcore` `SecureKeyValueStore`: AES with a key-encryption key, re-keyed when the user cipher changes. The user cipher is `AesKeyCipher` (AES-CBC, zero padding, SHA-256 checksum, custom Rijndael implementation).
- `AesKeyCipher.defaultKeyCipher()` is a **hardcoded default key**. The class comment states it gives no protection. It is the no-PIN path, not Android Keystore wrapping of the seed.
- PIN-derived `AesKeyCipher` is the actual user secret. Master-seed backup is the BIP39 word list and a PDF export. `android:allowBackup="false"`.
- `AndroidCAStore` is used for BIP70 payment-request certificate validation, not for seed storage.
- Fingerprint/biometric is an unlock gate in front of the PIN path.
- Hardware-wallet keys stay on Trezor, KeepKey, or Ledger.

Hardcoded secrets and project identifiers (values intentionally omitted):

- `mbw/.../external/changelly/ChangellyHeaderInterceptor.kt`: PKCS#8 RSA **private key** and a public API key, used to sign Changelly requests.
- `mbw/.../giftbox/client/GiftboxConstants.kt`: partner API key sent as `x-api-key`, plus `https://r6lnk2g9ki.execute-api.us-east-1.amazonaws.com/prd/` and `https://boatarde.xyz/api/mycelium/`.
- `mbw/google-services.json`: Firebase project `mycelium-media-flow` (project number 347858850803) and a client API key. Normal for a Firebase Android app, and it is the **Mycelium** project. Analytics collection is turned off via `firebase_analytics_collection_deactivated=true`. Messaging is still integrated.
- Prodnet `build.gradle` flavor block: Safello app ids in buy/sell URLs, Simplex base `https://exchange.mycelium.com/`, Bits of Gold URLs with `provider=mycelium`.
- Release signing falls back to the committed debug keystore. `debug.keystore` is the standard Android debug key (public, password is the well-known debug password). There is no release keystore in git. That part is fine. Logging the signing config is not.

RPC and backend endpoints compiled into prodnet:

- Electrum TLS: `electrumx-1a.mycelium.com`, `electrumx-1a0/1a1/1a2`, `electrumx-2a0.mycelium.com`.
- WAPI: `https://wapi.mycelium.com` with a pinned SHA-1 certificate fingerprint.
- ETH blockbook: `https://bb-eth.mycelium.com:9136`.
- Bitcoin Vault electrum hosts, colored-coins `gear.mycelium.com` / `coloredcoins.org`, RMC ICO API.
- FIO: many public `/v1/` endpoints (third-party infrastructure, not a single owner account).
- Media/news: `https://media.mycelium.com/wp-json/wp/v2/`.
- Bequant: `reg.bequant.io` App Links for email confirm, password set, and TOTP. KYC document upload exists.
- Tor: Orchid plus `netcipher`, and a `<queries>` entry for `org.torproject.android`.
- Local Trader uses coarse location.

No separate paid API key file is missing from the checkout. The keys that exist are third parties’ keys checked into source. A new publisher cannot treat them as their production credentials.

## Google Play financial-services policy

Policy reference: [Cryptocurrency Exchanges and Software Wallets](https://support.google.com/googleplay/android-developer/answer/16329703) (Play Console help, change log through October 2026) and [target API requirements](https://support.google.com/googleplay/android-developer/answer/11926878) (API 36 required for submissions after 31 August 2026).

- The core wallet is non-custodial: seeds and private keys are generated and stored on device. Play’s October 2026 update lets a **non-custodial software wallet** confirm that status in the Financial Features Declaration instead of uploading a local exchange license, in the countries where that option is offered. Local law can still require a license. That declaration does not cover the rest of this APK.
- The same binary includes **exchange and money-service features**: Local Trader (P2P BTC/fiat, location, chat), Bequant accounts and KYC, Simplex, Safello (card and SEPA), Bits of Gold, and Changelly swaps. For cryptocurrency **exchanges**, Play requires local authorization in, among others, the United States (FinCEN registration as a money services business, and state money-transmitter rules still apply outside Play), the United Kingdom (FCA), Canada (FINTRAC MSB), Japan (FSA crypto-asset exchange), South Korea (KoFIU VASP report), Hong Kong (SFC), Singapore is not in the short snippet but developers must follow local law, UAE (FSRA, VARA, DFSA, or CMA), Bahrain, Indonesia (OJK), Israel, Philippines (BSP), South Africa (FSCA), Thailand (SEC). If the owner does not hold those, those countries have to come off the store listing, or the exchange/on-ramp/Local Trader features have to come out. Removing them is a product change and was not done.
- Play Console will also require a public privacy-policy URL, a Data safety form (coarse location, camera, financial activity, KYC documents, FCM), and Financial features declaration. `allowBackup=false` is already set. 16 KB native-library alignment still has to be proven on the actual APK.
- Application id `com.mycelium.wallet` cannot be uploaded by a developer who does not own the existing Play app.

## Store listing inventory

Current prodnet identity:

- App name (prodnet strings): **Mycelium Wallet**
- Launcher short name: **Mycelium**
- Default `app_name` before flavor overlay: Mycelium Bitcoin Wallet
- Package / application id: **`com.mycelium.wallet`**
- Testnet id: `com.mycelium.testnetwallet` (“Testnet Mycelium Wallet”)
- Huawei flavor id: `com.mycelium.wallet.app`
- Version: 3.21.0.0 (3210000)

Assets still missing for a Play listing:

| Asset | Status |
| --- | --- |
| 512×512 hi-res icon | Missing. Launcher icon is the in-app `ic_launcher` drawable, not a Play 512 PNG. |
| 1024×500 feature graphic | Missing. `docs/images/accs.png` is 711×211 and is not this asset. |
| At least two phone screenshots | Missing. No screenshot set in the repo. |
| Short description (≤ 80 characters) | Missing. |
| Full description (≤ 4000 characters) | Missing. README feature list is developer docs, not store copy. |

A privacy-policy URL is also required and was not written, because this pass stopped before store-readiness work.

## Scores

| Question | Score |
| --- | --- |
| Build feasibility (this checkout, before license) | **4 / 10**. Wrapper, AGP 8.12, JDK 17, and API 36 are in place, and CI on the upstream project has assembled debug APKs. This checkout has empty submodules, release signing silently uses the debug key, R8 is off, the Docker image does not match compileSdk 36, and NDK r21 is pinned. |
| Production-release feasibility | **1 / 10**. MS-RSL on the app module forbids the release. Package name, trademark, compiled-in third-party secrets, and Mycelium backends remain even after a license grant. |

Work still required for a real production release, after a license exists: new application id and branding; owner-operated or explicitly permitted sync endpoints (WAPI, Electrum, ETH blockbook) or a decision to keep calling Mycelium; new Firebase project; new Changelly, Giftbox, Safello, Simplex, and Bits of Gold credentials or removal of those flows; Play exchange licenses or country exclusions for Local Trader and on-ramps; env-only release signing and a secrets-vault keystore; submodule checkout; Jackson/Protobuf/OkHttp upgrades with client fixes; manifest updates for Android 14–16 (foreground service type, notifications, storage); 16 KB native alignment check; R8 only if minify is turned on deliberately; privacy policy, Data safety form, and the missing store assets. Tests were not executed.

## Blockers (summary)

1. **License (stop).** `mbw` is MS-RSL (reference-only, no distribution, no modification). Root license is a table. Most sources have no header. GitHub SPDX is `NOASSERTION`. Commercial modification is not granted.
2. **Identity.** Shipping as Mycelium / `com.mycelium.wallet` needs the existing publisher and a trademark license.
3. **Backends and keys the owner does not control.** Mycelium Electrum, WAPI, blockbook, media, and exchange hosts; Changelly private key; Giftbox API key; Firebase project `mycelium-media-flow`; Safello app ids. Replacing them is an architecture and account decision.
4. **Play financial policy** for the exchange, P2P, KYC, and on-ramp features.
5. **Empty submodules** block even a local compile until `git submodule update --init --recursive`.
6. **Release signing** is file-based and defaults to the debug keystore. No owner keystore was created in this pass, on purpose.

No release build was run. No tests were run. No keystore, APK, or AAB artifact was produced.
