# TokenFlow Contracts

Smart contract implementation for [TokenFlow Protocol](https://github.com/TokenFlow-Labs).

## Phase 1 Contracts

| Contract | Description |
|----------|-------------|
| **Vault** | Stablecoin custody contract — deposit, withdraw, balance query |
| **Settlement** | Settlement contract — receipt verification, batch transfer |

## Phase 2 Contracts (Planned)

| Contract | Description |
|----------|-------------|
| **Pricing Engine** | Dynamic pricing engine — compute real-time price from utilization |

## Tech Stack

- Solidity ^0.8.x
- Foundry (build, test, deploy)
- OpenZeppelin (security base library)

## Security Principles

- **Vault**: Only the user can withdraw their own balance; providers can only receive payment through Settlement
- **Settlement**: Every settlement verifies provider signature and price consistency
- **Timelock**: All contract upgrades require a timelock (≥ 48h)

## Related Repositories

| Repository | Description |
|------------|-------------|
| [spec](https://github.com/TokenFlow-Labs/spec) | Protocol specification & interface definitions |
| [gateway](https://github.com/TokenFlow-Labs/gateway) | Provider gateway |
| [sdk](https://github.com/TokenFlow-Labs/sdk) | User SDK |
