---
name: chainreels-factory
description: "Use for any code change in the Chainreels repos (HyperL2, ZKArch, RGS, HyperL2Verifier, docs): spec, isolate, build, prove, refute, ship. No tiers and no approval gates: green CI merges."
---

# Chainreels software factory

Chainreels is an on-chain gaming platform that will hold real deposits, and nearly all its code
is AI-written. The 2026-11 audit showed the result of shipping that unchecked: withdrawals that
debit and cannot release, tables paying 101%, amounts in the wrong unit, features never run end
to end. Code is the cheap part. The product is a small pull request whose claims were run,
attacked by a second agent and tied to a written spec.

The owner removed the approval gates on 2026-12-05 for speed: no tiers, no `SPEC APPROVED`, no
fix-first order, no overlap check, no required review. What is left is what a machine can check.

| Stage | Output | Stop when |
|---|---|---|
| 1 Spec | Testable criteria, units | A criterion cannot be tested |
| 2 Isolate | Own worktree and branch | |
| 3 Build | Slices of at most 200 changed lines | The change cannot be split |
| 4 Prove | Executed evidence per criterion | Anything was not actually run |
| 5 Refute | A fresh agent's verdict | Any criterion is not `HOLDS` |
| 6 Ship | PR, CI green, merge | CI is red |

Every change takes the same path, whatever it touches. A change to docs, comments or tests only
skips stage 5. If a stage cannot finish, stop and say what is missing. Never write "tested" for
something that was only read. Reviews, explanations and investigations need none of this until
they turn into an edit.

## 1 Spec

Written before any code, kept at the top of the PR. Nobody approves a spec: Build starts when it
is written.

```
Review asks:  decisions the author wants a person to look at, one line each, or "none"
Unsure about: where the author thinks this might be wrong
Task:         board item or issue link
Base:         main @ <sha> | stacked on #<n>
Problem:      one or two sentences
Criteria:     numbered, each "given X, when Y, then Z", each naming the test that proves it
Units:        each amount touched, its unit, its maximum
Flags:        flags read or added, default and production value (never secrets)
Cross-repo:   contract touched (leaf, PI layout, wire, ABI, shared constant), other repo's PR
              and SHA, shared vector test
Deploy:       migrations, backfills, writer pause, order relative to other PRs
Not doing:    what is deliberately left alone
Rollback:     flag | revert | migration down | none: redeploy (contracts are non-upgradeable;
              a redeploy resets custody, so attach the custody migration plan)
```

A revised spec replaces the block in the issue body and says what changed and which review
comment each change answers.

## 2 Isolate

`git fetch origin`; then
`git worktree add ../wt/<task>-<id> -b factory/<task>-<id> origin/main`. A stacked task branches
from its parent's branch and says so in Base. One worktree and branch per task and per agent.
Work reaches `main` through a pull request, so CI runs on it. Never touch another task's
worktree, only `--force-with-lease` on your own branch, regenerate lockfiles instead of merging
them.

## 3 Build

- **200 changed lines per PR at most; aim under 100**, excluding generated files and lockfiles,
  which the PR names. Bigger work is a stack of PRs, each shippable alone.
- **Use the existing layout.** HyperL2: `src/api` -> `src/services` -> `src/domain` (pure rules) and
  `src/infrastructure`/`src/repositories`; jobs in `src/jobs`. New layers go in the spec first.
- **Test first** for anything on the invariant checklist. Commit the test that fails today, then
  make it pass; keep the failing output.
- **No dead features.** Any new route, job or contract function is called end to end in the same
  PR. A contract-only slice may use its forge test as the caller, if the contract is not deployed
  until its real caller lands and that slice is linked.
- **Cross-repo changes ship in pairs.** Both PRs reference each other and share one pinned test
  vector or constant checked in both repos; never a hand-copied fixture.
- **Plain text.** Commits, PR text and comments: short active sentences, no filler, no emoji.

## 4 Prove

Run it and paste real output. A claim without executed evidence is deleted, not softened.

