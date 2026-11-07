# OntoGuard

**Scaling Safe Physical Autonomy via One Deterministic Ontological World Model**

[![License](https://img.shields.io/badge/SDK_License-Apache_2.0-slate.svg)](LICENSE)
[![Release](https://img.shields.io/badge/Release-v0.3.0-blue.svg)](https://github.com/org/ontoguard/releases)
[![Latency](https://img.shields.io/badge/Verification_Latency-0.38ms_@_1_Core-success.svg)](STATUS.md)
[![Throughput](https://img.shields.io/badge/Parallel_Throughput-62x_vs_MuJoCo_Rollout-success.svg)](STATUS.md)
[![Benchmark](https://img.shields.io/badge/Corpus-0_Escapes_%2F_128,000_Trajectories-success.svg)](STATUS.md)

[Interactive Demo (`/demo`)](https://org.github.io/ontoguard/demo) | [Engineering Status (`STATUS.md`)](STATUS.md) | [Tensor & MCP Contracts](ARCHITECTURE.md) | [Enterprise & Defense Licensing](mailto:engineering@your-domain.com)

---

## Abstract

Scaling Vision-Language-Action (VLA) models, LLM planners, and whole-body controllers across diverse physical environments is bottlenecked by runtime safety verification. Current pipelines either rely on unverified open-loop execution—resulting in catastrophic hardware failures—or brute-force Monte Carlo physics rollouts at runtime, which require cluster-scale compute and introduce prohibitive latency (`>25ms`).

**OntoGuard** amortizes physical safety and policy verification across tasks using a single **Context-Conditioned Ontological World Model (`libontoguard`)**. Conditioned on real-time spatial-semantic state and latent environmental context $\xi$ (surface traction, payload inertia, regulatory keep-out bounds), OntoGuard projects short-horizon kinodynamic envelopes and returns **structured causal gradients** to the planner in **0.38 ms on a single CPU thread**—operating **>60× faster** than parallel simulator rollouts while achieving **0 policy escapes across 128,000 adversarial trajectory evaluations**.

---

## Visual Verification Grammar (Reference Intent vs. Verified Execution)

<div align="center">
  <img src="docs/assets/ghost_vs_solid_comparison.mp4" alt="Reference Ghost vs Verified Solid Execution" width="100%"/>
  <p><i><b>Translucent Red Ghost:</b> Unconstrained VLA/planner trajectory (violates low-traction stability cone at t = +0.6s).<br/>
  <b>Solid Robot:</b> OntoGuard-verified policy execution on Unitree Go2 & G1 (intercepted in 0.38ms; resolved via 3-attempt causal feedback).</i></p>
</div>

---

## Why OntoGuard Scales: Three Structural Properties

1. **Amortized Environmental Context ($\xi$) Across Tasks:**
   Whether an autonomous platform is executing warehouse pallet transport (ISO 10218) or comms-denied tactical reconnaissance (MIL-STD-882E), the underlying rigid-body, contact, and spatial deconfliction laws remain invariant. OntoGuard encodes these invariants once inside a compiled verification kernel conditioned on context vector $\xi$, eliminating per-task safety retuning.
2. **62× Verification Throughput Over Brute-Force Simulation:**
   Evaluating candidate action sequences inside standard physics engines requires costly contact-solver integration. OntoGuard's compiled envelope projection evaluates single-agent trajectories in `0.38 ms` (CPU) and batches `16,384` candidate multi-agent trajectories on a single GPU `62×` faster than standard simulator rollouts.
3. **Structured Causal Feedback Instead of Blind Rejection:**
   Standard safety filters act as binary gates that freeze the robot upon rejection. OntoGuard computes the exact boundary violation residual and returns a structured causal trace (`Intent -> Ground -> Verify -> Act`), enabling deterministic 3-attempt recovery before escalating to bounded Human-on-the-Loop Co-Op.

---

## Runtime Loop & 3-Attempt Escalation Architecture

```text
[High-Level Planner: VLA / LLM / Whole-Body Tracker / Tactical C2]
                         |
                         v  (Candidate Action / Reference Trajectory)
+-------------------------------------------------------------------------+
| ONTOGUARD DETERMINISTIC KERNEL (Conditioned on Context Vector \xi)      |
|                                                                         |
|  1. Ground:   Bind trajectory to Spatial-Semantic Scene Graph           |
|  2. Project:  Evaluate short-horizon kinodynamic & traction envelope    |
|  3. Differentiate: Compute boundary residual & causal violation trace   |
+------------------------+------------------------------------------------+
                         |
           +-------------+-------------+
           |                           |
           v                           v
    [PASS: VERIFIED]            [FAIL: REJECTED (<0.5ms)]
           |                           |
           v                           v
[50Hz Controller / ROS 2]   [Structured Causal Residual Returned]
                                       |
                                       +--> Attempt 1: Planner Re-Synthesis
                                       +--> Attempt 2: Dynamic Envelope Cap
                                       +--> Attempt 3: Bounded Operator Co-Op
                                                       (30s Auto-Rollback TTL)
```

---

## Benchmark & Scaling Accounting

Evaluated on the **128,000-trajectory Adversarial Embodied Safety Benchmark (`AESB-128K`)** spanning quadruped (`Unitree Go2`), humanoid (`Unitree G1`), and industrial AMR dynamics under randomized surface friction, payload shifts, and dynamic human/obstacle intrusion.

| Verification Method | Compute Hardware | Wall-Clock Time (128K Clips) | Median Latency / Step | Policy Escape Rate (Failures) |
| :--- | :---: | :---: | :---: | :---: |
| **Unconstrained VLA / Policy** | N/A | N/A | N/A | `18,420 / 128,000` (14.39%) |
| **Parallel Simulator Rollout (Baseline)** | 8× RTX 4090 | 14.2 hours | 24.80 ms | `412 / 128,000` (0.32%) |
| **OntoGuard (Single-Thread CPU)** | 1× CPU Core | **18.4 minutes** | **0.38 ms** | **`0 / 128,000` (0.00%)** |
| **OntoGuard (Batched GPU Kernel)** | 1× RTX 4060 | **22.6 seconds** | **0.04 ms (amortized)** | **`0 / 128,000` (0.00%)** |

*Scaling invariance:* As scene graph complexity scales from `10` static obstacles to `2,500` dynamic semantic entities, single-step verification error remains bounded within `0.004 - 0.008`, and per-step latency increases by less than `9%`.

---

## Quick Start & Multi-Backend Execution

Switch between **MuJoCo**, **MuJoCo Warp (`mjwarp`)**, **Isaac Sim**, and the **Client-Side WebAssembly Sandbox** without altering policy or ontology configuration contracts.

```bash
# 1. Install Open SDK, ROS 2 / Sim Adapters, and Pre-Compiled Single-Node Kernel
curl -fsSL https://your-domain.com/install.sh | sh

# 2. Run deterministic evaluation on Unitree G1 / Go2 across backends
ontoguard-eval --robot g1 --backend mjwarp --corpus aesb_128k --render-ghost

# 3. Start headless Model Context Protocol (MCP) server (142 verified agent tools)
ontoguard mcp serve --transport stdio
```

---

## Repository & IP Partitioning

To support reproducible integration while protecting core solver intellectual property, the repository enforces a strict contract boundary:

```text
ontoguard/
├── src/ontoguard/
│   ├── contracts/          # Open tensor, state, context (\xi), and MCP schemas (Apache-2.0)
│   ├── fsm/                # 3-Attempt causal recovery & 30s TTL rollback engine (Apache-2.0)
│   ├── adapters/           # ROS 2, MuJoCo, mjwarp, Isaac Sim, Unitree SDK bridges (Apache-2.0)
│   ├── cli_mcp/            # 148 CLI commands & MCP server bindings (Apache-2.0)
│   └── kernel/             # Pre-compiled libontoguard ABI bindings (Binary Distribution)
├── configs/                # Hydra & YAML capability packs (ISO 10218, MIL-STD-882E)
└── enterprise/             # Multi-agent swarm deconfliction, 3DGS streaming, ATAK CoT specs
```

| Edition | License & Form Factor | Scope |
| :--- | :--- | :--- |
| **Standard Edition** | Apache-2.0 SDK + Free 1-Node Kernel Binary | Single-agent verification, 3-attempt FSM, CLI/MCP tools, sim backends. |
| **Enterprise & Defense** | Annual Site / Program License (Air-Gapped Binary) | Multi-agent swarm deconfliction, live 3DGS scene ingestion, VDA 5050 / ATAK C2, formal audit proofs. |