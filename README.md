# TokenFlow Contracts

TokenFlow Protocol 链上合约实现。

## Phase 1 合约

| 合约 | 说明 |
|------|------|
| **Vault** | 用户稳定币托管合约 — 充值、提现、余额查询 |
| **Settlement** | 结算合约 — 凭证验证、批量转账 |

## Phase 2 合约（规划中）

| 合约 | 说明 |
|------|------|
| **Pricing Engine** | 动态定价引擎 — 根据利用率计算实时价格 |

## 技术栈

- Solidity ^0.8.x
- Foundry（构建、测试、部署）
- OpenZeppelin（安全基础库）

## 安全原则

- Vault：用户资金仅用户本人可提取，供应商只能通过 Settlement 结算获得付款
- Settlement：每笔结算需验证供应商签名与价格一致性
- 所有合约升级需经时间锁（≥ 48h）
