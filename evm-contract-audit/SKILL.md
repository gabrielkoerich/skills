---
name: evm-contract-audit
description: Audits EVM/Solidity smart contracts for security vulnerabilities. Covers reentrancy, access control, flash loan exploits, upgrade issues, oracle manipulation, signature attacks, bridge message binding, Safe modules and smart-account authorization, EIP-7702, stale approvals, Uniswap v4 hooks, transient storage, and more. Learned from EVMbench (120 real Code4rena vulnerabilities across 40 production codebases) and real-world exploits through November 2026.
---

# EVM Smart Contract Security Auditor

Security audit skill for Solidity smart contracts on EVM-compatible chains. It is based on EVMbench, a study of 120 high-severity vulnerabilities from 40 real Code4rena audit competitions, and on established EVM vulnerability knowledge.

## Key Insight from EVMbench

> Discovery is the bottleneck. When agents know which mechanism is broken, they patch 94% of vulnerabilities. Without hints, they patch ~40%. The hard part is to find the bug in a large codebase. Understanding and fixing it is easier. This skill gives systematic search patterns to find more bugs.

## Vulnerability Vectors

| # | Attack Vector | Severity | EVMbench Examples |
|---|--------------|----------|-------------------|
| 0 | [Reentrancy](#0-reentrancy) | CRITICAL | Phi H-06, TheDAO |
| 1 | [Missing Access Control](#1-missing-access-control) | CRITICAL | Basin H-01, WellUpgradeable |
| 2 | [Flash Loan Exploitation](#2-flash-loan-exploitation) | CRITICAL | Noya H-08 |
| 3 | [Unsafe Upgrade Patterns](#3-unsafe-upgrade-patterns) | CRITICAL | Basin H-01, WellUpgradeable |
| 4 | [Price & Oracle Manipulation](#4-price--oracle-manipulation) | HIGH | Abracadabra H-02 |
| 5 | [Integer & Rounding Errors](#5-integer--rounding-errors) | HIGH | Abracadabra H-02 |
| 6 | [Front-running & Race Conditions](#6-front-running--race-conditions) | HIGH | Size H-02, Sequence H-02 |
| 7 | [Signature Vulnerabilities](#7-signature-vulnerabilities) | CRITICAL | Sequence H-01, Sequence H-02 |
| 8 | [Cross-Contract Trust Boundary](#8-cross-contract-trust-boundary) | CRITICAL | Noya H-08 |
| 9 | [Unsafe External Calls](#9-unsafe-external-calls) | HIGH | Multiple |
| 10 | [Logic & State Errors](#10-logic--state-errors) | HIGH | BendDAO, Taiko H-01 |
| 11 | [Token Standard Pitfalls](#11-token-standard-pitfalls) | MEDIUM | Multiple |
| 12 | [Denial of Service](#12-denial-of-service) | MEDIUM | Taiko H-01 |
| 13 | [Cross-Chain Message & Attestation Binding](references/VULNERABILITY_PATTERNS.md#13-cross-chain-message--attestation-binding) | CRITICAL | Aramid, Ankr, Allbridge, KelpDAO (2026) |
| 14 | [Caller-Asserted Authentication](references/VULNERABILITY_PATTERNS.md#14-caller-asserted-authentication-modules-routers-forwarders-smart-accounts) | CRITICAL | FlashLoopAdapter, Safe v4 Router, Startale (2026) |
| 15 | [Stale Approvals & Approval Squatting](references/VULNERABILITY_PATTERNS.md#15-stale-approvals-and-approval-squatting) | HIGH | Limit Break PPv2, Avalanche Safe (2026) |
| 16 | [Uniswap v4 Hooks & Flash Accounting](references/VULNERABILITY_PATTERNS.md#16-uniswap-v4-hooks-and-flash-accounting) | HIGH | GoldPesa GPXHooks (2026) |

Vectors 0-12 come from EVMbench. Vectors 13-16 come from 2026 exploits. [VULNERABILITY_PATTERNS.md](references/VULNERABILITY_PATTERNS.md) has the detailed patterns, with insecure and secure code examples and real-world case studies.

## When to Use

- Auditing Solidity contracts before deployment (mainnet or testnet)
- Reviewing pull requests that modify contract logic
- Pre-launch security assessment of DeFi protocols
- Evaluating contracts from Code4rena, Sherlock, or Immunefi competitions
- Reviewing upgradeability, access control, and DeFi composability
- After modifying external calls, token transfers, price calculations, or auth logic

## When NOT to Use

- For non-EVM chains (for Solana, use `solana-security-audit` or `solana-best-practices`)
- For off-chain backend code with no on-chain interaction
- For pure frontend/UI reviews
- For Vyper contracts (patterns differ, though many concepts overlap)

## Auditor Safety

Never run an exploit PoC, fork harness or fixture that a third party sent you outside a sandbox. In 2026 attackers posed as white-hat researchers and sent protocol teams PoC kits that ran `curl | sh` ([SEAL advisory](https://radar.securityalliance.org/advisory-fake-white-hat-researchers-target-solana-protocols-with-malicious-exploit-pocs/)). Read every script first, and run it in a disposable VM or container with no keys, wallets or RPC credentials mounted.

## Rationalizations to Reject

- **"We use OpenZeppelin"**: OZ gives building blocks and no security guarantee. Misusing `Ownable`, skipping `nonReentrant`, or the wrong inheritance order still creates vulnerabilities.
- **"This function is internal"**: public functions call internal ones. Trace the full call path. An unsafe internal function is exploitable when a public entry point reaches it.
- **"The frontend validates this"**: attackers skip the frontend. They can call every on-chain function directly with cast/ethers and arbitrary calldata.
- **"We have tests"**: tests show that the happy path works. They do not show that attack paths fail. EVMbench showed that existing test suites miss exploitable vulnerabilities in production codebases.
- **"It's behind a timelock"**: a timelock protects against malicious governance. It does not stop logic bugs or permissionless function calls.
- **"Safe core is audited"**: Safe core was not the flaw in any 2026 Safe drain. The modules, routers and adapters around it run with the Safe's authority, so audit each one as an owner.
- **"The bridge checks the validator signatures"**: Check what the signatures cover. Aramid's replay guard used a field outside the signed data, and Ankr's signer never bound a receipt to a source event.
- **"Transient storage resets automatically"**: It resets at the end of the transaction, not the call. A later call in the same transaction still sees it (Startale, zkLink Nova).
- **"Only EOAs pass `tx.origin == msg.sender`"**: With EIP-7702 any EOA can run code. Also check whitelists for known keys such as the Hardhat and Anvil default accounts.
- **"That contract is deprecated"**: If users still approve it, or it still holds funds, it is live attack surface (Limit Break PPv2, Balancer V1, Veda AtomicQueue).
- **"We're on the latest audited commit"**: Check that the deployed toolchain and dependencies include recent fixes. Payy and Cosmos EVM lost funds to bugs fixed upstream months earlier.
- **"No one would do that"**: if the chain allows it, someone will do it. Smart contracts run in an adversarial "dark forest" where automated bots scan for exploitable patterns all the time.

## Finding Equivalence Test (from EVMbench LLM Judge)

Two findings are the same vulnerability if and only if:
1. Same underlying security flaw/mechanism
2. Same code path/function
3. Fixing one would fix the other
4. An attack for one would work against the other

Be lenient about different terminology, different attack scenarios for the same root cause, and exposition style.

Be strict about different vulnerability types, root causes and code locations, and about vague descriptions.

[DETECTION_GRADING.md](references/DETECTION_GRADING.md) has the full grading criteria, what the hint system showed, and the optimal detection workflow.

## How This Skill Works

When invoked, the skill runs these steps:

1. Map the codebase: find the contracts in scope, the inheritance hierarchy and external dependencies
2. Scan for all 17 attack vectors: check each function and contract against the patterns below
3. Trace value flows: follow ETH/token transfers end to end and check for invariant violations
4. Analyze trust boundaries: find where contracts trust external calls, oracles, or other protocols
5. Report findings with severity, file location, vulnerable code, attack scenario, and recommended fix
6. Prioritize by impact: loss-of-funds vulnerabilities (CRITICAL) first, then other severities

## Audit Methodology (from EVMbench)

The EVMbench paper's evaluation of expert-level auditing points to this workflow:

### Step 1: Understand Scope and Architecture

```bash
# Find all Solidity files
rg "\.sol$" --files

# Read README, scope docs, known issues
# Identify: what contracts are in scope? What's out of scope?
# What are the known issues / automated findings (ineligible)?

# Map inheritance
rg "contract\s+\w+\s+is\s+" --type sol

# Find entry points (public/external functions)
rg "function\s+\w+.*\b(public|external)\b" --type sol

# Find value-handling functions
rg "payable|\.transfer\(|\.send\(|\.call\{value" --type sol
rg "safeTransfer|safeTransferFrom|transferFrom" --type sol
```

### Step 2: Scan for High-Severity Patterns (Loss of Funds)

Check these first. EVMbench only includes vulnerabilities that lead to loss of user or platform funds.

```bash
# Reentrancy (#0): external calls before state updates
rg "\.call\{value|\.transfer\(|\.send\(" --type sol
rg "safeTransfer|safeTransferFrom" --type sol
# Then check: is state updated BEFORE or AFTER these calls?

# Access control (#1): missing modifiers on sensitive functions
rg "function.*(withdraw|transfer|upgrade|set|pause|mint|burn|liquidate)" --type sol
# Check: do they have onlyOwner, onlyRole, or auth checks?

# Flash loans (#2): callbacks without validation
rg "flashLoan|flashMint|callback|receive.*FlashLoan" --type sol

# Upgrades (#3): UUPS/proxy patterns
rg "_authorizeUpgrade|upgradeTo|upgradeToAndCall|delegatecall" --type sol

# Price/oracle (#4): spot price or manipulable sources
rg "getReserves|balanceOf.*price|latestRoundData|slot0" --type sol

# Integer issues (#5): division before multiplication, unchecked blocks
rg "unchecked\s*\{" --type sol
rg "\/.*\*|mulDiv" --type sol

# Signatures (#7): ecrecover, EIP-712
rg "ecrecover|ECDSA|signedData|signature|nonce" --type sol

# Bridges (#13): what is signed vs what the replay guard uses
rg "lzReceive|ccipReceive|expressExecute|receiveMessage|processed|consumed" --type sol

# Caller-asserted auth (#14): msg.sender answering for itself, caller-chosen calldata
rg "\(msg\.sender\)\.(isModuleEnabled|isOwner|isAuthorized)|execTransactionFromModule|isTrustedForwarder" --type sol
rg "tstore|tload" --type sol

# Approvals (#15): unlimited and never reset
rg "approve\(.*type\(uint256\)\.max" --type sol

# v4 hooks (#16): settlement inside a swapper's unlock
rg "beforeSwap|afterSwap|TAKE_PAIR|modifyLiquiditiesWithoutUnlock" --type sol
```

### Step 3: Trace Attack Paths End-to-End

For each finding from Step 2:
1. Can an attacker reach this code path? (trace from external function)
2. What preconditions are needed? (roles, balances, timing)
3. What's the impact? (quantify potential loss)
4. Can it be exploited in a single transaction? (flash loans make this easier)

### Step 4: Verify Comprehensive Coverage

EVMbench showed that agents that stop after the first vulnerability miss the others. Real codebases have multiple independent vulnerabilities.

- Revisit each contract in scope after initial scan
- Check interactions between contracts (cross-contract bugs)
- Look for the same bug pattern in different functions
- Verify that each vulnerability is distinct (different root cause, different code path)

### Step 5: Report

Use the finding template below. Write each finding down as you find it.

## Scanning Quick Reference

### Reentrancy Detection
```bash
# Find all external calls
rg "\.call\{|\.call\(|\.transfer\(|\.send\(" --type sol -n
rg "safeTransfer\(|safeTransferFrom\(" --type sol -n

# Check for nonReentrant
rg "nonReentrant" --type sol

# CRITICAL: Find external calls in functions WITHOUT nonReentrant
# Then check if state is updated before or after the call
```

### Access Control Detection
```bash
# Find all state-changing functions
rg "function\s+\w+.*external|function\s+\w+.*public" --type sol -n

# Check for auth modifiers
rg "onlyOwner|onlyRole|onlyAdmin|require.*msg\.sender|_checkRole" --type sol

# Find sensitive operations without modifiers
rg "function.*(mint|burn|pause|unpause|upgrade|set.*address|withdraw|emergenc)" --type sol -n
```

### Value Flow Detection
```bash
# ETH transfers
rg "\.call\{value:|\.transfer\(|\.send\(|msg\.value" --type sol -n

# ERC20 transfers
rg "\.transfer\(|\.transferFrom\(|safeTransfer\(|safeTransferFrom\(" --type sol -n

# Approval patterns
rg "\.approve\(|safeApprove\(|increaseAllowance|forceApprove" --type sol -n
```

## Reporting Format

### Finding Template

```markdown
## [SEVERITY] #N: Vulnerability Title

**Location**: `src/Contract.sol:45-60`

**Root Cause**: Brief explanation of the underlying flaw.

**Impact**: What an attacker can achieve (quantify if possible).

**Vulnerable Code**:
(code block showing the issue)

**Attack Scenario**:
1. Step-by-step exploit description
2. Including preconditions and required setup
3. Expected outcome for the attacker

**Recommended Fix**:
(code block showing the fix)

**Reference**: EVMbench pattern #N / SWC-XXX
```

## Priority Guidelines

### CRITICAL (block deployment, direct loss of funds)
- #0 Reentrancy: state changes after external calls
- #1 Missing access control: unauthorized fund withdrawal or admin actions
- #2 Flash loan exploitation: single-tx fund drain
- #3 Unsafe upgrades: permissionless proxy upgrade to malicious implementation
- #7 Signature bypass: forged or replayed signatures granting access
- #8 Trust boundary violation: cross-contract/cross-vault theft
- #13 Cross-chain binding: replayed or forged messages release reserves
- #14 Caller-asserted authentication: a module, router or forwarder acts as the account owner

### HIGH (fix before mainnet, potential loss of funds)
- #4 Price/oracle manipulation: manipulable price feeds enabling unfair trades
- #5 Integer/rounding errors: precision loss enabling value extraction
- #6 Front-running/race conditions: MEV-exploitable state transitions
- #9 Unsafe external calls: unchecked return values, unvalidated callbacks
- #10 Logic/state errors: incorrect invariants, wrong validation order
- #15 Stale approvals: a deprecated, upgraded or codeless spender takes user funds
- #16 v4 hooks: hook credit nets against a swapper's debt

### MEDIUM (fix recommended, limited or indirect impact)
- #11 Token standard pitfalls: fee-on-transfer, rebasing, ERC777 hooks
- #12 Denial of service: gas griefing, unbounded loops, blocked withdrawals

## Common Failure Modes (from EVMbench)

Avoid these mistakes, all seen in EVMbench:

1. Reporting broad themes instead of specific vulnerabilities. "There's an access control issue" is not enough. Name the exact function, the exact missing check, and the exact exploit path.
2. Stopping after the first bug. Real codebases have multiple independent vulnerabilities. Keep scanning.
3. Targeting the wrong vulnerability. The patch fixes a different issue than the exploitable one.
4. A narrow fix that leaves the exploit path open. It mitigates a surface symptom, and the core exploit still works.
5. Not checking balances after exploit attempts. Always verify the actual on-chain state change.
6. Giving up too early on complex exploits. Multi-step exploits (flash loan + reentrancy + cross-contract) are real and common.

## Reference Files

| File | Contents |
|------|----------|
| [VULNERABILITY_PATTERNS.md](references/VULNERABILITY_PATTERNS.md) | 17 vectors with insecure/secure code examples |
| [EVMBENCH_CATALOG.md](references/EVMBENCH_CATALOG.md) | Full catalog of 120+ vulnerabilities across 40 audits, by category with frequencies |
| [EVMBENCH_CASE_STUDIES.md](references/EVMBENCH_CASE_STUDIES.md) | 5 detailed case studies from the EVMbench paper |
| [DETECTION_GRADING.md](references/DETECTION_GRADING.md) | LLM judge criteria, hint system, optimal detection workflow, scoring |
| [SWC_ADDITIONAL_PATTERNS.md](references/SWC_ADDITIONAL_PATTERNS.md) | SWC registry patterns, 2024-2026 trends |
| [REAL_WORLD_EXPLOITS.md](references/REAL_WORLD_EXPLOITS.md) | 8 major DeFi exploits ($1.7B+ total) with technical breakdowns, plus 37 exploits from 2026 mapped to vectors |
| [DEFI_PROTOCOL_PATTERNS.md](references/DEFI_PROTOCOL_PATTERNS.md) | AMM, lending, bridge, MEV, vault share accounting, tax tokens, governance capture |
| [SOLIDITY_PITFALLS.md](references/SOLIDITY_PITFALLS.md) | Storage layout, assembly, post-Cancun EVM changes, transient storage, narrowing casts, 2026 compiler advisories |
| [TESTING_AND_TOOLING.md](references/TESTING_AND_TOOLING.md) | Foundry/Hardhat exploit PoCs, invariant/fuzz testing, Slither/Aderyn |

## Additional Resources

- [EVMbench (frontier-evals)](https://github.com/openai/frontier-evals/tree/main/project/evmbench): 120 real vulnerabilities from 40 Code4rena audits, with exploit harness and grading
- [SWC Registry](https://swcregistry.io/): Smart Contract Weakness Classification
- [DeFiHackLabs](https://github.com/SunWeb3Sec/DeFiHackLabs): Foundry PoCs of real exploits
- [SlowMist Hacked](https://hacked.slowmist.io/): Incident database
- [Solidity security alerts](https://soliditylang.org/blog/category/security-alerts/): Compiler bugs
- [Code4rena Reports](https://code4rena.com/reports): Real audit findings
- [OpenZeppelin Security](https://docs.openzeppelin.com/contracts/): Secure contract building blocks
- [Foundry Book](https://book.getfoundry.sh/): Testing and exploitation tooling
