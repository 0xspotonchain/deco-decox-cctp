# DECOX — Deco Crosschain (CCTP proof)

> Testnet only. Zero real money. Updated 2026-12-21 (GMT+7).

DECOX is the crosschain token proof for DECO: deployed on Arc Testnet, then sent crosschain so the balance split is **99 DECOX on Arc Testnet + 1 DECOX on Base Sepolia**.

## Balances (proof snapshot)

| Chain | Balance | Evidence |
|---|---|---|
| Arc Testnet | **99 DECOX** (total supply 99, 1 holder, 6 decimals) | [DECOX token on Arc explorer](https://explorer.testnet.arc.io/token/0xC46220518A8F57CfB12eD76EDeE1AFa260A38AbE) |
| Base Sepolia | **1 DECOX** | Crosschain transfer below (1 DECOX burned on Arc) |

- Token: **Deco Crosschain (DECOX)**, `CrossChainToken`, 6 decimals
- Arc contract: `0xC46220518A8F57CfB12eD76EDeE1AFa260A38AbE`
- Wallet: `0xF1d949ed9B0b62508203AB0B91Bf01E73309Ad31`

## Proof transactions (Arc Testnet explorer)

1. **First — deploy:** `deployCrossChainToken` on `CrossChainTokenService`, success, block 77334652, Dec 15 2026 02:04:21 (+07:00).
   - https://explorer.testnet.arc.io/tx/0x91cede34587e75fe41a3b421c27ba3bfa4379421cca5d6715ecf21e93ea799be
2. **Last — crosschain transfer:** `crossChainTransfer` on `CrossChainTokenService`, success, block 77336360, Dec 15 2026 02:19:43 (+07:00). **1 DECOX burned** on Arc; 0.253737 USDC routed via FeeManager (0.025373 + 0.228363 USDC splits); tx fee 0.00852875.
   - https://explorer.testnet.arc.io/tx/0x35e54f3d27f5444c8e973d130ec2fc6c9f00985dc7dbab2a22ee3cc1e8852f16

## How to verify

1. Open the Arc token page — total supply reads **99 DECOX**, holders **1**.
2. Open the first tx — method `deployCrossChainToken`, status **Success**.
3. Open the last tx — method `crossChainTransfer`, status **Success**, tokens burnt **1 DECOX**. 100 minted − 1 burned/sent = **99 Arc + 1 Base Sepolia**.

## Links

- Website: https://0xspotonchain.github.io/deco/ (root mirror: https://0xspotonchain.github.io/)
- Profile: https://github.com/0xspotonchain

## Status

- [x] DECOX deployed on Arc Testnet
- [x] 1 DECOX sent crosschain (burn on Arc) → Base Sepolia balance 1
- [x] Balances published on the DECO website (Latest / balances / cards)
- [ ] Next crosschain transfer + destination mint proof link
