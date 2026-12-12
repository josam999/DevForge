# Dev Forge

**Ten developer tools in one page, and nothing you paste ever leaves the device.** Format and validate JSON with the exact line of the error, encode Base64 text and files both ways, hash with MD5, SHA-1, SHA-256 and SHA-512, generate passwords with a strength readout, make UUIDs, encode URLs, decode JWTs, convert timestamps, compare two texts, and escape HTML entities.

عربي: عشرة أدوات للمطوّر في صفحة واحدة: JSON وBase64 والهاش ومولّد كلمات السر وUUID وURL وJWT والتاريخ ومقارنة نصين وHTML entities. كل حاجة بتتحسب في المتصفح على جهازك — مفيش حساب، مفيش رفع، ومفيش سيرفر في النص.

**[Open Dev Forge](https://josam999.github.io/DevForge/)** · [How it works](#how-it-works) · [Limitations](#limitations)

One HTML file and a small service worker. Nothing to install, no account, no server of ours, and nothing is uploaded. Once the page has loaded once, it opens offline.

## The tools

| | |
| --- | --- |
| **JSON** | Format with two spaces, four spaces or a tab; minify; validate. A broken document reports the line and the column, and the output shows the bad spot with a caret under it. |
| **Base64** | Text both ways in real UTF-8, so Arabic and emoji come back exactly. A file becomes Base64, and a Base64 string becomes a file you can download. URL-safe alphabet is one checkbox. |
| **هاش** | MD5, SHA-1, SHA-256 and SHA-512 of typed text or a chosen file, each with its own copy button. |
| **كلمة سر** | Length 6 to 64, which character classes to include, an option to drop look-alikes (`0O1lI`), and a strength bar in bits of entropy. |
| **UUID** | v4 identifiers, 1 to 200 at a time, with upper case and braces as options. |
| **URL** | `encodeURIComponent` / `encodeURI` and back, plus a breakdown of a full URL into scheme, host, port, path, hash and every query parameter. |
| **JWT** | Header and payload decoded and pretty-printed, with `exp`, `iat` and `nbf` turned into local times and a clear expired / valid / no-expiry badge. |
| **التاريخ** | A Unix timestamp in seconds or milliseconds, or a written date, converted to seconds, milliseconds, ISO 8601, local time, UTC, the timezone name, the weekday, and how far it is from now. |
| **مقارنة** | A line diff of two texts: added, removed and unchanged lines, with counts, and an option to ignore letter case. |
| **HTML entities** | Escape `& < > " '` for pasting code into a page, or decode named and numeric entities back. |

## How it works

No libraries, no build step, no framework, no network calls: `index.html` is the whole app.

- **JSON is checked by a small parser written for this page**, not by `JSON.parse`'s own message. That is what makes the position exact in every browser, and it is why a trailing comma, a missing colon, an unquoted key and an unclosed string each say what they are.
- **UTF-8 everywhere.** Text goes through `TextEncoder` / `TextDecoder` before it touches Base64, so «مرحبا» and emoji survive the round trip.
- **MD5 is implemented in the page**, because Web Crypto does not offer it. SHA-1, SHA-256 and SHA-512 come from `crypto.subtle.digest`, which is why the page needs https — GitHub Pages is.
- **Base64 runs over a `Uint8Array`**, not `btoa(String.fromCharCode(...bytes))`, so a large file cannot blow the call stack.
- **Passwords come from `crypto.getRandomValues` with rejection sampling**, so every character in the pool is equally likely. The strength bar is `length × log2(pool size)`.
- **The diff trims the common start and end first**, then runs a longest-common-subsequence over what is left, so the slow part only ever sees the lines that actually differ.
- **Big results are kept out of the page.** Anything over 20,000 characters is shown cut with a note, and the copy button still hands over the whole thing. Rendering a 300,000-character string is what freezes a phone.
- **`sw.js`** caches the page so it opens with no connection. Nothing else is cached and nothing is sent anywhere.

## Tested

Two passes, both against the live page at https://josam999.github.io/DevForge/:

- **51 checks on the core functions in Node**, compared with Node's own `crypto` and `Buffer`: MD5 on empty input, on the 56- and 64-byte boundaries, on Arabic text and on a 10,000-character string; Base64 of Arabic and emoji; every hash; the JSON error positions; the diff; the password generator; the timestamp parser; the entity encoder.
- **71 checks driven through the page itself in a phone viewport (390×844 and 360×640)**, pressing the real buttons and reading the real output. The awkward ones: broken JSON at line 6 column 3, a trailing comma, empty input in every tool, 120,000 characters through Base64, a 4,200-character Arabic text round-tripped exactly, a 4,000-item JSON document, an expired JWT and a valid one, timestamps of `0` and `-86400`, a diff with both added and removed lines, and a real file hashed from its own bytes.

What those checks showed, in numbers: MD5 of `abc` is `900150983cd24fb0d6963f7d28e17f72` and SHA-256 of `abc` is `ba7816bf…f20015ad`, matching Node byte for byte. A real 35-byte file hashed and encoded to exactly what Node computed from the same bytes. Formatting 4,000 JSON items takes 12 ms and minifying them 7 ms, an 800-line diff takes 17 ms, and 120,000 characters go through Base64 in 10 ms. No panel scrolls sideways at 360 px wide.

## Limitations

- **The JWT is decoded, not verified.** The signature is never checked, so a token that decodes is not a token that is real. Never treat this as authentication.
- **MD5 and SHA-1 are broken for security.** They are here because old systems still print them, not to protect anything. Use SHA-256 or SHA-512 for anything that matters.
- **JSON is formatted as text, not re-encoded.** Format and minify copy every number and string through exactly as written, so a 19-digit id stays a 19-digit id and `1.0` stays `1.0`; only the whitespace between tokens is rewritten. A number too large for JavaScript to hold at all (`1e400`) is refused with a message instead of coming back as `null`. The validator accepts strict JSON only: no comments, no trailing commas, no single quotes.
- **Base64 and hashing read the whole file into memory.** A few megabytes is fine on a phone; a 200 MB file is not. Base64 output is about a third bigger than the file.
- **The display stops at 20,000 characters.** The copy button still gets the full text, but what is on screen is cut, with a note saying so.
- **The password meter is an estimate.** It measures the entropy of the string it just made. It does not know whether a site will accept the password, and it knows nothing about breach lists.
- **The diff is line by line.** A changed word inside a long line shows as one removed line and one added line, not as a word-level highlight. It compares up to about 2,000 lines against 2,000; above that it asks you to split the text.
- **Dates depend on the device.** The local column uses the phone's timezone, and written dates are read the way the browser reads them, so `01/02/2026` means whatever your browser thinks it means. A Unix number is the safe input.
- **URL decoding refuses malformed input** (`%E0%A4%A` and the like) with a message instead of guessing what was meant.
- **No history and no sync.** No tool keeps your input; reload and the boxes are empty. That is on purpose, but it also means there is no undo.

## Files

- `index.html` — the whole app: markup, styles, the core functions and the UI.
- `sw.js` — the service worker that keeps the page openable offline.

Free, no account, no tracking, no upload. Made by [josam999](https://github.com/josam999).
