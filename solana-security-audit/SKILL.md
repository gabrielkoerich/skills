---
name: solana-security-audit
description: "Comprehensive Solana smart contract security auditor. Covers 70 attack vectors across Anchor, native Rust, and Pinocchio: sealevel attacks, arithmetic safety, CPI exploits, oracle manipulation, Token-2022 extension risks, donation and forced-balance accounting DoS, asymmetric paired accounting, loss-blind refreshes, JIT deposit sniping, exposure limits on the wrong base or grouping, multi-asset denomination collapse, collateral priced as the wrong asset, vault NAV set by a seller's terms, governance capture, durable-nonce replay on admin instructions, the on-chain/off-chain trust boundary (forged events, CPI log spoofing, unauthenticated webhooks, sponsored fee payers, keeper keys, off-chain co-signers), upgrade authority and deprecated programs, on-chain randomness, and real-world case studies through November 2026 (Loopscale, Drift, DeFiTuna, Aquifer, Raydium, Across, BonkDAO)."
---

# Solana Security Audit

## Attack Vector Index

### Section A: Core Sealevel Attacks (0-10)
 - A0: Missing signer authorization
 - A1: Account data mismatches
 - A2: Owner check gaps
 - A3: Type cosplay
 - A4: Re-initialization
 - A5: Arbitrary CPI
 - A6: Duplicate mutable accounts
 - A7: Bump seed canonicalization
 - A8: PDA sharing
 - A9: Unsafe account closing
 - A10: Sysvar address spoofing

### Section B: Extended Security Patterns (11-20)
 - B11: Stale account data after CPI
 - B12: Arithmetic safety (overflow, precision, saturating, division by zero, multiply-before-divide)
 - B13: SOL balance drainage via CPI
 - B14: Post-CPI ownership verification
 - B15: State machine inconsistencies
 - B16: Transaction atomicity violations
 - B17: Casting vulnerabilities (`as` truncation)
 - B18: Authority transfer pitfalls (single-step)
 - B19: CPI signer forwarding
 - B20: Frontrunning / missing slippage protection

### Section C: Advanced Patterns (21-27)
 - C21: Remaining accounts validation
 - C22: Seed collisions
 - C23: Ed25519 introspection bypass
 - C24: Account data reallocation stale data
 - C25: Security dependency chain (unconstrained root)
 - C26: Rent-exemption threshold violations
 - C27: Non-atomic initialization race condition

### Section D: Native Rust Patterns (28-32)
 - D28: Borsh deserialization without length pre-checks
 - D29: Native invoke vs invoke_signed misuse
 - D30: Native 3-step safe account closure
 - D31: Missing validation sequence (key → owner → signer → writable → discriminator → data)
 - D32: Unsafe Rust in on-chain programs

### Section E: Pinocchio Framework Patterns (33-35)
 - E33: No automatic discriminators (manual dispatch required)
 - E34: No built-in account validation (all checks manual)
 - E35: `no_allocator!` / `lazy_program_entrypoint!` pitfalls

### Section F: Oracle & Price Feed Security (36-38, 67)
 - F36: Oracle staleness & confidence (Pyth/Switchboard)
 - F37: Manipulable price source (spot AMM / illiquid collateral)
 - F38: Oracle account / feed ID substitution
 - F67: Collateral identity not bound to the deposited mint (cheap token priced as an expensive one, decimals mismatch)

### Section G: Token-2022 / SPL Token Extensions (39-43)
 - G39: Token program confusion (SPL vs Token-2022, `InterfaceAccount`)
 - G40: Transfer fee accounting (fee-on-transfer)
 - G41: Transfer hook risks (reentrancy, failure, extra accounts)
 - G42: Dangerous mint extensions (permanent delegate, freeze, close authority)
 - G43: Amount-semantics extensions (interest-bearing, non-transferable, confidential)

### Section H: Modern Anchor & Runtime Concerns (44-51)
 - H44: `init_if_needed` re-initialization
 - H45: Zero-copy / `AccountLoader` footguns
 - H46: Insecure on-chain randomness (use VRF)
 - H47: Durable nonce replay / out-of-context signing
 - H48: Program upgrade authority risk (incl. deprecated programs that still hold funds, upgrades that add bugs)
 - H49: Compute budget exhaustion (DoS)
 - H50: State compression / cNFT proof validation
 - H51: Address Lookup Table risks

### Section I: Economic & Accounting Invariants (52-61, 68-69)
 - I52: Donation / forced-balance griefing on strict accounting invariants (`require_eq!` against a donatable balance)
 - I53: Vault share-price inflation via donation (first depositor, round to zero)
 - I54: Griefable liveness on attacker-influenced inputs
 - I55: Asymmetric paired accounting (ghost debt, caps released early, two fee bases)
 - I56: Rejecting adverse observations instead of recording them (loss-blind refresh)
 - I57: Just-in-time deposits against a stale upstream rate
 - I58: Full-balance sweep instead of measured delta
 - I59: Unbounded protocol-funded subsidy
 - I60: Exposure limits on the wrong base (fixed liabilities in the total) or the wrong grouping (names instead of failure domains)
 - I61: Denomination collapse in multi-asset accounting (secondary-asset value claimed as primary at par)
 - I68: Vault values an asset on terms its seller set (attacker-chosen rate inflates NAV)
 - I69: Governance capture with bought or borrowed voting power

### Section J: On-Chain / Off-Chain Trust Boundary (62-66, 70)
 - J62: Unauthenticated identity fields in emitted events
 - J63: On-chain action not binding the account off-chain code assumes
 - J64: Keeper key acting on unvalidated off-chain input
 - J65: Forged transaction provenance at the consumer (CPI log attribution, signer read from an event, unauthenticated webhook)
 - J66: Sponsored fee payer signing user-shaped transactions (uncapped priority fee)
 - J70: Off-chain co-signer treated as a policy boundary

For detailed patterns with full insecure/secure/recommended code, see [VULNERABILITY_PATTERNS.md](references/VULNERABILITY_PATTERNS.md).

## When to Use

- Auditing Solana programs (Anchor, native Rust, or Pinocchio) before mainnet deployment
- Reviewing pull requests that modify Solana program logic
- Pre-launch security assessment of any Solana-based protocol
- Validating account constraints, CPI patterns, and PDA usage
- Bug bounty recon on deployed programs
- Training or learning about Solana-specific vulnerability patterns
- After modifying instruction handlers, account structs, or CPI logic

## When NOT to Use

- For non-Solana blockchain code (use `evm-contract-audit` for Solidity)
- For off-chain code in a repo with no Solana program (indexers, keepers, webhooks or a fee-sponsoring API shipped with the program are in scope under Section J)
- For pure frontend/UI reviews with no on-chain interaction logic
- For development best practices, testing, or Token-2022 compatibility guidance (use `solana-best-practices`)

## Auditor Safety

