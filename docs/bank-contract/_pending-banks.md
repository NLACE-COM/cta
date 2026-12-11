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

## Santander (`santander`, code 037) — most advanced

**Readable under ADR-004?** Looks yes, pending the first live login. The spike
(2026-10-14/15, upstream) met the evidence gate: `balances` and `transactions`
answered `200` from Node with the seven allowlisted headers only, no cookies,
within the ~10-minute session; no CAPTCHA and no second factor at login were
seen across five attended logins. Akamai Bot Manager and behavioural fraud
scoring run, but did not block a plain visible Playwright Chromium. If they
challenge the driver's browser at login, the driver stops with the bank's words
(ADR-004).

**Already in the repo**
- Contract: `docs/bank-contract/santander.md` (login, session, reads, formats, equality probe).
- ADRs ACCEPTED: `2026-10-14-santander-reads-over-http.md`,
  `2026-10-14-santander-accounts-from-the-login-answer.md`.
- Roadmap row: `santander` driver `login + reads` is 📋 planned.

**Missing**
- The driver itself: `packages/core/src/banks/santander/` (config + pure parsers
  + tests) and `packages/core/src/node/banks/santander-driver.ts` (Playwright
  glue), plus one line in `node.ts` `defaultDrivers`/exports and a Roadmap tick.
- One wire fact still unobserved: the `accountId` concatenation
  (`OFICINACONTRATO` + `NUMEROCONTRATO`) compared on the wire. The driver's first
  live login confirms it; a mismatch fails that login naming the step (per the
  accounts ADR). Also unobserved: how far back `transactions` pages, and
  credit-card (`TCR`) reads — out of scope (`tarjetas` → `NotYetSupported`).

**Because the ADRs are accepted and the contract records the evidence, the
driver can be written now with tests over synthetic fakes, then live-verified in
one attended login.** The public read headers live in a plain, unauthenticated
file (`/UI.Web.HB/Private_new/Saldos/assets/web/properties.js`), so the
properties parser can be pinned to the real file shape with public GETs (no
login, no cookies) — the same way the contract was recorded — if Cristian
approves fetching the public bundles ahead of the login.

**Spike = live verification (one attended login, ~10 min of reads)**
What Cristian sees and does:
1. A normal browser window opens on `mibanco.santander.cl`. He logs in with his
   RUT and clave (and a second factor only if the bank asks — none was seen).
2. On landing, `cta` captures the token from the page's own `oauth2/token`
   answer and closes the window. No clicks after his typing.
3. Within ~10 minutes, `cta cuentas/saldo/movimientos --banco santander` must
   answer. The probe records: the `accountId` built vs. the wire value, that
   `balances`/`transactions` answer `200` with config-built headers, and the
   movement amount format. No real figures leave the machine.
Driver scope: `cuentas`, `saldo`, `movimientos` (with `--desde`/`--hasta`);
`tarjetas` → `NotYetSupported`.

---

## Itaú (`itau`, code 039) — not started

**Readable under ADR-004?** Unknown. Needs the first attended spike. Nothing is
observed yet; no assumptions.

**Already in the repo:** nothing.

**Missing:** the contract (`docs/bank-contract/itau.md`), an ADR if the read
path differs from BCI/Santander (e.g. a different session model or a required
second factor at login), and the driver with fake tests.

**Spike plan (attended, observe only — no driver yet)**
Pre-login, public pages only (no cookies, plain GETs), to map the ground:
- Record the personas login entry (Itaú Chile personas banking), the login app's
  stack (SPA vs server-rendered), and any bot-management / CAPTCHA / fingerprint
  scripts on the login host. If a CAPTCHA or bot wall blocks a plain visible
  browser, the spike stops and the bank's words are recorded: result "no
  readable under ADR-004".
Attended login (Cristian at the keyboard):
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

**Readable under ADR-004?** Unknown. Needs the first attended spike. Nothing is
observed yet. (Slug to confirm at spike time: `bancochile` proposed; its code is
001, with `001` as an alias per the bank-code convention.)

**Already in the repo:** nothing.

**Missing:** the contract (`docs/bank-contract/bancochile.md`), an ADR if the
read path is new, and the driver with fake tests.

**Spike plan (attended, observe only — no driver yet)**
Same shape as Itaú:
Pre-login, public pages only: record the personas login entry (portal.bancochile),
the login app's stack, and any bot-management / CAPTCHA / fingerprint scripts.
Banco de Chile is known for a stricter login (it may require a second factor
on login itself); if it does, that is recorded and the driver reflects it. Stop
and record verbatim if a plain visible browser is challenged.
Attended login (Cristian at the keyboard):
1. Open the personas login in a visible browser; he types everything. Record the
   second-factor requirement at login and its kind.
2. Watch the network after landing (metadata + shapes only): what authorizes
   reads, the accounts source (RUT-free or not), balances and movements calls
   (hosts, shapes, date range, paging, formats), and session lifetime.
3. Decide `http` vs `headed` by the ADR-015 evidence gate.

---

## Drafts for upstream contribution — DO NOT open without Cristian's OK

Per the task, nothing is opened on `albertomarturelo/cta` (issues, PRs,
comments) without Cristian's explicit approval, which he requests himself. These
English drafts are ready for when he says go. Until then they live here and in
the fork's PR bodies only.

### Draft PR to upstream — Santander driver (after it ships in the fork)
> **Title:** feat: add the Santander driver (cuentas, saldo, movimientos)
>
> **Body:** Implements the `santander` driver (readMode `http`) behind the two
> accepted ADRs (`santander-reads-over-http`,
> `santander-accounts-from-the-login-answer`) and the recorded contract. Login
> ends on the `oauth2/token` answer; the grant and a four-field-per-product
> subset come from it (identity dropped unparsed); read headers come from the
> app's plain public config; `cuentas`/`saldo`/`movimientos` read `balances` and
> `transactions` within the ~10-minute session; `tarjetas` → `NotYetSupported`.
> Tests run on synthetic bundles and fakes; live-verified once against a real
> account. No bank client IDs in the repo.

### Draft issue to upstream — Itaú / Banco de Chile spikes
> **Title:** Spike: is <bank> readable under ADR-004? (login + reads)
>
> **Body:** Observe, on a live personas account, whether <bank> can be read
> without evading any control: login flow and second factor, what authorizes
> reads (bearer vs cookies), a RUT-free accounts source, balances/movements
> shapes and date range, session lifetime, and whether a read answers `200` from
> Node with the page's own headers (ADR-015 gate). Outcome: a contract doc, or
> "not readable under ADR-004" with the bank's words.

(Open only with Cristian's OK. Bodies are generic — no account details, no
personal facts, no bank client IDs; ADR-009, GH-43.)
