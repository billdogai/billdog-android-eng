# Changelog

All notable changes to the BillDog Android SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.1-beta.1] - 2026-12-04

### Fixed — a refused sign-up keeps the server's code

- `BillDogAuth.signUp` refused by the server still returns `Result.Failure(message)`, and the failure now also carries the server's answer in `Result.Failure.error`: a `BillDogException` with the HTTP `statusCode` and the wire `errorCode` (for example `CAPTCHA_REQUIRED`, 400), as iOS's typed error does. It is null when no answer came. Equality, `copy` and destructuring of `Result.Failure` are unchanged. The shared hybrid layer (`HybridAuth.signUp`, which the React Native, Expo, Flutter and Capacitor `BillDogAuth` use) answers a refused sign-up with the server's code and status on Android too (it was `BILLDOG_ERROR`).

### Fixed — a web redemption refusal keeps the server's code

- A web purchase whose redemption the server refuses with a code it may retry (for example `RATE_LIMITED` or a payment not recorded yet) now keeps that code: `RedemptionOutcome.Error.cause` is a `BillDogException` whose `errorCode` is the server's code. Its message is unchanged.

### Fixed — product and offering requests answer at once when Google Play Billing is unavailable

- On a device or account where Google Play Billing is unavailable, product and offering requests answered only after a 10-second wait for a billing connection that was not coming. They now answer at once. A billing connection that is still being set up is waited for as before.

### Fixed — purchase-path bus events carry what the wrappers send

Additive event properties on `BillDogEventBus`, for in-process listeners (the hybrid layer, the wrappers, other modules); no key is removed or renamed. Analytics does not record them, and `BillDogDelegate.onAnalyticsEvent` does not receive them: each event is recorded, and reaches the delegate, with exactly the properties it had (`BusOnlyProperties`).

