# Nova Fix

Patch layer over [j-marchon/nova-ai](https://github.com/j-marchon/nova-ai)
(pinned commit `cbb6601`, v2.0.1) that fixes custom provider endpoints being
rejected inside the Android app.

## The bug

Custom endpoints that send no `Access-Control-Allow-Origin` on their actual
response (even when the CORS preflight succeeds) are blocked by the Capacitor
WebView, so a working endpoint fails with "Could not reach ...". Nova already
ships a native `NovaHttp` plugin, but it was only used for allow-listed
built-in providers marked `cors: false` (NVIDIA only).

## The patch (`nova-corsfix9.patch`, supersedes `nova-corsfix7.patch` on v2.0.1)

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

## Janitor support and sheet placement (corsfix3)

Faithful translation is now plain text only (no JSON contract for HTML and
long fields to break), in ~2000-character chunks. Janitor HTML is cleaned to
structured text before sending — images, links and colours travel as
placeholders and are restored in position — then rebuilt as clean formatted
HTML. Fields duplicated verbatim are translated once and copied to both
homes; tags go in one request; placeholder greetings ("None", ".") are
dropped; a long descriptive title becomes the tagline when the card states
a real name. In the editor the Janitor design shows formatted in a sanitised
preview, never as raw HTML, and the model reads cleaned text only.

Every modal/sheet now renders at the app root instead of inside the scrolled
page it opened from, and fixed surfaces take a zoom-compensated dvh height,
so Filter and card details cannot escape above or below the screen from a
scrolled Chub list. Opening a Chub card no longer flies a view-transition
morph, and the list scroll place is restored on close.

## Serious translation and per-entry lorebook translation (corsfix4)

Faithful translation now carries the character with it: every request
states the character's identity and gender, so Arabic pronouns, adjectives
and tags agree (masculine tags on a female character were the fatal fault).
Proper names are transliterated once into a glossary and imposed verbatim
on every field, so a name cannot stay Latin in the description while the
card name is Arabic. Nothing is softened: profanity, insults, boldness and
roughness keep their strength; every point keeps its meaning, with no
conversion, invention or commentary. Each result is audited before
acceptance — numbers, macros and placeholders identical, paragraphs not
collapsed, no leftover English, sane length — and a clear violation is
retried once with the fault named; if it remains, the original is kept and
the field reported. The optional-addition field chips appear only once an
addition is written, with no default choice, and the panel returns to
normal after a translation ends.

The lorebook is not translated with the card. Inside the lorebook editor,
a translate mark in front of each entry translates that entry alone —
title and content under the same rules, activation keys keeping their
originals with Arabic equivalents appended, settings untouched — with a
visible working/done/failed status on the entry. There is no whole-book
translation.

Opening pictures show now: an <img> tag or Markdown image in a greeting
renders as a real sanitised https image in the first chat bubble and in
the editor preview (previously plain bubbles printed the markup and the
display-script sanitiser forbade img), sized to the bubble, and faithful
translation keeps Markdown pictures in place.

## Interface restored and translation speed (corsfix5)

Faithful translation hides nothing any more: the Part buttons (Whole card
and every field), Interview questions and the writing prompt with Custom
stay visible exactly as in the creative mode, because the mode is an extra
switch, not a different panel. Part also scopes translation — Whole card
translates everything, one chosen field translates alone — with Whole card
the default. The optional-addition chips still appear only once an
addition is written, with no default field, and the panel returns to
normal after a translation ends.

Translation was stalling because every field and ~2000-character chunk was
one sequential request (glossary first, audit retries with pauses), and the
percent was guessed from one reply's length against its token cap, so it
sat at 5% for minutes. Chunks are now ~4000 characters of plain text,
remote endpoints run three fields at once while local endpoints and Nova
Bridge stay sequential and are asked as little as possible — ~6000-character
chunks and no separate glossary request for a short name list, because the
AIS bridge allows only 2–3 requests a minute and queues the rest; the
progress line names the field, the finished/total count and the local
bridge wait, so a queue stall reads as a queue stall, not a frozen panel;
opening labels go in one combined request and opening texts are numbered
(33 openings read as 33, not as a hang or a lorebook), and the progress
row keeps the current field, count and elapsed seconds visible between
fields even when the endpoint streams no thinking,
retries happen only on a clear audit violation or an empty/refused reply
and never after a timeout, each request has its own deadline (90s remote,
180s local) with clean cancellation, and progress counts finished units
(glossary, chunks, tags, addition) so it moves with every field done.

## Card and lorebook together (corsfix6)

Faithful translation gains an "Include the lorebook" switch, off by
default. On, the card and its book translate in one run with one shared
name glossary: every entry's title (batched into one request), content
and keywords, plus the book name and description, under the same serious
rules. Original keywords stay with Arabic equivalents appended, entry
settings are never touched, a failed entry keeps its original whole and
is named, and progress counts book units with the current entry named.
Local/AIS stays sequential, remote endpoints overlap entries with fields.
The per-entry translate mark in the lorebook editor stays.

Lore translation faults found in audit and fixed: the book never reached
the translation panel at all; a short title returned still in English
passed the audit and reported done; regex and already-Arabic keys were
sent for translation; numbers inside keys could be dropped; an
already-Arabic entry was resent and could be rewritten; per-entry
translation truncated long entries at 4000 tokens with no deadline and
no local-bridge rules; and editing an entry while it translated was
silently overwritten by the result.

The same build fixes a crash reported on the previous update: streamed
thinking during translation appended every token to React state and grew
an unbounded string in the DOM, re-rendering the panel per token until
the WebView was killed on a big card. Thinking is now buffered, flushed
four times a second and capped. It also puts every top header flush at the top of the screen under the
status bar, with no extra gap above it. (It briefly added Arabic as a
full interface language; that was removed again in corsfix8, below.)

## Boot safety (corsfix7)

corsfix6 could exit on launch: Arabic interface translation walked the
whole DOM synchronously inside a layout effect and re-translated on every
single DOM mutation, freezing/killing the WebView on a weak phone when
Arabic was the saved language. Translation and restore are now queued
and processed in small time-sliced batches after first paint, mutations
caused by translation itself are discarded, and any failure or unknown
saved language falls back to English instead of taking the app down.
Nothing else changes; saved data is untouched.

## Arabic interface removed (corsfix8)

The app still exited on launch after corsfix7, so at the owner's order
the Arabic interface translation is removed completely: the dictionary,
the DOM observer, all i18n code and the Language setting are gone, and a
saved Arabic language value is simply ignored — the interface is English
exactly as before corsfix6, with nothing new on the boot path. Everything
else from corsfix6 stays: the merged card-and-lorebook translation, the
lore-translation fault fixes, the streamed-thinking buffering and the
flush top header.

## Nova 2.0.1 and Fusha Arabic (corsfix9)

The corsfix7 patch layer (native transport, faithful translation, Arabic
interface with boot safety) rebased onto upstream v2.0.1, merging upstream's
home-network native HTTP, linked pictures and stream meter with our opening
pictures and Janitor text. The Arabic interface dictionary grew from 1911
to 2157 entries (new 2.0.1 strings, error and toast text, sampler labels,
counted-phrase patterns) and was converted from Iraqi dialect to Modern
Standard Arabic. versionCode 49, version 2.0.1-corsfix9, same applicationId
and signing key, so it installs over 2.0.0-corsfix7 keeping all data.