Never run an exploit PoC, fork harness or fixture that a third party sent you outside a sandbox. In October 2026 SEAL warned that fake white-hat researchers were sending Solana teams PoC kits whose `poc.mjs` ran `curl | sh` and hid a C2 URL in a field that looked like signature bytes. Read every script before you run it, and run it in a disposable VM or container with no keys, wallets or cloud credentials mounted. See the [SEAL advisory](https://radar.securityalliance.org/advisory-fake-white-hat-researchers-target-solana-protocols-with-malicious-exploit-pocs/).

## Rationalizations to Reject

- "Anchor handles this automatically": Only if you use the correct types (`Signer<'info>`, `Account<'info, T>`, `Program<'info, T>`). Using raw `AccountInfo<'info>` bypasses all Anchor protections.
- "This account is always passed correctly by our frontend": Attackers craft their own transactions. Every account must be validated on-chain.
- "We check the data inside the instruction body": Constraints must be in the `#[derive(Accounts)]` struct for Anchor to enforce them before the instruction executes.
- "The PDA can only be derived one way": Multiple valid bumps exist for the same seeds. Only the canonical bump (from `find_program_address`) is safe.
- "Nobody would pass the same account twice": Duplicate mutable accounts can cause silent data overwrites.
- "We zero the data when closing": Without the closed-account discriminator and a force-defund mechanism, lamport top-ups can revive accounts.
- "Rust prevents overflow by default": Only in debug mode. Release builds (BPF) wrap silently. Always use `checked_*()` or set `overflow-checks = true`.
- "The account data is fresh, we just wrote it": After CPI, Anchor's deserialized account structs are stale. Always call `.reload()`.
- "We validate the account before CPI": After CPI returns, the account may have changed owner, been closed, or had lamports drained. Re-validate.
- "Our state transitions are straightforward": Without explicit state machine enforcement, attackers can skip states or replay transitions.
- "High code coverage means we're safe": Saber's comprehensive fuzzers missed a rounding bug worth $1M/day. Test economic invariants as well as code paths.
- "The oracle gives us the price": A price without a staleness bound and confidence check is a stale/uncertain number. Solana has no native flash loans, but one atomic transaction can move a spot price, read it, and revert. Loopscale lost $5.8M in 2025 pricing illiquid collateral off a manipulable source.
- "We support Token-2022, we use InterfaceAccount": `InterfaceAccount` proves the account is a token account, not that the mint is safe. A permanent delegate can burn your vault, a transfer fee makes received < sent, a transfer hook can reenter you. Screen extensions or allow-list mints.
- "We credit the amount the user deposited": On a fee-on-transfer mint the vault receives less than the requested amount. Credit the measured balance delta (`after - before`), never the requested amount.
- "The mint address can't change": With `MintCloseAuthority`, a mint can be closed and its address reused for a different account. Re-validate mint state instead of trusting a cached pubkey.
- "Our program is upgradeable so we can fix bugs": A single-key upgrade authority is a rug and a single point of failure: a leaked key swaps in a draining program past every on-chain check. Use a multisig + timelock, or make it immutable.
- "We seed randomness from the clock/slot": Clock, slot, and recent blockhash are predictable and validator-influenceable. Attackers grind or bias them. Use a VRF (Switchboard On-Demand, ORAO).
- "The transaction was signed by the council, so it's authorized": Durable nonces let a signed transaction execute weeks later, out of context. Drift lost ~$285M this way. Bind privileged actions to program-enforced expiries and sequence numbers.
- "Only our program can move tokens into this account": False for every SPL token account, PDA-owned ones and ATAs included. Anyone can transfer in without the recipient's consent, and anyone can send lamports with `system_program::transfer`. A live balance is an upper bound.
- "A donation only makes the pool richer": Not when a check requires the balance to *equal* internal bookkeeping. Then a 1-unit donation blocks every instruction behind that check, and if withdrawals sit behind it, funds stay stuck until a program upgrade.
- "It's just griefing, no funds are stolen": Rank griefing by how long it lasts and what it blocks. A permanent failure on a withdrawal path with no on-chain recovery is critical.
- "We measure the balance on chain, so it's accurate": Accurate numbers can still be attacker-influenced. Ask who else can move that number, and what breaks when they do.
- "Our admin instructions sit behind a multisig, so freshness doesn't matter": A multisig proves *who* signed, never *when* the transaction runs. Without a program-enforced expiry and sequence number, every admin signature stays valid until someone uses it.
- "Paying someone's rent is harmless": Initializing state for another user can also make choices for them. If that state sets a fee recipient or delegate and the user cannot change it later, the payer has decided for a user who never signed.
- "The account type is checked, so it's the right account": `Account<'info, T>` proves the discriminator and owner, not *which instance*. In a program with many pools or markets, an account from another pool passes every type check. Bind identity with PDA seeds that include the pool id.
- "The refresh reverts on a loss, so losses can't be booked wrong": It also means the one transaction that can see the loss changes nothing. The protocol keeps quoting its pre-loss price while informed holders exit.
- "The rate limiter bounds how much can be booked": A rejected refresh does not move the timestamp, so the same increase is accepted later once enough time has gone by. A rate limiter only delays it.
- "It's our own event, we emitted it": If the event fields came from instruction arguments, you emitted whatever the caller sent. Build events consumed by trusted off-chain code from `ctx.accounts`.
- "The keeper isn't part of the audit": If it holds a key the program trusts to act for users, it is a privileged role, and its inputs are attack surface.
- "Each position is under its cap, so we are diversified": Only if the cap is grouped by real failure domain and measured against loss-absorbing funds. Positions behind one bridge or adapter fail together, and a total that includes queued withdrawals lets a position exceed the buffer it is sized against.
- "Both assets are stablecoins, we count them at par": Then every path that turns secondary-asset value into a primary-asset claim (fee claims, yield, injections, combined balance checks) is a par swap an attacker can use during a depeg.
- "Only our program can emit our events": Any program can write a `Program data:` line. A parser that loses track of the invocation stack after a CPI, or a webhook whose body is trusted without refetching the transaction, accepts events nobody emitted.
- "Sponsorship needs a login, so it is safe": A login says who asked, not what the sponsor will pay. If the caller sets the priority fee or compute price, they set the sponsor's loss.
- "The validator handles that collateral type separately": A type branch that returns early skips every shared check after it. Loopscale priced kySOL as zBTC this way. Run mint and decimals checks before the dispatch.
- "The loan's rate is on chain, so its value is real": The seller set that rate. A vault that books an asset at its own terms lets the seller set the share price.
- "Our API co-signs every action, so bad requests never land": The attacker builds the transaction, and the co-signer signs what its code does not know to reject. Loopscale's co-signer signed every attacker instruction.
- "The upgrade went through the multisig": A multisig proves approval, not review. Compare the deployed build with the audited commit.
- "That's the old program, nobody uses it": If its vaults still hold funds, it is in scope. Raydium lost $1.34M from pools deprecated in 2021.
- "Governance is decentralized, the community will vote it down": At 2.9% turnout, seven wallets passed a BonkDAO proposal that took $20M. Count the cost to buy quorum.
- "We block durable nonces, so admin freshness is handled": Blocking `AdvanceNonceAccount` only restores the default blockhash expiry. Check that every privileged handler has the guard, that any opt-out flag's setter is guarded too, and remember it does nothing against a stolen key.

## How This Skill Works

Follow these steps:

1. Locate Solana programs: find `lib.rs` files under `programs/` and check for `#[program]`, `entrypoint!`, or Pinocchio markers.
2. Determine the framework: Anchor (with protections), native Rust (manual checks), or Pinocchio (zero-copy, no protections).
3. Scan for all attack vectors: check each instruction handler and account struct against 70 patterns in sections A-J.
4. Report findings with severity, file location, vulnerable code, and recommended fix.
5. Prioritize by severity: CRITICAL findings first, then HIGH, then MEDIUM.

## Quick Reference Tables

### Section A: Core Sealevel Attacks

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| A0 | Signer Authorization | CRITICAL | `Signer<'info>` or `is_signer` check |
| A1 | Account Data Matching | HIGH | `constraint` or `has_one` on data fields |
| A2 | Owner Checks | HIGH | `Account<'info, T>` or manual `.owner` check |
| A3 | Type Cosplay | HIGH | `Account<'info, T>` with `#[account]` discriminator |
| A4 | Initialization | CRITICAL | `#[account(init)]` or `is_initialized` flag |
| A5 | Arbitrary CPI | CRITICAL | `Program<'info, T>` or program ID validation |
| A6 | Duplicate Mutable Accounts | HIGH | `constraint = a.key() != b.key()` |
| A7 | Bump Seed Canonicalization | CRITICAL | `seeds` + `bump`, not user-provided bump |
| A8 | PDA Sharing | HIGH | Unique seeds per user/entity |
| A9 | Closing Accounts | CRITICAL | `close = dest` or discriminator + force-defund |
| A10 | Sysvar Address Checking | HIGH | `Sysvar<'info, T>` or address validation |

### Section B: Extended Security Patterns

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| B11 | Account Reloading After CPI | HIGH | `.reload()` after any CPI that modifies accounts |
| B12 | Arithmetic Safety | HIGH | `checked_*()`, `try_floor`, multiply-before-divide |
| B13 | SOL Balance Drainage via CPI | CRITICAL | Balance checks before/after CPI |
| B14 | Post-CPI Ownership Verification | HIGH | Re-verify `.owner` after CPI returns |
| B15 | State Machine Inconsistencies | HIGH | Explicit state enum, validated transitions |
| B16 | Transaction Atomicity Violations | HIGH | Multi-instruction exploit paths |
| B17 | Casting Vulnerabilities | HIGH | `try_from()` not `as` for narrowing casts |
| B18 | Authority Transfer Pitfalls | HIGH | Two-step nominate/accept pattern |
| B19 | CPI Signer Forwarding | CRITICAL | Protocol PDAs as CPI authorities, never user wallets |
| B20 | Frontrunning / Slippage | HIGH | `minimum_amount_out` + `deadline` parameters |

### Section C: Advanced Patterns

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| C21 | Remaining Accounts | MEDIUM | Manual owner/discriminator/data validation |
| C22 | Seed Collisions | HIGH | Unique prefixes per account type |
| C23 | Ed25519 Introspection | HIGH | Validate position, pubkey, message, nonce |
| C24 | Reallocation Stale Data | MEDIUM | `zero_init = true` after shrink+grow |
| C25 | Security Dependency Chain | CRITICAL | PDA or hardcoded root anchoring all constraints |
| C26 | Rent-Exemption Violations | MEDIUM | Check lamports stay above rent-exempt threshold |
| C27 | Non-Atomic Init Race | HIGH | Atomic create+init in single tx/CPI |

### Section D: Native Rust Patterns

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| D28 | Borsh Deserialization | HIGH | Length pre-check before `try_from_slice` |
| D29 | invoke vs invoke_signed | CRITICAL | Correct signer seeds, PDA authority |
| D30 | Native Account Closure | CRITICAL | Drain + zero + discriminator + force-defund |
| D31 | Validation Sequence | HIGH | key → owner → signer → writable → disc → data |
| D32 | Unsafe Rust | HIGH | Minimize, validate inputs, `// SAFETY:` docs |

### Section E: Pinocchio Framework

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| E33 | No Auto Discriminators | HIGH | Manual instruction dispatch + type tags |
| E34 | No Built-in Validation | HIGH | All checks manual, same as native |
| E35 | Allocator / Lazy Entry | MEDIUM | `no_allocator!` panics, lazy parsing skips |

### Section F: Oracle & Price Feed Security

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| F36 | Oracle Staleness & Confidence | CRITICAL | `get_price_no_older_than`, reject wide `conf`, apply `exponent` |
| F37 | Manipulable Price Source | CRITICAL | No spot-AMM/illiquid oracle, TWAP + divergence circuit breaker |
| F38 | Oracle Account Substitution | HIGH | Pin `feed_id` / oracle address, verify owner + `VerificationLevel` |
| F67 | Collateral Identity Mismatch | CRITICAL | Deposited mint and decimals match the priced asset, checked before any per-type branch |

### Section G: Token-2022 / SPL Token Extensions

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| G39 | Token Program Confusion | HIGH | `Interface`/`InterfaceAccount`, bind to passed `token_program` |
| G40 | Transfer Fee Accounting | HIGH | Credit measured balance delta, not requested amount |
| G41 | Transfer Hook Risks | HIGH | Checks-effects-interactions, screen/allow-list hook program |
| G42 | Dangerous Mint Extensions | HIGH | Reject `PermanentDelegate`, freeze, `MintCloseAuthority` |
| G43 | Amount-Semantics Extensions | MEDIUM | Raw `amount` for math, screen non-transferable/confidential |

### Section H: Modern Anchor & Runtime Concerns

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| H44 | `init_if_needed` Re-init | HIGH | Guard against overwriting initialized state |
| H45 | Zero-Copy / AccountLoader | MEDIUM | `load_init` on first init, `#[repr(C)]`, `#[account(zero)]` |
| H46 | Insecure Randomness | HIGH | No clock/slot/blockhash randomness, use VRF |
| H47 | Durable Nonce Replay | HIGH | Program-enforced expiry + sequence on privileged actions |
| H48 | Upgrade Authority Risk | CRITICAL | Multisig + timelock or immutable, verify `programdata` authority, close deprecated programs, diff builds against the audit |
| H49 | Compute Budget Exhaustion | MEDIUM | Bound loops, cap collections, paginate cranks |
| H50 | State Compression / cNFT | MEDIUM | Verify leaf + proof against on-chain root |
| H51 | Address Lookup Table | LOW | Enforce account identity on-chain, never trust tx construction |

### Section I: Economic & Accounting Invariants

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| I52 | Donation / Forced-Balance Griefing | HIGH | Balance invariants use `require_gte!`, never `require_eq!` |
| I53 | Share-Price Inflation via Donation | HIGH | Price shares off tracked assets with a virtual offset, reject zero-share deposits |
| I54 | Griefable Liveness | MEDIUM | For each critical check: who can make it fail, and does the failure stick? |
| I55 | Asymmetric Paired Accounting | MEDIUM-HIGH | Compare every write site of a field with every write site of its pair |
| I56 | Rejecting Adverse Observations | HIGH | A loss must be recordable or must freeze exits, never just revert |
| I57 | JIT Deposit Against Stale Rate | MEDIUM-HIGH | Refresh the upstream rate in the same transaction before minting shares |
| I58 | Full-Balance Sweep vs Delta | MEDIUM-HIGH | Credit `after - before` around your own CPI, never `account.amount` |
| I59 | Unbounded Subsidy | MEDIUM | Compute subsidized amounts on chain, cap per user, provide a reclaim path |
| I60 | Exposure Base / Grouping | HIGH | Cap = loss-absorbing funds, checked against the same quantity, grouped by explicit failure domain |
| I61 | Denomination Collapse | MEDIUM-HIGH | Fees, yield and claims keep their source asset, solvency checked per asset |
| I68 | Seller-Set Asset Terms | HIGH | Bound rates and terms of bought assets, mark at the lower of cost and model, cap NAV growth |
| I69 | Governance Capture | HIGH | Votes from pre-locked tokens, quorum priced against buy cost, hold-up and outflow cap on treasury moves |

### Section J: On-Chain / Off-Chain Trust Boundary

| # | Attack | Severity | What to Check |
|---|--------|----------|---------------|
| J62 | Unauthenticated Event Identity | HIGH | `emit!` reads `ctx.accounts.*.key()`, never instruction arguments |
| J63 | Unbound Account vs Off-Chain Assumption | MEDIUM | PDA constraints on every path, not only the create branch |
| J64 | Keeper Key on Unvalidated Input | MEDIUM-HIGH | Audit the input channel that steers the keeper key, along with the key |
| J65 | Forged Transaction Provenance | MEDIUM-HIGH | Invocation-stack log parsing, signers from the message, webhooks refetched from RPC |
| J66 | Sponsored Fee Payer | MEDIUM | Capped priority fee set on the server, decode before signing, session bound to the owner |
| J70 | Co-Signer as Policy Boundary | HIGH | Every check the API makes before co-signing also runs in the program |

## Scanning Workflow

### Step 1: Identify Programs and Framework

```bash
# Find all Solana programs
rg "#\[program\]" programs/          # Anchor programs
rg "entrypoint!" programs/           # Native programs
rg "pinocchio" Cargo.toml            # Pinocchio programs
rg "lazy_program_entrypoint" programs/ # Pinocchio lazy entry

# Check framework version
rg "anchor-lang" Cargo.toml
rg "solana-program" Cargo.toml
rg "pinocchio" Cargo.toml

# Check overflow settings
rg "overflow-checks" Cargo.toml
```

Anchor gives built-in protections when you use the correct types. Native and Pinocchio programs need manual checks for everything.

### Step 2: Scan Account Structs (Most Vulnerabilities Live Here)

```bash
# Find all account structs (Anchor)
rg "#\[derive\(Accounts\)\]" programs/ -A 20

# CRITICAL: Find raw AccountInfo usage (bypasses Anchor protections)
rg "AccountInfo<'info>" programs/

# Check for missing Signer type (A0)
rg "authority.*AccountInfo|admin.*AccountInfo|owner.*AccountInfo" programs/

# Check for constraints (A1, A6, A8)
rg "#\[account\(" programs/ -A 3

# Check for unconstrained roots (C25)
rg "Account<'info" programs/ | grep -v "seeds\|has_one\|constraint\|init\|close"
```

**Every `AccountInfo<'info>` in an Anchor program is a red flag.** It should be `Signer<'info>`, `Account<'info, T>`, `Program<'info, T>`, or `Sysvar<'info, T>` unless documented with `/// CHECK:`.

### Step 3: Scan Instruction Bodies

```bash
# CPI calls (A5, B11, B13, B14, B19)
rg "invoke\(|invoke_signed\(" programs/
rg "\.reload\(\)" programs/

# PDA creation (A7, A8, C22)
rg "create_program_address|find_program_address" programs/
rg "seeds.*bump" programs/

# Account closing (A9, D30)
rg "lamports.*borrow_mut|close\s*=" programs/
rg "CLOSED_ACCOUNT_DISCRIMINATOR" programs/

# Sysvar usage (A10)
rg "load_instruction_at|load_current_index" programs/

# Arithmetic (B12, B17)
rg "\+\s*amount|\-\s*amount|\*\s*amount|/\s*amount" programs/
rg "checked_add|checked_sub|checked_mul|checked_div" programs/
rg "\bas\s+(u8|u16|u32|u64|i8|i16|i32|i64)" programs/

# State management (B15)
rg "enum.*State|status.*=|state.*=" programs/

# Slippage (B20)
rg "swap|trade|exchange" programs/
rg "minimum_amount|slippage|deadline" programs/

# Ed25519 (C23)
rg "ed25519_program|Ed25519" programs/

# Remaining accounts (C21)
rg "remaining_accounts" programs/

# Realloc (C24)
rg "realloc" programs/
```

### Step 4: Scan for Native/Pinocchio Patterns

```bash
# Borsh deserialization without length checks (D28)
rg "try_from_slice|BorshDeserialize" programs/

# invoke vs invoke_signed confusion (D29)
rg "invoke\(|invoke_signed\(" programs/

# Manual account creation (D31)
rg "create_account|CreateAccount" programs/
rg "next_account_info" programs/ -A 10

# Unsafe blocks (D32)
rg "unsafe\s*\{" programs/

# Pinocchio patterns (E33-35)
rg "no_allocator!|lazy_program_entrypoint" programs/
```

### Step 4.5: Scan Oracle, Token-2022, and Modern Patterns

```bash
# Oracle security (F36-F38, F67)
rg "get_price_unchecked|load_price_feed_from_account_info" programs/   # unsafe/deprecated reads
rg "get_price_no_older_than|get_feed_id_from_hex|PriceUpdateV2" programs/ # safe Pyth pattern (should exist)
rg "PullFeedAccountData|get_value|switchboard" programs/               # Switchboard
rg "conf|exponent|publish_time|max_stale|maximum_age" programs/        # staleness/confidence handling
rg "reserve|vault.*amount.*/.*amount|sqrt_price|get_spot_price" programs/ # spot-AMM-as-oracle (F37)
rg -n "fn (verify|validate)_\w*(collateral|oracle|asset)\w*" programs/ -A 60 | rg "match|return Ok\(\(\)\)" # F67 early return before the mint check

# Token-2022 / extensions (G39-G43)
rg "TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA" programs/             # hardcoded classic program
rg "Program<'info, Token>|Account<'info, TokenAccount>|Account<'info, Mint>" programs/ # classic-only types
rg "InterfaceAccount|TokenInterface|Interface<'info" programs/         # multi-standard support
rg "TransferHook|PermanentDelegate|TransferFeeConfig|withheld_amount" programs/
rg "MintCloseAuthority|DefaultAccountState|NonTransferable|ConfidentialTransfer|InterestBearingConfig|CpiGuard" programs/
rg "get_extension|StateWithExtensions" programs/                       # extension screening (should exist)

# Modern Anchor & runtime (H44-H51)
rg "init_if_needed" programs/                                         # H44
rg "zero_copy|AccountLoader|load_init|load_mut" programs/             # H45
rg "Clock::get|unix_timestamp|slot_hashes|recent_blockhash|random|lottery|winner" programs/ # H46
rg "nonce|advance_nonce|DurableNonce" programs/                       # H47
rg "programdata|upgrade_authority|BPFLoaderUpgradeab1e|set_upgrade_authority" programs/ # H48
rg "for .* in .*remaining_accounts|while " programs/                  # H49 unbounded loops
rg "MerkleTree|concurrent_merkle|account_compression|Bubblegum|verify_leaf" programs/   # H50
rg "AddressLookupTable|lookup_table" programs/                        # H51
```

### Step 4.6: Scan Accounting Invariants (I52-I54)

This code usually looks correct: validated accounts, checked arithmetic, an explicit safety check. The bug is that the check compares against a number an outsider can move.

```bash
# I52: exact equality on a balance or bookkeeping figure, the highest-signal grep here
rg -n "require_eq!|assert_eq!" programs/ | rg -i "amount|balance|supply|total|reserve|vault"

# I52: live token balances that feed a check
rg -n "\.amount\b" programs/ -B 4 -A 4 | rg -i "require|assert|check"

# I52: helpers named like invariants, read each one in full since the check can sit far below the signature
rg -n "fn (check|verify|assert|validate)_" programs/ -A 30 | rg "require_eq!|require_gte!|require_gt!"

# I52: lamport invariants
rg -n "lamports\(\)" programs/ | rg -i "require|assert|=="

# I53: share math reading a live balance
rg -n -i "total_assets|share_price|rate" programs/ -A 6 | rg -i "supply|mint_to|checked_div"

# I53: zero-share guard, which should exist
rg -n -i "require_gt!\(shares|zero.?share|virtual_" programs/
```

Triage every hit by its operator:
- `>=` in the safe direction (live >= tracked): fine, the check absorbs a donation.
- `==` between a live balance and tracked state: an I52 finding. Then check whether the gap survives a deposit and withdraw cycle (it almost always does) and whether any instruction can re-sync the tracked value. With no re-sync path, escalate to CRITICAL and say that recovery needs a program upgrade. An admin bookkeeping instruction that can book exactly the surplus (a loss or injection entry) counts as a re-sync path: then rate the finding by how long users stay blocked before an admin acts, usually MEDIUM to HIGH.
- `<=`, or `==` in the other direction: look for the reverse bug, a shortfall that goes unnoticed.

Programs often get this right in one helper and wrong in another. When the main asset path uses a tolerant check, grep the helpers for secondary assets and newly added collateral, which is where a strict check tends to survive.

### Step 4.7: Scan the Accounting Model (I55-I61, I68-I69)

Step 4.6 finds checks that exist and are wrong. This step finds accounting that is never checked. It is mostly reading, and these greps show where to read.

```bash
# I55: paired fields, build a write-site table per field and compare the pairs
rg -n "total_\w+\s*[-+]?=|\.checked_(add|sub)\(" programs/ -B 2
rg -n "fn \w*(liquidat|fee|close|migrat|admin|settle)\w*" programs/ -A 40 | rg "checked_sub|checked_add|-=|\+="

# I56: refreshes that reject bad news
rg -n "fn \w*(refresh|update|sync|accrue)\w*" programs/ -A 30 | rg "require!\(.*>=|require_gte!|< 0|return Err"

# I57: upstream valuations read without a refresh in the same transaction
rg -n -i "rate|share_price|index" programs/ -B 4 -A 8
rg -n "fn \w*deposit\w*" programs/ -A 25 | rg -i "refresh|accrue|update|stale"

# I58: whole-balance forwards after a CPI
rg -n "reload\(\)\?;" programs/ -A 12 | rg "\.amount"

# I59: caller-controlled subsidies from a shared treasury
rg -n -i "treasury|subsid|rent" programs/ -B 4 -A 10 | rg "transfer|lamports"

# I60: exposure weight from one base, target or check against another, families from id slices
rg -n -i "max_weight|max_exposure|target" programs/ -B 6 -A 12
rg -n -i "fn parent|family|group" programs/ -A 6 | rg "\[\.\.|\[0\.\."

# I61: value that loses its asset on the way to a claim
rg -n -i "fn \w*claim\w*|accumulated_\w*fee|unclaimed" programs/ -A 20 | rg -i "mint|asset|primary"

# I68: assets the vault takes on, valued on fields the seller set
rg -n -i "fn \w*(sell|buy|purchase|refinance|assign)\w*" programs/ -A 40 | rg -i "rate|apy|interest|nav"

# I69: voting weight from live balances, execution without a hold-up
rg -n -i "quorum|vote_weight|voting_power" programs/ -B 3 -A 6 | rg -i "\.amount|snapshot|locked"

# I54 rate-limiter variant: a live receipt balance valued and APY-gated
rg -n -i "apy|max_rate|rate_limit" programs/ -B 6 -A 6 | rg "\.amount|require|return Err"
```

I57 has two layers. Check cached upstream rates and also the vault's own cached price. A deposit that only checks the price's age mints shares against yield that is earned but not yet booked, and the next update pays part of it to the new shares.

For I60, write the exposure promise as one inequality (for example "losing any one failure domain is covered by the junior buffer") and check that the code enforces that exact inequality. Then list every position with the programs its CPIs reach, and group them by shared dependency rather than by name.

To find I55 and I56, ask this for each quantity the program tracks: which paths move it, and do they all move its counterpart? No grep can ask it for you. Build the table. A field written in six places whose pair is written in four is the finding, and the two missing paths are usually a fee path and an admin path.

### Step 4.8: Scan Admin Instructions for Durable-Nonce Exposure (H47)

Run this as a pass over the privileged surface. The nonce lives in the transaction, so grepping program code for "nonce" finds nothing.

```bash
# 1. The privileged surface
rg -n "Signer<'info>" programs/ -B 6 | rg -i "admin|authority|governance|guardian|operator|owner|keeper|multisig"
rg -n "has_one = (admin|authority)|address = .*(admin|authority)" programs/

# 2. Freshness binding per handler, usually absent, which is the finding
rg -n "valid_until|expires_at|expiry|deadline" programs/
rg -n "seq|sequence|epoch|version" programs/ | rg -i "require|expected"

# 3. Timelocks and two-step authority changes, which mitigate
rg -n -i "propose|timelock|pending_|accept_" programs/

# 4. An existing nonce block through the instructions sysvar
rg -n "sysvar::instructions|load_instruction_at_checked|load_current_index_checked" programs/
```

If there is no nonce block, recommend one (see the H47 mitigation in VULNERABILITY_PATTERNS.md).

If there is one, look for gaps. List the privileged handlers yourself and compare that list with the handlers carrying the guard. Never trust the list of files a PR touched. Two things hide gaps, so check them by hand:
- Nested account structs: a handler's outer `Context<T>` may carry no gate itself, with the privileged signer inside an embedded shared accounts struct. Resolve one level of nesting before comparing.
- Other privileged gates: a handler gated on a hardcoded address constant instead of a config field is privileged too, and a grep for config fields will not see it.

Then confirm: the sysvar account is pinned with `address = sysvar::instructions::ID`, any opt-out flag's setter is guarded too, the guard runs before any state change, and a zero default in reused padding means blocked. Say in the report that this only restores the blockhash expiry. It does not bind freshness and does not help against a stolen key.

For each privileged instruction, answer the checklist in [H47 of VULNERABILITY_PATTERNS.md](references/VULNERABILITY_PATTERNS.md#h47-durable-nonce-replay--out-of-context-signing).

Report it as: *"`transfer_admin`, `change_config` and `claim_fees` carry no program-enforced expiry or sequence number. A signature obtained today (durable nonce, social engineering, or an old hardware-wallet approval) stays executable indefinitely. Recommend an expiry and a sequence number, or a timelocked two-step flow with a guardian veto."* Flag single-step authority transfers here too, since they make this worse (B18).

### Step 4.9: Scan the Off-Chain Trust Boundary (J62-J66, J70)

Run this only when the repo ships the consumers (indexer, webhook receiver, keeper, worker, bot, transaction-building API) with the program. If it does, they are in scope: an attacker who cannot move funds on chain can often make a trusted keeper move them.

```bash
# 1. What can the keeper key do, and does any of it act for a user?
rg -n -i "keeper|crank|operator|bot" programs/ -B 4 -A 4 | rg "Signer|address =|has_one|constraint"

# 2. Events built from arguments instead of accounts
rg -n "emit!\(" programs/ -A 10 | rg -v "ctx\.accounts|\.key\(\)"

# 3. Off-chain consumers of those events
rg -l -i "keeper|crank|cron|worker|queue|indexer" --glob '!programs/**' .

# 4. J65: how does the consumer decide a log is ours, and who signed?
rg -n "Program data:|logMessages|invoke \[" --glob '!programs/**' . -B 3 -A 12
rg -n -i "webhook|app\.post|router\.post" --glob '!programs/**' . -A 20 | rg -i "auth|secret|signature|getTransaction"

# 5. J66: what does a sponsored fee payer sign?
rg -n -i "feePayer\s*=|partialSign|sponsor|priorityFee|setComputeUnitPrice" --glob '!programs/**' . -B 4 -A 6

# 6. J70: which checks exist only in the co-signing API?
rg -n -i "cosigner|co_signer|api_signer|backend_signer" programs/ -B 3 -A 6
```

Then trace one path end to end: instruction, emitted event, indexer row, keeper action, on-chain effect. At each hop, ask what an unprivileged attacker controls. For the first hop, ask how the consumer learned of the transaction (a webhook body, or a refetch from its own RPC) and how it decided which program wrote each log line. A wrapper program can CPI into yours and then log a fake event of its own. Look hard at consumer checks where both sides of a comparison come from the same event field: they read as validation and enforce nothing. Also check the queue for retry caps, a terminal failure state, and whether one job type can starve another.

### Step 5: Cross-Reference Findings

For each finding, verify:
- Is there a corresponding constraint in the `#[derive(Accounts)]` struct?
- Does the instruction body duplicate checks that should be in constraints?
- Are there integration tests that attempt to exploit the vulnerability?
- For native/Pinocchio: is the full validation sequence followed (key → owner → signer → writable → discriminator → data)?
- For CPI: is there a `.reload()` after every CPI that modifies accounts read later?
- For arithmetic: is every operation using `checked_*()` or is `overflow-checks = true` in Cargo.toml?
- For oracles: is every price read bounded for staleness AND confidence, exponent-scaled, and pinned to the expected feed?
- For tokens: does the program screen mint extensions (or allow-list mints) before accepting arbitrary Token-2022 assets, and credit measured balance deltas?
- For upgradeable programs: is the upgrade authority a multisig/timelock or immutable, not a single EOA?
- For every balance invariant: is the comparison `>=` in the safe direction, and can a third party push it out of range with a donation? If the failure sticks, is there an on-chain re-sync path?
- For share pricing: is the denominator tracked state or a live, donatable balance?
- For every admin instruction: is there a program-enforced expiry and sequence number, or is a signature valid forever once obtained?

### Step 6: Report

Use the finding template below. Group by severity.

## Reporting Format

### Finding Template

```markdown
## [SEVERITY] #ID: Attack Name

**Location**: `programs/my-program/src/lib.rs:45-60`

**Description**: Brief explanation of the vulnerability.

**Vulnerable Code**:
(code block showing the issue)

**Attack Scenario**:
1. Step-by-step exploit description

**Recommended Fix**:
(code block showing idiomatic fix for the detected framework)

**Reference**: solana-security-audit #ID
```

## Priority Guidelines

### CRITICAL (Block deployment)
- A0 Missing signer authorization: unauthorized access to any instruction
- A4 Re-initialization: attacker can overwrite account data
- A5 Arbitrary CPI: attacker-controlled program execution
- A7 Non-canonical bump seeds: PDA spoofing
- A9 Unsafe account closing: account revival attacks
- B13 SOL balance drainage via CPI: fund theft
- B19 CPI signer forwarding: user wallet drained via malicious CPI
- C25 Unconstrained dependency chain root: all downstream validation bypassed
- D29 invoke vs invoke_signed misuse: unauthorized PDA signing
- D30 Unsafe native account closure: account revival
- F36 Oracle staleness & confidence: acting on stale/uncertain prices (Mango, Loopscale)
- F37 Manipulable price source: spot/illiquid oracle moved in-tx (Loopscale, Nirvana)
- H48 Program upgrade authority: single-key rug / full-fund compromise, deprecated programs still holding funds
- F67 Collateral identity mismatch: a cheap token priced as an expensive one (Loopscale 2026)
- I52 Donation-forced invariant failure *on a withdrawal path*: funds unwithdrawable without a program upgrade

### HIGH (Fix before mainnet)
- A1 Account data mismatch: operations on wrong accounts
- A2 Missing owner check: fake account data injection
- A3 Type cosplay: wrong account type accepted
- A6 Duplicate mutable accounts: silent data corruption
- A8 PDA sharing: cross-user fund access
- A10 Sysvar address spoofing: fake sysvar data
- B11 Stale data after CPI: reading pre-CPI values
- B12 Arithmetic safety: overflow, precision loss, division by zero
- B14 Post-CPI ownership change: account taken over during CPI
- B15 State machine inconsistency: skipped or replayed transitions
- B16 Atomicity violations: multi-instruction exploits
- B17 Casting vulnerabilities: silent truncation via `as`
- B18 Authority transfer: single-step, irrecoverable
- B20 Missing slippage protection: sandwich attacks
- C22 Seed collisions: cross-feature PDA overlap
- C23 Ed25519 introspection: signature verification bypass
- C27 Non-atomic init race: rent thief pattern
- D28 Borsh deserialization: buffer overread
- D31 Missing validation sequence: native program gaps
- D32 Unsafe Rust: memory safety bypass
- F38 Oracle account substitution: attacker-supplied feed
- G39 Token program confusion: classic vs Token-2022 mismatch / fake token program
- G40 Transfer fee accounting: over-credit on fee-on-transfer mints
- G41 Transfer hook risks: reentrancy / DoS via mint-controlled hook
- G42 Dangerous mint extensions: permanent delegate / freeze seizure
- H44 init_if_needed re-init: reset authority/state on repeat call
- H46 Insecure randomness: predictable clock/slot/blockhash seeds
- H47 Durable nonce replay: pre-signed tx executed out of context (Drift)
- I52 Donation / forced-balance griefing: a 1-unit transfer blocks every instruction behind a `require_eq!`
- I53 Share-price inflation via donation: first depositor captures later deposits through rounding
- I56 Rejecting adverse observations: the protocol quotes a pre-loss price it cannot update while informed holders exit
- I58 Full-balance sweep vs measured delta: a donation is booked as proceeds or as yield
- I68 Seller-set asset terms: an attacker-chosen rate inflates NAV for a same-bundle redemption (Loopscale 2026, CRITICAL when atomic)
- I69 Governance capture: bought votes pass a treasury transfer (BonkDAO 2026)
- J70 Co-signer as policy boundary: the API signs past a check the program never makes (Loopscale 2026)
- J62 Unauthenticated event identity: an unprivileged attacker steers a trusted keeper key
- I60 Exposure limit on the wrong base or grouping: one compliant position or shared-dependency failure exceeds the buffer and reaches senior funds

### MEDIUM (Improve before mainnet)
- C21 Remaining accounts: unvalidated dynamic accounts
- C24 Reallocation stale data: old data exposure
- G43 Amount-semantics extensions: interest-bearing/non-transferable/confidential mispricing
- H45 Zero-copy / AccountLoader: uninitialized memory, type confusion
- H49 Compute budget exhaustion: DoS on critical paths
- H50 State compression / cNFT: unverified merkle proof
- H51 Address Lookup Table: reliance on tx construction for security
- C26 Rent-exemption violations: account garbage collection
- E33-35 Pinocchio framework gaps: manual everything
- I54 Griefable liveness: attacker-influenced inputs on critical paths (HIGH if the failure sticks)
- I55 Asymmetric paired accounting: ghost debt, caps released before the risk leaves, fee basis drift
- I57 JIT deposit against a stale rate: a late depositor captures earlier yield
- I59 Unbounded protocol-funded subsidy: shared treasury drained at transaction-fee cost
- J63 Unbound account vs off-chain assumption: jobs that can never settle, queue starvation
- J64 Keeper key on unvalidated input: severity follows what the keeper may do
- I61 Denomination collapse: secondary-asset value claimed as primary at par (HIGH with a depeg path)
- J65 Forged transaction provenance: CPI log spoofing, signer read from an event, unauthenticated webhook (severity follows what the keeper may do)
- J66 Sponsored fee payer: a caller-chosen priority fee drains the sponsor wallet

## Testing Recommendations

For each vulnerability class, write negative tests that attempt the exploit:

```typescript
import * as anchor from "@coral-xyz/anchor";

describe("security audit tests", () => {
  // A0: Pass non-signer as authority
  it("rejects unsigned authority", async () => {});

  // A1: Pass mismatched token account
  it("rejects token not owned by signer", async () => {});

  // A3: Pass wrong account type
  it("rejects metadata account as user account", async () => {});

  // A5: Pass fake token program
  it("rejects non-SPL token program", async () => {});

  // A6: Pass same account for both user_a and user_b
  it("rejects duplicate mutable accounts", async () => {});

  // A9: Revive closed account
  it("prevents closed account revival", async () => {});

  // B11: Read stale data after CPI
  it("returns correct values after CPI", async () => {});

  // B12: Overflow arithmetic
  it("rejects overflowing deposit", async () => {});

  // B13: SOL drainage via CPI
  it("prevents unauthorized lamport transfer via CPI", async () => {});

  // B15: State machine skip
  it("rejects out-of-order state transition", async () => {});

  // B17: Casting overflow
  it("rejects u64 value that truncates to u32", async () => {});

  // B20: Missing slippage
  it("rejects swap below minimum output", async () => {});

  // C25: Unconstrained root
  it("rejects fake config account in dependency chain", async () => {});

  // F36: Stale / low-confidence oracle
  it("rejects a price update older than max age", async () => {});
  it("rejects a price with an excessively wide confidence interval", async () => {});

  // F38: Oracle substitution
  it("rejects a price account for the wrong feed", async () => {});

  // F67: Collateral identity
  it("rejects every supported mint deposited under another collateral config", async () => {});
  it("rejects collateral whose mint decimals differ from the config", async () => {});

  // G40: Fee-on-transfer over-credit
  it("credits only the received amount for a transfer-fee mint", async () => {});

  // G42: Dangerous mint extension
  it("rejects a collateral mint with a permanent delegate", async () => {});

  // H44: init_if_needed re-init
  it("prevents re-initializing an existing account", async () => {});

  // H46: Insecure randomness
  it("does not derive winner selection from clock/slot", async () => {});

  // H47: Durable nonce / stale admin authorization
  it("rejects an admin action after its signed expiry", async () => {});
  it("rejects a second pre-signed admin action once the sequence moved", async () => {});
  // one table-driven case per privileged instruction, so new admin instructions are covered too
  it("rejects every admin instruction inside a durable-nonce transaction", async () => {});
  it("rejects turning off the nonce guard from inside a nonce transaction", async () => {});

  // I52: Donation griefing, the most valuable test in this section
  it("still deposits after an unsolicited transfer into the vault token account", async () => {});
  it("still withdraws after an unsolicited transfer into the vault token account", async () => {});
  it("still refreshes after a 1-unit donation to every program-owned token account", async () => {});
  it("still works after a lamport top-up to a program-owned PDA", async () => {});

  // I53: Share-price inflation
  it("rejects a deposit that would mint zero shares", async () => {});
  it("prices shares correctly after a large donation to the vault", async () => {});

  // I55: Paired accounting
  it("keeps pool totals equal to the sum of user values after liquidation and fee paths", async () => {});
  it("keeps cap capacity used until tokens leave custody", async () => {});

  // I56: Adverse observation
  it("records a loss on refresh, or freezes exits, instead of reverting", async () => {});
  it("blocks exits priced against a value older than the latest refresh", async () => {});

  // I57: JIT deposit
  it("gives a new depositor no share of yield earned before the deposit", async () => {});

  // I58: Sweep vs delta
  it("withdraws correctly when the landing token account was pre-funded", async () => {});
  it("does not book a pre-existing landing balance as proceeds or yield", async () => {});

  // I59: Subsidy
  it("refuses to subsidize a second account for the same user", async () => {});

  // I54 rate-limiter variant
  it("still refreshes after receipt tokens are donated to the receipt account", async () => {});

  // I57 own-price variant
  it("gives a deposit made just before an update no share of that update's gain", async () => {});

  // I60: Exposure base and grouping
  it("rejects a position larger than the junior buffer after large withdrawal requests", async () => {});
  it("caps the sum of positions that share one bridge or adapter", async () => {});

  // I61: Denomination
  it("settles a fee charged in a secondary asset in that asset", async () => {});

  // I68: Seller-set terms
  it("rejects buying a loan whose rate exceeds the vault limit", async () => {});
  it("redeems at the pre-purchase price in the same transaction as a purchase", async () => {});

  // I69: Governance
  it("gives no voting weight to tokens deposited after the proposal was created", async () => {});
  it("refuses to execute a treasury transfer before the hold-up period ends", async () => {});

  // J62: Event identity
  it("emits the signer's key, not a key passed in instruction data", async () => {});
  it("ignores an event that references another user's job id", async () => {});

  // J65 / J66 (consumer-side tests)
  it("ignores a Program data log written by a wrapper after a depth-2 CPI returns", async () => {});
  it("rejects a webhook body for a signature RPC cannot find", async () => {});
  it("refuses to sponsor a transaction whose priority fee exceeds the cap", async () => {});

  // J70: replay each co-signed instruction with out-of-policy inputs and the co-signer's signature
  it("rejects an out-of-policy action even when co-signed", async () => {});
});
```

Write the donation test first. For every program-owned token account, send 1 unit from an unrelated wallet, then run the full instruction set. Anything that breaks is an I52 finding. The test is a few lines long and also covers code added later.

```typescript
// I52 harness sketch
const stranger = Keypair.generate();
await mintTo(conn, payer, mint, strangerAta, authority, 1);
await transfer(conn, stranger, strangerAta, vaultAta, stranger, 1); // no consent needed
await program.methods.deposit(amount).accounts({ /* ... */ }).rpc();  // must still succeed
await program.methods.withdraw(amount).accounts({ /* ... */ }).rpc();
await program.methods.settleYield().accounts({ /* ... */ }).rpc();
```

## Real-World Case Studies

| Exploit | Impact | Root Cause | Pattern |
|---------|--------|------------|---------|
| Wormhole Bridge | $320M+ | Missing sysvar validation | A10 |
| Cashio | $48-52M | Missing account/mint validation (account confusion) | A1, A2 |
| Crema Finance | ~$8.8M | Missing owner check on passed "tick" account | A2, C21 |
| Mango Markets | $115M | Oracle price manipulation (thin market, in-tx) | F36, F37 |
| Loopscale (2025) | $5.8M | Illiquid collateral priced off manipulable spot source | F37 |
| Loopscale (Nov 2026) | ~$933K, restored | kySOL priced as zBTC through a validator early return, then vault NAV inflated by a seller-set loan rate, every step co-signed by its API | F67, I68, J70 |
| Nirvana (2022) | $3.5M | Bonding-curve price manipulation via flash loan | F37 |
| DeFiTuna (Jul 2026) | ~$580K | Fixed-point truncation in solvency check + "empty = healthy" default | B12, B17 |
| Jet Protocol | -- | PDA without caller validation | A8 |
| Saber Stable Swap | ~$1M/day potential | Rounding direction (round vs floor) | B12 |
| Solend Rent Thief | ~0.008 SOL/iter | Non-atomic account init race condition | C27 |
| Drift (Apr 2026) | ~$285M | Durable-nonce pre-signing of council multisig + social-engineered fake oracle | H47 (+ operational) |
| Aquifer (Aug 2026) | ~$2.47M | Swap took a caller-supplied token program and unowned fake token accounts, paid out first, never checked the vault balance rose | A2, A5, I58 |
| Across Solana relayer (Jul 2026) | <$4M | Relayer accepted forged deposit events with no discriminator or self-CPI origin check | J65 |
| BonkDAO (Jul 2026) | ~$20M | Bought tokens passed a treasury transfer at 2.9% turnout | I69 |
| Raydium legacy AMM V3 (Jun 2026) | $1.34M | Deprecated program never checked the LP mint on withdraw | A1, H48 |
| Solana web3.js (2024) | ~$160-190K | Supply-chain: backdoored npm package stole keys | Operational |
| Step Finance (Jan 2026) | ~$27-30M | Admin key compromise (social engineering) | Operational |
| ERC-4626 inflation attack (bug class, all chains) | varies | Share price read off a donatable balance, deposit rounds to zero | I53 |
| Donation DoS (bug class, common audit finding) | liveness | `require_eq!` between a program-owned token balance and internal bookkeeping | I52 |

The table labels the Drift, web3.js, and Step incidents operational because a review of on-chain program code cannot catch them. Auditors should still flag the underlying risk (durable-nonce assumptions, dependency supply chain, single-key admin authority). BonkDAO had no code bug either: its governance parameters were the bug. Loopscale's code-level cause comes from one researcher's analysis, so treat it as unconfirmed until Loopscale publishes a post-mortem. Other 2026 losses came from leaked operator keys (validator operators, the Bloom and King trading bots) and are out of scope for a program review.

## Tools & Resources

### Audit Tools
- [Trident](https://github.com/Ackee-Blockchain/trident): Fuzzing framework for Solana programs
- [Anchor X-ray](https://github.com/trailofbits/anchor-x-ray): Account visualization (Trail of Bits)
- [Sec3 IDL Guesser](https://github.com/nickvdp/idl-guesser): Reverse-engineer program IDLs
- `cargo-audit`: Dependency vulnerability scanner
- `cargo clippy`: Lint for common Rust mistakes

### Learning Resources
- [Sealevel Attacks](https://github.com/coral-xyz/sealevel-attacks): Original 11 attack examples
- [SlowMist Best Practices](https://github.com/slowmist/solana-smart-contract-security-best-practices): Comprehensive vulnerability catalog
- [Safe Solana Builder](https://github.com/Frankcastleauditor/safe-solana-builder): Framework-agnostic patterns
- [Awesome Solana Security](https://github.com/0xMacro/awesome-solana-security): Curated resource list
- [Solana Security by Example](https://github.com/ubadineke/solana-security-by-example): Interactive examples
- [Neodyme Common Pitfalls](https://neodyme.io/blog/solana_common_pitfalls/): Native Rust pitfalls
- [Helius Security Guide](https://www.helius.dev/blog/a-hitchhikers-guide-to-solana-program-security): Practical walkthrough
- [Ackee Auditors Bootcamp](https://github.com/Ackee-Blockchain/Solana-Auditors-Bootcamp): 7-week audit training

### Related Skills
- [solana-best-practices](../solana-best-practices/SKILL.md): Development practices, Token-2022 compatibility, testing methodology (31 patterns + 14 practices)
- [solana-dev](../solana-dev/SKILL.md): End-to-end development playbook (UI, SDK, Anchor, Pinocchio, testing, payments)

### Oracle & Token-2022 References
- [Pyth Price Feeds Best Practices](https://docs.pyth.network/price-feeds/best-practices): staleness, confidence, exponent handling
- [Pyth on Solana](https://docs.pyth.network/price-feeds/use-real-time-data/solana): `pyth-solana-receiver-sdk`, `PriceUpdateV2`, `get_price_no_older_than`
- [Switchboard On-Demand (Solana)](https://docs.switchboard.xyz/): `PullFeedAccountData`, staleness/variance gating
- [SPL Token-2022 Extensions Guide](https://solana.com/developers/guides/token-extensions/getting-started): transfer hooks, fees, permanent delegate, confidential transfers
- [Anchor Token Interface](https://www.anchor-lang.com/docs/tokens): `InterfaceAccount`, `TokenInterface` for Token-2022

### Incident Post-Mortems (2024-2026)
- [Helius: Complete History of Solana Hacks](https://www.helius.dev/blog/solana-hacks)
- [Immunefi: 2026 Solana Hacks](https://immunefi.com/blog/research/2026-solana-hacks/)
- [Halborn: Loopscale Hack (2025)](https://www.halborn.com/blog/post/explained-the-loopscale-hack-april-2025)
- [NullTX: Loopscale kySOL priced as zBTC (Nov 2026)](https://nulltx.com/loopscale-pauses-protocol-after-kysol-collateral-was-priced-as-zbtc-in-a-4597-sol-loan)
- [Solana Compass: Loopscale Genesis Vault attack campaign (Nov 2026)](https://solanacompass.com/news/loopscale-pauses-protocol-after-week-long-attack-campaign-on-its-sol-and-usdc-genesis-vaults)
- [Bitquery: Aquifer Exploit (2026)](https://bitquery.io/investigations/aquifer-solana-hack-2-5-million)
- [Blackhart: Across Solana Forged-Deposit Relayer Drain (2026)](https://blackhart.io/hacks/across-solana-forged-deposit-relayer-drain)
- [The Block: BonkDAO Governance Attack (2026)](https://www.theblock.co/post/407343/bonkdao-loses-20-million-following-malicious-governance-proposal-attack)
- [Cryptonews: Raydium Legacy Pool Exploit (2026)](https://cryptonews.com/news/raydium-exploit-fake-lp-tokens-deprecated-solana-pools/)
- [Halborn: Step Finance Hack (2026)](https://www.halborn.com/blog/post/explained-the-step-finance-hack-january-2026)
- [CertiK: DeFiTuna Incident (2026)](https://www.certik.com/blog/defituna-incident-analysis)
- [BlockSec: Drift Durable-Nonce Governance Compromise (2026)](https://blocksec.com/blog/drift-protocol-incident-multisig-governance-compromise-via-durable-nonce-exploitation)
- [Chainalysis: Lessons from the Drift Hack (2026)](https://www.chainalysis.com/blog/lessons-from-the-drift-hack/)
- [Solana: Durable Nonce Deprecation, SIMD-0723](https://solana.com/upgrades/durable-nonce-deprecation)
- [Account Confusion Bug Class ($50M+)](https://medium.com/@tolgacohce/50m-bug-class-a-practical-guide-to-solana-account-confusion-afb01224d955)

### Official Documentation
- [Anchor Security Exploits](https://www.anchor-lang.com/docs/references/security-exploits)
- [Anchor Account Constraints](https://www.anchor-lang.com/docs/references/account-constraints)
- [Solana Security Best Practices](https://docs.solanalabs.com/security)