- `purchase_completed` carries `transaction_id` (Play's order id, or the id a host `PurchaseController` answered with) and `original_transaction_id`, when there is one, for a store purchase and for `purchase(custom:)`.
- `purchase_failed` carries the failure's typed details next to `error` and `error_code`: `store_code`, `reason`, `retryable`, `proof`, `max_age_seconds`, `selector`, `placement_identifier`, whichever the error holds. `product_id` stays the purchase's product.
- `restore_completed` carries `items`, one `{product_id, transaction_id, original_transaction_id}` per restored purchase. A failed restore is reported on the bus as `restore_failed` (`BillDogEventBus.EventTypes.RESTORE_FAILED`) with `error_code` and `message`; it reported nothing. Analytics does not record it.
- `subscription_status_changed` carries `entitlements` and `previous_entitlements`, the active entitlements after and before the change, each as the Flutter bridge sends an entitlement (`identifier`, `isActive`, `expiresAt`, `willRenew`, `productIds`, …), next to `old_entitlements` / `new_entitlements`.
- `paywall_presented` and `paywall_dismissed` carry `identifier`, the identifier the app asked for (what `onPaywallPresented` / `onPaywallDismissed` hear). `paywall_id` stays the wall's id.
- `web_checkout_failed` carries `message`, the failure in words (`The redemption token has expired.`, a refusal's own message, …), and, for a checkout link, `url`: the link with its query and token removed.
- `observePurchaseStart`, `observePurchaseResult` and `observePurchaseError` report `purchase_started`, `purchase_completed` and `purchase_failed` on the bus as SDK events (`source: observed`), as a purchase BillDog runs does: every bus listener hears an observed purchase, with or without the analytics module. Analytics records each once, from the bus, with exactly the properties it recorded before (the bus also carries `transaction_id` on an observed `purchase_completed` and `error_code` on an observed `purchase_failed`; neither is recorded). They reached the bus only as analytics' echo of a tracked event. The React Native bridge (`billdog-hybrid`) does not pass them to the JS delegate, which never heard observed purchases: no change for React Native apps.

### Fixed — a floating-launcher survey's present is always answered

- `SurveyPresenter.present` with a `floating_launcher` survey answered nothing in three cases, so a caller waiting for the outcome (a React Native or Flutter `presentSurvey` promise) waited for ever. Each now reports the survey as not shown through `onNotPresented`, then `onDismiss`, as every other not-shown survey does: the activity has no content view (`no_presenter`, new `SurveyNotPresentedReason.NO_PRESENTER`); the survey's launcher is already on screen (`already_presenting`; a second launcher is no longer stacked on the first); the launcher leaves the screen before it is tapped (`no_presenter`). A tapped launcher's survey reports its own outcome, as before.

### Fixed — bus events say what the hybrid layer and analytics need

- `purchase_failed` on `BillDogEventBus` carries `error_code`, the failure's wire code (`STORE_ERROR`, `NETWORK_ERROR`, `REAUTH_REQUIRED`, …), next to `error`, for a store purchase and for `purchase(custom:)`. `BillDogError.wireCode` gives the same code for any error. Analytics records it with the event.
- `web_checkout_failed` reports every checkout link that did not end in a redeemed token, with `reason`: `missing_redemption_token`, `no_app_user`, or the redemption's outcome (`expired`, `already_redeemed`, `user_mismatch`, `invalid`, `refused` with `error_code`, `error`). It reported only a link with no token. A cancelled checkout is not a failure and reports nothing, as before.
- `redeemAndNotify` (an app, or a wrapper finishing its own `purchaseViaWeb`) reports its outcome on the bus as well: `web_checkout_completed` on success, `web_checkout_failed` otherwise. A checkout link reports once, not twice.
- Analytics' echo of an app's own tracked event is marked `_analytics_echo` (`BillDogEventBus.ANALYTICS_ECHO`) next to `_internal`, so a listener can tell it from the SDK's own notifications (`survey_completed` carries `_internal` too). The mark is never recorded.

### Added — `io.billdog:billdog-hybrid` and `io.billdog:billdog-hybrid-eng`

- The bridge logic of the React Native, Expo and Flutter SDKs, compiled: what those packages shipped as Kotlin source in `android/src` is now these AARs (Full edition over the modules the wrappers used before; Eng edition over `billdog-eng`, without paywall UI or virtual currency). The wrappers keep a thin registration shim. Published with the SDK, at its version. No other module changes.
### Fixed — an identity change never shows the new user the previous user's entitlements

- `logIn`, `switchUser` and `logOut` set the new user first, then refreshed paywall data and told the modules, and only after that replaced the previous user's customer info and status. In that window, a module told of the change (flags, in-app messages, journeys), and anything reading `getAppUserId()` with `subscriptionStatus`, `customerInfo` or `hasEntitlement`, saw the new user with the previous user's entitlements. The new user's own customer state (their stored slot, or unknown) is now activated in the same step as the id, before anything else runs, as iOS does.

### Added — Google Play's external purchase flow for web checkout, and the storefront policy

Web checkout and a paywall's custom checkout now follow where Google Play allows a link out to a web purchase. The dashboard sets this per project, `create-web-checkout` enforces the same rules, and Play decides which program applies at runtime. No country list is built into the SDK. iOS has the same model.

- **Play requires a program for every link-out, the US included.** By default web checkout is unavailable on Android until the dashboard's External purchase compliance is on. Before, it opened everywhere.
- **With compliance on and the app enrolled in Play Console:**
  - The SDK asks Play which billing program it offers this user: external content links in the US, external offers in the EEA (`isBillingProgramAvailableAsync`).
  - It gets a new reporting token (`createBillingProgramReportingDetailsAsync`) and creates the checkout with it, so BillDog can report the purchase to Google.
  - It runs Play's `launchExternalLink`, with `CALLER_WILL_LAUNCH_LINK` and `LINK_TO_DIGITAL_CONTENT_OFFER`; Play shows its information dialog when it decides to. Only on Play's OK does the Custom Tab open.
  - Declining Play's dialog gives `ExternalPurchaseCancelledException`, and the paywall reports a cancelled purchase, not a failed one.
- **Anywhere else:** web checkout is unavailable and nothing is created. `purchaseViaWeb` fails with `ExternalPurchaseUnavailableException` (with a `reason`), and a paywall reports a failed purchase.
- **A paywall's custom checkout follows the same rules,** on the Compose and the WebView paywall. Under Play's program its token is recorded with BillDog, its id is appended to your URL as `bd_external_purchase_token_id`, and Play's link flow runs before it opens.
- **New `BillDogConfig.externalPurchases`.** `FOLLOW_DASHBOARD` (the default) or `OFF`.
- **The policy reaches the SDK in `sdk-config`** (`web_checkout.external_purchase`) and is kept across launches. Unless the SDK's own `sdk-config` fetch already brought it, it's fetched once per launch before the first decision.
- **Play Billing Library: `billing` 8.3.0, `billing-ktx` stays 8.0.0.** The billing programs above need Play Billing 8.2+. From 8.2, `billing-ktx` requires Kotlin 2.2 (stdlib 2.2.10 metadata), which this SDK's Kotlin 2.0 and many apps' compilers can't read. So `billdog-paywall` now also depends on the Java `billing` artifact at 8.3.0, and Gradle resolves the app's billing library to it. The 8.0.0 Kotlin extensions run on any 8.x billing. An app that ships an older Play Billing Library (some only include `billdog-core`, and RevenueCat 9 pins 8.0) has no billing programs. There, Play's program counts as unavailable: `purchaseViaWeb` fails with `ExternalPurchaseUnavailableException("play_billing_unavailable")`, and nothing crashes.

### Fixed — a store purchase on an inline paywall ends its tap's sequence

- **On a paywall the app embeds, a purchase tap now waits for the store purchase to end.** That covers an app's own `PaywallScreen`, and the React Native, Expo, Flutter and embedded WebView views. The app runs the purchase (`onPurchase`) through BillDog, and BillDog's purchase path now reports its end to the tap: Purchased / Restored → success, Cancelled / Pending → cancelled, Failed or thrown → failed.
  - Before, nothing reported it, so on a native-rendered inline paywall [Purchase, Close] waited out the 30-minute timeout and never closed, and a Purchase's onComplete never ran.
  - An embedded WebView paywall now tells its page it reports purchases, so its page waits too.
- **A custom product's purchase ends the tap too.** A product sold through the app's `PurchaseController` (Stripe, Paddle, in-house) reports its end the same way, whether bought through `purchase(product)` or through a paywall tap or `purchase(params)` that names it.
- **Only the purchase of the tapped product answers the tap.** A purchase the app starts meanwhile, for another product, leaves the tap waiting. A tap that names nothing the paywall can buy fails at once, and fails no other paywall's waiting purchase.
- **After an inline purchase tap with onComplete succeeds, a paywall presented later closes after its own purchase as it should.** The tap left a "keep the paywall open" flag that only a presented paywall clears.
- A presented paywall (`PaywallActivity`) still reports its own purchases, timed around the host's post-purchase answer, as before.

### Fixed — an embedded WebView paywall runs every tap action, once

An embedded paywall (`PaywallScreen`, and so Flutter's and React Native's inline `PaywallView`) whose paywall renders as a WebView now runs its taps with the same action handler as a native-rendered one. Before, it ran almost none of them:

- **These now run:**
  - **Sign-in, "Show Another Paywall", server actions.** They did nothing, and the page's button then waited forever. Sign-in and server actions now always answer the page (`billdog:oauth_result`, `billdog:execute_action_result`), also when they cannot run or fail.
  - **Restore.** It now reports its outcome to the page, shows "No Subscription Found" or the error, and reaches the host's `onRestored`. Before, its button spun forever.
  - **Manage subscription, upgrade and downgrade.** They did nothing.
  - **Refund requests.** They always failed.
- **Purchases follow the tap's checkout mode.** Web checkout and custom checkout taps went to the store as a plain purchase, with the wrong product id or none.
- **Links and deep links open once.** They opened twice. A link the host's `onOpenUrl` takes is no longer also opened by the page (`PaywallActionListener.takesUrl`, new, default false).
- Share, copy and surveys run in the page, as before, once.
- **An embedded WebView paywall's tap sequences wait for a restore, another paywall and a refund request to end**, as on a presented WebView paywall. Its page is now told which ends this host reports. It was told none, so [Restore, Close] closed before the restore ended. A store purchase on an inline paywall is run by the app (`onPurchase`) and is not waited for.
- **"Show Another Paywall" on any inline paywall ends when the wall it opened closes.** This covers a native-rendered or WebView `PaywallScreen` in the app's own screen, and Flutter's and React Native's `PaywallView`. Its tap's next actions used to wait for the one-hour timeout and then fail, because only a wall opened over a presented paywall reported its end.

### Fixed — intro offers show their cycles, multi-cycle trials their whole length, and `showInAppMessages` always answers

- **`Package.introductoryOffer` carries the intro's cycles.** `numberOfPeriods` is the intro phase's `billingCycleCount`, and several cycles are `PAY_AS_YOU_GO` (one is `PAY_UP_FRONT`). It said 1 period and pay-up-front for every intro, so "€1.99/month for 3 months" read as one month. iOS has the same fix.
- **A free trial of several cycles is its whole length.** A free phase of `P1W` × 2 cycles is a 2-week `freeTrialPeriod`, and the longest trial is chosen by its whole length. It used to read as one week.
- **`showInAppMessages(activity, listener)` always calls the listener.** When Play Billing reported ready but had no client, refused the request at once (a non-OK result, e.g. a disconnect or `FEATURE_NOT_SUPPORTED` on an old Play Store), or threw, the listener was never called, and a wrapper awaiting it waited forever. These now answer `-1`, as before configure, and the listener is answered exactly once.

### Fixed — an embedded `PaywallScreen` tells its host every action it ran, as iOS does

- **New `PaywallScreen(onAction = { action, value -> … })`**, an optional last parameter, and a public `PaywallAction` sealed class. It has iOS's `PaywallAction` cases and payloads, one for one: `Purchase`, `WebCheckout`, `CustomCheckout`, `Restore`, `Close`, `OpenUrl`, `OpenTerms`, `OpenPrivacy`, `OAuth(provider)`, `Custom(name)`, `ManageSubscription`, `RequestRefund(productIdentifier)`, `Upgrade/DowngradeSubscription(current, new)` and `ExecuteAction(actionType, componentId, idempotencyKey)`. `value` is iOS's value for each, listed on `PaywallAction`.
- It is an observer. The screen runs each action as before, and tells the host when iOS tells its delegate: after most actions ran or started, and just before web checkout, manage subscription, upgrade / downgrade and server actions start (listed per action on `PaywallAction`). A host that throws can't break the paywall, and the existing callbacks (`onPurchase`, `onDismiss`, `onOAuthResult`, `onOpenUrl` and the rest) are unchanged.
- Why: iOS gives a host every action through `PaywallViewControllerDelegate.didReceiveAction`, and Android's embedded screen gave none, because its action handler was built inside with no way in. So the Flutter and React Native inline `PaywallView` heard about 11 kinds of action on iOS and only sign-in results on Android. Both wrappers can now forward `onAction` to `onTrackEvent`.
- An embedded WebView-rendered paywall reports the actions it runs: purchase, restore, close, links, Terms / Privacy, deep links, custom actions and track events.

### Fixed — a post-purchase custom action reaches the app

- A paywall's post-purchase custom action now reaches the app the way a button's custom action does: `BillDogDelegate.handleCustomPaywallAction` and the `paywall_custom_action` event, which the React Native, Flutter and Capacitor bridges listen to. The event carries `source: "post_purchase"` and the paywall's id. Before, it was only sent as an analytics event named after the action, which no app could hear. That analytics event is still sent. iOS has the same fix. Android already read post-purchase actions from the device configuration the paywall shows; iOS now does too.

### Fixed — a paywall underneath honours its host's later answer after the wall on top closes

- In a "Show Another Paywall" chain, a purchase on the wall on top also asks the wall underneath's host. If that host answered later (`onPurchaseSuccessDeferred`) and the user closed the wall on top meanwhile, the answer was lost with the wall on top's scope, and the buyer stayed on the wall underneath even when its host answered CLOSE. The question now runs in the purchase's own scope, which no single wall's close cancels: CLOSE closes the wall underneath (as the purchase) and KEEP_OPEN keeps it, whatever happened to the wall on top. iOS has the same fix.

- **Every wall in the chain is asked, whatever the user closes.** With walls G → A → B, a purchase on B asks A's host and then G's, nearest first, once B's own host has answered, and each closes on CLOSE / `.close`. Closing B, or A, while a host decides no longer drops the questions above it.
- **A wall underneath closes as the purchase.** Each wall the purchase converts closes as the purchase from the moment it is made. That holds even if the user closes it before its host answers. Its host's KEEP_OPEN / `.keepOpen` still keeps it open.
- **The wall it was bought on does not wait.** Its post-purchase actions follow its own host's answer alone, and no longer wait for the hosts of the walls it was opened from. Both platforms now behave this way.

### Fixed — prompt errors, placement on presented paywalls, analytics logging

- **`BillDog.fetchPrompt` throws why it failed.** It throws `BillDogException`: `ConfigurationError` before `configure`; for a server answer, the server's error with `statusCode` and `errorCode` (e.g. 404 `NOT_FOUND` for an unknown prompt); `NetworkError` with no status when no server answered. It returned null for every failure, so the React Native bridge resolved a bare null where iOS rejected with `NOT_FOUND`. The return type is now non-null (`Map<String, Any?>`).
- **A paywall shown by `register(placement)` names its placement.** `PaywallInfo.placementId` now carries the placement's server id (the id a purchase on it carries as `presented_placement_id`), and the new `PaywallInfo.placementIdentifier` carries the identifier the app passed to `register` (Superwall's placement name). Both are set in `willPresentPaywall`, `didPresentPaywall` and `didDismissPaywall`. The `paywall_presented` and `paywall_dismissed` events carry them as `placement_id` (the server id only, as the SDK's headless events already do) and `placement_identifier`. This covers walls from `register` and from inline placement configuration (`registerWithConfig`). The server id is included only when the SDK knows it. The rule is the join with purchases: an impression carries the placement a purchase from the same wall carries as `presented_placement_id`. A paywall presented directly, or embedded (`PaywallView` / `PaywallScreen`), that renders an offering a placement returned carries that placement's server id as `placement_id` (no identifier: the app named none). One with no placement anywhere carries neither. Android's embedded `PaywallScreen` impression now carries it too, as iOS's did. `PaywallInfo.placementId` used to always be empty.
- **A paywall's impressions and its purchases always name the same placement.** A wall's placement is decided once, when it is shown. It is the placement the app named, if the server answered it (its id is known); otherwise it is the placement the offering it renders came from. A purchase made on the wall (by product id, which is how a paywall buys) carries that value as `presented_placement_id`, and every impression of the wall carries it as `placement_id`: `paywall_presented`, `paywall_dismissed` and `PaywallInfo.placementId`. On Android that includes the paywall screen's own claim when it renders or comes back to the front (Compose and WebView), and the draft preview. A purchase from a wall shown by inline placement configuration with a known placement id used to carry the offering's placement while its impression named the configured one. A named placement whose id is not known no longer pairs its identifier with the offering's placement id. For a host-drawn paywall (`trackPaywallPresented`), the impression now carries the placement its offering came from; before, it carried none unless the app passed one. If the offering came from no placement, the impression carries the id of the placement the app passed, when that id is known. Until `trackPaywallDismissed`, and while no BillDog paywall is on screen, a purchase by product id is resolved within that offering and carries exactly the placement the impression decided. It used to resolve the current offering's package first, which carries no placement. A purchase of a `Package` carries that package's own placement, as before.
- **Analytics logs through the SDK logger.** The analytics module used `println`, so `logLevel` and `BillDogDelegate.handleLog` never saw its lines. They now go through `BillDogLogger` under the scope "Analytics", at the same levels as iOS ("Event ingest suspended" at error).

### Fixed — store failures, background pushes and store messages report what happened

- **`BillDog.getProducts` throws on a store failure.** It now throws `BillDogException`, with `BillDogError.StoreUnavailable` when Play Billing is not connected or Play is unreachable after retries, or `BillDogError.StoreError` (Play's response code) when Play refuses the query. iOS `fetchProducts` throws StoreKit's error the same way. Every failure used to answer an empty list, so React Native, Flutter and Capacitor resolved `[]` on Android where iOS rejected, and an app could not tell a store outage from unknown ids. Ids Play does not list are still simply absent; an empty result means no products. Without `billdog-paywall` linked, products fail as `StoreUnavailable` (as a restore already does). Callers inside the SDK: offerings still load with backend products when the store fails (unchanged); a plan change that cannot tell a product's type still treats it as unknown. Both product queries share one implementation, and a refusal is no longer retried three times. The unused `PlayBillingPurchaseManager.fetchProducts` duplicate is removed.
- **The foreground notification handler only runs in the foreground.** `setNotificationWillShowInForegroundHandler`'s handler now decides a BillDog push only while the app is in the foreground; in the background the push is shown, as iOS asks only in `willPresent` and OneSignal's `foregroundWillDisplay` does. It was consulted in any app state, so an app suppressing pushes while on screen suppressed them in the background too.
- **`showInAppMessages`' listener hears `SUBSCRIPTION_STATUS_UPDATED` after the re-sync.** The listener is called once the device's purchases are re-synced and the customer info refreshed (also when either fails), so an app reading customer info there sees the new entitlements, as the doc already said (RevenueCat re-syncs on a status update and hands back the resulting CustomerInfo). It was called at once, before the sync started. Other response codes are reported at once, as before.

### Fixed — a host can answer `onPurchaseSuccess` later, so a wrapper can keep the paywall open

- New `PaywallPresentationHandler.onPurchaseSuccessDeferred: ((productId, decide) -> Unit)?` (a constructor parameter and a settable property). It is called on the main thread when a purchase completes; the host calls `decide(CLOSE | KEEP_OPEN)` once, from any thread. The paywall waits without blocking the main thread (the registry suspends), then takes exactly the path a synchronous answer takes: CLOSE runs the wall's post-purchase actions (or the tapped Purchase's onComplete actions) and closes it as a purchase (close reason `purchase_completed`); KEEP_OPEN keeps it open. With no answer within `PaywallPresentationRegistry.PURCHASE_ANSWER_TIMEOUT_MS` (10 s) it counts as CLOSE, the default, and a late or second answer is ignored. When set, it is used instead of `onPurchaseSuccess`, which keeps working as before.
- Why: `PaywallPresentationRegistry.reportPurchased` called `onPurchaseSuccess` synchronously on the main thread, so a host whose answer comes through the main thread could not answer. That covers Flutter (one UI/platform thread since 3.29) and Capacitor's bridge; React Native worked only because its JavaScript answers on its own thread. A wrapper that answered KEEP_OPEN and then dismissed the paywall skipped the post-purchase actions and closed as `programmatic`. This is the small piece that fixes that path, not a new feature. `reportPurchased` (internal to the SDK's modules) is now `suspend`.
- A placement's handler, `withSkipNotices` and an upgrade completed on the wall pass the deferred answer through.
- A wall the user closes while the host decides still closes as the purchase (`purchase_completed`), the tapped Purchase still hears it succeed, and the tap's keep-open flag is read for that purchase, before the host is asked. It used to be left set when the wall closed mid-wait (or after a KEEP_OPEN answer), so the next wall's purchase stayed open and skipped its post-purchase actions.

### Fixed — one event per real change: push subscription and identity status

- Push-subscription observers (`PushSubscriptionObserver`, and the React Native, Flutter and Capacitor `pushSubscription` events that forward it) hear each change of the subscription state once, and nothing when it did not change, as OneSignal's push-subscription observer fires. An opt-out told them twice with the same state (at once, and again after the server step); a refused prompt, a repeated opt-out, the same token or the same subscription id told them of a change that was none. Every step still publishes the state, so an opt-in racing an opt-out still ends on the right state; only a state different from the last one told is delivered (`publishSubscriptionState`). Observers are now called on the main thread, one change at a time, each with the state as it is then (they were called from the SDK's background scope too), so a change made on another thread can no longer reach them after a newer one; they are kept in a thread-safe list.
- An identity change announces the new user's subscription status once. `logIn`, `logOut` and `switchUser` announced `UNKNOWN` and then the real status (two `onSubscriptionStatusChanged`, `subscription_status_changed` events and bus events per change). The new user's status is now announced when it is known, from their saved answer or the read that follows, as the change from the status the app last heard; it is announced as `UNKNOWN` only when that read brings no answer (offline, refused). `subscriptionStatus` and `customerInfo` still show `UNKNOWN` / null from the moment of the switch until then, never the previous user's. RevenueCat calls back once with the new user's CustomerInfo. iOS has the same fix.

### Changed — every customer info the SDK reads updates `subscriptionStatus` and `customerInfo`

- `getCustomerInfo` (any fetch policy) that reaches the server, a stale cache's refresh and a purchase's recorded answer now update `BillDog.subscriptionStatus` and `BillDog.customerInfo`, and a status change fires `onSubscriptionStatusChanged`, `subscription_status_changed` and the bus event, as on iOS. Before, those answers reached only `onCustomerInfoUpdated` and the customer-info stream: a fetch that showed a refund or expiry left `subscriptionStatus` granting access, and the status callback silent, until the next foreground refresh, `refreshSubscriptionStatus` or logIn. A cache hit (`FROM_CACHE_ONLY`, or a fresh cache) takes no new answer and publishes nothing.
- `onCustomerInfoUpdated` fires once per answer. A status change used to deliver the same customer info to it a second time.
- A read no longer publishes its own answer over a newer one. `logIn`, `switchUser`, `refreshSubscriptionStatus` and `refreshEntitlementsIfStale` published the answer they read; when another read applied a newer answer in between, the status flipped back to the older one and forward again (two `onSubscriptionStatusChanged`). They now publish what the SDK holds, as the customer-info listener does.
- A launch still restores the status without announcing it.

