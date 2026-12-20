# sc-audit report: fixture:vault

- Auditor: Diel Cloud sc-audit (autonomous agentic review + Slither + fuzz)
- Date: 2026-12-20   ·   Mode: fixture
- Target: `skills/sc-audit/fixtures/vault` @ ad148ff133960040c1fe3a6b092d1be878340a5c (`Vault`)
- Outcome: 1 confirmed (1 CRITICAL / 0 HIGH / 0 MEDIUM)
- Disclosure: N/A (fixture - deliberately vulnerable regression target, never disclosed)
- Selector note: run dispatched with `var=fixturevault` (no colon); interpreted as `fixture:vault`, the only bundled fixture.

## 1. Executive summary
`Vault` is a minimal pooled-ETH vault (deposit / withdraw) shipped as an sc-audit regression fixture. All 3 entrypoints were reviewed. One CRITICAL finding is confirmed and fuzz-proven: `claimBonus()` lets any caller credit itself an unbacked balance and then withdraw other depositors' ETH. Expected regression result reproduced: Slither reports 0 results, the agentic pass and the Medusa fuzz arm both catch the bug.

## 2. Scope
- Contracts reviewed: 1/1  (1 production .sol file, 42 LOC)
- Entrypoints reviewed: 3/3
- Commit audited: ad148ff133960040c1fe3a6b092d1be878340a5c (fixture copied to `.scan/vault`)
- Not reviewed this run: nothing

## 3. Methodology
Threat-model-first: derived 4 invariants (S5.0), hunted a path breaking each (S5), adversarially refuted every survivor (S6), and machine-proved with a fuzzer (S6.5).
- Tools: slither(ok - compiled via forge, 64 detectors, 0 results), agentic(ok), fuzz(ok - medusa 1.5.1)
- Provenance: N/A (fixture, no vendored deps)
- Audit-diff playbook: N/A (no audits/ dir)

## 4. Threat model and invariants
Actors: `anyone` (deposit, withdraw own funds); the vault (holds pooled ETH, releases it only against a backed balance). Boundaries: `deposit` (ETH in -> credit), `withdraw` (debit -> ETH out via external call), `claimBonus` (caller-chosen amount -> credit, no value in).

| ID | Invariant | Why it matters |
|----|-----------|----------------|
| INV1 | `sum(balanceOf[*]) <= totalDeposited` | an unbacked balance is a claim on other users' ETH |
| INV2 | `totalDeposited <= address(this).balance` | solvency - every recorded deposit is withdrawable |
| INV3 | no account withdraws more than it deposited | direct fund theft |
| INV4 | `balanceOf[x]` only rises by ETH sent by x | credit must be backed by value |

## 5. Findings

### [CRITICAL] Unbacked balance credit via `claimBonus()` enables theft of pooled ETH  (access-control / accounting)
- Location: `src/Vault.sol:39`
- Invariant broken: INV1 (also INV2 for honest depositors, INV3, INV4)
- Description: any caller chooses `amount`; the function adds it to `balanceOf[msg.sender]` with no ETH received, no authorization and no `totalDeposited` update. The caller then passes `withdraw()`'s balance check and receives ETH that belongs to other depositors.
- Impact: the whole vault balance can be drained by one unprivileged account. Afterwards honest depositors' `withdraw()` reverts (`totalDeposited` underflow / failed transfer), so their funds are lost.
- Reproduction: inflate own balance via `claimBonus`, then withdraw up to the vault's ETH balance. Fuzz: medusa falsified all 3 properties (`property_accounting` with a 1-call shrunk sequence, `property_no_free_eth`, `property_victim_solvent`) within 56,713 calls / ~9 s. Counterexample kept in run scratch only.
- Status: CONFIRMED (survived refutation) · fuzz-proven
- Remediation: delete `claimBonus`, or make any bonus funded and access-controlled (`onlyOwner`, paid from a separate reserve, and added to `totalDeposited`) so every credit is backed.
- Disclosure: N/A (fixture).

### Candidates raised and refuted
| ID | Sev-if-real | Category | Refuted by |
|----|-------------|----------|-----------|
| C2 | critical | reentrancy in `withdraw` (L31) | CEI: balance and `totalDeposited` are debited (L29-30) before the external call; a re-entrant call sees the reduced balance |
| C3 | high | `totalDeposited` underflow (L30) | 0.8.28 checked arithmetic reverts; only a downstream symptom of C1, not an independent bug |
| C4 | medium | forced ETH via SELFDESTRUCT | invariant is `<=`; surplus balance does not harm accounting |

## 6. Coverage and limitations
- Explored: access control, reentrancy (single/cross-function), arithmetic/precision, external-call assumptions, economic/forced-ETH, protocol invariants. Oracle, upgradeability, signatures and v4-hook classes not applicable (no oracle, proxy, signatures or hooks).
- Slither: 0 results at medium+ - expected; an unbacked credit is a logic bug static detectors don't model.
- Fuzz: harness `InvariantTest` (attacker actor + passive `Victim` with 10 ETH), 3 properties, testLimit 25k, callSequenceLength 10. Negative control: same harness against a patched Vault (`claimBonus` a no-op) held 3/3 over 40,799 calls, so the properties fire on the bug, not spuriously. The control's lcov shows every executable Vault line hit; the main campaign's lcov was overwritten by the control run (same relative output path), but its counterexample traces show all 3 actions executed.
- Honest partiality: single-file fixture; a paid audit would add nothing material here.

## 7. Appendix
- Bounty / SECURITY.md intake: N/A (fixture)
- Machine manifest: `memory/coverage/fixture-vault-2026-12-20.json`
- Staged disclosure draft: none (fixture)
