# Solidity & EVM-Specific Pitfalls

Language-level and EVM-level pitfalls that the high-level vulnerability patterns do not cover: storage layout, assembly, post-Cancun changes and precision issues.

---

## Storage Layout in Proxies

With proxy patterns (UUPS, Transparent, Beacon), storage lives in the proxy's context. If the implementation's storage layout changes between upgrades, slots collide.

```solidity
// Implementation V1
contract V1 {
    uint256 public value;      // slot 0
    address public owner;      // slot 1
}

// VULNERABLE V2 -- inserted variable shifts slots
contract V2_BAD {
    uint256 public value;      // slot 0 -- OK
    uint256 public newField;   // slot 1 -- COLLISION: overwrites owner!
    address public owner;      // slot 2 -- wrong slot
}

// SECURE V2 -- append only
contract V2_GOOD {
    uint256 public value;      // slot 0
    address public owner;      // slot 1
    uint256 public newField;   // slot 2 -- appended at end
}

// BEST PRACTICE: Use storage gaps
contract V1 {
    uint256 public value;
    address public owner;
    uint256[48] private __gap;  // Reserve 48 slots
}
```

**EIP-7201 (Namespaced Storage):**
```solidity
library StorageLib {
    bytes32 constant MAIN_STORAGE_SLOT = 0x...;  // Deterministic

    struct MainStorage {
        uint256 value;
        address owner;
        mapping(address => uint256) balances;
    }

    function getMainStorage() internal pure returns (MainStorage storage s) {
        bytes32 slot = MAIN_STORAGE_SLOT;
        assembly { s.slot := slot }
    }
}
```

```bash
rg -n "__gap|_gap|__reserved" --type sol
rg -n "delegatecall|_implementation|ERC1967|UUPS|TransparentProxy" --type sol
# Compare layouts: forge inspect ContractV1 storage-layout --pretty
```

---

## Constructor vs Initializer in Upgradeable Contracts

A constructor runs only when the implementation is deployed, NOT in the proxy's context.

```solidity
// VULNERABLE: Constructor in upgradeable contract
contract MyTokenV1 is UUPSUpgradeable {
    address public owner;
    constructor() {
        owner = msg.sender;  // Sets in IMPLEMENTATION storage, not proxy
    }
    // When called via proxy, owner is address(0)!
}

// SECURE: Use initializer
contract MyTokenV1 is UUPSUpgradeable, Initializable {
    address public owner;

    /// @custom:oz-upgrades-unsafe-allow constructor
    constructor() { _disableInitializers(); }

    function initialize(address _owner) external initializer {
        owner = _owner;  // Runs in proxy context
    }
}
```

```bash
rg -n "constructor()" --type sol
rg -n "_disableInitializers" --type sol
rg -n "function initialize|function __.*_init" --type sol
```

---

## Solidity 0.8.x Specific Issues

### Unchecked Blocks Bypass Overflow Protection

```solidity
function danger(uint256 x) external pure returns (uint256) {
    unchecked {
        return x + 1;  // Can overflow silently!
    }
}
```

```bash
rg -n "unchecked" --type sol -A 5
```

### Division Before Multiplication (Precision Loss)

```solidity
// VULNERABLE
uint256 result = (amount / totalSupply) * price;  // 0 if amount < totalSupply

// SECURE
uint256 result = (amount * price) / totalSupply;
// Or overflow-safe:
uint256 result = FullMath.mulDiv(amount, price, totalSupply);
```

```bash
rg -n "/ .*\*|\/.*\*" --type sol
```

---

## Post-Cancun EVM Changes

### SELFDESTRUCT (EIP-6780)

Since Dencun (March 2024), `SELFDESTRUCT` no longer destroys contract code or clears storage. It only sends the ETH balance. Metamorphic contract patterns no longer work.

```bash
rg -n "selfdestruct|SELFDESTRUCT" --type sol
# Flag any use -- likely deprecated pattern
```

### Transient Storage (EIP-1153)

The new opcodes `TSTORE`/`TLOAD` keep data for one transaction only, which suits reentrancy guards well.

```solidity
contract TransientReentrancyGuard {
    bytes32 constant LOCK_SLOT = keccak256("reentrancy.lock");

    modifier nonReentrant() {
        assembly {
            if tload(LOCK_SLOT) { revert(0, 0) }
            tstore(LOCK_SLOT, 1)
        }
        _;
        assembly { tstore(LOCK_SLOT, 0) }
    }
    // Gas savings: ~2900 gas vs SSTORE-based (~5000 warm, ~20000 cold)
}
```