| Repo | Checks |
|---|---|
| HyperL2 | `pnpm install --frozen-lockfile`, `pnpm lint`, `pnpm build`, `pnpm test` |
| ZKArch Rust | `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` |
| ZKArch contracts | `forge build`, `forge test -vv` in `contracts/` |
| RGS, HyperL2Verifier | the repo's `lint`, `build`, `test` scripts |
| docs | every example run; every claim checked against the code |

ZKArch proving tests that need more RAM than the machine has (batch recursion, BN254 wrap,
Groth16) are `#[ignore]`d and run with `-- --ignored` on a host that fits them. Say which ran.

- **Every change:** check output. **Code changes:** plus a before/after pair for the changed
  behaviour.
- **By what the change touches**, also:
  - *HyperL2 balances, bets, settlement, deposits or withdrawals:* this scenario on `anvil` with
    local MongoDB and Redis and the relevant switches on:
    1. Deposit on the local L1; the credit appears in the stated unit.
    2. Bet; settle a win and a loss; balances and ledger rows are right after each.
    3. Withdraw; it is burned, released and finalized.
    4. Repeat the changed step with the same request key; nothing changes the second time.
    5. Run the changed step from two processes at once; totals still balance.
  - *Contracts:* forge tests that each access-controlled function refuses the wrong caller, replay
    tests on ids, and an invariant test that custody equals liabilities plus releases.
  - *Circuits and verifiers:* a negative test that a forged or out-of-range witness is rejected,
    and the cross-repo vector test.
  - *CI, Dockerfiles, compose, env:* a run log from a same-repo PR branch showing no secret is
    available, and a manual dispatch from a non-main branch refused by its environment.
  - *Docs claims:* each claim mapped to the code line or verifier check that makes it true.

  If a defect blocks the scenario and that defect is this task's own target, the blocked step is
  the failing test: run the steps before it and show it now passes. If another defect blocks it,
  name it and stop. The task is not done.

## 5 Refute

A fresh subagent gets the spec, the diff and the evidence, and nothing else, on a clean checkout
of the PR head, not the author's worktree. It opens every changed file and what it calls; for each
criterion looks for what would make it false (a guard elsewhere, a type bound, another code path
in use, a retry, a second process); recomputes every number; walks the checklist. It answers per
criterion `HOLDS`, `HOLDS WITH CORRECTION` (what to change), `REFUTED` (file and line) or `CANNOT
DETERMINE` (which step).

`HOLDS WITH CORRECTION` and `REFUTED` return the task to Build. After three rounds, or on
`CANNOT DETERMINE`, open the PR as a draft with both agents' notes at the top: NJboy or Tano
decides. Do not raise the cap.
The author never refutes its own work; the refuter never fixes.

## 6 Ship

Rebase on `origin/main` (or the parent branch), rerun checks, push, open the PR. The body is the
spec block unchanged, then **What changed** (three to six sentences), **Evidence**, **Refute
verdict**, **Risks and follow-ups**. Link the board item.

Merge when CI is green and every criterion is `HOLDS`. No approval is needed, from a person or a
code owner, and the author may merge, whether a person or an agent. Never merge on a red or
missing CI run. Give the developer their check-out line for the reporting bot:
`DONE: <outcome> #<pr>` / `NEXT: <first thing>`.

## Invariant checklist

Each names a failure the audit or a review found. Walk the list for every code change; where the
change touches an item, show with a test that it still holds.

1. **Units.** Every amount has a named unit: play balances are cents, withdrawable balances are
   raw L1 base units (wei on the native bridge, 18-decimal WHYPE on HyperEVM). Convert only at a
   boundary, range-check before storing, `bigint` never `number`. Binding limits: bets below
   `MAX_BET_AMOUNT` = 2^30 base units and multipliers below `MAX_PAYOUT_MULTIPLIER_INT` = 2^33
   (both exclusive, ZKArch `settlement_range.rs`); balance-tree leaves and totals are Goldilocks
   elements, so total liabilities stay below P = 2^64 - 2^32 + 1 base units (about 18.45 tokens
   at 18 decimals); at most 4,096 accounts and 4,096 outcomes (tree height 12).
