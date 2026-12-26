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

## The patch (`nova-corsfix2.patch`, supersedes `nova-corsfix1.patch`)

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

## Faithful translation (corsfix2)

An extra mode inside Fill with AI, off unless chosen; the creative
whole-card write, single-part rewrite and interview questions are unchanged.
Faithful translation translates every non-empty field into Arabic on its own
request (long fields in chunks) — including system prompt, post-history
instructions, creator notes, all greetings, tags and example dialogue. Empty
fields stay empty; nothing is templated, compressed or invented, and
duplicated Janitor fields are each translated as stored. A non-empty field
is never erased by an empty result: the request retries once, then the
original is kept and the field is named in a warning. Description images
(`<img>` tags) are masked before the request and restored verbatim, link and
position intact. An optional user addition (for example «ضيف سيناريو جديد»)
is generated separately and appended to the one named field only.
