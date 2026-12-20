# sc-audit: fixture:vault

The audit worked as a regression test: it found the planted bug, as the fixture's README predicts. Slither reported nothing, and both the source review and the fuzzer caught the bug.

**About the selector:** `var=fixturevault` has no colon, so it matches none of the forms the skill accepts. The only bundled fixture is `vault`, so I ran it as `fixture:vault`. That mode doesn't fork a repo, write to the dedup ledger, disclose anything or send a notification. If you meant a GitHub repo, re-run with the `owner/repo` form.

## Result: 1 CRITICAL confirmed, fuzz-proven
- **Location:** `src/Vault.sol:39`, `claimBonus(uint256)`
- **Bug:** anyone can add any amount to their own balance without sending ETH, and `totalDeposited` is never updated. They can then call `withdraw()` and take other depositors' ETH.
- **Invariants broken:** INV1 (`sum(balanceOf) <= totalDeposited`), INV3 (no free ETH), and the honest depositor's solvency. Once the vault is drained, honest withdrawals revert.
- **Fix:** delete `claimBonus`, or restrict it to the owner and fund it from a reserve that is added to `totalDeposited`.

## What ran
| Step | Result |
|---|---|
| Slither 0.11.6 | Compiled with forge, 64 detectors, **0 results**. Expected: static analysis doesn't catch this kind of logic bug. |
| Threat model | 4 invariants written down before reviewing the code |
| Source review | 1/1 file, 3/3 entrypoints; 4 candidates, 1 confirmed, 3 refuted |
| Medusa 1.5.1 | **3/3 properties broken** in 56,713 calls (about 9 s); the accounting one breaks after a single call |
| Control run | Same harness against a patched Vault (`claimBonus` does nothing): **3/3 held** over 40,799 calls. The properties fail only because of the bug. |

**Refuted candidates:**
- **Reentrancy in `withdraw`:** the balance is debited before the external call, so a re-entrant call sees the reduced balance.
- **`totalDeposited` underflow:** Solidity 0.8 reverts instead of wrapping around; this only happens as a result of the confirmed bug.
- **ETH force-sent via `SELFDESTRUCT`:** the invariant is `<=`, so extra ETH in the vault does no harm.

**Coverage gap:** the control run overwrote the main campaign's line-coverage file, because both write to the same path. The control's coverage shows every executable Vault line was hit. For the main run, the counterexample traces show all three functions (`deposit`, `withdraw`, `claimBonus`) actually ran.

## Summary
- **Target:** `fixture:vault`. 1/1 contract and 3/3 entrypoints reviewed. Slither, source review and fuzzing all ran.
- **Confirmed:** 1 CRITICAL (`claimBonus` credits balance without a deposit; breaks INV1 and INV3). 3 other candidates refuted.
- **Disclosure:** none; fixtures are never disclosed.
- **Files written:**
  - `memory/reports/fixture-vault-2026-12-20.md` (new)
  - `memory/coverage/fixture-vault-2026-12-20.json` (new)
  - `memory/logs/2026-12-20.md` (appended a `### sc-audit` entry)
  - Scratch files and the fixture copy are in `/tmp/sc-audit` and `.scan/vault`, both outside the tracked tree.
- **Not done (fixture mode):** no ledger row, no notification, no commit.
- **Follow-up:**
  - Dispatch future runs as `var=fixture:vault`.
  - Optionally, have the skill's fuzz step write the control run's coverage file to its own path, so it doesn't overwrite the main campaign's.
