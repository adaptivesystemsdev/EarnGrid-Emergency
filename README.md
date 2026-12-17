# EarnGrid — emergency withdrawal

A single self-contained page that withdraws your USDC from the [EarnGrid](https://earngrid.site)
vault on Base **with nothing but your wallet and a public RPC**: no earngrid.site, no indexer,
no CDN.

🔗 **Live:** https://adaptivesystemsdev.github.io/EarnGrid-Emergency/

It is the same file earngrid.site serves at [`/emergency.html`](https://earngrid.site/emergency.html),
published here so it stays reachable if the site is down. **Save it to disk and it still works
from `file://`.**

## What it does

1. Connects any browser wallet (EIP-6963: MetaMask, Rabby, Coinbase Wallet, …) on Base (8453).
2. Reads your position straight from the vault: shares, value, and how much can be withdrawn now.
3. **Withdraw everything** — `redeem(shares, you, you, minAssets)` with an onchain floor of
   `previewRedeem × 99.5%`, so the transaction reverts rather than pay out less.

Viem is bundled and inlined (no `<script src>`), reads go through keyless public RPCs
(publicnode → Tenderly → mainnet.base.org), and the transaction is signed by your wallet.

## Contracts (v3, Base mainnet)

| Contract | Address |
|---|---|
| BlendedVault v3.0.0 (bvUSDC) | [`0xd3f4b7044ee61F38541668d5FBcdCbd6cb90D745`](https://basescan.org/address/0xd3f4b7044ee61F38541668d5FBcdCbd6cb90D745) |
| USDC | [`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`](https://basescan.org/address/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913) |

The v2 vault (`0xbDacA8B7…`) is permanently paused and is not served by this page.

## No browser? Use `cast`

Withdrawals are never paused by the TVL cap. With [Foundry](https://getfoundry.sh) and any Base RPC:

```bash
VAULT=0xd3f4b7044ee61F38541668d5FBcdCbd6cb90D745
RPC=https://base-rpc.publicnode.com
ME=<your address>
SHARES=$(cast call $VAULT "maxRedeem(address)(uint256)" $ME --rpc-url $RPC | cut -d' ' -f1)
cast send $VAULT "redeem(uint256,address,address)" $SHARES $ME $ME --rpc-url $RPC --interactive
```

Or on BaseScan: *Contract → Write Contract → `redeem`* with the same three values.

---

Docs and links: [EarnGrid-Docs](https://github.com/adaptivesystemsdev/EarnGrid-Docs)
