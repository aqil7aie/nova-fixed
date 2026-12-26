# Nova Fix

Patch layer over [j-marchon/nova-ai](https://github.com/j-marchon/nova-ai)
(pinned commit `fa28f22`, v2.0.0) that fixes custom provider endpoints being
rejected inside the Android app.

## The bug

Custom endpoints that send no `Access-Control-Allow-Origin` on their actual
response (even when the CORS preflight succeeds) are blocked by the Capacitor
WebView, so a working endpoint fails with "Could not reach ...". Nova already
ships a native `NovaHttp` plugin, but it was only used for allow-listed
built-in providers marked `cors: false` (NVIDIA only).

## The patch (`nova-corsfix1.patch`)

- On Android, every remote HTTPS provider request goes native first through
  `NovaHttp` (streaming, cancellable) or Capacitor native HTTP. No
  fetch-then-native fallback, so a POST is never sent twice.
- Localhost, LAN and `.ts.net` Nova Bridge addresses stay on `fetch`.
- Covers `send()` (chat, models list, completeText / Card Studio) and
  `providerFetch` (Anthropic-format custom endpoints, Google, credits,
  image generation). Binary TTS audio stays on `fetch` (`native: false`)
  because the native plugin pumps text.
- Separate install identity: applicationId `com.nova.roleplay.fix`, label
  "Nova Fix", so it installs beside the official Nova with its own data.
- Tests for the new routing in `tests/providerTransport.test.js` and
  `tests/providers.test.js`.

## Build

The GitHub Actions workflow clones upstream at the pinned commit, applies
the patch, builds the web app, syncs Capacitor and assembles an unsigned
release APK. The APK is signed locally with a fixed key so updates install
over each other.

Loopback HTTP providers (for example AIS Companion served by Neconyan at
`http://127.0.0.1:41892/v1`) also go native; the Java plugin allows plain
HTTP only to loopback. Nova Bridge on port 5005 stays on `fetch` so its
pairing flow is untouched. The AIS server lives and dies with Neconyan, so
Neconyan must be running when that endpoint is tested.
