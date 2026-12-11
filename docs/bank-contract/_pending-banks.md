# Pending banks — readability, gaps and spike plans

Planning note for the drivers not yet shipped: **Santander** (037), **Itaú**
(039) and **Banco de Chile** (001). It records, per bank, whether it looks
readable under ADR-004, what is already in the repo, what is missing, and the
exact steps of the **attended spike** an account holder runs. It is not a wire
contract: observed truth lives in each `docs/bank-contract/<slug>.md` once a
spike produces it. No personal data, no account details, no names (ADR-009,
contract README).

The method is the project's own: observe first-hand on a live account, cite
every value (`// observed at <URL> on <YYYY-MM-DD>`), write the contract, write
an ADR for any new decision, then the driver with tests over synthetic fakes
(ADR-004, CONVENTIONS). Every bank-scoped read stays read-only (ADR-008); a
login opens the bank's real page in a visible browser and the holder types the
RUT, clave and any second factor — `cta` never sees them (ADR-006). One login
attempt, never retried; if the bank challenges or blocks, stop and record its
words verbatim (ADR-004).

A spike never runs unattended: the account holder is at the keyboard for the
login, and the probe records request **metadata and JSON shapes only**, redacted
at the source and scanned with `scripts/pii-scan.pl` before anyone reads it
(CONVENTIONS "Security, secrets & PII"). Captures live in a temp directory
outside the repo and are deleted afterwards.

---

## Santander (`santander`, code 037) — blocked by the bank (2026-12-11)

**Readable under ADR-004?** **No, as observed on 2026-12-11.** The driver was
written (code + fake tests) and taken to two attended logins in cta's visible
Playwright Chromium; the bank refused the sign-in, showing its own message:
«Ocurrió un error al ingresar a tu banco en línea. Por favor, inténtalo
nuevamente. Si el error persiste, vuelve más tarde.» The same person's ordinary
browser signs in, so this is the bank declining the automated browser. No grant
was obtained; the driver was never live-verified. Reading it would need evading
the control (ADR-004 forbids it), so the outcome is "not readable today", not a
workaround. Details and the verbatim message in `docs/bank-contract/santander.md`
("Login refused in an automated browser").

Earlier context (upstream spike 2026-10-14/15): `balances`/`transactions`
answered `200` from Node with the seven allowlisted headers within the ~10-minute
session, and a plain visible Playwright Chromium was not blocked then. The
2026-12-11 refusal is a change from that; the bank's own words ("vuelve más
tarde") leave open whether it is permanent.

**Already in the repo**
- Contract: `docs/bank-contract/santander.md` (login, session, reads, formats, equality probe).
- ADRs ACCEPTED: `2026-10-14-santander-reads-over-http.md`,
  `2026-10-14-santander-accounts-from-the-login-answer.md`.
- Roadmap row: `santander` driver `login + reads` is 📋 planned.

**Written, then blocked**
- The driver exists: `packages/core/src/banks/santander/` (config + pure parsers
  + tests) and `packages/core/src/node/banks/santander-driver.ts` (Playwright
  glue), plus the `node.ts` line. Fake tests only; `readMode: 'http'`; scope
  `cuentas`/`saldo`/`movimientos`, `tarjetas` → `NotYetSupported`.
- It was never live-verified: the two attended logins (above) were refused by the
  bank, so no grant was ever obtained and no read ran against a live session.
- Still unobserved, now behind the block: the `accountId` concatenation
  (`OFICINACONTRATO` + `NUMEROCONTRATO`) on the wire; where `x-client-code` and
  `x-organization-code` come from (ADR `santander-read-headers-source`, Proposed);
  how far back `transactions` pages; credit-card (`TCR`) reads.

**Pre-flight public observation (2026-12-11, public GETs, no session):** the read
config file `/UI.Web.HB/Private_new/Saldos/assets/web/properties.js` is public
and parses; it mixes single/double-quoted values and carries `//` comments, which
the parser now handles. This is the only part confirmed against reality; the live
read path remains unexercised because of the block.

---

## Itaú (`itau`, code 039) — not started

**Readable under ADR-004?** Unknown. Needs the first attended spike. The public
spike (below) shows the public site sits behind an Imperva/Incapsula edge that
hard-blocks a plain non-browser client; nothing about the login app or its reads
is observed yet.

**Already in the repo:** nothing.

**Missing:** the contract (`docs/bank-contract/itau.md`), an ADR if the read
path differs from BCI/Santander (e.g. a different session model or a required
second factor at login), and the driver with fake tests.

**Public spike (done 2026-12-11, public GETs, honest client, no session, no
cookies)**
- `https://www.itau.cl` and `https://www.itau.cl/personas` both answer
  **`403 Forbidden`** to a plain non-browser client, served from an
  **Imperva/Incapsula** edge (`X-Iinfo` header, `visid_incap_*` /
  `incap_ses_*` cookies on `.itau.cl`). No login app, bundle or endpoint is
  reachable this way.
