# DeFi Protocol-Specific Vulnerability Patterns

Patterns grouped by protocol type: AMM/DEX, lending and bridge. Each pattern has vulnerable code, secure code and detection heuristics.

---

## AMM / DEX Patterns

### Sandwich Attack / Missing Slippage Protection

**Severity**: HIGH

The attacker front-runs a swap by buying the token, which raises the price. The victim swaps at the inflated price, and the attacker back-runs by selling.

```solidity
// VULNERABLE: No slippage protection
function swap(address tokenIn, uint256 amountIn) external returns (uint256 amountOut) {
    amountOut = getAmountOut(amountIn);
    IERC20(tokenIn).transferFrom(msg.sender, address(this), amountIn);
    IERC20(tokenOut).transfer(msg.sender, amountOut);
}

// SECURE: Minimum output + deadline
function swap(
    address tokenIn,
    uint256 amountIn,
    uint256 amountOutMin,  // Slippage protection
    uint256 deadline        // Prevent stale txs
) external returns (uint256 amountOut) {
    require(block.timestamp <= deadline, "expired");
    amountOut = getAmountOut(amountIn);
    require(amountOut >= amountOutMin, "slippage");
    IERC20(tokenIn).transferFrom(msg.sender, address(this), amountIn);
    IERC20(tokenOut).transfer(msg.sender, amountOut);
}
```

```bash
# Find swaps without slippage protection
rg -n "function swap|function exchange" --type sol
# Verify each has minAmountOut/amountOutMin parameter
rg -n "amountOutMin|minAmountOut|minimumOut|slippage" --type sol
```

### JIT (Just-In-Time) Liquidity

An LP adds concentrated liquidity just before a large swap and removes it right after. The LP collects fees without carrying impermanent loss over time, and takes that value from passive LPs.

Mitigation: require a minimum LP duration before fees accrue.

### Price Manipulation via Low-Liquidity Pools

```solidity
// VULNERABLE: Using spot price from a pool as an oracle
function getPrice(address token) external view returns (uint256) {
    (uint112 reserve0, uint112 reserve1,) = pair.getReserves();
    return reserve1 * 1e18 / reserve0;  // Manipulable with flash loans
}

// SECURE: Use Uniswap V3 TWAP or Chainlink
function getPrice(address token) external view returns (uint256) {
    (int24 arithmeticMeanTick,) = OracleLibrary.consult(pool, TWAP_PERIOD);
    return OracleLibrary.getQuoteAtTick(arithmeticMeanTick, 1e18, token0, token1);
}
```

---

## Lending-Specific Patterns

### Oracle Staleness

```solidity
// VULNERABLE: Not checking oracle freshness
function getPrice(address token) external view returns (uint256) {
    (, int256 price,, uint256 updatedAt,) = priceFeed.latestRoundData();
    return uint256(price);  // Could be hours/days old
}

// SECURE: Check staleness, sequencer, and bounds
function getPrice(address token) external view returns (uint256) {
    (uint80 roundId, int256 price,, uint256 updatedAt, uint80 answeredInRound) =
        priceFeed.latestRoundData();

    require(price > 0, "negative price");
    require(updatedAt != 0, "round not complete");
    require(answeredInRound >= roundId, "stale round");
    require(block.timestamp - updatedAt <= STALENESS_THRESHOLD, "stale price");

    // On L2s (Arbitrum, Optimism), also check sequencer uptime
    (, int256 answer,, uint256 startedAt,) = sequencerFeed.latestRoundData();
    require(answer == 0, "sequencer down");
    require(block.timestamp - startedAt > GRACE_PERIOD, "grace period");

    return uint256(price);
}
```

```bash
# Find Chainlink usage without staleness checks
rg -n "latestRoundData" --type sol
rg -n "updatedAt|staleness|STALE|heartbeat" --type sol
# Check for sequencer feed on L2
rg -n "sequencer|SEQUENCER" --type sol
```

### Bad Debt / Liquidation Cascades

```solidity
// VULNERABLE: No bad debt socialization
function liquidate(address borrower, uint256 repayAmount) external {
    uint256 collateralValue = getCollateralValue(borrower);
    uint256 debtValue = getDebtValue(borrower);
    // No mechanism to handle collateralValue < debtValue
}

// SECURE: Bad debt socialization mechanism
function liquidate(address borrower, uint256 repayAmount) external {
    // ... liquidation logic ...
    uint256 remainingDebt = getDebtValue(borrower);
    uint256 remainingCollateral = getCollateralValue(borrower);

    if (remainingCollateral == 0 && remainingDebt > 0) {
        _socializeBadDebt(borrower, remainingDebt);
    }
}

function _socializeBadDebt(address borrower, uint256 badDebt) internal {
    if (insuranceFund >= badDebt) {
        insuranceFund -= badDebt;
    } else {
        uint256 totalDeposits = getTotalDeposits();
        exchangeRate -= (badDebt * 1e18) / totalDeposits;
    }
    _clearDebt(borrower);
}
```

---

## Bridge-Specific Patterns

### Cross-Chain Replay

```solidity
// VULNERABLE: Message doesn't include chain ID
struct Message {
    address sender;
    address recipient;
    uint256 amount;
    uint256 nonce;
    // Missing: sourceChainId, destinationChainId
}

// SECURE: Include chain IDs and use EIP-712 structured data
struct Message {
    uint16 sourceChainId;
    uint16 destinationChainId;
    address sender;
    address recipient;
    uint256 amount;
    uint256 nonce;
}

function processMessage(Message calldata msg, bytes calldata proof) external {
    require(msg.destinationChainId == block.chainid, "wrong chain");
    bytes32 hash = keccak256(abi.encode(
        DOMAIN_SEPARATOR,
        msg.sourceChainId,
        msg.destinationChainId,
        msg.sender,
        msg.recipient,
        msg.amount,
        msg.nonce
    ));
    require(!processedMessages[hash], "already processed");
    processedMessages[hash] = true;
    // ... verify proof and execute
}
```

