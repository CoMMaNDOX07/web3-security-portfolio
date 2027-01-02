# CoMMaNDO

**Independent security researcher. I find vulnerabilities in blockchain clients, virtual machines, compilers and smart contracts.**

[LinkedIn](https://www.linkedin.com/in/hamza-nasser-3a35a8246/) | [Telegram](https://t.me/CoMManDOX07) | Discord `commandooo7` | [Code4rena](https://code4rena.com/@CoMMaNDO) | HackenProof `CoMManDOO`

| 14 | 28 | 1 High, 6 Medium | Ethereum Foundation |
|:---:|:---:|:---:|:---:|
| rewarded bounties | valid reports on clients, VMs and compilers | [Code4rena](https://code4rena.com/@CoMMaNDO), 8 contests | [bug bounty leaderboard](https://github.com/ethereum/ethereum-org-website/pull/19745) |

Open to protocol security, security research and smart contract audit roles.

## The collection

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/collection-dark-tall.svg">
  <source media="(max-width: 600px)" srcset="./assets/collection-light-tall.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/collection-dark.svg">
  <img src="./assets/collection-light.svg" width="100%" alt="Bug collection, 28 specimens by layer. Smart contracts: Reflector V3 H-01, M-01 and M-04, Ekubo M-01, Swafe M-02, Chainlink Medium, Injective Medium. Virtual machine and node core: TON, 12 rewarded. Execution client: Erigon, 5 valid, 2 rewarded. Compiler: Vyper, 2 valid. Consensus clients: Teku and Prysm, 2 valid.">
</picture>

28 of my 35 reports and findings, pinned to the layer where I found them.

## Bug bounties

| Program | Target | Reports | |
|---|---|---|---|
| TON Security Bug Bounty | [TON](./responsible-disclosures/ton/README.md) | 12, all rewarded | node core and virtual machine, C++ |
| Ethereum Foundation | [Erigon](./responsible-disclosures/ethereum/README.md) | 5, 2 rewarded | execution client, Go |
| Ethereum Foundation | [Vyper](./responsible-disclosures/ethereum/README.md) | 2 | smart contract compiler, Python |
| Ethereum Foundation | [Teku](./responsible-disclosures/ethereum/README.md) | 1 | consensus client, Java |
| Ethereum Foundation | [Prysm](./responsible-disclosures/ethereum/README.md) | 4 | consensus client, Go |
| Ethereum Foundation | [Lighthouse](./responsible-disclosures/ethereum/README.md) | 2 | consensus client, Rust |
| Ethereum Foundation | [Nimbus](./responsible-disclosures/ethereum/README.md) | 1 | consensus client, Nim |
| Ethereum Foundation | [Besu](./responsible-disclosures/ethereum/README.md) | 1 | execution client, Java |
| HackenProof | [Aptos Network](./hackenproof/README.md) | 3, not in the totals above | Layer 1 blockchain |

Details stay private until each program allows publication.

## Published findings

<table>
<tr><th width="130">Severity</th><th>Finding</th><th>Protocol</th><th>Code</th></tr>
<tr><td nowrap width="130"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/bug-high-dark.svg"><img src="./assets/bug-high-light.svg" alt="" height="30" align="absmiddle"></picture>&nbsp;High&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td><a href="#h-01-reflector-v3-no-admin-check-on-the-fee-settings">H-01: no admin check on the oracle's fee settings</a></td><td>Reflector V3</td><td>Rust, Soroban</td></tr>
<tr><td nowrap width="130"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/bug-medium-dark.svg"><img src="./assets/bug-medium-light.svg" alt="" height="30" align="absmiddle"></picture>&nbsp;Medium&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td><a href="#m-01-ekubo-storage-collision-in-the-oracle">M-01: storage collision corrupts another token's oracle data</a></td><td>Ekubo</td><td>Solidity</td></tr>
<tr><td nowrap width="130"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/bug-medium-dark.svg"><img src="./assets/bug-medium-light.svg" alt="" height="30" align="absmiddle"></picture>&nbsp;Medium&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td><a href="#m-02-swafe-recovery-reads-the-wrong-list">M-02: account recovery reads the wrong list</a></td><td>Swafe</td><td>Rust, Partisia</td></tr>
<tr><td nowrap width="130"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/bug-medium-dark.svg"><img src="./assets/bug-medium-light.svg" alt="" height="30" align="absmiddle"></picture>&nbsp;Medium&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td><a href="./code4rena/2025-10-reflector-v3/S-459-M-unbounded-fee-scaling-causes-user-overcharge-risk.md">M-01: callers pay for records the oracle never returns</a></td><td>Reflector V3</td><td>Rust, Soroban</td></tr>
<tr><td nowrap width="130"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/bug-medium-dark.svg"><img src="./assets/bug-medium-light.svg" alt="" height="30" align="absmiddle"></picture>&nbsp;Medium&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td><a href="./code4rena/2025-10-reflector-v3/S-457-M-incorrect-twap-fee-scaling-allows-underpayment-exploitation.md">M-04: TWAP queries over many periods are billed as one</a></td><td>Reflector V3</td><td>Rust, Soroban</td></tr>
</table>

### H-01, Reflector V3: no admin check on the fee settings

The comment above `set_invocation_costs_config()` says "Requires admin authorization", and the other admin functions in the oracle call `auth::panic_if_not_admin(e)`. This one wrote straight to storage. Any account could make oracle calls free, or too expensive for anyone to use.

```diff
  // Requires admin authorization
  pub fn set_invocation_costs_config(e: &Env, config: Vec<u64>) {
+     auth::panic_if_not_admin(e);
      set_costs_config(e, &config);
  }
```

[Write-up](./code4rena/2025-10-reflector-v3/S-453-H-missing-admin-check-allows-unauthorized-fee-changes.md) | [Official report](https://code4rena.com/reports/2025-10-reflector-v3)

### M-01, Ekubo: storage collision in the oracle

A token's `Counts` is stored at slot `token`, and its snapshots at `(token << 32) | index`. Nothing separates the two. Calling `expandCapacity()` with `address(0)` writes `1` to slots 0, 1, 2 and so on, over any `Counts` stored there. A comment in the same file says "we know count is always g.t. 0 in the places this is called".

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ekubo-slots-dark.svg">
  <img src="./assets/ekubo-slots-light.svg" width="100%" alt="Oracle storage slots 1 to 8. expandCapacity(address(0), 9) writes 1 to every slot. Slot 5 held another token's Counts. Its count is now 0, so index % count reverts and swaps in its oracle pools stop.">
</picture>

[Write-up](./code4rena/2025-11-ekubo/S-1065-M-unrestricted-expandcapacity-overwrites-oracle-storage-permanently-bricking.md) | [Official report](https://code4rena.com/reports/2025-11-ekubo)

### M-02, Swafe: recovery reads the wrong list

`mark_recovery()` moves a backup from `backups` to `recover`. `recover_backups()` still read `backups`, so the marked backup was the one it could never return. The fix is one word.

```diff
  pub fn recover_backups(&self) -> Vec<&BackupCiphertext> {
-     self.backups.iter().collect()
+     self.recover.iter().collect()
  }
```

[Write-up](./code4rena/2025-11-swafe/S-545-M-recover-backups-returns-stored-backups-ignores-marked-recoveries.md) | [Official report](https://code4rena.com/reports/2025-11-swafe)

## Audit contests

| | Contest | Findings | Stack | |
|---|---|---|---|---|
| Mar&nbsp;2026 | [Chainlink Payment Abstraction V2](./code4rena/2026-03-chainlink-payment-abstraction-v2/README.md) | 1M,&nbsp;tied&nbsp;9th | Solidity | private report |
| Feb&nbsp;2026 | [Injective Peggy Bridge](./code4rena/2026-02-injective-peggy-bridge/README.md) | 1M | Go, Cosmos SDK, Solidity | not published yet |
| Nov&nbsp;2025 | [Garden](./code4rena/2025-11-garden/README.md) | 1L | Solidity, Bitcoin bridge | [report](https://code4rena.com/reports/2025-11-garden) |
| Nov&nbsp;2025 | [Ekubo](./code4rena/2025-11-ekubo/README.md) | 1M,&nbsp;tied&nbsp;6th | Solidity | [report](https://code4rena.com/reports/2025-11-ekubo) |
| Nov&nbsp;2025 | [Swafe](./code4rena/2025-11-swafe/README.md) | 1M, 3L | Rust, Partisia | [report](https://code4rena.com/reports/2025-11-swafe) |
| Nov&nbsp;2025 | [Sequence Transaction Rails](./code4rena/2025-11-sequence-transaction-rails/README.md) | 4L | Solidity | [report](https://code4rena.com/reports/2025-11-sequence-transaction-rails) |
| Oct&nbsp;2025 | [Reflector V3](./code4rena/2025-10-reflector-v3/README.md) | 1H,&nbsp;2M,&nbsp;1L | Rust, Soroban | [report](https://code4rena.com/reports/2025-10-reflector-v3) |
| Oct&nbsp;2025 | [Covenant](./code4rena/2025-10-covenant/README.md) | 1L | Solidity | [report](https://code4rena.com/reports/2025-10-covenant) |

All 21 submissions are in the [Code4rena archive](./code4rena/README.md), with 19 public write-ups.

## Toolkit

| | |
|---|---|
| **Contracts** | Foundry, Hardhat, Slither, Echidna, Medusa |
| **Clients** | Kurtosis, Docker, Go and Rust fuzzing, Semgrep, CodeQL |
| **Languages** | Solidity, Rust, Go, C++, Java, Python, Vyper |
| **Certifications** | CEH, eCTHPv2, eCIR |

I test client bugs on a local Kurtosis devnet, once with the attack and once without it, because an overloaded machine can look exactly like a working attack.

Before Web3 I worked as a SOC analyst and tested web applications on HackerOne.

## Counting

Valid means the program confirmed the bug, even if someone else reported it first. Rewarded means it paid a bounty. Contest findings are counted per bug, not per submission. [Counting and disclosure](./DISCLOSURE.md)
