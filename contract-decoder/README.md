# Contract Decoder

Recovers the attack surface of a deployed smart contract when you have no source code. It covers Solana `.so` programs and EVM bytecode, and is built for bug bounty recon and for checking that a deployed binary matches its published source.

## What It Recovers

| Target | Output | Method |
|--------|--------|--------|
| Solana (Anchor) | Instruction names | `Instruction: <Name>` log strings in `.rodata` |
| Solana (Anchor) | Instruction and account discriminators | `sha256("global:<snake_case>")[..8]`, `sha256("account:<PascalCase>")[..8]` |
| Solana | PDA seed candidates, error messages | `strings` and `objdump` on `.rodata` |
| Solana (Anchor) | Full IDL, when published | `anchor idl fetch` |
| Solana | Live account layout and owner | `solana account`, discriminator match |
| EVM | Function selectors and their signatures | `cast selectors`, 4byte.directory |
| EVM | Opcodes, decompiled source | `cast disassemble`, `heimdall decompile` |
| EVM | Verified source, when published | `cast etherscan-source` |
| Both | Deployed build vs source | `shasum` on a local build, `solana-verify` |

## Workflow

1. Recon: dump the program or bytecode and fetch any published IDL or verified source.
2. Instruction or function discovery: strings, discriminators, selectors.
3. Account and storage discovery: live account data on Solana, storage reads on EVM.
4. Cross-reference: list state-changing entry points, privileged operations and missing checks, then hand off to an audit skill.

## Requirements

| Chain | Tools |
|-------|-------|
| Solana | `solana` CLI, `anchor` CLI, `objdump` (llvm-objdump on macOS), `python3`, `shasum` |
| EVM | `cast` (Foundry), `heimdall` (optional), a block explorer API key for verified source |

## Limits

- Instruction names come from Anchor log strings. Native and Pinocchio programs have no standard discriminator, so you recover their dispatch from the disassembly by hand.
- An on-chain IDL may be stale. Compare it with the strings in the deployed binary.
- 4byte lookups return candidate signatures. Two functions can share a selector, so confirm against the bytecode.

## Related Skills

- [solana-security-audit](../solana-security-audit/README.md): audit what you decoded on Solana
- [evm-contract-audit](../evm-contract-audit/README.md): audit what you decoded on EVM
- [solana-best-practices](../solana-best-practices/README.md): Solana development patterns

## References

- [Anchor IDL](https://www.anchor-lang.com/docs/basics/idl)
- [Foundry `cast` reference](https://getfoundry.sh/cast/reference/cast)
- [heimdall-rs](https://github.com/Jon-Becker/heimdall-rs)
- [solana-verify](https://github.com/Ellipsis-Labs/solana-verifiable-build)
- [4byte.directory](https://www.4byte.directory/)