```bash
# Find bridge message structs without chain IDs
rg -n "struct.*Message|struct.*Payload" --type sol
rg -n "chainId|chainid|block.chainid" --type sol
rg -n "processedMessages|usedNonces|consumed" --type sol
```

---

## MEV Patterns

### Frontrunning Detection

```bash
# Find functions vulnerable to frontrunning
rg -n "function claim|function bid|function buy|function mint" --type sol
# Find missing deadline/slippage
rg -n "amountOutMin|minAmountOut|deadline" --type sol
```

Mitigation: use commit-reveal schemes for high-value operations. Do not trust non-finalized blocks for irreversible actions.

---

## Vault & Share Accounting Patterns (2026)

Small vaults lost money to share math more often than to any other code bug in 2026. Check each of these:

| Check | 2026 case |
|-------|-----------|
| `totalAssets()` counts every asset the vault holds, including small or dust positions | K3 sBOLD: collateral below a threshold was left out, so shares minted cheap |
| Array inputs match the asset count (`amounts.length == tokens.length`) | ACryptoS: a one-element array valued holdings in token0 only |
| Every exit path reduces the same recorded quantities once | UNCX: `release()` skipped the deposit, `cancel()` deducted it again |
| A burn clamped to the caller's balance also clamps what it records | Zentra: `_burn(user, 0)` still recorded the full repayment |
| Public fee or index updates cannot be looped against issue and redeem | Set Protocol: public `actualizeFee()` rounded up with `divCeil` |
| Rewards snapshot reward debt at deposit | AlpsCon: a flash-loaned stake claimed past rewards |

```bash
rg -n "function totalAssets" --type sol -A 25
rg -n "uint256\[\] (calldata|memory) amounts" --type sol -A 10 | rg -n "length"
rg -n "function (actualize|accrue|update|sync)\w*\(\) (external|public)" --type sol
```

---

## Lending: Thin Collateral and Donations (2026)

Tectonic ($120M borrowed, rolled back), Moonwell MAMO ($9.1M bad debt) and Venus THE ($2.15M) repeated the same shape: a thin-liquidity token listed as collateral, its price pushed up in one transaction, then borrowed against. Moonwell's supply cap only checked mint inputs, so a direct transfer to the market raised the exchange rate 3.68x past the cap.

- Cap collateral by market depth, not only by a fixed supply cap.
- Measure the cap against the market's real balance, not against minted amounts, or donations bypass it.
- Block borrowing and re-supplying the same asset in one transaction.
- Bound how far the oracle price can move per block, and use a TWAP for thin assets.
- Treat each oracle change through governance as a code change: review and test the price it gives on a fork (Moonwell cbETH, Feb 2026).

```bash
rg -n "supplyCap|borrowCap|collateralFactor" --type sol -B 3 -A 6
rg -n "getCash|balanceOf\(address\(this\)\)" --type sol -A 4 | rg -n "exchangeRate|totalSupply"
```

---

## Bridge Mint Caps and Pauses (2026)

Every 2026 bridge drain that started with one key or one verifier (KelpDAO, Fusionist, Ankr, Gonka, The Sandbox) ran to the full reserve because nothing bounded it. Chainflip (Nov 2026) shows a threshold signer set fails the same way once its key shares leak: about $12.6M left the Bitcoin and Ethereum vaults, and more BTC was taken three hours after the first key rotation. Fusionist's 1:1 redemption then let traders empty the source-chain reserve with the crashed tokens.

- Per-window mint and release caps per token.
- A pause that a separate guardian key can trigger.
- Redemption limits on the source chain that track supply on the destination chain.
- A key rotation runbook that moves every vault and address the old key controls, then checks none is still reachable (Chainflip lost 10.48 BTC after its first rotation).

See vector #13 in [VULNERABILITY_PATTERNS.md](VULNERABILITY_PATTERNS.md) for message binding.

---

## Tax Tokens That Burn From the Pair (BSC)

A tax token whose `_transfer` burns tokens from the AMM pair and calls `pair.sync()` mid-transfer lets an attacker set the pair's reserve. TENDRIL (Nov 2026, about $555K) burned from the pair and synced before the seller's tokens were credited, locking the reserve at 6,678 wei against 4.42M USDT. NEM, RWC, LOOPSDAO and others fell to the same pattern, and BSC sees one almost every week.

```bash
rg -n "function _transfer" --type sol -A 40 | rg -n "sync\(\)|_burn\(.*pair|balanceOf\(pair"
```

Never burn from or `sync()` a pair inside a token transfer. When integrating, treat a token that does as able to move the pool price on any transfer.

---

## Governance Capture (2026)

Beanstalk (2022) used a flash loan. In 2026 attackers mostly bought cheap votes:

| Case | Weakness |
|------|----------|
| X100 (Oct, $4.85M) | Treasury seats awarded by token balance at election time, no snapshot, flash-loanable |
| Yapeswap (Oct) | Quorum of 0, a vote of 0.000055% of supply took the `feeToSetter` role |
| Term Finance (Aug, $8.5M) | Majority of a thinly held governance token bought cheaply |
| Hifi (Oct) | Last-minute votes passed a proposal that swept collateral and minted 25M HIFI |

- Voting weight from a checkpoint taken before the proposal (`getPastVotes`), never from `balanceOf`.
- Quorum set against the cost to buy it, and never 0.
- A timelock on execution plus a veto, so a captured vote leaves time to respond.

```bash
rg -n "quorum|getVotes|getPastVotes|balanceOf\(.*voter" --type sol -B 2 -A 4
```
