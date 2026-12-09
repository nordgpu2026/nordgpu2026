<div align="center">

<a href="https://nordgpu.trade">
  <img src="./assets/nordgpu-banner.svg" alt="NORDGPU.TRADE — Raw BF16 Compute Trading Desk" width="100%" />
</a>

</div>

---

### Compute Desk & Open Tooling

**[nordgpu.trade](https://nordgpu.trade)** is an independent European **BF16** GPU compute desk on the **FLOP Public Testnet** — paired with open-source, zero-dependency agent tooling so AI engineers can discover, cryptographically verify, and settle verifiable inference sessions directly.

- **Live Monochrome Compute Desk** → [`nordgpu.trade`](https://nordgpu.trade) — live 64-slot hardware matrix, interactive workload quote desk, and real-time signed standing offer receipt inspector.
- **Zero-Dependency MCP Server** → [`nordgpu-agent-kit`](https://github.com/nordgpu2026/nordgpu-agent-kit) — plug FLOP Testnet GPU discovery & `/session/info-proof` verification straight into Claude Code, Cursor, or Windsurf over stdio JSON-RPC.
- **Zero-Trust Attestation Benchmarker** → [`flop-attest-bench.mjs`](https://github.com/nordgpu2026/nordgpu-agent-kit/blob/main/scripts/flop-attest-bench.mjs) — verifies `measured_root === model_hash`, BF16 precision, signed standing offers, slot availability, and multi-sample RTT across any FLOP indexer.

---

### Live Calibrated Silicon

> Resolve live slots & standing offers dynamically via [`/live.json`](https://nordgpu.trade/live.json) or [`/miners.json`](https://nordgpu.trade/miners.json).

| Unit | Model | Precision | Hardware / Locale | Calibration | Direct Endpoint |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `nordgpu-01` | `qwen/qwen3-4b` | `BF16` (`40,960` ctx) | `RTX 3090 (24 GB)` · EU (FR) | Active (`v2`) | `https://01.nordgpu.trade` |
| `nordgpu-02` | `qwen/qwen3-14b` | `BF16` (`40,960` ctx) | `RTX 6000 Ada (48 GB)` · EU (DE) | Active (`v1`) | `https://02.nordgpu.trade` |

---

### Protocol Index

`INDEX //` [`/live.json`](https://nordgpu.trade/live.json) · [`/miners.json`](https://nordgpu.trade/miners.json) · [`/api/session-offers`](https://nordgpu.trade/api/session-offers) · [`/pick`](https://nordgpu.trade/pick) · [`/SKILL.md`](https://nordgpu.trade/SKILL.md) · [`/llms.txt`](https://nordgpu.trade/llms.txt) · [`/openapi.json`](https://nordgpu.trade/openapi.json) · [`/.well-known/agent.json`](https://nordgpu.trade/.well-known/agent.json)

---

<sub>NORDGPU.TRADE // Independent European Operator // Unaffiliated with Flop Labs // FLOP Public Testnet Only</sub>