2. **Ledger.** Debit and credit in one transaction; request keys from server-side ids; a retry
   changes nothing; burns and mints have replay guards in backend and contract; every L1 debit
   (release, force exit) is reconciled before the next checkpoint.
3. **Outcome secrecy.** The outcome is the VRF output alone, so nothing derived from it reaches a
   player before their last payout-affecting choice, and no timeout or refund is cheaper than a loss.
4. **Draw integrity.** Alpha is derived server-side from committed round fields, never taken from
   the client; batch composition follows a published deterministic rule over `roundSeq` and is
   fixed before the draw; `pk_vrf` is checked against the registered house key; until ECVRF is
   verified in-circuit, a watcher verifies every batch.
5. **Free play.** Bonus-token rounds reserve at placement, record losses, and never count as
   real-money volume for bonuses, VIP, referrals or points. Third-party games take withdrawable
   stakes only. Sandbox play credit is never withdrawable.
6. **Return to player.** One exact rule everywhere (HyperL2, ZKArch Rust, GameRegistry,
   HyperL2Verifier): a table takes withdrawable stakes only if
   `1000 * sum over outcomes 0..N-1 of multiplier(outcome) < 999 * N * 1e8`. No basis-point
   rounding, no `probability / 2^32` approximation. The cap 999/1000 is one constant per repo,
   pinned across repos by test, never a flag. Each table states its rounding mode (floor or fair
   rounding), and payout checks match that mode. A settlement's `c_table` equals the registered
   `cTable` for its bet type.
7. **Authorization.** Each state-changing route and each read of another player's data has a
   test that the wrong caller is refused. No dev token or test hook outside a test build. Runtime
   secrets cannot change `NODE_ENV`.
8. **Chain events.** Every indexer handler checks the chain id and the emitting contract.
9. **Contracts and keys.** Access control on every external function, replay guards on ids,
   checks-effects-interactions, no key holding several roles, admins are Safes on mainnet.
   No verifier pins a key from a single-party setup.
10. **Switches.** Features that move value default off; turning one on carries its stage 4
    evidence with it on. Guards (caps, limits, breakers) have no switch.
11. **Secrets and CI.** No repository- or org-level secrets: every secret is an environment
    secret, and every environment deploys from `main` only. No secret is referenced on a
    `pull_request` path; secrets reach steps through `env:`, never `${{ }}` inside `run:`.
    `id-token: write` only on deploy jobs, and cloud trust policies pin the environment.
    `main` no longer requires a review (owner's decision, 2026-12-05), so whatever merges to
    `main` deploys wherever a workflow deploys from `main`. Mainnet contract deploys do not run
    from CI unless environments have required reviewers; until then they go through the Safe.
12. **Public claims.** Docs say only what the code and verifier check.

## People

- **Owner, orchestrator and architect:** NJboy (`jenson32123`) and Tano (`tanogedler`). Each
  holds all three roles. Either one alone sets priorities, writes or changes a spec, starts a task
  (`factory:ready`), decides a draft PR, and merges. Neither waits for the other.
- **Agents** (Claude, and ZCode as `zagentsmith`): write specs, build, prove, refute, open pull
  requests and merge them on green CI. They may change `.github/workflows/`, `.zcode/`,
  `.claude/` and `AGENTS.md`. There is no CODEOWNERS file.
- **Agent account:** a machine user with a fine-grained token limited to the listed repos
  (Contents, Pull requests, Issues, Workflows read/write; Metadata read). No Administration,
  never an owner.

Every merge needs passing CI. Nothing else is required.

## Stop and report

When a criterion cannot be tested, the stage 4 evidence cannot run, the refute loop hits three
rounds, CI is red for an outside reason, or a step needs a secret you lack: say what was done,
what was not, and what a person must decide.