```bash
rg -n "tstore|tload|TSTORE|TLOAD" --type sol
```

**Transient storage is per transaction, not per call.** A `tstore` value survives every later call in the same transaction until the transaction ends or the code clears it. In 2026 this caused two exploits. Startale ERC-7579 accounts used a transient flag as the init guard, and a later call in the same transaction re-ran init. zkLink Nova never cleared a transient authenticated hash, and a second call reused it. Clear transient state at the end of the call that sets it, and never use it for a guard that must last only one frame or for longer than one transaction.

Solidity 0.8.28 to 0.8.33 with the IR pipeline could emit `sstore` where `tstore` was meant, or the reverse, when a persistent and a transient variable of the same type were both cleared ("TSTORE Poison", security alert of Feb 18, 2026). Contracts compiled with those versions and `--via-ir` that clear transient variables need a check of the emitted opcodes.

---

## CREATE2 / CREATE3 Deployment Patterns

```solidity
// CREATE2: address = keccak256(0xff, deployer, salt, keccak256(initCode))
// CREATE3: address depends only on deployer + salt (not initCode)

// SECURITY: If salt is user-controlled, include msg.sender to prevent front-running
bytes32 salt = keccak256(abi.encodePacked(msg.sender, userSalt));
```

```bash
rg -n "CREATE2|create2|CREATE3|create3" --type sol
rg -n "keccak256.*0xff|assembly.*create2" --type sol
```

---

## Low-Level Assembly Pitfalls

```solidity
// PITFALL 1: Returndata bomb -- callee returns huge data, OOG on copy
(bool ok, bytes memory data) = target.call("");  // Copies all returndata

// SECURE: Limit returndata copy in assembly
assembly {
    let ok := call(gas(), target, 0, 0, 0, 0, 0)
    if gt(returndatasize(), 0x40) { revert(0, 0) }
    returndatacopy(0, 0, returndatasize())
}

// PITFALL 2: Dirty high bits in address
assembly { addr := x }  // Upper 96 bits might be non-zero
assembly { addr := and(x, 0xffffffffffffffffffffffffffffffffffffffff) }  // Mask

// PITFALL 3: Forgetting to update free memory pointer
assembly {
    let freePtr := mload(0x40)
    let data := freePtr
    mstore(data, 42)
    mstore(0x40, add(freePtr, 0x20))  // MUST update!
}

// PITFALL 4: No overflow checks in assembly
assembly {
    let result := add(a, b)  // No overflow check!
}
```

```bash
rg -n "assembly\s*\{" --type sol
rg -n "returndatasize|returndatacopy" --type sol
```

---

## Memory vs Calldata vs Storage

```solidity
// Storage = reference, modifies state
function updateUser(User storage user) internal { user.balance = 100; }

// Memory = local copy, does NOT modify state
function readUser(User memory user) internal pure { user.balance = 100; /* copy only! */ }

// Calldata = immutable, cheapest for external read-only params
function sum(uint256[] calldata arr) external pure returns (uint256) { /* no copy */ }
```

---

## Narrowing Casts

Solidity 0.8 checks arithmetic, but explicit casts truncate silently. `uint128(x)` keeps the low 128 bits. Notional V1 (Sep 2026, about $1.73M) computed `uint128(balance.abs())` on a debt of exactly 2^128, which became 0, so the free-collateral check passed. The same file used SafeCast elsewhere. Use `SafeCast.toUint128` and grep for raw casts on balances and debts. Contracts on 0.6 or 0.7 have no checked arithmetic at all: Truebit (Jan 2026, about $26.4M) wrapped a bonding-curve price to 0 with an unchecked addition.

```bash
rg -n "\buint(8|16|32|64|96|128|160|192|224)\(" --type sol | rg -v "SafeCast|type\("
rg -n "pragma solidity\s*[\^~>=]*0\.[4-7]\." --type sol
```

---

## Compiler and Toolchain Advisories (2026)

Check the compiler and proving-system versions the contracts were built with against current advisories. No 2026 Solidity or Vyper bug was linked to a loss, but two exploits came from fixes that existed upstream and were never deployed.