- cta does not spoof a browser user-agent or defeat the edge (ADR-004), so the
  login host, the app's stack (SPA vs server-rendered) and any
  CAPTCHA/fingerprint scripts can only be mapped inside the **attended visible
  browser**, where the person's real Chromium passes the edge as itself.

**Spike plan (attended, observe only — no driver yet)**
Pre-login, inside the visible browser (the public GETs above are already done):
- Record the personas login entry, the login app's stack (SPA vs
  server-rendered), and any bot-management / CAPTCHA / fingerprint scripts on the
  login host. If a CAPTCHA or bot wall blocks the visible browser, the spike
  stops and the bank's words are recorded: result "no readable under ADR-004".
Attended login (account holder at the keyboard):
1. Open Itaú personas login in a visible browser; he types RUT + clave and any
   second factor. Record whether a second factor is required at login and of
   which kind.
2. Watch the network after landing (metadata + JSON field names/types only):
   - What authorizes the reads — a bearer/JWT (which host, which `exp`
     lifetime), or session cookies on rendered pages?
   - The accounts source (a list endpoint, or products embedded in a login
     answer as Santander does), with NO RUT in any request `cta` would build
     (ADR-012). If the only account source needs the RUT, that constrains the
     driver.
   - The balances and movements calls: hosts, request shape, whether movements
     take a date range, paging, and the amount/date/sign formats.
   - Session lifetime and how an expired session shows up.
3. Decide readMode: `http` only if a read answers `200` from Node with the
   page's own headers and no cookies (ADR-015 evidence gate); otherwise `headed`
   (ADR-012).

---

## Banco de Chile (`bancochile`, code 001) — not started

**Readable under ADR-004?** Unknown. Needs the first attended spike. The public
spike (below) shows an Imperva/Incapsula edge and hCaptcha on the public surface;
nothing about the login app or its reads is observed yet. (Slug to confirm at
spike time: `bancochile` proposed; its code is 001, with `001` as an alias per
the bank-code convention.)

**Already in the repo:** nothing.

**Missing:** the contract (`docs/bank-contract/bancochile.md`), an ADR if the
read path is new, and the driver with fake tests.

**Public spike (done 2026-12-11, public GETs, honest client, no session, no
cookies)**
- `https://www.bancochile.cl` → `301` to `sitiospublicos.bancochile.cl/personas`,
  then a `307` served from an **Imperva/Incapsula** edge (`X-Iinfo`,
  `visid_incap_*` / `incap_ses_*` cookies on `.bancochile.cl`). The login portal
  `https://portales.bancochile.cl` sits behind the same edge.
- The public homepage's own **Content-Security-Policy** (returned in the response
  headers, so disclosed by the bank) names the host topology the login and reads
  likely use: `portales.bancochile.cl`, `gw.api.bancochile.cl`,
  `sitiospublico.api.bancochile.cl`, `metrics.bancochile.cl`, plus
  `cuentacorrienteonline.bancochile.cl`. It also loads **hCaptcha**
  (`js.hcaptcha.com`, `newassets.hcaptcha.com`) and Dynatrace/New Relic RUM —
  i.e. bot/fraud instrumentation on the public surface.
- cta does not spoof a browser or solve a CAPTCHA (ADR-004). The login app's
  stack, whether hCaptcha gates the login itself, and the read endpoints are
  mapped inside the **attended visible browser** only. If hCaptcha or the edge
  challenges the visible browser at login, the spike stops with the bank's words:
  result "no readable under ADR-004".

**Spike plan (attended, observe only — no driver yet)**
Pre-login, inside the visible browser (the public GETs above are already done);
note Banco de Chile may require a second factor on login itself — record it if so.
Attended login (account holder at the keyboard):
1. Open the personas login in a visible browser; he types everything. Record the
   second-factor requirement at login and its kind.
2. Watch the network after landing (metadata + shapes only): what authorizes
   reads, the accounts source (RUT-free or not), balances and movements calls
   (hosts, shapes, date range, paging, formats), and session lifetime.
3. Decide `http` vs `headed` by the ADR-015 evidence gate.

---

## Upstream contribution (authorized 2026-12-11)

Contributing this work to `albertomarturelo/cta` was authorized on 2026-12-11.
PRs are opened from this fork (`NLACE-COM/cta`), small and separate, following
the upstream `CONTRIBUTING.md` and the project's language and conventions; no
merges, no review requests to particular people. Every piece is scanned with
`scripts/pii-scan.sh` first: no account data, no personal facts, no identity of
whose account was observed, no bank client IDs (ADR-009). Bodies describe shapes
and observations, not people.

The contributions:
1. The Santander read-config parser fix (quotes + comments), with its test.
2. The Santander contract update: the 2026-12-11 attended logins in a visible
   Playwright Chromium, the bank's verbatim refusal, and the capture fix; the
   conclusion that it is not readable under ADR-004 today.
3. The Itaú and Banco de Chile public findings (Imperva edge, CSP, hCaptcha) as
   pending-contract notes.
4. The Santander driver as a **draft** PR — clearly never live-verified and
   blocked by the bank — plus the Proposed ADR `santander-read-headers-source`.
