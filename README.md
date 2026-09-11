# jwtforge

A single-file, offline JWT workbench: decode, inspect, verify and sign JSON Web Tokens
entirely inside the browser.

**Everything is one `index.html`.** No backend, no build step, no npm, no CDN, no external
JavaScript, CSS or fonts, and no network requests of any kind. Save the file and open it
directly — it works with networking switched off.

## What it does

**Decoding**
- Splits a token into header, payload and signature, Base64URL-decodes it and pretty-prints the JSON.
- Accepts a raw JWT, `Bearer <token>`, a whole `Authorization:` header line, a quoted string or a
  token that got wrapped across lines, and reports what it cleaned up.
- Handles malformed Base64URL, invalid JSON and non-UTF-8 bytes with precise, non-blocking errors,
  and recognises the five-segment JWE shape.

**Verification (kept strictly separate from decoding)**
- HS256/384/512, RS256/384/512, PS256/384/512, ES256/384/512 through the Web Crypto API.
- Explicit states: *not verified*, *verified*, *invalid signature*, *key required*,
  *unsupported algorithm*, *cannot verify*. A token is never called verified because it parsed.
- Keys: plain-text or Base64URL HMAC secrets; PEM in PKCS#8, PKCS#1 or SEC1 form; X.509
  certificates; JWK and JWK Set (with `kid` selection). PKCS#1 → SPKI, SEC1 → PKCS#8 and
  certificate → SPKI conversions are done in-page, and a public half can be derived from a private key.
- **Public and private keys sit side by side**, as a pair: the public half verifies, the private half
  signs. When both are loaded jwtforge says whether they actually belong together — it reduces each to
  its public JWK parameters, compares them exactly, and confirms the answer with a sign/verify round
  trip over a random challenge. A mismatch is reported in the key panel *and* as a critical finding,
  which is the usual explanation for "my signature suddenly stopped verifying".
  Either half works alone: a public key verifies, a private key signs and its public half is derived
  locally to verify.
- Algorithm confusion is refused, not worked around: a PEM/JWK offered as an HMAC secret, a key type
  that disagrees with `alg`, a curve mismatch or a JWK whose own `alg` differs are all rejected with
  an explanation. `alg: none` can be inspected but never reports as authentic.
- ECDSA signatures must be raw `r‖s` per RFC 7515; ASN.1 DER signatures are detected, converted so
  the maths can still be checked, and flagged as non-conforming.

**Signing**
- `New token` starts from a template and signs it immediately, minting a random 256-bit secret when
  no key material is loaded — an encoder workflow, not just a decoder.
- Edit the header or payload and regenerate the token, manually or with auto-regenerate.
  A clear notice appears whenever the decoded editors have drifted from the encoded token.
- Generates throw-away RSA/EC test key pairs locally so no production key needs to be pasted.

**Analysis**
- A per-algorithm formula showing exactly what gets signed —
  `HMAC-SHA-256(base64url(header) + "." + base64url(payload), shared secret)` — with the caveats that
  matter for that algorithm (key-length guidance, raw `r‖s` for ECDSA, PSS salting).
- `iat`, `nbf` and `exp` rendered in human form directly under the payload, colour-coded by state.
- Lifetime timeline plotting `iat`, `nbf`, now and `exp`, with the token marked
  *not active yet* / *active* / *expiring soon* / *expired*.
- Claims inspector separating JOSE header parameters, registered claims (RFC 7519), widely used
  claims (OpenID Connect, OAuth 2.0) and private claims, each with type, raw value and interpretation.
- Findings covering `alg: none`, unsupported algorithms, `jku`/`x5u`/`jwk`/`crit`, suspicious `kid`
  values, NumericDate mistakes (milliseconds, strings), empty validity windows, very long lifetimes,
  duplicate JSON keys, oversized payloads, weak or well-known HMAC secrets and sensitive-looking
  payload data (passwords, tokens, emails, Luhn-valid card numbers, embedded private keys).
- Diagnostics: token length, per-segment sizes, algorithm, type, key ID, token age, lifetime and expiry state.
- Side-by-side comparison of two tokens, diffing header, payload, algorithm, expiry and signature.

**Privacy and key handling**
- Secrets and private keys live in memory only, are masked by default, are cleared on reload and are
  excluded from exported reports.
- `localStorage` stores UI preferences only (theme, pane width, auto-regenerate, active tab).
- The privacy panel shows the browser's own count of sub-resource requests made by the page: zero.

**UX**
- Desktop split-pane with a draggable divider; panels stack on mobile.
- Light, dark and system themes; keyboard shortcuts (`Alt+D` demo, `Alt+V` verify, `Alt+S` sign,
  `Alt+F` format, `Alt+C` compare, `Alt+N` new token, `Alt+X` clear, `Alt+T` theme, `Alt+/` help,
  `Ctrl/⌘+Enter` verify).
- A demonstration token is generated and signed locally at load, clearly labelled as such.

## Running it

Open `index.html` in Chrome, Edge, Firefox or Safari. That is the whole procedure.

Signing and verification need the Web Crypto API (`crypto.subtle`), which browsers expose on
`file://`, `localhost` and HTTPS. Where an algorithm is unavailable, jwtforge says so instead of
failing silently — decoding and inspection keep working regardless.

## Security notes

JWTs are signed, not encrypted: anyone holding a token can read its header and payload. Only a
signature check against a key you trust establishes authenticity, and `exp`/`nbf` mean nothing until
that check has passed. Servers should pin the expected algorithm rather than trusting the token's
own `alg`. Avoid pasting production private keys into any tool, this one included — use the built-in
test key generator instead.

## Deploying

The repository ships `.github/workflows/pages.yml`, which publishes the root of the default branch
to GitHub Pages on every push. GitHub Pages has to be switched on once by a repository admin —
the Actions token is not permitted to create the Pages site itself:

- **GitHub Actions source** — *Settings → Pages → Build and deployment → Source: GitHub Actions*.
  Then re-run the workflow (*Actions → Deploy jwtforge to GitHub Pages → Run workflow*) or push again.
  If the run fails with `Resource not accessible by integration`, also set
  *Settings → Actions → General → Workflow permissions* to **Read and write permissions**.
- **Branch source** — *Settings → Pages → Source: Deploy from a branch*, pick this repository's
  default branch and the `/ (root)` folder. Nothing needs building, so this publishes `index.html`
  as-is; `.nojekyll` is already committed.

The site is then served at `https://<owner>.github.io/jwtforge/`.

Because the application is a single self-contained file, hosting is optional: downloading
`index.html` and opening it locally gives exactly the same result.