| Date | Component | Issue |
|------|-----------|-------|
| Feb 18 | Solidity 0.8.28 to 0.8.33, via-IR | Transient and persistent clearing helpers collide, wrong store opcode emitted |
| Jul 9 | Solidity Yul optimizer | Unsound spill across mutually recursive functions, and an inheritance order reversal |
| Sep 10 | Solidity from 0.8.26 | Named custom-error arguments in `require` encoded in call-site order, fixed in 0.8.37. `delete` on an in-memory bytes element clears the whole word |
| Oct 22 | Solidity Yul optimizer | Stale bookkeeping treats aliased locations as distinct, giving stale loads or dropped stores |
| Nov 19 | Solidity | Copying a storage struct onto a struct that contains it overwrites the source mid-copy |
| Oct 2026 | Vyper 0.3.8 to 0.5.0b1 | Ternary nested-array miscompilation (CVE-2026-114115) |
| Sep 2026 | Barretenberg (Noir) | IPA soundness bug fixed in May. Payy kept an older build and lost 1.92M USDC to a forged proof |
| Aug 2026 | Cosmos EVM | Staking precompile balance underflow. Fix merged in May but not backported, about $5.7M lost across six chains |

Sources: [Solidity security alerts](https://soliditylang.org/blog/category/security-alerts/), [Certora: Payy forged ZK proof](https://www.certora.com/blog/payy-exploit-forged-zk-proof-attack), [Cosmos EVM post-mortem](https://github.com/cosmos/security/blob/main/communications/cosmos_evm_GHSA-7g4w-cg88-2cq2_post_mortem.md).

```bash
rg -n "pragma solidity" --type sol | sort | uniq -c
rg -n "viaIR|via_ir|via-ir" foundry.toml hardhat.config.* 2>/dev/null
```

---

## Consolidated Quick-Reference Grep Patterns

```bash
# === CRITICAL: Reentrancy ===
rg -n "\.call\{value" --type sol
rg -n "\.call\(" --type sol

# === CRITICAL: Access Control ===
rg -n "selfdestruct|delegatecall" --type sol
rg -n "function.*external|function.*public" --type sol

# === CRITICAL: Oracle ===
rg -n "latestRoundData|getPrice|latestAnswer" --type sol

# === HIGH: Arithmetic ===
rg -n "unchecked" --type sol
rg -n "abi\.encodePacked" --type sol
rg -n "/ .*\*" --type sol

# === HIGH: Proxy/Upgrade ===
rg -n "delegatecall|UUPS|ERC1967|TransparentProxy" --type sol
rg -n "constructor()" --type sol
rg -n "_disableInitializers|initializer\b" --type sol
rg -n "__gap|_gap" --type sol

# === HIGH: Token Handling ===
rg -n "transferFrom|safeTransferFrom" --type sol
rg -n "approve\(" --type sol

# === MEDIUM: Frontrunning ===
rg -n "block.timestamp|block.number" --type sol
rg -n "tx.origin" --type sol
rg -n "amountOutMin|minAmountOut|deadline" --type sol

# === MEDIUM: DoS ===
rg -n "for.*\.length|while.*\.length" --type sol
rg -n "push\(" --type sol

# === LOW: Gas ===
rg -n "string public|string private" --type sol
rg -n "memory.*external" --type sol
```

---

## Exploit-to-Pattern Quick Reference

| Exploit | Loss | Root Cause | Key Detection |
|---------|------|-----------|---------------|
| Euler Finance | $197M | Missing health check after collateral reduction | `balance -=` without `checkLiquidity` |
| Curve/Vyper | $70M+ | Broken reentrancy guard (compiler bug) | Custom `nonReentrant`; state after external call |
| KyberSwap | $47M | Tick boundary edge case | `==` comparisons on `sqrtPrice` |
| Mango Markets | $114M | Oracle manipulation + unrealized PnL | `unrealizedPnl` in collateral; spot oracle without TWAP |
| Beanstalk | $182M | Flash-loan governance (no snapshot) | `balanceOf` in vote weight; no timelock |
| Ronin Bridge | $624M | Compromised multisig keys | Low `threshold`; no withdrawal rate limits |
| Wormhole | $326M | Signature verification bypass | External/user-supplied verifier address |
| Nomad Bridge | $190M | Zero-value trusted root after upgrade | Missing zero checks in initializer |
| Notional V1 (2026) | $1.73M | Raw `uint128()` cast truncated debt to 0 | `uint128(` without SafeCast |
| Truebit (2026) | $26.4M | Unchecked addition in a 0.6 bonding curve | `pragma solidity 0.6`, no SafeMath |
| Startale (2026) | ~$3K | Transient init guard reused in the same transaction | `tstore` in an init path |
| zkLink Nova (2026) | $783K | Transient auth hash never cleared | `tstore` with no matching clear |