### Fixed — a failed push opt-in no longer reads as opted in

- `pushSubscription.optIn()` / `handlePermissionResult(true)` lifted the device's opt-out (and registered the install's token again) before telling BillDog (`sync-subscriber`). When that request failed, a user who had opted out read as opted in (`optedIn`, and what React Native's and Capacitor's `optIn` resolve). The next token registration also turned the token back on, while the server kept `push_subscribed = false` and delivered nothing. The opt-out is now lifted only once BillDog has the opt-in, and a failed request leaves the user as they were. Every customer starts subscribed on the server, so a user who never opted out is opted in by the permission alone. An opt-out made while the opt-in request is in flight stands: the check runs inside the registry's locked step (`PushTokenRegistry.optIn(stillWanted)`, which now returns whether it lifted the opt-out). Same fix as iOS (#1203).
- New `pushSubscription.optInAsync(activity)` and `handlePermissionResultAsync(granted)` return `optedIn` once BillDog has answered, as iOS's `await optIn()` does. With the opt-out lifted only after the server answers, reading `optedIn` straight after `optIn()` returns the state before it. The React Native and Capacitor plugins resolve `optIn` with these.
- An opt-out made before the module is registered and configured (no network client yet) is remembered on the device and now also sent to BillDog once the module is ready, as on iOS. It used to stay on the device only, so the server kept delivering. `optOutAsync()` fails clearly in that case.
- After a background opt-out reaches the registry, the subscription state is published again, and observers hear it if it changed: an opt-in lifting the opt-out at that moment could otherwise leave them with `optedIn: true`.

### Fixed — found by the React Native method-parity audit (2026-11-28)

- **Breaking (behaviour change):** `BillDogAuth.deletePasskey` / `BillDogPasskeys.delete` throw `ApiException` when not signed in and when the server refuses (the only sign-in method, re-authentication needed), with the server's reason, as iOS does. Both answered `false`, so a caller could not tell them from "nothing was deleted", and the React Native and Flutter bridges resolved where iOS rejected. Kotlin callers that read `false` as the failure must now catch the exception; `false` now only means the server answered without deleting.
- `BillDogAnalytics.identify(userId, properties)` sends `properties` as the person's (`$user_update` `$set`). They rode on the `$identify` event only, and only `$user_update` writes person properties, so `identify('u1', {plan: 'pro'})` never set `plan` on Android.

### Fixed — `SubscriptionPeriod.fromIso8601` reads the backend's hyphenated durations

- `"2-month"`, `"3-month"` and `"6-month"` (admitted values of `products.subscription_duration`) parse as `P2M` / `P3M` / `P6M`. The loose form needed a space or nothing between the number and the unit, so they read as no period, and a backend product carrying one had no period at all. The other admitted values (`weekly`, `monthly`, `quarterly`, `yearly`, `lifetime`) already parsed. The wrappers (Flutter) use this parser for every period they pass on.

### Fixed — `getCustomerInfo(fetchPolicy)`, the iOS cache policies

- `BillDog.getCustomerInfo(fetchPolicy: CacheFetchPolicy)`, as iOS `getCustomerInfo(fetchPolicy:)`: `FROM_CACHE_ONLY` never touches the network and `NOT_STALE_CACHED_OR_CURRENT` fetches only when the cache is older than five minutes. Only `getCustomerInfo(forceRefresh)` existed, so a wrapper (Flutter's `getCustomerInfo(policy:)`) could express just `FETCH_CURRENT`; the other two read as `CACHED_OR_FETCHED`. `getCustomerInfo(forceRefresh)` is unchanged and now calls the new overload.

### Fixed — `onProductSelectionChange` keeps observing after a paywall opens or closes

- `BillDog.onProductSelectionChange(componentId, callback)` subscribed through the compose `PaywallStateManager`'s per-wall subscriptions, which every paywall's start (with none on screen) and end drop, and before that store was first used it went to a bridge list nothing wrote to. An app that subscribed and then showed a paywall heard nothing, and no paywall after the first could be observed. The React Native, Flutter and Capacitor selection streams all sit on this call.
- The observer now belongs to the app: `ProductSelectionBridge` keeps it outside any paywall's state, and the store tells it of every write to `element:<componentId>.selectedIndex` (the paywall's initial selection, a tap, `setSelectedProductIndex`). It hears every paywall shown after it is added, a paywall opened on top included, and survives `clearCache()` and `reset()` (it holds no user's data, and the wrappers keep one per component). Only the returned function removes it, and only it; calling it twice does nothing. A cleared selection no longer reaches it as index 0. The renderer's own subscriptions keep their paywall scope.
- `ProductSelectionBridge.registerExternalStateManager` no longer takes `subscriber`; only the SDK's paywall store calls it.

### Fixed — `purchase(activity, PurchaseParams)` buys what `purchase(activity, productId)` buys

- One purchase pipeline: `purchase(activity, productId)` and `purchase(activity, productId, offerToken)` are now exactly `purchase(activity, PurchaseParams(…))`, as iOS `purchase(productId:)` and `purchase(params:)` share one coordinator. The params path skipped three things the productId path did:
  - A custom (non-store, e.g. Stripe) product went to Play, where it failed. It now goes to the app's purchase controller (`purchase(CustomProduct)`), whichever entry point named it.
  - The package's pinned Play offer (`playOfferId`) was not applied: without an `offerToken` the purchase bought whichever offer Play listed first. It now buys the offer the package pins, unless the params carry an `offerToken` or `winBackOfferId` (RevenueCat: `PurchaseParams.Builder(activity, package)` buys the package's option).
  - `obfuscatedProfileId` was written into the purchase manager and stayed for every later purchase, replacing the app's `setObfuscatedProfileId`. It now applies to that purchase only.
- React Native Android buys through `purchase(activity, params)` on every call, and Flutter Android whenever a purchase carries an offering context or a plan change, so these fixes reach them with this release.

### Fixed — a paywall's custom actions and links reach every listener, once

- A paywall's custom action, link and deep link now also go on `BillDogEventBus`, with the same timing as `BillDogDelegate`'s `handleCustomPaywallAction`, `paywallWillOpenURL` and `paywallWillOpenDeepLink`. The new event types are `EventTypes.PAYWALL_CUSTOM_ACTION` (`paywall_custom_action`, properties `name` and `paywall_id`), `PAYWALL_WILL_OPEN_URL` (`url` and `paywall_id`) and `PAYWALL_WILL_OPEN_DEEP_LINK` (`url` and `paywall_id`). These events are how the React Native, Expo and Capacitor wrappers hear them: those wrappers don't own the native delegate.
- `paywall_id` is the tapped paywall's own id. It is left out when the paywall isn't known (a refund link). It is never `latestPaywallInfo`.
- A WebView paywall now announces its links; it never did. The embedded Compose WebView paywall now announces custom actions, links and deep links; it dropped them. A Compose paywall's Terms and Privacy links are announced like any other link.
- A link is announced before a host `onOpenUrl` (`PaywallScreen`) may take it, as before.
- The delegate is now called on the main thread. A WebView paywall's custom action or deep link used to call it on the WebView's JavaBridge thread.
- All three are fire-and-forget, as with Superwall: the paywall opens the link itself.
- These are notifications for the host, not analytics. The analytics module doesn't record them (`EventTypes.NOT_RECORDED_BY_ANALYTICS`).
- `ActionHandler.paywallId` (default `null`) names the paywall a handler belongs to.
### Fixed — the dashboard's replay sampling no longer overrides the host's rate

- The session's keep-or-drop roll is saved once per session, whatever rate made it. The dashboard's `session_replay` switch usually starts first (the cached `sdk-config` is applied at launch), so a later `enableSessionReplay` reused the switch's roll: a dashboard at 20 % and a host at 100 % recorded about 20 % of sessions. The roll now records who made it (`sampled_by` in `billdog_replay`). A drop the switch rolled is rolled again, once, at the host's rate, under the same recording token. A keep is never rolled again, because dropping a recording that already exists would only truncate it. iOS has the same fix.

### Fixed — in-app message handlers can be cleared

- `BillDogInAppMessaging.setClickHandler`, `setClickResultHandler` and `setLifecycleHandler` take `null` to clear the handler, as on iOS. They took non-null handlers only, so nothing (the React Native and Flutter bridges included) could remove one once set.

### Fixed — `storefrontCountryCode` is Play's billing country, not the phone's locale

- `BillDog.storefrontCountryCode` (React Native / Flutter `getStorefrontCountryCode()`) now answers Google Play's billing country (`BillingConfig.countryCode`, ISO alpha-2), the Play account's country. It answered the device locale's region, so an en-US phone billed in India said "US" while Play, and every purchase, said "IN". The SDK already read Play's country when the billing client connected but the property ignored it. The locale's region is now only the answer until Play has answered, or when it cannot (no Play Billing, billing unavailable). New `awaitStorefrontCountryCode()` waits for Play (up to 5 s) first; RevenueCat parity `awaitStorefrontCountryCode()`, iOS `await storefrontCountryCode`. Simulated purchases are booked in the same country, and an app-to-web checkout is created for it (`region`, which the server's region gating compares; it sent the locale's region, while iOS sends its storefront's): one resolver (`StorefrontCountry`) answers all three. Where Play refuses billing setup (no Play, billing unavailable) nothing waits: the locale's region is answered at once. A billing-config read Play never answers gives up after 10 s, and the next caller asks again. iOS keeps answering the App Store storefront in alpha-3 ("USA"), as RevenueCat does.
- **Visible change: web checkout region gating can now give a different answer.** With region gating on, an app-to-web checkout is allowed or refused by the Play billing country, not the phone's locale. A customer whose phone locale differs from their Play country gets the other answer: an en-US phone billed in India, with `allowed_regions = ['US']`, used to be let through and is now refused ("Web checkout not available in your region"), and the same phone with `allowed_regions = ['IN']` used to be refused and now passes. This matches iOS, which gates by the App Store storefront. A phone with no country at all now omits `region` (the server answers `region_required`) instead of sending `""`, which the server rejected as malformed.

### Fixed — `presentFeedbackWidget` says what it does

- `BillDog.presentFeedbackWidget(options)` never showed anything: BillDog has no feedback form, and nothing in the SDK answered the call. It only emits the `present_feedback_widget` signal (`BillDogEventBus.EventTypes.PRESENT_FEEDBACK_WIDGET`, carrying `options`) once the SDK is configured, and the survey presenter ignores that signal. The method is now deprecated and documented as that signal. To collect feedback, show your own form and send it with `captureFeedback(email, category, message, metadata)`. Behaviour is unchanged.

### Changed — a launch no longer announces the restored subscription status

- `configure` restores the last-known status without announcing it. Before, every cold start fired `onSubscriptionStatusChanged`, the `subscription_status_changed` analytics event and the bus event as `unknown → active` (or the stored status). Restoring is not a change: iOS and Superwall restore silently. logIn, switchUser, logOut and a new guest still announce the new user's status, and a server answer that differs from the restored status is announced as usual.
- **If your app unlocked its UI only from that launch-time callback**, read the status at launch instead (`BillDog.subscriptionStatus.value`; `getSubscriptionStatus` in React Native, Flutter and Capacitor) or follow `onCustomerInfoUpdated` / the customer-info stream.

### Fixed — one rule for a subscription status change, on Android and iOS

- `onSubscriptionStatusChanged`, `subscription_status_changed` and the bus event now fire only when the status (`active`, `trial`, …) or the set of active entitlement ids changes, the rule iOS now uses too (Superwall's `subscriptionStatusDidChange` dedupes the same way). iOS compared five entitlement fields and Android all of them, so a renewal or turning off auto-renew fired `active → active`, and a product bought under an entitlement the user already had fired on Android but not on iOS. Renewal details still reach the app as customer info.
- `subscription_status_changed` now carries `old_entitlements` and `new_entitlements` (sorted ids) beside `old_status` / `new_status`, so a change between two `active` statuses says what changed.
- A cold start that had only the last-known status (no stored customer info) restored it with no entitlements, so the first answer fired `active → active`. The status is now stored with its entitlements and restored with them; an entitlement whose `expiresAt` has passed is not restored (judged as a cached CustomerInfo is). The first such launch after upgrading still fires one `active [] → active [x]`: the status saved by the earlier version has no entitlements beside it.
- `subscriptionStatus` (the observable value) still updates when an entitlement's details change (a renewal's new `expiresAt`), as Superwall's `$subscriptionStatus` does; only the change callback and event follow the rule above.

### Fixed — analytics names the user the SDK acts as

