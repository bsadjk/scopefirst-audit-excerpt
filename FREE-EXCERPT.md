# Free Excerpt — The Eligibility Gate + EV Formula Card

*From the Authorized Bug Bounty Audit Skills Pack (12 skills). Methods and
templates for authorized targets only. No tools, no target lists, no earnings
promises.*

## The headline is lying to you

A program advertising "up to $50,000" tells you almost nothing. That number
usually belongs to a tier, an asset, or a finding class you may never reach —
and it says nothing about whether you may test, may submit, or can be paid.
Before any deep work, run two cheap checks: the eligibility gate, then
conservative EV scoring.

## Part 1 — Eligibility first, EV second

Record an official link and the date you verified it for every answer.
"Not stated" means unverified, not "allowed". Ask, in order:

1. **Scope** — Is the exact asset (host, contract, app, repo) named in the
   program's own rules? Marketing pages and aggregator listings are not scope.
2. **Methods** — Are your intended techniques allowed, or on an excluded list?
3. **Status** — Is the program live, not paused, suspended, or invite-only?
4. **Identity gate** — KYC, tax forms, region or age restrictions for payout?
5. **Money gate** — Deposit, stake, submission fee, paid subscription?
6. **Reputation gate** — Rank, points, or account-age thresholds?
7. **Environment** — Sandbox/testnet only, or is production impact allowed?
8. **Timing** — Time-boxed exclusivity or embargo affecting submission?
9. **Submission quirks** — Required alias, request header, or template?
10. **Payout** — Currency, minimums, caps, and who actually pays?
11. **History** — Any public payout history, or purely discretionary?
12. **Safe harbor** — Does the wording cover your good-faith methods?

**Decision:** fail on scope, methods, or status — or any gate you cannot or
will not meet — and you stop before testing, not after finding something.
Unverified identity/money/payout answers cap the opportunity as speculative:
probe lightly, ask through the official channel, do not invest deep time.

Three traps worth memorizing:

- "No identity requirement stated" is not "no KYC for payout".
- A product marketed as no-KYC for users says nothing about researcher payout.
- Silence is not permission. Authorization is explicit, current, asset-specific.

Separate three questions that often have different answers: *May I test?
May I submit? Can I be paid?* Record all three.

## Part 2 — EV formula card

Score the face you can actually test, at the tier that face can reach:

```text
amount input = min(testable-tier up-to, period cap, reachable vault/pool)
EV input     = amount input x discretion discount
```

- **Testable-tier up-to**: top of the tier your reachable finding class could
  plausibly land in, from the official tier table.
- **Period cap**: any per-week/month/report ceiling that binds first.
- **Reachable vault/pool**: funds actually reserved or demonstrably paid from,
  not a marketing total.
- **Discretion discount**: shrink for "sole discretion" wording, no floor, no
  payout history, own-token payment, slow triage. Sole discretion plus zero
  payout history caps the opportunity in the lowest band, whatever the headline.

**If you cannot write all three amount numbers from official sources, do not
assign a mid-or-higher EV.** The headline maximum never enters EV.

### Worked example (fictional)

Program headline: $50,000. Your reachable face is authenticated settings;
realistic tier up-to: $500. Period cap: $1,000. No reserved pool, ad-hoc
payment, sole discretion, no payout history found.

```text
amount input = min(500, 1000, unverified) -> speculative
discount     = heavy (sole discretion + no history)
verdict      = low band: do not open deep work; revisit on payout evidence
```

The $50,000 never entered the math. That is the point.

## What the full pack adds

The complete pack (12 skills, 21 files, Chinese guide + PDF, 4 fillable CSV
sheets) covers the eight-gate check, dedup and deployment verification,
evidence reports with negative controls, blind-test falsification, recon cold
faces, contract audit method, web dual-account testing, English report writing,
triage follow-up, and team QC gates — with two worked examples.

- Gumroad: https://9840304329313.gumroad.com/l/uhjdtj
- Ko-fi: https://ko-fi.com/s/c393042738

Authorized targets only. Always follow the program's current official rules.
