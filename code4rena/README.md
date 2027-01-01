# Code4rena

[Portfolio](../README.md) / Code4rena

[CoMMaNDO](https://code4rena.com/@CoMMaNDO) on C4. 8 contests, 21 valid submissions, **1 High, 6 Medium and 10 Low**, counting each bug once.

| | Contest | H | M | L | Submissions | |
|---|---|---:|---:|---:|---:|---|
| Mar&nbsp;2026 | [Chainlink Payment Abstraction V2](./2026-03-chainlink-payment-abstraction-v2/README.md) | 0 | 1 | 0 | 1 | [contest](https://code4rena.com/audits/2026-03-chainlink-payment-abstraction-v2) |
| Feb&nbsp;2026 | [Injective Peggy Bridge](./2026-02-injective-peggy-bridge/README.md) | 0 | 1 | 0 | 1 | [contest](https://code4rena.com/audits/2026-02-injective-peggy-bridge) |
| Nov&nbsp;2025 | [Garden](./2025-11-garden/README.md) | 0 | 0 | 1 | 1 | [report](https://code4rena.com/reports/2025-11-garden) |
| Nov&nbsp;2025 | [Ekubo](./2025-11-ekubo/README.md) | 0 | 1 | 0 | 1 | [report](https://code4rena.com/reports/2025-11-ekubo) |
| Nov&nbsp;2025 | [Swafe](./2025-11-swafe/README.md) | 0 | 1 | 3 | 5 | [report](https://code4rena.com/reports/2025-11-swafe) |
| Nov&nbsp;2025 | [Sequence Transaction Rails](./2025-11-sequence-transaction-rails/README.md) | 0 | 0 | 4 | 4 | [report](https://code4rena.com/reports/2025-11-sequence-transaction-rails) |
| Oct&nbsp;2025 | [Reflector V3](./2025-10-reflector-v3/README.md) | 1 | 2 | 1 | 7 | [report](https://code4rena.com/reports/2025-10-reflector-v3) |
| Oct&nbsp;2025 | [Covenant](./2025-10-covenant/README.md) | 0 | 0 | 1 | 1 | [report](https://code4rena.com/reports/2025-10-covenant) |
| **Total** | | **1** | **6** | **10** | **21** | |

## All submissions

| | Bug | Contest | Submission | In the report |
|---|---|---|---|---|
| H | [`set_invocation_costs_config()` has no admin check, fees](./2025-10-reflector-v3/S-453-H-missing-admin-check-allows-unauthorized-fee-changes.md) | Reflector V3 | S-453 | H-01 |
| H | [`set_invocation_costs_config()` has no admin check, costs](./2025-10-reflector-v3/S-458-H-missing-admin-check-allows-unauthorized-cost-reconfiguration.md) | Reflector V3 | S-458 | H-01 |
| M | [private report](./2026-03-chainlink-payment-abstraction-v2/M-01-private-medium-finding-details-withheld.md) | Chainlink Payment Abstraction V2 | private | |
| M | [report not published yet](./2026-02-injective-peggy-bridge/README.md) | Injective Peggy Bridge | private | |
| M | [`expandCapacity()` overwrites oracle storage](./2025-11-ekubo/S-1065-M-unrestricted-expandcapacity-overwrites-oracle-storage-permanently-bricking.md) | Ekubo | S-1065 | M-01 |
| M | [`recover_backups()` returns the wrong list](./2025-11-swafe/S-545-M-recover-backups-returns-stored-backups-ignores-marked-recoveries.md) | Swafe | S-545 | M-02 |
| M | [fee uses the raw `periods`, the loader caps at 20](./2025-10-reflector-v3/S-459-M-unbounded-fee-scaling-causes-user-overcharge-risk.md) | Reflector V3 | S-459 | M-01 |
| M | [`prices()` charges for records it never returns](./2025-10-reflector-v3/S-463-M-overcharging-occurs-because-records-exceed-capped-limit.md) | Reflector V3 | S-463 | M-01 |
| M | [`x_prices()` charges for records it never returns](./2025-10-reflector-v3/S-464-M-x-prices-overcharges-requested-records-exceeding-cap.md) | Reflector V3 | S-464 | M-01 |
| M | [`twap()` always charges for 1 period](./2025-10-reflector-v3/S-457-M-incorrect-twap-fee-scaling-allows-underpayment-exploitation.md) | Reflector V3 | S-457 | M-04 |
| L | [`recover()` uses `.transfer()`, fails for contract wallets](./2025-11-garden/S-156-L-transfer-to-contracts-can-permanently-lock-eth.md) | Garden | S-156 | |
| L | [threshold not checked again after bad shares are dropped](./2025-11-swafe/S-548-L-threshold-uses-unverified-shares-breaking-recovery-correctness.md) | Swafe | S-548 | |
| L | [backups can't be decrypted after two key rotations](./2025-11-swafe/S-547-L-old-backups-undecryptable-after-multiple-key-rotations.md) | Swafe | S-547 | |
| L | [`decrypt_share()` only tries the last old key](./2025-11-swafe/S-546-L-old-backups-break-after-multiple-key-rotations.md) | Swafe | S-546 | |
| L | [`upload_msk` overwrites an existing email association](./2025-11-swafe/S-538-L-unauthorized-email-association-overwrite-allows-recovery-hijack.md) | Swafe | S-538 | |
| L | [`depositToIntent()` emits the requested amount, not the received one](./2025-11-sequence-transaction-rails/S-112-L-events-misreport-deposits-for-rebasing-tokens.md) | Sequence | S-112 | |
| L | [`injectSweepAndCall()` breaks with fee-on-transfer tokens](./2025-11-sequence-transaction-rails/S-108-L-injectsweepandcall-miscalculates-received-tokens-causing-reverts.md) | Sequence | S-108 | |
| L | [public `injectAndCall()` spends the router's own balance](./2025-11-sequence-transaction-rails/S-104-L-public-injectandcall-allows-full-router-asset-drain.md) | Sequence | S-104 | |
| L | [anyone can drain ERC20 left on the router](./2025-11-sequence-transaction-rails/S-102-L-unrestricted-erc20-sweep-allows-router-balance-drain.md) | Sequence | S-102 | |
| L | [`fixed_div_floor()` can scale the divisor down to 0](./2025-10-reflector-v3/S-462-L-divisor-scaling-causes-zero-panic-and-incorrect-floor.md) | Reflector V3 | S-462 | |
| L | [aToken price stays positive when the market is undercollateralized](./2025-10-covenant/L-01-undercollateralized-atoken-may-be-incorrectly-priced-as-positive.md) | Covenant | S-554 | |

## Counting

Same bug, counted once:

- Reflector V3: S-453 and S-458 are H-01. S-459, S-463 and S-464 are M-01.
- Swafe: S-546 and S-547 are the same key rotation bug.

Highs and Mediums show on [my C4 profile](https://code4rena.com/@CoMMaNDO), and the Reflector V3, Ekubo and Swafe reports credit me by name. The Lows come from my own submission records.
