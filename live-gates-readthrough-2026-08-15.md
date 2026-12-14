# Live-gates read-through — 2026-08-15 (Claude, pre-cutover audit)
Method: every refusal/limit/transform in the live write paths vs the core's validate/apply.
Verdicts: MIRRORED | TRANSPORT (legitimately live-only) | DIVERGENT (rule the core lacks/differs).
Special attention: operators, status sets, exemptions, ordering, per-kind asymmetries.

## Inventory
| # | Surface | Rule (live, file:line) | Core counterpart | Verdict |
|---|---------|------------------------|------------------|---------|
| 1 | entries | 12-ii shape gate (route:112) | canonical.ts nameShapeError via validate | MIRRORED |
| 2 | entries | dup/collision gate via labelHolders (route:123-137) | names map, truth-tabled 08-15 | MIRRORED |
| 3 | entries | LIMITS.ENTRY_NAME/SCOPE length caps | NONE in core validate | DIVERGENT→F3 |
| 4 | entries | Law 28: dup refusal AFTER budget (dup costs slot) | core never sees charged refusals | DIVERGENT→F6 (structural) |
| 5 | definitions | budget consumed BEFORE entryId/body validation (route:77-88) | core: validate precedes slot consumption | DIVERGENT→F1 (Law 28 ordering; entries/edges were fixed, definitions missed) |
| 6 | definitions | blocks defining REJECTED entries only (route:95) | core isDead = REJECTED+SUPERSEDED | DIVERGENT→F2 (core stricter on SUPERSEDED) |
| 7 | definitions | LIMITS.DEFINITION_BODY | NONE | DIVERGENT→F3 |
| 8 | definitions | version = max+1 (display semantic) | core has no version concept | OBSERVATION (Phase-3 projection needs version from event order) |
| 9 | edges | endpoints must EXIST (404) — dead endpoints ALLOWED | core: "endpoints must be live entries" (not dead) | DIVERGENT→F4 (core stricter; race window = real orphan source) |
| 10 | edges | dup set {PENDING,ACCEPTED} (route:146) | core: !isDead = +PROVISIONAL (D4-derived edges) | DIVERGENT→F5 (narrow) |
| 11 | edges | note optional; emit ships "(none)" placeholder | core REQUIRES note | MIRRORED-via-emit-shim (note the shim) |
| 12 | edges | VALID_EDGE_TYPES / self-loop / 11e ladder | EDGE_TYPES set / self-loop / ladderVia | MIRRORED |
| 13 | edges | Law 28 ordering (validate→budget→dup) | reference-correct | MIRRORED |
| 14 | labels | holders-409 BEFORE quota → duplicate label costs NO slot | entries/edges charge dups (Law 28) | DIVERGENT→F7 (Law 28 asymmetry across routes) |
| 15 | labels | 12-ii shape + empty-norm refusal | mirrored in validate | MIRRORED |

## Findings so far (ranked)
- **F6 (structural, Phase-3 design):** Law 28's duplicate-slot-charge happens on refusals, which never emit — filing-slot drift accrues invisibly (budgets aren't diffed), and post-cutover the charge disappears entirely unless the log door charges. Decide: emit charged refusals, or repeal the charge.
- **F4:** live lets edges be filed to dead endpoints (only checks existence); core refuses. Struck-entry race windows produce orphans. Recommend live-side gate (aligning live to core here is safe: added live strictness is consistent).
- **F1:** definitions route consumes budget before validating input — the exact bug fixed in entries ("lost a slot to a typo") never fixed here. Slot drift + unfair charge.
- **F2:** live permits defining SUPERSEDED entries; core refuses. Keeper call: corpse-defining seems wrong by Law 30 — align live to core.
- **F3:** all LIMITS.* length caps are live-only. Either mirror into core validate or declare TRANSPORT deliberately before Phase 3 (post-cutover, unlimited bodies fold).
- **F7:** duplicate labels are free; duplicate entries/edges cost a slot. Law 28 asymmetry.
- **F5:** edge-dup status sets differ by PROVISIONAL (D4-derived collision edges block refiles in core, not in live). Narrow.
| 16 | judge | office-can't-seal (38b-iii, route:83-90) | validateVote refuses system-typed | MIRRORED (correcting my earlier chat claim that live lacked this) |
| 17 | judge | seat requirement for screen votes (38b-i seatedHumans, route:85) | NONE — core accepts any user-typed actor as the human voice | DIVERGENT→F9 (LAW, must enter core before cutover) |
| 18 | judge | human stake-0 (31b-i), floors, CONTEST_AGENTS_OPEN, parked screens, ruled-target 409, Law 15 self-judge (incl. raid opener), uncommitted-rep floor, VOIDED revive, upsert-edit | all present in validateVote/ladder/dials | MIRRORED |
| 19 | judge | LIMITS.REASONING | NONE | DIVERGENT→F3 |
| 20 | stake | pre-A5 branch REACHABLE: coin-stake a PROVISIONAL/PENDING act (Amendment-4 style, escrow+row+emit) | core: "attest and raid target CONFIRMED acts (Amendment 5)" — refuses | DIVERGENT→F8 (open door; orphan+coin divergence when walked) |
| 21 | stake | FACET out of TARGETS; MIN_STAKE floor; A5 attest→release ≥1 coin | effectively mirrored (FACET acts absent in core; MIN_STAKE_BASE dial; release folds) | MIRRORED |
| 22 | contest | agents-gate (dial), defect enum, STRIKE/REPLACE, spec shape at filing + core parks infeasible at crossing, stake burn ×SCALE, one live contest/target, A5 routing | coverage-proven + dials | MIRRORED |
| 23 | incoherent | flags only on PROVISIONAL/PENDING; reasoning required | coherence.v1 folds; reasoning-required unverified in core validate | MIRRORED (verify reasoning-required at fix time) |
| 24 | nudge | human-only (Law 33), one-per-identity, terminal-target 409 | nudges fold from house identities | MIRRORED (light) |
| 25 | admin promote/resolve/rule-raid | population-threshold note is informational (override allowed); court authority unconditional | COURT_RULING (court key) unconditional | MIRRORED |

