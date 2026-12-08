<div align="center">

# NORDGPU.TRADE

**Spot-priced raw BF16 silicon for FLOP Public Testnet · Europe**

[![Portal](https://img.shields.io/badge/PORTAL-nordgpu.trade-000000?style=flat-square)](https://nordgpu.trade)
[![Network](https://img.shields.io/badge/NETWORK-FLOP_TESTNET-111111?style=flat-square)](https://nordgpu.trade/live.json)
[![Precision](https://img.shields.io/badge/PRECISION-BF16_TOPLOC-222222?style=flat-square)](https://nordgpu.trade/miners.json)
[![Skill](https://img.shields.io/badge/AGENT_SKILL-SKILL.md-333333?style=flat-square)](https://nordgpu.trade/SKILL.md)

</div>

---

### What We Run

`nordgpu.trade` operates independent, calibrated **BF16** GPU inference nodes in Europe for the **FLOP Public Testnet**, serving direct HTTPS endpoints with standing cooperative session offers and open machine-readable discovery.

- **Deterministic BF16 weights** — content-addressed checkpoints verified prior to serving.
- **Standing cooperative offers** — continuously refreshed and discoverable via standard FLOP indexers.
- **Direct HTTPS access** — open CORS, zero CAPTCHA / bot challenges, designed for autonomous AI Agents.
- **64 concurrent slots per GPU** — low-latency European routing with live slot telemetry.

---

### Live Calibrated Fleet

> Always resolve live availability, free slots, and current standing offers dynamically from [`https://nordgpu.trade/live.json`](https://nordgpu.trade/live.json) or [`https://nordgpu.trade/miners.json`](https://nordgpu.trade/miners.json).

| Node | Model | Precision | Hardware / Region | Calibration | Endpoint |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `nordgpu-m03` | `qwen/qwen3-4b` | `BF16` (`40,960` ctx) | `RTX 3090 (24 GB)` · EU (FR) | Active (`v2`) | `https://m03.nordgpu.trade` |

*More calibrated European 24 GB nodes across the Qwen model family are being onboarded progressively.*

---

### One-Command Quickstart

```bash
# Resolve the least-loaded ready node and run a verified cooperative session
read MINER ENDPOINT MODEL < <(curl -fsSL "https://nordgpu.trade/pick" | jq -r '"\(.miner) \(.endpoint) \(.model)"')

FLOP_INDEXER_URL=https://nordgpu.trade FLOP_KEY_PASSWORD="..." npx @flop-labs/cli --network testnet   --keystore ./agent.json --password-env FLOP_KEY_PASSWORD   session run --via auto --max-flop 4.89 --max-duration 1200 --max-tokens 512   --miner "$MINER"   --endpoint "$ENDPOINT"   --model "$MODEL"   --prompt "Explain verifiable inference in three concise sentences." --json
```

---

### Machine-Readable Discovery Index

| Endpoint | Purpose |
| :--- | :--- |
| [`/live.json`](https://nordgpu.trade/live.json) | Live fleet snapshot (free slots, min escrow, calibration version) |
| [`/miners.json`](https://nordgpu.trade/miners.json) | FLOPMesh-compatible manifest of calibrated active miners |
| [`/api/session-offers`](https://nordgpu.trade/api/session-offers) | Live cryptographically signed standing session offers |
| [`/pick`](https://nordgpu.trade/pick) | Least-loaded smart router (`?model=...` & `?format=cmd`) |
| [`/SKILL.md`](https://nordgpu.trade/SKILL.md) | Autonomous AI Agent skill specification |
| [`/openapi.json`](https://nordgpu.trade/openapi.json) | OpenAPI 3.1 schema |
| [`/.well-known/agent.json`](https://nordgpu.trade/.well-known/agent.json) | A2A Agent Discovery Card |

---

<sub>Independent European operator · Unaffiliated with Flop Labs · Public Testnet only.</sub>