- Analytics no longer keeps its own copy of the identified user. `$distinct_id` (and a session replay's customer id) is now the SDK's identified user, else the install's guest. The copy (`io.billdog.analytics.user_id` in `billdog_analytics`) drifted from the SDK's identity: `switchUser` never updated it, and a sign-out made while analytics was not registered, an SDK upgrade or a relaunch could leave it naming a user the SDK had left. Events, and the journeys they enrolled, then landed on a customer the app never polled. `configure` deletes the old copy and never acts as its user: it could name someone the app had signed out or switched away from. Only the SDK's remembered user continues across launches. An app that signed in only through `BillDogAnalytics.identify` is the guest after upgrading until it calls `identify` again; from then on the SDK keeps its user.
- `BillDogAnalytics.identify(userId, properties)` (React Native / Flutter `BillDogAnalytics.identify`) now identifies the SDK. The SDK acts as that user from then on and keeps them across launches, and every module follows. The switch is local; the SDK reads the user's customer info in the background. An empty or anonymous id identifies nobody. `switchUser` now tells analytics, as `logIn` does.

### Fixed — one rule for what an anonymous app user id is

- `isAnonymous()` is now false for an app user id in RevenueCat's `$RCAnonymousID:` format, such as one a host passes to `logIn` when moving from RevenueCat. Only the SDK's own `$BillDogAnonymousID:` guest id is anonymous, the rule the server applies and the one the relaunch now uses to decide whether a user is kept. Before, such a label was kept across launches and the server treated it as a person's customer, but `isAnonymous()` called it anonymous, so the wrappers returned a null app user id and the Superwall bridge never identified the user. The rule now lives in one place (`DeviceIdentityStore.isAnonymousId`), not four copies in `BillDog`.

### Fixed — `trackEvent` gates by the event's purpose, as the analytics module and the server do

- With consent required and only some purposes granted ("analytics on, marketing off", no blanket consent), `trackEvent` dropped every event, essential ones (purchases, subscriptions) included, while the analytics module, web and the server's gate keep each event whose purpose is granted. The facade checked only the blanket flag; it now asks `ConsentManager` for the event's purpose, the one rule every gate reads.

### Fixed — a logged-in user is still logged in after a relaunch

- `configure` with no app user id now continues as the user the last launch left logged in, as RevenueCat continues as its cached `appUserID` (and as the iOS SDK now does). Before, the logged-in id lived only in memory: every cold start, a force-stop included, was the install's guest again (`getAppUserId()` the guest, or null from the wrappers, and the guest's customer info), until the app called `logIn` again. `logIn`, `identify` and `switchUser` keep the user for the next launch; `logOut` (a new guest) and `reset()` forget them. The id is kept in SharedPreferences (`billdog_identity`, key `app_user_id`); the device proof stays in the encrypted store and is still sent with every request.

### Fixed — a `logIn` the server refuses leaves the identity as it was

- `logIn` asks the server for the customer before switching identity, as RevenueCat does. A refused id (`PROOF_REQUIRED` for a BillDog Auth account, any other refusal or server error) now fails with the previous user still signed in. It used to switch first, so the refused id stayed set: `getAppUserId()` returned it, the app read as signed in, and every later call was refused for it.
- With no answer at all (offline), `logIn` still switches to the user and serves their own saved customer info, as before, so an app that calls `logIn` at launch keeps its subscriber's access offline.

### Fixed — a Purchase on a button's label buys the button's product

- A Purchase that names no product, on a component inside a `button` whose own Purchase names one (the label of an "Annual" button), now buys the button's product, as it already did inside every other container and as on iOS and the web renderer. The button branch of the renderer returned before handing its product down, so the tap reached the host as the label's component id: `PaywallActivity` bought the selected plan, or nothing when none was selected, and the React Native and Flutter inline views answered "Unable to identify product for purchase".
- `PaywallPurchaseProduct` (billdog-compose): the store SKU a Purchase tap on `PaywallScreen` buys — the product it names, else the selection, else the wall offering's selected or only package, mapped to the Play SKU through the wall's offering. `PaywallActivity` and the wrappers' inline paywall views now share it.

### Fixed — a carousel's page no longer picks the plan a Purchase buys

- A Purchase that names no product, with nothing named by the tap or the selection, bought the wall's package at any `*.selectedIndex` state, so on a wall with several plans, no plan picker and a carousel on its second page, "Continue" bought the second plan. It now reads only `products.selectedIndex`, which product pickers publish and the price text follows: a carousel's page or a tab picker's tab picks nothing. An index past the wall's packages now buys nothing instead of the first package, and the index is read against the wall's own package list, the one product pickers index (`PaywallPurchaseProduct`).

### Removed — `CustomerManager.restoreFromDiskForUser`

- Removed: it had no caller in the SDK. The SDK has restored the current user's saved customer info since 1.1.1-beta.4: `configure`, `logIn`, `switchUser` and `logOut` read that user's disk copy before any fetch (`CustomerManager.activate`), so `getCustomerInfo()`, `customerInfo`, `subscriptionStatus` and `BillDog.entitlements` answer from disk offline. Nothing replaces the call.

## [1.2.0-beta.1] - 2026-11-20

### Fixed — billing retry is reported

- `EntitlementInfo.isInBillingRetry` was always false: the server never sent the state, and the parser dropped `renewalInfo`. The server now sends `state` `billing_retry` and a full `renewalInfo`, and the parser reads it (grace end, lifecycle state included).
- New `CustomerInfo.isInBillingRetry` and `billingIssueDetectedAt`. A Play account hold or App Store retry runs after access ended, when no entitlement is left to carry the flag, so read the customer-level value for "update your payment method" prompts.

### Fixed — a host purchase the server refused is not a success

