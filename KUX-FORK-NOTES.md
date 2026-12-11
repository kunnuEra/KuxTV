# Kux.tv — fork notes

This is a fork of **wishissue/WishyBrowser v4.3.1** (GPL-3.0).
Original: https://github.com/wishissue/WishyBrowser

The goal: **one added feature**, everything else byte-for-byte the same app
(same screens, same settings, same Material 3 Expressive "Pixel-like" look).

## What changed (4 app files + 1 CI file)

| File | Change |
| --- | --- |
| `app/src/main/java/org/wishy/browser/BrowserController.kt` | Added `PromptRequest.Redirect`, `isUnaskedRedirect()`, `askBeforeRedirect()`; hooked into `WebViewClient.shouldOverrideUrlLoading()` and the pop-up helper WebView. |
| `app/src/main/java/org/wishy/browser/ui/Prompts.kt` | One new `when` branch: the same M3 `AlertDialog` used everywhere else, showing "From" / "To" addresses and **Yes / No** buttons. |
| `app/src/main/res/values/strings.xml` | `app_name` → `Kux.tv` |
| `app/build.gradle.kts` | `applicationId` → `tv.kux.browser` |
| `.github/workflows/build.yml` | Free GitHub Actions build (manual `workflow_dispatch` from a phone), exact SDK packages, signing-key restore, APK + checksum published to a Release |

A ready-to-apply copy of this diff lives at `../KuxTV/kux-redirect-feature.patch`.
Build/install from a phone: `../KuxTV/BUILD-ON-PHONE.md`.

## How the redirect gate works

`shouldOverrideUrlLoading()` is called for page-initiated main-frame navigations.
A navigation is treated as a redirect when:

```kotlin
request.isForMainFrame && (request.isRedirect || !request.hasGesture())
```

* `isRedirect` — WebView's flag for HTTP 3xx redirects (API 24+).
* `!hasGesture()` — catches JavaScript `location.*`, `meta refresh`, timers and
  pop-under navigations, which have no user gesture.

Ordinary link taps (including the D-pad pointer's synthetic `MotionEvent`) carry
a gesture and are left to the original code path untouched, so link cleaning and
HTTPS upgrade still behave exactly as upstream.

When a redirect is detected the navigation is cancelled (`return true`) and a
Compose dialog is posted on the main thread. **Yes** re-issues the load through
the app's own `loadUri()` (which is app-initiated, so it does not re-trigger the
gate). **No**, Back, or dismiss simply drops it. There is no persisted "allow"
state: every redirect is asked about again.

If a second redirect arrives while a dialog is open it is dropped too and a
"Redirect blocked" notification card is shown, so dialogs never stack.

The dialog's focus starts on **No** on purpose: on a TV remote an accidental OK
must never allow an ad redirect.

## Unchanged on purpose

All 18 privacy switches, the 46,000-host blocklist, `AdRules`, `wishy.js` /
`adblock.js` / `privacy.js`, the YouTube data cleaner, per-site Shields, the
OkHttp download manager, pointer/cursor packs, 45 palettes, 9 search engines,
toolbar layouts, full-screen mode, reader view, bookmarks, update checker,
onboarding, icons, banner and fonts. No new dependencies, no new permissions,
no new settings screens, no new network calls.

## Build

```
JDK 21+, Android SDK Platform 37.1, Build Tools 37.0.0
./gradlew assembleRelease
```

Release signing uses the existing upstream env-var convention:
`WISHY_KEYSTORE`, `WISHY_KEYSTORE_PASSWORD`, `WISHY_KEY_ALIAS`,
`WISHY_KEY_PASSWORD`. Keep the same keystore for every future Kux.tv build so
`adb install -r` updates the installed app without losing data.

## License

GPL-3.0, same as upstream. The original `LICENSE`, `NOTICE.md`,
`CURSOR_CREDITS.md` and the Plus Jakarta Sans OFL file are preserved. If you
distribute the APK, offer the corresponding source under the same license.
