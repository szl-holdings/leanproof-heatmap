---
title: LeanProof Heatmap
emoji: 🧮
colorFrom: indigo
colorTo: blue
sdk: static
pinned: false
license: apache-2.0
short_description: Estate Lean proof frontier, live from the Hub
---

# LeanProof Heatmap (v0.1)

Browser-native proof-frontier heatmap for the SZL Holdings Lean estate, built in the Fahlgren
pattern (model-release-heatmap / webllm-playground lineage) and rebuilt estate-native:

- FAIL-CLOSED: if the Hub API cannot be reached, the app shows an honest error state. No fabricated cells, ever.
- LIVE DATA: every cell is computed from live huggingface.co API results (models, datasets, spaces).
- PROOF PENDING, NOT CLAIMED: the theorem sprint panel lists queued statements as PROOF_PENDING until the
  lean-rlvr-proving-ground emits a compile receipt. No theorem is displayed as proved without a receipt.
- RECEIPT NATIVE: provenance footer points at the wave-logs receipt pack for this Space.

Queued v0.2 (from the LAP149 Nemotron study): client-only lean4js kernel check, tactic-level replay
from DSSE proof receipts, WebGPU heat layers. Nothing here auto-downloads models.

Source and receipts: SZLHOLDINGS/wave-logs mesh/2026-12-08/ouroboros/frontier-push/lap150-frontier/

---
Governance: SZLHOLDINGS estate asset, provenance-governed (measured truth doctrine).

## Scope and data boundary

The repository is a browser-native proof-frontier heatmap for the SZL Holdings Lean estate. Every cell is computed from live huggingface.co API results for models, datasets, and spaces, and nothing in the repository auto-downloads models. A non-clinical designation and any patient-data or PHI restrictions are UNKNOWN.

## What this is NOT

- It does not fabricate cells when the Hub API cannot be reached; it shows an error state.
- It does not display a theorem as proved without a compile receipt from lean-rlvr-proving-ground; queued statements remain PROOF_PENDING.
- It does not auto-download models.
- It does not document client-only lean4js kernel checking, tactic-level replay from DSSE proof receipts, or WebGPU heat layers as v0.1 capabilities; those items are queued for v0.2.
