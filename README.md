# XE Network Hunt Notes — Methodology Only

Methodology notes from hunting the XE Network bug bounty (test.network/bounty, standing programme since 16 Nov 2026). This repo contains **methodology and lessons only — no live vulnerability details, no exploit code, no PoC**.

## Programme facts (public, verified 27 Nov 2026)
- Pool: 2% of supply (900,000 XE stated by the programme; the bounty page at one point showed a different figure — noted, not yet explained).
- Rewards: Critical 50,000 / Severe 25,000 / High 10,000 / Medium 2,500 / Minor 650 XE per finding, paid in XE at mainnet.
- Reports via bounty.xe.network. Duplicate goes to the first submitter. A submission cannot be withdrawn — decide before you submit.
- Desk state 27 Nov 2026: 1,405 open, 216 awarded, 244 patched; no new award in ~18 days at that point. Testnet was still `testnet-0006`.

## What I learned
1. **Check duplicates first.** Most of my early tickets closed $0 as duplicate or invalid. The desk is crowded; a finding that feels new often is not.
2. **Review the diff before a version opens.** When a launch date is known (e.g. a new testnet), review the diff against the previous version in advance so the hunt starts from leads, not from zero.
3. **Migration stale-state:** look for old state that is still updated but no longer read after a migration (see `agentic-bug-hunter-methodology`).
4. **Ask what verification is skipped, not just what can be bypassed.** Cheap inputs that pass through a path without verification are DoS / poisoning candidates.
5. **Verify audit assumptions in the other party's code** — an assumption an audit relies on may not hold in the host.
6. **Keep a landing log** for every candidate that passes the gate: full path, what was ruled out, creative turns, block-bypass tricks. See `LANDING-LOG-TEMPLATE.md` in the methodology repo.

## Status tracker
Use `status-tracker.md` to track your own tickets: ID, date, claim, status, outcome. Do not publish other researchers' private ticket contents — a ticket ID you saw in passing is not yours to disclose.

## Ethics
Test only in scope, on the testnet, at the programme's rate limits. No mainnet, no real-user data, no public disclosure of unpatched issues.
