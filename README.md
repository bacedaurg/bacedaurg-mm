# BACEDAURG-MM — Self-Hosted Rust Market-Making & Volume Engine

Non-custodial, MEV-protected execution engine deployed on your own Linux VPS.
Zero SaaS lock-in, zero third-party key custody.

**Rust Native · Zero-Network Signer · Jito Atomic Bundles · 2–4 Days Deployment**

[Watch 90s Mainnet Demo](#) · [Verify Live Solscan Proof](https://solscan.io/account/CyCwrq1DDRbpHfJdYqfG9WBJRhHmBNZfNgegEth93Uov)

---

## Live Mainnet Proof

90-second screencast: *[link to your uploaded video]*

Verifiable on-chain today:

| What | Proof |
|---|---|
| Atomic Jito Bundle (SELL + BUY + TIP, single slot, 0.0005 SOL tip) | [`4RgWsCmhniZCiUwNMNTVrX2ByYQvohMRQg8qJP6jKf8aoiAtwFAUBFeYifGcjADUrhCV9pD4yvPW9kUFSHqAV511`](https://solscan.io/tx/4RgWsCmhniZCiUwNMNTVrX2ByYQvohMRQg8qJP6jKf8aoiAtwFAUBFeYifGcjADUrhCV9pD4yvPW9kUFSHqAV511) |
| Policy Firewall Reject | `policy violation: program FzFAtwLSSzxhug4sEvUeusLxFdjAS3ByYqgseUYkFpkN not whitelisted` |
| Emergency Drain + Rent Sweep (7/7 ATAs closed, 0.01042 SOL rent reclaimed, workers = 0) | [`solscan.io/account/CyCwrq1DDRbpHfJdYqfG9WBJRhHmBNZfNgegEth93Uov`](https://solscan.io/account/CyCwrq1DDRbpHfJdYqfG9WBJRhHmBNZfNgegEth93Uov) |

---

## Security Architecture — Zero-Trust Model

```mermaid
flowchart LR
    A[amm-engine<br/>networked] -- "Unix Socket 0600" --> B[amm-signer<br/>PrivateNetwork=yes<br/>RAM-locked]
    B --> C[Policy Firewall<br/>pre-signing checks]
    C --> D[Signed TX<br/>Jito Block Engine]
```

1. **Process & Network Isolation.** `amm-signer` compiled with zero HTTP/TLS/network crates (`cargo tree -p signer` clean) and runs under systemd `PrivateNetwork=yes`.
2. **Memory Hardening.** Argon2id + AES-256-GCM encrypted keystore; keys locked in RAM (`mlockall`, `VmLck > 0`), core dumps disabled (`prctl Dumpable: 0`, `RLIMIT_CORE=0`), explicit zeroize after every signature.
3. **Pre-Signing Policy Firewall.** Signer parses raw Solana v0/legacy transactions before unlocking keys and rejects any non-whitelisted program ID, unauthorized destination, or excessive slippage.
4. **100% Client Custody.** Deployed strictly on the client's own VPS; zero telemetry, zero remote backdoors; one-click drain sweeps all tokens and closes ATAs back to Master.

---

## Unit Economics — Cost per $100,000 Volume

Example: Solana (Raydium 0.25% pool, average lot $500–$1,000 per bundle → 100 bundles per $100k volume).

| Cost Component | Mechanics | Per $100k Volume |
|---|---|---|
| DEX Pool Fee | Fixed by target pool (e.g. Raydium 0.25%) | $250 (protocol-level) |
| Jito MEV Protection Tip | 100 atomic bundles × 0.0005 SOL | 0.05 SOL |
| Solana Base TX Fees | 300 tx × 5,000 lamports | 0.0015 SOL |
| ATA Rent (Sub-wallets) | Locked during run, 100% reclaimed on drain | $0 net |
| MEV / Sandwich Bleed | Prevented via atomic Jito bundles (vs 0.5%–2% public mempool loss) | $0 |

Infrastructure (VPS + RPC) is fixed — $50–$150/month, independent of volume.

---

## Deployment Tiers & Retainer

| Feature | **Core — $3,000** | **Pro — $5,000** | **Institutional — $8,500+** |
|---|---|---|---|
| Target Chain / DEX | 1 Chain, 1 DEX (Solana / Raydium or Jupiter) | 1 Chain, Multi-DEX + custom pools | Multi-Chain (Solana + EVM/Base) |
| Sub-Wallets | Up to 25 HD workers | Up to 200 HD workers | Unlimited + multi-strategy runner |
| Execution | Stochastic sizing, Poisson intervals, Jito atomic bundles | + Inventory skew control & price corridor | + Custom hedging / bespoke MM logic |
| Security & Controls | Isolated Rust Signer, Policy Firewall, drain | + Telegram alerts & remote kill-switch | + Full source audit walkthrough & SLA |
| Deployment Time | 2–3 days | 3–4 days | 5–7 days |
| Support (Month 2+) | $350/mo optional | $550/mo optional | $900/mo dedicated |

---

## Operational Flow & Terms

Four management commands end-to-end: `init-keystore` → `fund` → `run` → `drain`.

Terms: 50% upfront, 50% upon verified live mainnet test on client VPS (USDT/USDC). No free custom test runs — all capabilities verified via live Solscan proof above.

Contact (async only): Telegram **[@bacedaurg](https://t.me/bacedaurg)** · X **[@vladbacelaur](https://x.com/vladbacelaur)** · **vlad@bacelaur.com** · X **[@vladbacelaur](https://x.com/vladbacelaur)**
