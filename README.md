<!--
  Published copy of native-sdks/android/distribution/eng/README.md in the billdog monorepo.
  Edit it there; scripts/sync-distribution-readmes.sh pushes it here on every release.
-->
# BillDog Android SDK — Eng

![Maven Central](https://img.shields.io/maven-central/v/io.billdog/billdog-eng?label=version)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![minSdk](https://img.shields.io/badge/minSdk-21-orange)
![Maven Central](https://img.shields.io/badge/Maven%20Central-io.billdog-blue?logo=apachemaven)
![License](https://img.shields.io/badge/license-MIT-green)
[![Docs](https://img.shields.io/badge/docs-billdog.io%2Fdocs%2Fandroid--eng-black)](https://billdog.io/docs/android-eng)

The **Eng** edition of the [BillDog](https://billdog.io) Android SDK — a single umbrella artifact, **`io.billdog:billdog-eng`**, published as a **compiled AAR** (closed source) to **Maven Central** at version **`1.2.1-beta.2`** — no account or token required.

> `billdog-eng` bundles the Eng feature set transitively: **core, auth, analytics, A/B testing, notifications, in-app messages, session replay, and surveys**. It is **mutually exclusive** with the full `io.billdog:billdog` suite — install one or the other, never both.
>
> For the full (non-Eng) SDK and per-module installs, see **[billdog-android-full](https://github.com/billdogai/billdog-android-full)**.

---

## 🏗️ What's inside

`billdog-eng` is a convenience umbrella that pulls these modules transitively (all published to Maven Central under `io.billdog`):

```text
billdog-eng  →  billdog-core            (identity + billing foundation)
             +  billdog-auth            (native auth, hosted cards & sessions)
             +  billdog-analytics       (events + user properties)
             +  billdog-ab-test         (A/B testing)
             +  billdog-notifications   (push + deep links)
             +  billdog-inappmessages   (in-app messaging)
             +  billdog-replay          (session replay)
             +  billdog-survey          (survey engine)
             +  billdog-survey-compose  (survey UI)
```

---

## 🚀 Installation

### 1. Add the registry

`billdog-eng` and all its transitive dependencies are on **Maven Central** — no account, credentials, or token required. Ensure `mavenCentral()` is in your `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

### 2. Add the dependency

```kotlin
dependencies {
    implementation("io.billdog:billdog-eng:1.2.1-beta.2")
}
```

That one line brings in the full Eng suite transitively.

---

## ⚡ Quick start

Initialize once, in your `Application`, with your project's **public** key (`bd_public_test_…` or `bd_public_live_…`):

```kotlin
import android.app.Application
import io.billdog.analytics.BillDogAnalytics
import io.billdog.core.BillDog

class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        BillDog.configure(this, "YOUR_API_KEY")

        // use and initializeAutoTracking are both needed, or every event is dropped
        val analytics = BillDogAnalytics()
        BillDog.use(analytics)
        analytics.initializeAutoTracking(this)
    }
}
```

Name the class in `AndroidManifest.xml` (`<application android:name=".MyApp" …>`), or it never runs.

Then, anywhere in your app:

```kotlin
// Track a product / analytics event
BillDog.trackEvent("checkout_started", mapOf("plan" to "pro"))

lifecycleScope.launch {
    // After your own sign-in. Use an id like user_<uuid>, the same one on every device.
    BillDog.logIn("user_3f2b8c1e-5d47-4a90-9b6e-2c7f10a8d934")
        .onFailure { Log.w("BillDog", "Login failed", it) }   // retry before you sell anything

    // Check access
    val hasPremium = BillDog.getCustomerInfo().getOrNull()?.hasEntitlement("premium") == true
}
```

```kotlin
// When the user signs out. Also lock paid features in your own UI: offline, the
// SDK sends no update.
BillDog.logOut()
```

If your app must ask for consent first, call `BillDog.setConsentRequired(true)` before `configure`, then `BillDog.setConsentGiven(userAccepted)` with the user's own answer. With a `minSdk` below 26, that also needs [core library desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring).

Flags, push, surveys, replay and recording your Play purchases: [Android Eng guide](https://billdog.io/docs/android-eng).

### Web checkout

`BillDog.purchaseViaWeb` follows Google Play's external purchase rules: it is
unavailable until you enrol in a Play billing program and BillDog support turns
on external purchase compliance for your app, and it needs Play Billing 8.2+ in
the app. The Eng edition does not bring Play Billing, so without it the call
fails with `ExternalPurchaseUnavailableException("play_billing_unavailable")`.
`BillDogConfig.externalPurchases` (`FOLLOW_DASHBOARD` by default, or `OFF`)
controls it. See [billdog.io/docs/web-checkout](https://billdog.io/docs/web-checkout#external-purchase-rules).

---

## ✅ Requirements

- **minSdk 21** (Android 5.0+)
- **JDK 17**, with `jvmTarget` 17 in your app module

---

## Documentation and resources

- [Android SDK guide](https://billdog.io/docs/android) — install, configure and ship the full SDK
- [Android Eng SDK guide](https://billdog.io/docs/android-eng) — analytics, flags, surveys and messaging without billing
- [Quickstart](https://billdog.io/docs/quickstart)
- [Product analytics](https://billdog.io/docs/product-analytics)
- [Feature flags](https://billdog.io/docs/feature-flags)
- [Session replay](https://billdog.io/docs/session-replay)
- [Support](https://billdog.io/support) — questions, bugs and feature requests

## Other BillDog SDKs

| Platform | Package | Docs |
|---|---|---|
| iOS (Swift) | [billdog-ios-spm](https://github.com/billdogai/billdog-ios-spm) | [iOS guide](https://billdog.io/docs/ios) |
| Android (Kotlin) | [billdog-android-full](https://github.com/billdogai/billdog-android-full) · [billdog-android-eng](https://github.com/billdogai/billdog-android-eng) | [Android guide](https://billdog.io/docs/android) |
| React Native · Flutter · Web | npm · pub.dev | [React Native](https://billdog.io/docs/react-native) · [Flutter](https://billdog.io/docs/flutter) · [Web](https://billdog.io/docs/web) |
| Superwall bridge (iOS) | [billdog-ios-superwall](https://github.com/billdogai/billdog-ios-superwall) | [Superwall integration](https://billdog.io/docs/superwall-integration) |
| Server (Go, PHP, Node, Python…) | [billdogeng-go](https://github.com/billdogai/billdogeng-go) · [billdogeng-php](https://github.com/billdogai/billdogeng-php) | [Server SDKs](https://billdog.io/docs/server-sdk) |
| AI coding agents (MCP) | [billdog-mcp](https://github.com/billdogai/billdog-mcp) | [MCP server](https://billdog.io/docs/mcp-server) |

Not sure which one you need? See [choosing an SDK](https://billdog.io/docs/sdk-selection).

## 📄 License

MIT — see the published POM metadata. Artifact is a compiled AAR; **source is not distributed**.

<sub>© BillDog.io</sub>