- A purchase made by a host controller (RevenueCat, Superwall, the app's own code) whose recording `record-store-evidence` refused (`OWNED_BY_OTHER`, `BUNDLE_MISMATCH`, …) now ends `PurchaseResult.Failed` (`PurchaseOwnerConflict` or `ReceiptValidationError`), as BillDog's own purchases already did (H8). A purchase the server holds, still queued or awaiting the store stays a success; a client-side `EVIDENCE_DEFERRED` (BillDog's Play listener records it later) too.
- RevenueCat bridge: a RevenueCat `logIn` / `logOut` that failed is applied again before the next purchase or restore, so RevenueCat records it for BillDog's current user.

## [1.1.2-beta.5] - 2026-11-18

### Removed — session replay's `$snapshot` frame path

- `BillDogReplay.captureFrame()` and `BillDogReplay.flush()` are gone. They drove a second recorder that buffered JPEG frames and sent them as `$snapshot` analytics events: the server refused every batch (the frames went out as one JSON string), it skipped the session sample rate, and had it worked it would have filed a second recording per visit beside the video. Recording is the video pipeline's alone, driven by the capture interval; nothing replaces the two calls.
- Deprecated, with no effect: `BillDogReplay.setSessionIdProvider` (recordings link to the registered analytics module's session on their own — remove the call), `SessionReplayConfig.jpegQuality` and `SessionReplayConfig.batchSize` (nothing read them).

### Fixed — a restore unlocks only what is active

- A restore tapped on a paywall (Compose and web view) closes it and reports success only when the customer then holds an active entitlement (`BillDog.restoreGrantedAccess`, Superwall `RestoreFlow`); otherwise the paywall stays open. A restore lists what the store or a host controller found — the RevenueCat bridge lists every product ever bought, expired ones included — so a non-empty list no longer counts as access.
- `registerFeature` unlocks on a restore only when the placement's gate now passes, as RevenueCatUI's `presentPaywallIfNeeded` does.

### Added — a host purchase controller can leave finishing to BillDog

- `PurchaseController.leavesFinishingToBillDog` (default `false`): BillDog then acknowledges or consumes each purchase after its server has recorded it, as it does for its own controller. Whether to consume comes from the server's answer (`consume`, from the product type in the BillDog catalog), else the loaded offerings; a product of unknown type is acknowledged, never consumed.
- Only a purchase just made, or one Play holds on the device (its JSON, from the listener or the sweep), is finished. A bare token from a history (RevenueCat's customer info, a restore) is recorded but never finished, so a launch doesn't re-acknowledge old purchases.
- `billdog-integration-revenuecat` declares it when RevenueCat is `purchasesAreCompletedBy = MY_APP`, so a bridge purchase is no longer left unacknowledged (Google Play refunded those after 3 days), and consumables are recorded with Play's token before they are consumed. The React Native and Flutter bridges do the same.
- Acknowledging or consuming runs beside recording, not inside it. A finish can wait tens of seconds for Play Billing to connect and retry, and it used to hold up recording the next purchase. `flush()` (and the background worker) still waits for it, and a finish that fails leaves the purchase unfinished on Play, where the next sweep finds it again.

### Fixed — a purchase is reported as the product the app bought

- A host purchase controller (`billdog-integration-revenuecat`, a React Native or Flutter controller, your own) answers with the store's name for a purchase. Play names a purchase by its subscription only (`premium` for `premium:yearly`), and RevenueCat answers a DEFERRED plan change with the purchase being replaced. `purchase_completed` (`product_id` and its price), `onPurchaseCompleted` and the `PurchaseResult` returned by `purchase(...)` used that id, so they named a product the app never bought, with no price or the old plan's. They now name the catalogue product the purchase was made with. A controller that charged an unrelated product is still reported as that product. Recording the purchase with BillDog is unchanged. BillDog's revenue reports were not affected: they come from the store-verified purchase, not this event.
- A plan change made with `replacementMode` adds `product_change` to `purchase_completed` (`deferred`, `with_time_proration`, `charge_prorated_price`, `charge_full_price`, `without_proration`), and carries the plan's price only for `IMMEDIATE_AND_CHARGE_FULL_PRICE`: the other modes charge nothing at the change or only a prorated difference (Play Billing, "Subscription replacement modes"). The default upgrade mode (`IMMEDIATE_WITH_TIME_PRORATION`) used to send the new plan's full price.
- A host purchase named `subscriptionId:basePlanId` with no order id is now matched to its Play purchase by `subscriptionId` (observer mode too), instead of waiting for a sweep.

### Fixed — simulated purchases record the buyer's country

- With `BillDogConfig.simulatedPurchases`, each purchase now sends the buyer's country to BillDog: Play's billing country (`BillingConfig.countryCode`, alpha-2) once Play has reported it, else the device locale's region. Simulated purchases used to be recorded with no country, so Revenue by country showed them as Unknown. When no 2- or 3-letter country is known the field is left out, never guessed. Needs the server's `record-simulated-purchase` with `country` support (an older server ignores the field).

### Added — Play installment plans

- A Play installment base plan (Play Billing 7+) carries `StoreProduct.installmentsInfo` (`InstallmentsInfo`: payment count, renewal count, installment and total prices, periods) from `SubscriptionOfferDetails.installmentPlanDetails`; buy it as any base plan, `subscriptionId:basePlanId`. `EntitlementInfo.commitment` (`CommitmentInfo`) reports the commitment of an installment or Apple 12-month-commitment subscription. Paywall variables `product.isCommitment`, `commitmentPaymentsCount`, `installmentPrice`, `commitmentTotalPrice`, `commitmentPeriod` (+ raw values). `purchase_completed` adds `billing_plan`. Guide: https://billdog.io/docs/commitment-plans

### Changed — one survey at a time, and a reason when none is shown

- `SurveyPresenter.present` shows one survey at a time. A request while another survey is open or loading is refused and the open survey is left alone: the refused request gets `onNotPresented(surveyId, "already_presenting")`, then `onDismiss`. A second request used to overwrite the open survey's callbacks or stack a second survey on top of it.
- New `SurveyPresentationHandler.onNotPresented: ((surveyId, reason) -> Unit)?` (default `null`), called before `onDismiss` whenever a survey is not shown. `reason` is a `SurveyNotPresentedReason` constant (`already_presenting`, `disabled`, `consent`, `show_once`, `sampling`, `intercept`, `recurring`, `wait_period`, `display_conditions`, `not_eligible`) or, when the server declined this user, the server's own reason (e.g. `audience_not_matched`), which used to arrive as a bare `onDismiss`. `onDismiss` still fires for every survey that is not shown, and callers using named arguments still compile. A journey's survey step reports `not_presented:<reason>`.
- Every gate, failure and close frees the presenter, including a custom `showUI` that closes itself after submit, so a lost callback can't block later surveys. `SurveyActivity` and `WebViewSurveyActivity` keep their callbacks when the system recreates them (dark mode, font size, locale), and report a close once when they finish any other way.

### Fixed — web view surveys finish when a submit fails

- The survey screen bundled in `billdog-webview` is rebuilt with the shared survey fix: after Submit a survey shows its thank-you screen, or a default "Thank you!"; a failed submit keeps the answers with a retry message and a **Close for now** button; closing while a submit is in flight ends as a dismiss instead of hanging.

### Fixed — a paywall purchase applies the offer its own offering pins

- A paywall tap names only a product, and the Play offer (`playOfferId`) applied came from the first loaded package selling it, current offering first. A paywall rendering another offering (a placement's, an experiment arm's) that pinned an offer for a product the current offering also sells charged the base plan's price, and an offer pinned in the current offering was applied to a paywall that pinned none. The purchase now takes the package in the offering the paywall rendered, as attribution already did, else the first match. `BillDog.purchase(activity, productId)` and plan changes both follow it.

### Fixed — `user.isEligibleForPromo` is no longer always `false`

- The paywall variable was hard-coded `false`, so a component shown on it (the Builder's Promotional Offer Text) appeared only in the Builder preview. It is now `true` when the package pins a Play offer (`playOfferId`) that Play lists for this account: Play lists only offers the account is eligible for, and the purchase applies a listed pin. Compose and web view paywalls both read it.

### Fixed — a second `configure()` stops the first one's purchase recording

- Calling `BillDog.configure()` again left the previous configuration's store recording running. `BillDogRevenueCat.configure` is such a second call whenever the app configured BillDog first. Both recorders posted the same purchase evidence and finished the same purchases: one purchase got up to three consume calls, the extra ones failing with `ITEM_NOT_OWNED`, and with RevenueCat in its default mode BillDog tried to consume a purchase RevenueCat had already consumed. `configure()` now stops the previous recording first, as RevenueCat closes its previous instance; a finish it skips is picked up by the next sweep.
- Handlers no longer pile up with each `configure()`: the notification-opened paywall route, the event-triggered survey route, and the VirtualCurrency and Notifications purchase handlers (VirtualCurrency ran twice per purchase) are replaced, not added.

### Fixed — Play Billing is found in R8-minified apps

- In a release build minified with R8, which includes every Flutter release build, BillDog decided Play Billing was missing: `canMakePayments` / `awaitCanMakePayments` answered `false`, and purchases made outside the app were not observed. (Purchases from the app still worked.) The check now survives R8 renaming Play Billing's classes, with no keep rule, so R8 can still shrink the library.
- `billdog-core`'s consumer rules add `-dontwarn com.android.billingclient.**`, so a minified app that doesn't ship Play Billing builds. R8 failed it with `Missing class com.android.billingclient.api.BillingClient`.

### Changed — `enableLogging` now silences SDK debug output

- With `enableLogging = false` (the default), the SDK no longer prints its debug, info and verbose lines. About 360 of them wrote to Logcat directly, so release builds logged even with `enableLogging = BuildConfig.DEBUG`. They now go through `BillDogLogger` and follow `enableLogging` and `logLevel`; lines logged before `configure` are dropped. Warnings and errors the SDK writes straight to Logcat stay visible in release, as RevenueCat's do. If you read SDK debug lines in Logcat, set `enableLogging = true`.

### Changed — package metadata

- The Maven POM's project `url` is https://billdog.io/docs/android (it was the redirect-only billdog.app).

## [1.1.1-beta.5] - 2026-11-03

### Fixed — Superwall 2.9: paywall purchases reach BillDog

- `billdog-integration-superwall` now implements the `purchase(…, ProductReplacement)` overload Superwall 2.9 added to `PurchaseController` and calls for every paywall purchase. Compiled against Superwall 2.0, the controller lacked it: on Superwall 2.9 every tap on a paywall's buy button was an `AbstractMethodError` that Superwall swallowed, and nothing was bought. A Superwall plan change (`ProductReplacement`) becomes BillDog's (`oldProductId` + `replacementMode`). The module now compiles against Superwall 2.9.0; Superwall 2.0–2.8 keep working.

### Fixed — OAuth sign-in opens in a browser, never in another app

- The sign-in tab is pinned to a browser (the default one if it supports Custom Tabs, else any that does). Unpinned, Android handed `https://www.facebook.com/...` to the installed Facebook app, which drops a web OAuth request it did not start, so Facebook sign-in came back "cancelled by the user" on every phone with the Facebook app. AppAuth pins its tab the same way. The manifest now also declares the Custom Tabs service and `http` browsers under `<queries>` so Android 11+ can see them.

### Fixed — analytics batches name the SDK that sent them

- Each ingest batch carries `lib` / `lib_version` (PostHog's `$lib` / `$lib_version`): `billdog-android` at the SDK version, or the wrapper that runs it (`billdog-flutter`, `billdog-react-native`, `billdog-expo`, …, from `BillDogPlatformInfo.current`) at the wrapper's version. Native rows were stored with no lib, so their `event_source` was 'other' instead of 'mobile'.

### Fixed — analytics flushes when the app goes to the background

- The queue is flushed when the process goes to the background (server `flush_on_background`, default on) and the WorkManager sync is scheduled, whether or not session auto-tracking runs. Both lived in `AutoTracker`, which runs only with session tracking on (off by default), so an app on defaults left its last events for a timer tick in a process the OS may freeze, or for the next launch. posthog-android flushes on every process `onStop` the same way.

### Added — session replay for the wrappers

- `SessionReplayConfig.externalFrames` and `BillDogReplay.appendExternalFrame(bitmap)`: a recording whose frames the host draws and masks itself (the Flutter SDK), encoded and uploaded like screenshots.
- `SessionReplayConfig.maskAllImages` (default false). React Native's `testID` is read as a `bd-mask` marker, and Fabric's `PreparedLayoutTextView` is masked as text.

### Changed (round 3 platform parity)

- **`billdog-notifications` declares no exact-alarm permission.** `USE_EXACT_ALARM` (Google Play restricts it to alarm and calendar apps) and `SCHEDULE_EXACT_ALARM` (denied by default from Android 14) are gone from the library manifest, so no host inherits a Play-policy problem. Reminders go through WorkManager, now as unique work per reminder (re-scheduling replaces instead of queueing a duplicate), and with the same fire-time refund recheck as the alarm path. An app that declares `SCHEDULE_EXACT_ALARM` itself and is granted it still gets exact alarms; a revoked grant falls back to WorkManager instead of dropping the reminder.
- **The web-checkout return scheme is app-specific.** `BillDogConfig.customUrlScheme` defaults to empty, meaning `<applicationId>.billdog` (`CheckoutUrlScheme`), instead of the `billdog` every app shared — with two BillDog apps installed a return or redeem link (a bearer token) could open the other one. An app that still registers only `billdog` keeps using it (logged) until it adds its own intent filter; incoming `billdog://` links stay accepted in default mode. A scheme set in the config is the only one claimed.
- **One consent path.** `ConsentManager` tells its listeners after every write (`addChangeListener`), and `BillDog` drops its kept placement answers there, so a per-purpose grant, a module's own consent setter or a wrapper calling `ConsentManager` directly has the same effect as `BillDog.setConsentGiven`. New facade calls `BillDog.setConsent(purpose, granted)` / `hasConsent(purpose)` (iOS parity).

### Added

- **FCM token path** (`io.billdog.notifications.fcm`): with `firebase-messaging` and `google-services.json` in the app (the SDK links Firebase compile-only), the install's FCM token is registered at every configure, and `BillDogFirebaseMessagingService` — declare it in the app manifest — registers new tokens and draws BillDog's pushes. Without Firebase nothing changes.

### Deprecated (could never work; no longer offered by any wrapper)

- `VirtualCurrencyManager.addCurrency`, `deductCurrency`, `grantCurrency` and `exchangeCurrency` throw `BillDogException(ConfigurationError)` at once, without a request. Every wallet write needs the project's secret key and the server answers an app's publishable key 403, so they failed on every device (`/exchange` is retired server-side). Virtual currencies are read-only in the client, as in RevenueCat: credit and spend from your server (`POST /v1/virtual-currency/transactions` or `/adjustments`). `getCurrencyBalance` and `getTransactionHistory(currencyId)` take a currency code as well as its id. iOS: the same.
- `BillDogNotifications.addTag` / `addTags` / `removeTag` / `removeTags` / `getTags`, the alias calls, `addEmail` / `removeEmail` / `getEmails` and `addSms` / `removeSms` / `getSmsNumbers` are no-ops that log one warning; the getters return nothing. They kept their values in memory and never sent them. Tags, email and phone are contact fields only your server may write (`sync-subscriber`, secret key); an alias is `BillDog.logIn(appUserId)`. iOS: the same.

### Fixed

- Session replay lost the chunk, video included, whenever the user scrolled for a few seconds: every touch move the panel reported was recorded (a 400 ms swipe was 381 events), the chunk went over record-session-replay's 500 events and was refused (400). Moves are thinned as iOS and rrweb thin them (one per 50 ms, 10 dp apart) and a chunk's touches stay under 400.
- Session replay recordings were never stored: every chunk named `project_id` = `BillDogConfig.projectId`, the backend's ref, and record-session-replay refused it (403 "API key does not match the project ID"); the uploader drops a 403. Chunks name no project now — the API key decides it.
- Session replay started while a screen was already showing (a button, the dashboard's `session_replay` once sdk-config lands after launch) recorded nothing until the user left the app and came back. It now starts on the Activity in front.
- An active user's session ended at the analytics session timeout unless the app tracked an event, and session replay, which follows the session, split the recording there (each part billed as a recording). A touch is now session activity: new `BillDogAnalytics.touchSession()`, called by the replay touch tracker, as PostHog's `touchSession` does.
- Notification permission observers (`PushSubscriptionManager.addPermissionObserver`) hear a change made in Settings when the app returns to the foreground: `BillDogNotifications` re-reads the permission on each foreground, as iOS does on `didBecomeActive`. They used to hear it only when the app read the status itself. Subscription observers hear it too (`optedIn` follows the permission), as on iOS.

### Added

- `PaywallPresentationHandler.onOAuthSuccess(PaywallSignIn)` (public, also a constructor parameter): the paywall closed after a sign-in made on it that the server verified, with no purchase or restore. Called just before `onDismiss`, from `presentPaywall` and from `register(…, presentationHandler)`, which reported that close as a plain dismissal. Same shape as iOS.
- `PaywallScreen(onOpenUrl: ((String) -> Boolean)?)`: a host that embeds the screen hears an "Open URL" tap and the Terms / Privacy links, and returns true to take the URL (the screen then does not open it) or false to let the screen open it. The screen opened every URL itself with no callback, so the Flutter and React Native inline paywall views could not report it. Deep links, checkout and sign-in tabs are unaffected. iOS hands the same URLs to its `PaywallViewControllerDelegate`.

- `BillDogConfig.showsPurchaseFailureAlert` (default true), as on iOS: turns off the paywall's restore alerts and its purchase-failed Toast for an app that shows its own message.
- `BillDog.canMakePayments(features, callback)` and `awaitCanMakePayments(features)`: connect a BillingClient and answer whether Play can take payments, and whether each requested `BillingClient.FeatureType` is supported (RevenueCat `Purchases.canMakePayments`). The synchronous `canMakePayments()` is deprecated.

### Fixed

- Restore on the native paywall tells the user when nothing was restored ("No Subscription Found / We couldn't find an active subscription for your account.") or the restore failed (the error), in an alert over the paywall; a cancellation shows nothing. It only logged, and the button looked dead. iOS (contract C4) and Superwall Android (`PaywallOptions.RestoreFailed`) show the same alert.
- `BillDog.compose.presentPaywall` runs through core's presentation: the delegate hears `willPresentPaywall`, `onPaywallPresented`, `didPresentPaywall` and `onAnalyticsEvent(paywall_presented)` once the screen has started, and `willDismissPaywall`, `onPaywallDismissed` and `didDismissPaywall` when it closes, as from `BillDog.presentPaywall` and on iOS. It told the delegate nothing, and counted its `paywall_presented` before the screen started, for a launch that might never render.
- An embedded `PaywallScreen` counts one `paywall_presented` across Activity recreations (rotation, dark mode, a locale change in an app that does not declare `configChanges`). Each recreation counted another, deflating conversion rates. iOS guards the same case.
- `setUserAttributes` is refused until consent is given when `setConsentRequired(true)`, like every other identity setter and as on iOS. It sent the attributes regardless.
- `redeemAndNotify` without a `delegate` argument tells `BillDog.delegate` (`onWillRedeemLink` / `onDidRedeemLink`), as on iOS; it told nobody. After a successful `redeemPurchase` or `redeemAndNotify`, customer info and `subscriptionStatus` are read again and published, so a web purchase unlocks at once (RevenueCat `WebPurchaseRedemptionHelper`).
- `getCustomerInfo` sends store purchases still waiting to be recorded (offline, a timed-out recording) before it reads, as `refreshSubscriptionStatus` and iOS do (RevenueCat `CustomerInfoHelper`). A paid purchase was missing from an explicit `getCustomerInfo(forceRefresh = true)`.
- `subscriptionStatus` judges the subscription's end date: an answer, restored from disk or stale, whose subscription has since lapsed no longer reads `ACTIVE` (RevenueCat's date-judged `activeSubscriptions`, iOS `hasActiveSubscription`).
- `canMakePayments()` asked `PackageManager.hasSystemFeature("com.android.vending.billing.IN_APP_BILLING")`, which is not a system feature, so it answered false on every device. React Native's `canMakePayments()` now asks Play through the callback form.
- `logOut()` clears each module's user-scoped state (feature flags, experiment variants and payloads, in-app message triggers and displayed ids), and the A/B test module, when it was evaluating flags for a user, fetches them again for the new guest (PostHog `reset()`). They survived logOut and served the next user on the device. `logIn` still keeps them.

- In-app messages: on a fullscreen message the title and the first line of the body no longer run under the ✕. The ✕ floated over the card 32 dp down; it now has its own row (a 48 dp target, read as "Close" by TalkBack) and the content starts below it. The fullscreen also no longer draws its title under the status bar (the window is translucent-status, and the white status icons vanished on the white background).
- In-app messages: an Open URL (`deeplink`) button opens the URL in an app that never called `BillDogInAppMessaging.registerActivityLifecycleCallbacks` — every React Native and Flutter app, and any native app following the README. It opened nothing while the click result reported `InAppMessageUrlTarget.BROWSER`. It now uses the Activity in front that core tracks, as showing a message already did.
- In-app messages: a message with no image no longer draws an empty 180 dp image box, and a button with no URL reports `url = null` to the click-result handler, not the string `"null"`. The server sends `"image_url": null` / `"url": null`, which Android's `JSONObject.optString(key, null)` reads as the string `"null"`.
- A module's event on the in-process `BillDogEventBus` reaches each subscriber once. The analytics module records a bus event through `track()`, and `track()` broadcast every event back onto the bus — the one it had just taken from it too — so an event emitted once without the recorded-elsewhere marker (`survey_dismissed`, paywall and purchase lifecycle events) was delivered to every other subscriber twice: React Native's `onSurveyDismissed` fired twice for one survey close. An event taken from the bus is no longer broadcast back (iOS: `track(event:fromEventBus:)`); an app's own tracked event is still broadcast once, for event-triggered surveys. Each event is still recorded once.
- A purchase through `billdog-integration-superwall` is attributed to the BillDog offering behind the Superwall paywall on screen, when `SuperwallBillDogPurchaseController(offeringMap = …)` names it (Superwall paywall identifier → BillDog offering identifier); the Play offer Superwall selected still applies. Superwall presents its own paywall, so no BillDog paywall was on screen and a product sold in more than one offering (experiment arms, a seasonal offering) was credited to the first loaded offering selling it. A purchase with no mapped paywall on screen, or whose mapped offering is not loaded or does not sell the product, is attributed as before (the last two log a warning). New: `PurchaseParams.presentedOfferingContext` (`Builder.presentedOfferingContext`) names the offering a `purchase(activity, params)` is attributed to, ahead of the first loaded offering selling the product, as a package's own context does (RevenueCat `PurchaseParams.Builder.presentedOfferingContext`). Code compiled against 1.1.1-beta.3's nine-property `PurchaseParams` constructor and `copy` still links.

### Added (also in this release)

- `BillDog.setProxyURL(url, trustedForProofs)` and `BillDogConfig.setProxyURL(url, trustedForProofs)` (`@JvmOverloads`, default `false`): an opted-in proxy also gets the customer proofs (the BillDog Auth session, the device key), so customer-scoped calls such as in-app account deletion work through a proxy you run. Behind a proxy the SDK withheld them, and those calls answered `PROOF_REQUIRED`. The proofs go only to the proxy's exact scheme, host and port, over https (plain http only to a loopback or private-network host in a debug build of the SDK); otherwise the trust is refused and logged, and the proxy still routes. Setting the proxy again without the flag, or clearing it, withdraws the trust; WorkManager workers follow the app's choice. `setProxyURL` now returns whether the trust was granted, and a refusal made before `configure` is logged once `configure` turns logging on.
- Feature flags record `$feature_flag_called` (`$feature_flag`, `$feature_flag_response`, and `$feature_flag_payload` when the flag is on and has one) once per user, flag and value per process, from the flag getters, as iOS and PostHog do; `getFeatureFlagPayload` does not report, and nothing is recorded without the analytics module. Flag results count only this event, so native Android flag results were empty. Set `sendFeatureFlagEvents = false` on the `BillDogABTest` module to turn it off. New on the module: `isReady` and `waitForFlags(timeoutMs)`.
- `PlacementResult.OAuthSuccess`: `register` reports a wall that closed after a verified sign-in on it (it was a dismissal). `SkipReason.wireValue` gives the skip reason's cross-platform name.
- `BillDogInAppMessages.queueCount`, `showNextMessage()` and `resetFrequencyCaps()`, as on iOS.
- `BillDogNotifications.handleNotificationIntent(intent)`, for a push tap that reaches a running Activity (`onNewIntent`).

### Fixed (also in this release)

#### Identity and auth

- `logOut()` ends a BillDog Auth session held for the signed-in person. The new guest kept sending that session, so the server answered the guest as the signed-out person (their customer info, and any purchase, push token or attribute write), and the session stayed live. It is now signed out locally and revoked on the server.
- `reset()` ends the BillDog Auth session and revokes it on the server. Android kept the session on purpose, and the new guest's requests carried the previous person's session. A feature-flag or customer-info answer that was in flight for the previous user is never applied to the new one, and the A/B module's `logOut` also drops the targeting attributes, as iOS does.
- A BillDog Auth sign-in (a wall's sign-in button included) refreshes customer info at once. The SDK kept the guest's cached customer info until its next refresh, so a returning subscriber who signed in on a wall stayed unentitled and a gated `register` showed them the paywall again.
- An app that configures while a screen is already showing (every React Native and Flutter app, an app that shows a consent screen first) reads the customer's access at launch. `subscriptionStatus` stayed `UNKNOWN`, or the last stored status, for the whole session.
- `setUserAttributes` saves custom attributes on the server. Every write was answered "No attributes to update" and nothing was stored. Values are now kept on disk per user until the server has them, sent together, resent with the next write and on foreground or launch if a write failed (a rejected value is not resent), and merged on the server; `null` removes a key, and `getUserAttributes` returns the stored values.
- Google sign-in: the native flow asks for the ID token with the project's Web client id, as Google requires. With an Android client id saved it failed every time with `ApiException 10` (`DEVELOPER_ERROR`). With no native Google configuration, Google sign-in takes BillDog's hosted redirect, as iOS does, instead of failing with "provider not configured".
- A sign-in on a wall that fails says so on the button ("Couldn't sign in. Try again.", localizable) for a few seconds; the spinner just stopped before. A user cancel shows nothing: the SDK now tells the wall when the user cancelled.
- BillDog Auth reads a JSON `null` as null, not the string `"null"`: a pending TOTP factor no longer reads as verified, and clearing the active organization answers `null`.
- A paywall hosted in an Activity that cannot launch the Google sign-in screen (Flutter's inline paywall) no longer crashes; that sign-in answers an error.

#### Purchases and paywalls

- Buying a product the user already owns, and that was already recorded, fails with `AlreadyOwned`, as RevenueCat answers. It came back as a success with the old order id: the paywall closed as if it had sold something and `purchase_completed` fired again.
- An explicit purchase always records the transaction on the server. A transaction an earlier automatic sync had been refused for was answered from the local record, so the purchase reported success without reaching the server.
- `restore()` returns each `RestoredPurchase` with its Play order id as `transactionId`; it was empty.
- A Purchase action with no product, inside a button or package that names one, buys that product. Tapping an "Annual" button bought Monthly when its label sat in a stack with a product-less Purchase.
- A Purchase with no product, on a wall with several packages and nothing selected, buys nothing and reports a failed purchase (logged), instead of buying the offering's first package. A wall with exactly one package still buys it, and a products component's selection still applies.
- The delegate's `onPaywallSkipped` hears a skipped placement (entitled, holdout, no paywall configured) from the closure `register` too, not only from the presentation-handler variant.
- `SubscriptionStatus.name` is the cross-platform value (`active`, `trial`, `gracePeriod`, `expired`, `notSubscribed`, `unknown`), as on iOS; it was `ACTIVE`, `GRACE_PERIOD`, …. The `subscription_status_changed` event carries the same values. A status saved under the old name still restores.
- `SubscriptionManager.previewUpgrade` (and its server-only upgrade / downgrade siblings) fail at once with a server-only error, as on iOS; use `BillDog.upgradeSubscription` / `downgradeSubscription` to change the Play plan. `PresentationResult.Error` keeps its exception.
- `billdog-core` keeps Room databases' no-argument constructor for apps minified with R8 on AGP 9 (strict full mode). Those apps crashed at start with `NoSuchMethodException: androidx.work.impl.WorkDatabase_Impl.<init>`.

#### Feature flags

- Flags are evaluated for `setUserId`'s id, else the current user, else the install's anonymous id, and every getter (`getFeatureFlags` included) starts this launch's fetch when none was asked for.
- `logIn` reloads flags for the signed-in user. An answer in flight for the guest was dropped and nothing asked again, so flags stayed empty for the launch and `waitForFlags` returned false. Flag requests name the platform, SDK version and app version, so the dashboard's platform and app-version conditions match.
- `ab_variant_assigned` carries `variant_name`, `is_control` and `config`.

#### Analytics

- `BillDogConfig.exceptionAutocapture = true` and `autocaptureEnabled = true` turn those features on; set locally, they did nothing unless the dashboard also enabled them.
- With analytics consent declined, `$revenue` events are no longer uploaded. Events are classed by name, as on iOS and the server; the `$transaction_id` property made them count as essential.

#### Push and journeys

- Push delivery and opens reach the dashboard: the SDK reports each delivery (`notification_delivered`) under the push's BillDog id, and a tap is recorded from the Activity intent it opens (click handler first, then `onNotificationOpened`), with a tap the app also reports counted once.
- Push action buttons work (up to three, each with a title and URL), and a push's action URL, or the tapped button's, opens on tap; `opensActionUrlOnTap = false` turns that off.
- A tap that arrives before a click handler is set is held and given to the first handler (the latest one only); `clearClickHandler()` is new.
- `optedIn` survives a relaunch: it follows the saved opt-out and the OS permission. The permission status is `NOT_DETERMINED` until the prompt was shown. An opted-out install no longer turns its token back on at the next token callback.
- The push token moves to the new customer on `logIn` / `logOut` / `switchUser`.
- Post-purchase reminders are opt-in: `BillDogNotifications.autoSchedulesPurchaseReminders` (default `false`). A purchase used to schedule a local renewal or expiry reminder by itself, in every app that registers the notifications module (every Flutter, React Native and Expo app). Reminders you schedule yourself are unaffected, and a purchase still cancels the reminders of what was bought.
- The notifications module reads and writes the SDK's consent (the `messaging` purpose) instead of its own copy.
- In an app that configures after its first screen (every React Native and Flutter app), journey paywall and survey steps, a push tap that opens a paywall, and event-triggered surveys use the screen in front. A journey step was held for the whole session, an `open_paywall` push tap did nothing, and event-triggered surveys never armed.
- A journey step that arrives with no screen to show it on (a cold start, before the first screen resumes) is kept and shown when one resumes; it was handed back and never delivered again. A journey survey step its gating declines is reported, instead of parking the journey until it expired.

#### In-app messages

- Messages show in an app that configures after its first screen, without `registerActivityLifecycleCallbacks`. They sat in the queue ("No Activity available, cannot display message").
- A bottom-sheet message can be swiped away (past a third of its height, or a downward fling), like tapping outside or Back.
- A button tap reports `closingMessage = true` for every button (the message always closes), not only for a dismiss button.

#### Surveys

- Survey state works on Android. The presenter `BillDog.getSurveyPresenter()` returns was built without the part that keeps it, so event triggers never armed or fired, `show_once` / recurrence / wait periods never applied, drafts were never saved, a failed submit was never queued for retry, and `hasCompletedSurvey` was always false.
- A respondent who answers part of a survey and closes it keeps those answers: partial answers are sent page by page (as on iOS), one at a time, and submit and abandon wait for them.
- A survey closed while its submit is still in flight is completed, not abandoned, and the app hears `onComplete` (or `onError`) before `onDismiss`.
- Event-triggered surveys (`registerEvent`, armed triggers) announce their dismissal and completion, so the wrappers' survey listeners and analytics hear them.
- The survey sheet's Back / Next / Submit sit above the navigation bar (they were drawn under it, and with 3-button navigation could not be tapped), the sheet opens at its full height, and the NPS row fits the screen (9 was cut off and 10 could not be chosen).
- Rating questions draw the number of stars the builder set (`scale`), and text questions show the builder's placeholder and multi-line setting.
- TalkBack reads each rating star as "N of M stars" with its selected state, emoji ratings as "N of M", thumbs as "Thumbs up" / "Thumbs down", and the close button as "Close" (localized). It read "★" and "✕".
- WebView surveys load in apps that target API 30 or later.

## [1.1.1-beta.4] - 2026-10-24

### Fixed

- `downgradeSubscription` (and any plan change with `GoogleReplacementMode.DEFERRED`) returns: under DEFERRED Play answers with the subscription being replaced, and BillDog waited for the new product, so a successful downgrade never resolved and no `DOWNGRADE_SUBSCRIPTION_COMPLETED` fired. Play's answer is now matched to the billing flow BillDog launched (RevenueCat parity), which also keeps that flow's user and paywall attribution from attaching to a later purchase or renewal, and stops a later, unrelated billing error from failing it.
- `restorePurchases()` fails when Play cannot be read (billing unavailable, an error answer) with `BillDogError.StoreUnavailable`; it answered `Restored` with nothing in it. When the device is offline and BillDog's server kept none of the restored purchases, it fails with `BillDogError.NetworkError` to retry; the purchases are saved and still sent when the device is back online. Without `billdog-paywall` linked, BillDog's own restore fails as `StoreUnavailable`.
- `purchase(activity, package)` attributes the purchase to that package's own offering and placement (`Package.presentedOfferingContext`), in the `purchase_*` events and the recorded purchase. When the same product was sold in more than one loaded offering, it was credited to the first package found selling it (RevenueCat and iOS parity).
- A purchase from a paywall (WebView or Compose, including an upgrade or downgrade from it) is attributed to the offering that paywall rendered. A paywall buys by product id, and when that product was sold in more than one loaded offering (experiment arms, a seasonal offering), the purchase was credited to the first offering found selling it; the paywall id was right. `BillDog.claimPaywallAttribution` gains overloads naming the rendered offering (an `Offering`, or its id and placement id) for a custom rendering surface.
- Analytics applies the dashboard's **Session timeout** (default 300 s): an event after that long without one, or after 24 hours, starts a new session, and returning to the app after the timeout records `$session_start` for it. The setting was read and never used; a session lasted as long as the process. The session also outlives the process: Android kills backgrounded apps freely, and a launch within the timeout continues the visit instead of starting another. Each session gets exactly one `$session_start` — however it began (a launch, the timeout passing while the app stayed open, an opt-in) — and `$app_backgrounded` / `$session_end` durations run from the session's start. The timeout (the client override or the dashboard's) is clamped to 60 s – 24 h: 0 made every event its own session.
- A journey action the guest's poll delivered is not delivered again after `logIn` (or `switchUser` / `logOut`): each poller kept its own in-flight set, so the signed-in user's poll — the guest adopted into the account — delivered the same action, and the app ran one journey step twice. The pollers now share one ledger, as on iOS; only `reset()` empties it.
- Journey actions across an identity change: after `logOut` (or `logIn` / `switchUser`), an answer to the previous identity's poll still in flight is no longer delivered — the signed-out user's step reached the next guest.
- Fonts from an older paywall config's family map (`resources.fonts: { "Inter": { weights: [...] } }`) load: only the server's array was read, so such a paywall drew every custom family in the system font. Read as iOS reads it (`tests/parity/font-faces.vectors.json`).
- A font face with an explicit JSON `null` (`"url": null`) is read as absent; it became the URL "null". A face's weight may be a decimal or a numeric string.
- A paying subscriber who is offline at a cold launch gets through a gated placement. Each placement's last-known gate (`gated` + `required_entitlement`) is kept per user on the device; when the server cannot be reached (an `IOException`: no connection, an unknown host, a timeout — never a server answer such as the 403 withheld or a 5xx) and that gate is a gate, the customer info on the device decides it: holding the required entitlement (or any active one when it names none) reports `PlacementResult.Entitled` / `onSkip(USER_HAS_ENTITLEMENT)`, runs `registerFeature`'s closure, `getPresentationResult` says `UserSubscribed`, `getPaywall` throws `PaywallSkippedException(USER_HAS_ENTITLEMENT)` and `hasAccessForPlacement` answers `true`. Anything else still fails as before; an ungated or never-resolved placement is never unlocked offline, and one user's gates never answer for another (Superwall `ConfigState` falls back to its persisted config the same way).
- Background work (analytics sync, receipt sync, the Play acknowledgement deadline) in a process WorkManager starts without your `configure` — always so for React Native and Flutter apps — routes through the proxy you configured; it went straight to BillDog. The WebView survey page's API base follows the proxy and the environment (it was the production URL), and relative paywall asset paths resolve against the proxy's host when one is set.
- A `setProxyURL` URL that does not end in `/v1` gets it: a bare host (`https://proxy.example.com`) was used as given and missed the version every BillDog route is under. A URL ending in `/v1` is unchanged (`BillDogConfig.functionsBase`, the same rule as iOS and React Native).
- `BillDogConfig.localeOverride` takes effect: `BillDog.configure` applies it as `BillDogConfig.setLocaleOverride` does (iOS's config always did). Nothing read it — every paywall, survey and the localization resolver read the runtime override — so a configured locale did nothing. A blank one is no override.
- The background analytics sync (a process WorkManager starts without the app's `configure()` — always the case for React Native and Flutter apps) applies the app's `BillDogConfig` analytics overrides from its last configure. It rebuilt its config from the API key alone, so it sent queued events for an app that had set `analyticsEnabled = false`.
- `survey_presented` was recorded twice per presentation when analytics was registered (once from the event bus, once by the survey presenter); it is recorded once. The bus copy of `survey_completed` (recorded server-side) is no longer sent either. Bus events whose record is made elsewhere carry `BillDogEventBus.recordedElsewhere` / `RECORDED_ELSEWHERE`.
- Customer info belongs to the user it was read for. An answer that lands after its user signed out or switched away (a read already in flight at `logOut`) is dropped: it no longer became the new guest's `getCustomerInfo()`, `hasEntitlement` and placement gate, reached the delegate and `customerInfoStream`, or was written back to disk. A `logIn` whose read fails shows the new user their own stored customer info or none — never the previous user's — and `customerInfoStream` no longer replays the previous user's to a new subscriber.
- A launch restores the current user's stored customer info before anything reads it (RevenueCat parity): a subscriber is entitled at once, `getCustomerInfo()` answers offline from disk instead of failing, and `entitlements` / `subscriptionStatus` name the stored entitlements. The disk copy was written on every read and never read back.
- `getCustomerInfo()` (the default cached-or-fetched policy) refreshes in the background only when its cached answer is five minutes old, as RevenueCat does; it started a server read on every call. `refreshSubscriptionStatus()` always reads the server.
- `switchUser` and `invalidateCustomerInfoCache()` keep every other user's stored customer info (they wiped them all), so switching back answers from disk. `logOut` still wipes every user's.
- `subscriptionStatus` and `entitlements` are always the current user's: `logIn`, `switchUser`, `logOut` and a new guest set them from that user's stored customer info or stored status, or `UNKNOWN` when there is none, instead of keeping the previous user's until a refresh. The last-known status is stored per user (`logOut` wipes all of them); the device-wide status an earlier version stored, whoever it belonged to, is no longer restored at launch.
- A failed `refreshSubscriptionStatus()` keeps the last-known status: it published and stored `UNKNOWN`, so the next launch restored no status at all.

### Added — products naming a Play base plan (`subscriptionId:basePlanId[:offerId]`)
- A BillDog product's Play id may name one base plan of a Play subscription, as RevenueCat (`productId:basePlanId`) and Superwall (`productId:basePlanId:offerId`) write it: `premium:monthly` and `premium:yearly` are two products, each showing and buying its own base plan's price, period, free trial and intro price, and `premium:yearly:intro-50` also pins an offer (the base plan when the user is not eligible). Play is queried with the subscription id; its purchase, which names only the subscription, answers the purchase of the base plan asked for, under that id (callbacks, attribution, `PurchaseResult.productId`). A base plan Play does not list is unavailable, never swapped for another. A bare id keeps choosing among every base plan. Restore reports Play's subscription id (Play's purchase carries no base plan); the server maps each purchase to its base plan's product. New public type: `io.billdog.core.models.PlayProductId`.
- A plan change (`upgradeSubscription`, `PurchaseParams` with `oldProductId`) buys the offer a purchase of the same package would: its base plan, its pinned offer (`playOfferId` or the id's `:offerId`), else the default rule (longest free trial, else cheapest intro, skipping `-ignore-offer`). It bought whichever offer Play listed first — a win-back or another base plan's offer included.

### Changed — a product Play does not sell fails on every key; simulating is opt-in
- A test key used to turn "Play returned no product" into a synthesized success (a
  `sandbox_<uuid>` transaction): the app was told it purchased, its paywall closed as
  purchased, post-purchase actions ran and `purchase_completed` was sent, while nothing was
  charged and no entitlement was ever granted. It also hid real misconfiguration (a SKU
  Play does not sell) exactly while the app was being tested. That fallback is removed: the
  purchase fails, on every key, with an error naming the id Play was asked for and what to
  check.
- New: `BillDogConfig.simulatedPurchases` (default false), RevenueCat Test Store parity. On a
  test key every purchase is simulated: no billing sheet, nothing charged, and BillDog records it
  on the server as a simulated SANDBOX purchase that grants its entitlements, so the app's
  customer info matches what it was told. Results carry a `sim:` transaction id, every
  purchase event carries `simulated: true`, and none carries revenue. Ignored with an error
  on a live key; a `purchaseController` passed to `configure` wins over it. Needs the
  `record-simulated-purchase` edge function.
- A sandbox purchase is no longer also posted to `sdk-create-test-purchase` (the dashboard
  test-store table). Real sandbox purchases are recorded once, in the purchase ledger.

### Fixed — a Paywall Builder purchase button asked Play for the wrong product
- The Builder's Purchase action names its product by the BillDog `product_identifier`
  (`sbx-sub-monthly`), which Play does not sell; the Play SKU is `play_store_product_id`.
  Only a package identifier was mapped to the SKU, so the tap queried Play with the BillDog id:
  product-not-found on a live key, and on a test key the sandbox simulator's synthesized
  success, with no billing sheet and nothing recorded.
- Every purchase path now resolves its product reference to the SKU before Play Billing:
  `purchase(activity, productId)`, `purchase(productId)`, `purchase(activity, params)`,
  `purchase(activity, package)`, both paywall Activities, and the observer-mode
  `observePurchase*` calls. A SKU, a package identifier, a `product_identifier` or a
  `products.id` all resolve, across every loaded offering and the offering a placement wall
  sells; an id no package knows is used as given, as the SKU.
- `purchase(activity, package)` for a package with a Play offer (`playOfferId`) sent the bare
  package identifier when the package had no loaded Play product; it now sends the SKU.
- The purchase's offering attribution and revenue follow the resolved SKU.
- A WebView tap with no product falls back to the wall's first package by its Play SKU, not its
  BillDog id; a tap naming only its `packageId` purchases that package.

### Fixed — test walls and attribution follow the purchased SKU
- Draft (`fetchPaywallDraft`) and preview-link (`fetchPreviewPaywall`) fetches now name the
  platform, so the server serves their purchase actions by the Play SKU, as it does for a live
  wall. Previously only the SDK's own resolver mapped a draft or preview wall's purchase.
- A purchase's offering attribution is resolved through the same `StoreProductReference` as the
  purchase, then credited to the package selling that SKU. The lookup had its own matcher, which
  knew no Builder `product_identifier` or `products.id`, so attribution and the purchased SKU
  could disagree.

## [1.1.1-beta.3] - 2026-10-17

### Fixed — every package of a bound product list is shown
- A product list bound to the offering (`bindToPackages`) drew only its authored cards, so a
  package added to the offering (a new lifetime plan, say) never appeared until someone added a
  card in the builder. A package beyond the authored cards now gets a copy of the last card:
  its own ids (`__pkg<n>`) and selection state, filled from its package like any card. Fewer
  packages than cards still shows the first N, and a copy of the badged card shows no badge.
  The same rule runs on Android, iOS and the web, pinned by a shared conformance suite.

### Fixed — a one-time product's card shows no period
- A lifetime or other one-time product's period is empty; its card showed a bare "/". It now
  shows nothing, as on the web.

### Fixed — shadows and theme colours drawn as designed
- A shadow is drawn once. A second, rectangular pass drew every authored shadow twice.
- Shadow geometry authored as `{value, unit}` (what the builder exports) is read; it was
  dropped.
- An inner shadow is not drawn as an outer one, and a negative-offset hairline (`0 -1px 0`) is
  drawn.
- Text resolves its colour with the theme, so a semantic token draws in its own theme colour
  instead of plain foreground.

### Removed — `ImmediatePaywallHandler`
- **BREAKING**: `ImmediatePaywallHandler` and `ImmediatePlaceholderView` (billdog-webview) are removed.
  Nothing in the SDK called them, and nothing stored the "immediate" paywall ids that
  `shouldShowImmediately` read, so it always answered `false`. `presentImmediately` replaced the
  host Activity's content and bypassed the presentation path (no host callbacks, no stacking, no
  purchase attribution). Present paywalls with `BillDog.presentPaywall` / `register`.

### Fixed — signing in keeps the user's cached paywalls
- `logIn` and `switchUser` keep the incoming user's own cached paywalls (memory and disk) and
  drop every other identity's. They cleared the whole cache, although it is keyed by user; and
  identity starts each launch as the install's guest, so an app calling `logIn` at every launch
  discarded the disk cache the user built last session, and its first paywall went to the
  network. `logOut` still clears everything.

### Changed — WebView paywalls open on a renderer page started ahead of time
- Once the app has fetched a wall that draws in a WebView, the SDK boots one renderer page off
  screen, and the WebView paywall screen shows that page and only injects the paywall. Measured
  on a Redmi Note 11 Pro+: the paywall's data is on screen 139–228 ms after its screen starts,
  against 321–419 ms when the screen boots its own page.
- One page is kept; the next is booted after one is shown. It outlives the app going to the
  background, is released under memory pressure and on `reset()`, and is booted again when the
  app returns to the foreground. `PaywallPrerenderer.enabled = false` turns it off.
- The pool no longer builds a hidden WebView for every fetched wall (native walls included):
  no screen ever showed them.

### Fixed — a WebView paywall's images and fonts are downloaded ahead
- When a WebView wall is fetched, its images and fonts (and Google Fonts stylesheets with the
  font files they name) are downloaded to the app's cache directory, and its WebView is served
  them from disk. Nothing warmed them before — the WebView pool loads only the renderer — so
  the first time a user saw a WebView wall, its images and fonts arrived after the page.
  Bounded to 30 MB (5 MB per file), kept for 7 days; `cacheConfig.preloadAssets = false` skips
  the images. Anything not downloaded is fetched by the WebView as before.

### Fixed — a native paywall's images warmed before display
- Every image a paywall's server manifest lists (every device layout's, up to 64) is warmed.
  The list was cut to 12 after every URL had been marked warmed, so images 13+ were never
  requested — by that fetch or any later one — and drew cold, e.g. after a rotation.
- An image that failed to warm is tried again on the next fetch; it stayed marked warmed.
- An image is warmed again on its wall's next fetch whenever Coil no longer holds it in memory.
  It used to count as warm for the life of the process, though Coil empties its memory cache when
  the system tells a backgrounded app to trim memory (and halves it when memory runs low), and its
  disk cache trims itself to its size: the paywall then showed an empty space while it decoded the
  image, or downloaded it. Whether an image is ready is now asked of Coil's memory cache, under
  the key the paywall's own request uses: in memory → skipped; bytes still on disk → decoded from
  there with no request; neither → downloaded.

### Fixed — a paywall's offerings, prices and trial eligibility are ready before it opens
- Offerings are served from cache and refreshed in the background once older than 5 minutes
  (up to a day), instead of making the next paywall wait for a refetch. They are refreshed on
  return to the foreground and for a newly signed-in user, and another user's are never served.
- Trial eligibility is fetched with the offerings — at configure, on every refresh, for a new
  user and after a purchase or restore — so a paywall no longer waits for it. It is kept per
  user (another user's answer was served for up to 5 minutes after a sign-in) and refreshed in
  the background the same way.
- Trial eligibility is asked again whenever the caller's active entitlements change, however
  they changed — a purchase here or on another device, a restore, a web redemption, a renewal,
  an expiry, a `purchase()` the store answers as already owned — not only after a purchase
  made here. An answer that was being fetched when the purchase landed is not kept.
- A placement's offering is enriched from the Store products already fetched; only products
  not yet known are asked for. Every presentation used to query Play Billing again.
- Which renderer page a WebView paywall loads is decided once per downloaded renderer, off
  the main thread, instead of reading and scanning ~1.5 MB on the main thread at every open —
  for the screen's own page and the page started ahead of time alike.

### Changed — `register` presents a preloaded placement at once
- `register` presents the answer it kept for the placement — from `preloadPaywalls` or the
  previous `register`, for the same user, params and request context, up to 30 minutes old —
  without waiting for the server, and asks the server again in the background so a targeting
  change reaches the next presentation. It asked `get-wall-for-placement` on every call, even
  right after a preload, and nothing showed until the reply came back.
- Kept answers are dropped when the user, their attributes (`setUserAttributes`), their consent
  or their active entitlements change — however they changed: a purchase here or on another
  device, a restore, a web redemption, a renewal, an expiry. An answer being fetched when one of
  these changed is not kept. A gated wall's entitlement gate is still checked on the device at
  every `register`, and the server still records experiment exposure when it answers.

### Changed — plan changes and what a purchase could bill beside (purchase path)
- **New**: `PurchaseController.heldSubscriptions(): SubscriptionLookup` (`Held` / `None` / `Unknown`).
  BillDog asks it when it cannot read Play itself (billdog-core without billdog-paywall, or Play's
  query failed). The default is `Unknown`, so a purchase that depends on it fails closed rather than
  assume nothing is held. `RevenueCatAdapter` answers from a fresh `CustomerInfo` read
  (`FETCH_CURRENT`, bounded to 10 s). That needs RevenueCat ≥ 9 at runtime:
  `subscriptionsByProductIdentifier` does not exist in RevenueCat 8, which now answers `Unknown`
  instead of crashing.
- **BREAKING (behaviour)**: `upgradeSubscription` / `downgradeSubscription` replace exactly
  `currentProductId`. When that product was not held they used to replace the first active
  subscription, a plan the caller never named; now nothing is bought and a `ConfigurationError` names
  what is held. With no `currentProductId`, the one subscription that can be replaced is; with
  several, or none replaceable yet, nothing is bought. `PurchaseParams.oldProductId` follows the
  same rule.
- **BREAKING (behaviour)**: `PurchaseParams.replacementMode` without `oldProductId` is refused while
  a subscription is held, and whenever BillDog cannot tell what is held: no billdog-paywall and a
  purchase controller that does not implement `heldSubscriptions()` (`ConfigurationError`), or Play
  or the controller could not be read (`StoreUnavailable`). It used to be dropped silently, so such
  a purchase went through, including a first purchase through a non-reporting host controller,
  which now fails. Migrate by implementing `heldSubscriptions()` in your controller (the RevenueCat
  adapter does), linking billdog-paywall, or leaving `replacementMode` unset for a purchase that
  replaces nothing. With nothing held, the mode is ignored as before.
- A subscription whose payment is pending (prepaid plans) or that is not yet acknowledged counts as
  held: a `replacementMode` purchase is refused beside it, and it cannot be replaced until active.
- A request carrying `oldProductId` needs `PurchaseCapability.UPGRADES`, as one carrying
  `oldPurchaseToken` does. A replacement BillDog learned from a host carries `oldProductId` and no token.

### Changed — `PurchaseParams`
- `isPersonalizedOffer` is now Play's EU personalised-price disclosure: the caller's value, or, when
  unset, disclosed for EEA storefronts. It used to be ignored.
- New `oldProductId`: with `replacementMode`, a real Play replacement of that subscription. A
  `replacementMode` used to launch a plain purchase, a second subscription.
- `appAccountToken` is `@Deprecated` and ignored: BillDog binds every Play purchase to the
  customer's issued store-account token.
- Binary compatible with 1.1.0-beta.3: its eight-property constructor and `copy` remain, hidden.

### Fixed — a web purchase is redeemed only when the server says so
- `redeem-purchase` counts as a redemption only on an explicit `data.redeemed: true`. A 2xx without
  it (an empty body, `{}`, `data: null`, a `data` with no `redeemed`) used to read as redeemed, so
  `redeemAndNotify` reported `Success` and the pending token was forgotten. It is now handled as an
  answer that did not redeem: retried, then an error, and the token kept.

### Fixed — module registration order
- `BillDog.use(module)` works before or after `configure`: a module registered first now gets the
  network client and the config. `VirtualCurrencyManager` registered before `configure` used to fail
  every call with "BillDog is not configured".

### Fixed — customer-scoped writes
- `setDeviceToken`, the attribution setters, `setCustomerEmail` / `setCustomerPhoneNumber` /
  `setCustomerDisplayName` and `setDeviceIdentifiers` address the current app user id. They work right
  after `configure`, `logOut` and `switchUser` with no `getCustomerInfo()` first; between `logIn` and
  its fetch they used to write to the previous user.

## [1.1.0-beta.3] - 2026-10-12

### Fixed — `$app_open`
- `$app_open` is now sent: once per launch, when the app is first in the foreground (or at
  configure, if an activity is already on screen). The cold-start check read a session time
  that configure had already set, so every launch arrived as `$app_foregrounded` and an
  "App Opened" journey enrolled nobody.

## [1.0.2-beta.3] and earlier - 2026-10-03

### Changed — acknowledgement deadline, RevenueCat ≥ 9, adapter contract (PR-D4)
- Under BillDog's own controller, `PlayAckDeadlineWorker` acknowledges any Play purchase still
  unacknowledged 48 hours after it was made, so an outage never triggers Google's 3-day
  auto-refund. A purchase the server refused to record is left for Google to refund.
- **BREAKING**: `billdog-integration-revenuecat` requires RevenueCat Android ≥ 9 (Play Billing 8).
  The adapter returns store evidence (purchase token, order id, products, JSON, signature) and
  forwards RevenueCat's non-subscription purchases; entitlement mapping is removed.
- **BREAKING**: `BillDogPurchaseAdapter.getEntitlements`, `onEntitlementsChange`,
  `removeEntitlementsListener`, `BillDog.setEntitlements` and `BillDog.setPurchaseController` are
  removed. BillDog never accepts vendor entitlements; register an adapter only through
  `BillDog.configure(..., purchaseController = adapter)`.

### Changed — purchase recording (store-evidence ledger, PR-D3)
- **BREAKING**: purchases are recorded by posting Play store evidence (token, order id, products,
  `originalJson`, signature) to `record-store-evidence` through a durable Room-backed recorder.
  `PurchaseQueue`, `ReceiptProcessor`, `DeadLetterStore`, `BackoffPolicy` and `ApiClient.postReceipt`
  are removed; receipts an older SDK left queued are carried over by the v3→v4 database migration.
- **BREAKING**: a refused recording is `PurchaseResult.Failed` (`PurchaseOwnerConflict` /
  `ReceiptValidationError`), never success. The trial gate and its "acknowledge then deny" path are gone.
- BillDog acknowledges / consumes only under its own controller with `finishTransactions = true`, and
  only after the server says so. With a host controller it never acknowledges or consumes.
- Every purchase entry point runs through the controller's new `purchase(activity, request)`
  (`PurchaseRequest` / `PurchaseOutcome` / `RestoreOutcome`, `capabilities`); a request needing an
  undeclared capability (quantity, win-back, an upgrade) fails with a typed error. A host's
  purchase is recorded from its evidence, else derived from the store's purchases.
- `setObfuscatedAccountId` carries the customer's issued store-account token, never the app user id;
  the `"anonymous"` fallback is gone.
- `billdog-core` compiles against the base `billing:8.0.0` artifact; `io.billdog.store.PlayStoreObserver`
  observes Play for core-only and billdog-eng apps without billing-ktx.
- New: `syncStorePurchases()` (`syncPurchases()` deprecated), `recordPurchase(StoreEvidence)`,
  `storeAccountToken`, `purchaseRecordingIssues`, `BillDogDelegate.onPurchaseRecordingIssue`,
  `BillDogPurchaseAdapter.attach(host)`.

### Added
- Initial public release
- Jetpack Compose paywall rendering
- AI-generated paywall support
- Native component library
- Variable substitution
- Theme customization
- A/B testing support
- Real-time analytics tracking
- Multi-language localization
- Dynamic remote updates
- Material 3 theme integration
- Advanced Caching System with PaywallCacheManager
- GZIP compression (60% storage reduction)
- Multi-level caching (memory + SharedPreferences + internal storage)
- Intelligent prefetching based on access patterns
- Real-time cache analytics
- Background version checking
- Offline-first architecture
- Kotlin coroutines integration

### Component Support
- Text components with custom styling
- Image components with Coil integration
- Button components with Material Design
- Stack layouts (vertical/horizontal)
- Package subscription cards
- Feature lists with checkmarks
- Price displays with formatting
- Badges and labels
- Dividers and spacers
- Icon components (Material Icons)
- Video components with ExoPlayer

### API Features
- `PaywallView` composable - Main rendering component
- `PaywallConfiguration` - Configuration data class
- `PaywallAPI` - API client with coroutines
- `PaywallViewModel` - State management
- Kotlin coroutines support
- Flow-based reactive updates
- Error handling
- Loading states

## [1.0.0-beta.1] - 2026-06-16

### Added
- First stable release
- Complete documentation
- Example application
- Unit test coverage
- CI/CD workflows
- ProGuard rules

## Future Roadmap

### Planned for 1.1.0
- [ ] Animation customization
- [ ] More component types
- [ ] Enhanced analytics

### Planned for 1.2.0
- [ ] Wear OS support
- [ ] Android TV support
- [ ] Widget extensions
- [ ] Glance widgets
- [ ] Compose Multiplatform support

---

[Unreleased]: https://github.com/billdogai/billdog-android/compare/v1.0.0-beta.1...HEAD
[1.0.0-beta.1]: https://github.com/billdogai/billdog-android/releases/tag/v1.0.0-beta.1