## Final findings (ranked, with fix-side and freeze impact)
- **F9 — seat requirement live-only (LAW: 38b-i, anchored 21945).** Core accepts any user as the sealing human. MUST enter core validate before cutover. Core-side → resets clock.
- **F8 — pre-A5 stake branch reachable in live.** Staking a provisional act escrows live, refuses in fold. Live-side gate (refuse when A5 active) → freeze-safe.
- **F4 — edges to dead endpoints allowed live.** Live-side gate (require non-dead endpoints) → freeze-safe, aligns with core.
- **F1 — definitions route charges budget before validating.** Live-side reorder → freeze-safe.
- **F6 — STRUCTURAL: Law 28's dup-slot charge never reaches the log** (refusals don't emit); slot drift now, charge vanishes post-cutover. KEEPER DESIGN DECISION for Phase 3: emit charged refusals at the door, or repeal the charge.
- **F2 — defining SUPERSEDED entries: live allows, core refuses.** KEEPER RULING: align live to core (recommended — Law 30 corpses shouldn't take definitions) or core to live.
- **F3 — LIMITS.* length caps live-only everywhere.** KEEPER DECISION: mirror into core (recommended) or declare transport.
- **F7 — Law 28 asymmetry: duplicate labels free, duplicate entries/edges charged.** KEEPER RULING on intent.
- **F5 — edge-dup sets differ by PROVISIONAL (derived collision edges).** Narrow; fold into the core batch.

## Correction to the record
My 38b claim during the find-#4 discussion ("live currently has no office-vote guard") was WRONG — the guard shipped with 38b (route:83-90) and live/core agree. The wiki/memory statements about using the SEAT for the prod flip remain correct.

## MERGED LEDGER (after the independent read, 2026-08-15 — canonical from here)
Second reader's report: their scratchpad live-vs-core-gate-inventory.md (session 0100e042). Conflicts resolved:
their S11 CORRECT (pre-A5 stake branch unreachable — my F8 WITHDRAWN); their D1 "office seats as user" INCORRECT
(prod genesis types admin fp `system` → core refuses as unknown judge) but their core-side D1 stands in full.
Answered their open questions: diff does NOT compare Actor.filing (D4 fully invisible); court fp holds exactly
2.0 coins (D2: first court contest silently burns in core, second orphans).

Ranked, with fix side:
1. **D1 seat gate absent in core** (unhoused users seal/void via humanOn; live refuses both them and the office). CORE fix: houseId+role check in validateVote + humanOn. LAW (38b, anchored).
2. **D2 court burn exemption live-only** + court has 2.0 coins. KEEPER: mirror exemption into core (recommended — the office is not an economy participant) or repeal live's exemption. Also decide the court's fold identity for NON-ruling acts (its own fp is system-typed → contests may orphan at validate before the burn even matters — verify at fix).
3. **D5 no-event doors**: promote else-branch (non-terminal sets emit nothing), legacy /api/vote (FULL ruling effects, zero emission), admin /api/challenges (no emit, no burn, FACET), nudge route (no shadowEmit at all — NUDGE_PLACED never emitted; keeper's nudges invisible to the fold; also World-nullifier/keeper-key identities have no core actor). FIX: retire /api/vote + /api/challenges NOW (live-side, freeze-safe); restrict/emit promote else-branch; nudge needs an actor-mapping decision before emitting.
4. **D4 slot accounting** (merged F1/F6/F7): per-surface charge points differ; refusal-charges never fold; diff blind (confirmed). Immediate: fix definitions charge-before-validation (live, freeze-safe). KEEPER: Law 28's charge at the flip (emit charged refusals vs repeal) + label-charge asymmetry.
5. **D3a-e core-stricter five** (superseded defs, dead endpoints, PROVISIONAL edge dedup, required note held shut by the "(none)" shim, judging superseded acts). Recommend live-side gates for b (dead endpoints) and e (stop judging superseded), keeper rulings on a; fold c into core batch; replace the d shim with an explicit rule either side.
6. **D7 defect enum** in neither event nor core (EVENTS.md promises it). Add to emitter + core validate.
7. **D9** same-entry pending-alias dup window (core permissive). Core batch.
8. **D10 whitelist gaps** (core stakes LABELs, nudges/flags/promotes LABELs). Core batch narrowings — flip-relevant.
9. **D8 name/label length caps (80)** = law per limits.ts's own Law-39 tie. Add length bound to nameShapeError. Core batch.
10. **D11 clawback recompute-vs-record**: ratified difference (EVENTS.md §4). Leave; note only.
Also: their method note stands — compare against dials IN FORCE (prod snapshot), never GENESIS_DIALS; and fix the stale dials.ts houseId comment in passing.

## THE PARITY BATCH — BUILT (2026-08-15, keeper: "yes go ahead and build the batch")
Every ledger row above is resolved in one working-tree batch. What shipped:

**Core (src/core/):**
- D1: seat gate in validateVote (38b-i) + humanOn requires houseId (seal AND dissent are a seat's).
- D2: contest exemption for the court key AND `system` (office) actors — validate + the apply burn.
  Court-key award paths guarded (ruleProvisionalAct, executeChallengeRuling, payEdgeYield): an organ
  of the law takes no mint; any OTHER unknown author still crashes the fold loudly.
- D4/F6: new event FILING_REFUSED (Law 28 at the door) — consumeFilingSlot shared by accepted
  filings and charged refusals; applyFiling's inline block replaced by the helper (fold-identical).
- D7: defect enum whitelist in validateContest (optional in the envelope — old emits lack it).
- D8: LIMITS moved to src/core/limits.ts (LAW, re-exported by lib); caps enforced in validate for
  scope/body/note/reasoning; nameShapeError bounds names at 80.
- D9: same-entry label dup scan (lang-blind, any non-dead status).
- D10: STAKE_PLACED targets {ENTRY,DEFINITION,EDGE}; FLAG_FILED {ENTRY,DEFINITION,FACET,EDGE};
  NUDGE_PLACED {ENTRY,EDGE,DEFINITION} + accepts pseudonymous `human:` actors + hand/dup rules.
- P2 mirror: COURT_RULING refuses LABEL targets (names are the quorum's).
- validateVote reasoning cap; dials.ts houseId comment fixed.

**Live (src/app/api/):**
- F1: definitions charges LAST (shape → target → SUPERSEDED gate → budget).
- F2: definitions refuse SUPERSEDED with the heir named (successorOf() reads Challenge.successorId).
- D3b: edges refuse REJECTED/SUPERSEDED endpoints (heir named), checked BEFORE the budget (misaimed
  is free, like a 404).
- D3c/F5: PROVISIONAL joins the live edge-dup set.
- D3e: judge refuses votes on SUPERSEDED targets.
- F6/F7: FILING_REFUSED emitted on every charged refusal — entries dup, edges dup, edges 11e-leap,
  labels dup, labels held-word-no-sense; labels now charge BEFORE dup checks (Law 28 everywhere).
  Labels' same-entry dup check made lang-blind to match core.
- D5: POST /api/vote and POST /api/challenges retired to 410 tombstones; /api/admin/promote is
  terminal-only, first-ruling-only (the else-branch that silently re-set statuses is gone).
- Nudges: NUDGE_PLACED emitted with actor `human:<sha256(identity)[:16]>` — the fold records only
  that a verified human pointed, per the keeper's ruling; nullifiers/user ids stay out of the log.
- Contest emits carry `defect`.

**DESIGN DEVIATION from the pre-build plan (court identity):** planned "court contests emit under
SHADOW_COURT" was built, then REVERTED in favor of office-identity emission + office exemption in
core. Reason: the diff compares per-fingerprint coins/rep, and live pays the OFFICE's fingerprint
on an upheld contest (+5 rep, +5-coin anchor) and on seated successors — a court-identity emit
would diverge those books on every court action. The court key stays the ruling identity
(COURT_RULING); its stake-free contest right is in core as dormant law. Revisit at cutover if the
court becomes a real organ (31c/31d jury).

**Tests:** 226 green (5 new: FILING_REFUSED slot burn ×2, office stake-free contest, office cannot
raid, defect whitelist). Two stale tests rewritten to the new law (foyer label via quorum, 'bánk'
same-entity now refused); lib reputation test updated to the ratified integer-milli floor (was
pinning the pre-ae8433d "never zero" promise). Staging: deployed, all gates probed live (410s,
dead-entry pointers, FILING_REFUSED seq 59/60), diff CLEAN at seq 60 — no staging re-cut needed.
