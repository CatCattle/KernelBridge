<div align="center">

<h1>KernelBridge</h1>

<h3><em>The SOTA Solution in CANN-Bench: Roofline-Guided Parallel Kernel Search and Evolving Context</em></h3>

<p>
  <img src="https://img.shields.io/badge/Status-Released-2E7D32?style=for-the-badge" alt="Status: Released">
  <img src="https://img.shields.io/badge/CANN--Bench-SOTA-B8533E?style=for-the-badge" alt="CANN-Bench SOTA">
  <a href="#"><img src="https://img.shields.io/badge/Technical%20Report-Paper-1F3A5F?style=for-the-badge&logo=arxiv&logoColor=white" alt="Technical Report"></a>
  <a href="#"><img src="https://img.shields.io/badge/Project%20Page-Overview-3F3F46?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Project Page"></a>
  <a href="https://github.com/FreedomIntelligence/KernelBridge"><img src="https://img.shields.io/badge/Code-GitHub-3F3F46?style=for-the-badge&logo=github&logoColor=white" alt="Code"></a>
  <a href="source/LICENSE"><img src="https://img.shields.io/badge/License-MIT-3F3F46?style=for-the-badge" alt="License"></a>
</p>

<p align="center" width="84%">
  <strong>Breaking the spatial and temporal ceilings of LLM kernel optimization.</strong><br>
  KernelBridge combines <em>Roofline-guided parallel divide-and-conquer search</em> with a <em>fingerprint-indexed evolving external context</em> — automatically specializing kernels across conflicting workload shapes and adapting across shifting hardware bottlenecks on Huawei Ascend NPUs and NVIDIA GPUs.
</p>

<br>

<img src="assets/fig_kernelbridge_workflow.png" alt="KernelBridge Overall Architecture" width="100%">
<p>
  <sub>
    <strong>KernelBridge Overall Architecture.</strong>
    <strong>Part I · Roofline-guided parallel search:</strong> partitions workloads by static fingerprint (<em>Divide</em>), optimizes per-bucket specialists in parallel with profiling feedback and dynamic Split/Merge (<em>Conquer</em>), and dispatches via a shape router with safe fallback (<em>Combine</em>).
    <strong>Part II · Fingerprint-guided context evolution:</strong> queries an external rule store by live profiling fingerprint, skips failing rules, verifies code diffs from execution records, and selectively adds, strengthens, narrows, or retires shared rules.
  </sub>
</p>

</div>

---

## 🏆 CANN-Bench Leaderboard & Results

<!-- ========================================================================= -->
<!-- 👇 PASTE YOUR CANN-BENCH SCREENSHOT HERE                                  -->
<!-- Save your screenshot to assets/cannbench_leaderboard.png and uncomment    -->
<!-- the <img> tag below (then remove the placeholder table).                  -->
<!-- ========================================================================= -->

<div align="center">
  <!-- <img src="assets/cannbench_leaderboard.png" alt="KernelBridge SOTA on CANN-Bench" width="100%"> -->
  <table>
    <tr>
      <td align="center" width="840" height="240">
        <strong>[ Placeholder · CANN-Bench Leaderboard Screenshot ]</strong><br><br>
        <sub>Save screenshot to <code>assets/cannbench_leaderboard.png</code> and uncomment the <code>&lt;img&gt;</code> tag above.</sub>
      </td>
    </tr>
  </table>
  <p>
    <sub>
      <strong>CANN-Bench Evaluation Results.</strong>
      KernelBridge achieves state-of-the-art performance across multi-workload NPU kernel optimization benchmarks.
    </sub>
  </p>
</div>

> [!TIP]
> **Released & SOTA on CANN-Bench:** KernelBridge achieves a **1.54×** geometric-mean speedup over the vendor `CANN-Ops` baseline across all 20 Ascend 910C Grouped-Query Attention (GQA) workloads (winning **20/20** shapes), raises CANN-Bench v1.1 pass rate to **76.1%**, cuts CUDA first-hit compilation cost by up to **32%**, and improves held-out cross-operator success by **+21.5 pp** on Ascend and **+13.2 pp** on CUDA.

---

## ✨ Why KernelBridge?

Production neural-network operators such as **MLA Prefill**, **MLA Decode**, **Grouped-Query Attention (GQA)**, and **FP8 MoE** must serve inputs spanning radically different hardware regimes — from launch-bound short decoding to compute-bound long prefill. Existing LLM kernel agents hit two fundamental walls:

- **Spatial conflict across workloads:** A single rewrite that accelerates one shape can severely regress another. Even at the *exact same arithmetic intensity* (`32 FLOPs/byte`) on Ascend 910C, a short-decode GQA specialist hits **3.19×** on 4-token decoding while a long-prefill kernel drops to **0.39×** — and on 128-token prefill, the preference completely reverses (**0.11×** vs. **1.68×**).
- **Temporal drift across iterations:** Relieving one bottleneck (e.g., Softmax vector stalls) exposes the next (e.g., Cube compute or HBM tiling). Appending raw logs triggers context compaction collapse (**94.54%** wasted overhead, **0.12%** kernel edits), while static tip libraries inject stage-mismatched advice that causes buffer overflows and correctness crashes.

<div align="center">
  <img src="assets/fig_roofline_conflict.png" alt="Cross-Workload Performance Conflict Across Four Frontier LLM Operators" width="100%">
  <p>
    <sub>
      <strong>Cross-workload Roofline conflict across four LLM operators</strong> (<code>MLA Prefill</code>, <code>MLA Decode</code>, <code>GQA</code>, and <code>FP8 MoE</code>).
      Each spoke is a workload; launch-, memory-, and compute-oriented specialists win in their own regime while regressing outside it.
    </sub>
  </p>
</div>

<br>

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>🎯 Workload-Specific Specialization</h4>
      Partitions heterogeneous shapes via 6D static fingerprints, optimizes per-bucket specialists in parallel with adaptive Roofline budgeting, and dispatches inputs through a zero-overhead shape router with a verified fallback.
    </td>
    <td width="33.3%" valign="top">
      <h4>🧠 Fingerprint-Indexed Context</h4>
      Keeps raw execution traces outside the prompt and rebuilds a clean, bounded context each turn — indexing cross-operator rules by live profiling fingerprints to deliver <strong>2× faster</strong> convergence with <strong>zero crashes</strong>.
    </td>
    <td width="33.3%" valign="top">
      <h4>⚡ Cross-Platform &amp; Model-Agnostic</h4>
      Projects platform-specific counters (<code>msprof</code> 7-pipe on Ascend 910C, <code>ncu</code> on NVIDIA H100) into one unified representation, generalizing across five frontier LLM backbones.
    </td>
  </tr>
</table>

---

## 🧩 Core Design Principles

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔀 Roofline-Guided Parallel Divide-and-Conquer</h4>
      Rather than forcing conflicting shapes into one compromised kernel, KernelBridge decomposes the suite via a 6D static workload fingerprint <code>φ_w(w)</code> (2 Roofline bounds + 4 hardware constraints: capacity, alignment, parallelism, precision). Parallel agents optimize each bucket under adaptive latency-gap budgeting <code>G_m</code>, dynamically <strong>splitting</strong> clashing workloads and <strong>merging</strong> compatible ones before assembling a compact shape router <code>R(w)</code> guarded by a verified fallback <code>p_fb</code>.
    </td>
    <td width="50%" valign="top">
      <h4>🔄 Closed-Loop Context Evolution</h4>
      Optimization rules live outside the prompt as structured quadruples <code>e = (φ_e, c_e, X_e, σ_e)</code> capturing bottleneck fingerprint, concise guidance, exclusion boundaries, and verified speedup history. At every step, KernelBridge skips excluded/regressive rules and injects only top-<em>k</em> fingerprint-matched hints. Offline curation checks actual <strong>code diffs</strong> before crediting wins — selectively <strong>adding</strong>, <strong>strengthening</strong>, <strong>narrowing</strong>, or <strong>retiring</strong> rules from <code>K_v → K_{v+1}</code>.
    </td>
  </tr>
</table>

---

## 🔬 Framework Walkthrough & Key Findings

### 01 · Roofline-Guided Parallel Search (`Divide → Conquer → Combine`)

Starting from a pre-verified general fallback kernel `p_fb`, KernelBridge partitions workloads by static Roofline bounds and hardware constraints, runs parallel profile-guided searches coordinated by remaining latency gap `G_m`, refines buckets via conflict-driven splits and guarded merges, and compiles a lightweight shape router `R(w)`. On 20 Ascend 910C GQA workloads, routing `p_short` (7 decode shapes) and `p_long` (13 bandwidth/long shapes) lifts full-suite speedup to **1.54×** — outperforming the long-only specialist (`1.09×`) by **+41.5%** and a single jointly tuned kernel (`0.85×`) by **+80.8%**.

<div align="center">
  <img src="assets/fig_section3_search.png" alt="Roofline-Guided Parallel Divide-and-Conquer Kernel Search on GQA" width="100%">
  <p>
    <sub>
      <strong>Roofline-guided parallel divide-and-conquer search.</strong>
      (a) Divide via 6D static workload fingerprint <code>φ_w(w)</code>; (b) Conquer via parallel bucket loops with live profiling diagnosis <code>φ_p</code> and dynamic Split/Merge; (c) Combine via compact shape router <code>R(w)</code> and safe fallback <code>p_fb</code>.
    </sub>
  </p>
</div>

<br>

### 02 · Closed-Loop External Context Evolution

In a controlled 30-turn fork study on 20 Ascend 910C GQA workloads (starting from the same Turn-10 `0.48×` checkpoint with an identical 40-rule cross-operator pool), **KernelBridge** matches the active Softmax vector bottleneck on Turn 11 (`+72.0%` jump to `0.82×`), beats the vendor baseline at **Turn 12** (`1.09×`, reaching `1.20×` by Turn 17), sustains a **76.7%** valid pass rate, and incurs **0 crashes**. By contrast, Static Context stalls until **Turn 24** with **13 crashes** (7 on-chip buffer overflows + 6 numerical failures, `36.7%` pass rate). Across operators, offline evolution (`K_v → K_{v+1}`) raises held-out success by **+21.5 pp** on Ascend (`43.75% → 65.28%`) and **+13.2 pp** on CUDA (`47.22% → 60.42%`).

<div align="center">
  <img src="assets/fig_context_evolution_A3.png" alt="Closed-Loop External Context Evolution Mechanics" width="100%">
  <p>
    <sub>
      <strong>Closed-loop external context evolution mechanics.</strong>
      From external store <code>K_v</code>, the fingerprint filter queries the live state <code>φ̄_p(p_t)</code>, skips exclusions <code>X_e</code>, and ranks by <code>σ_e</code> to emit top-<em>k</em> rules <code>C_t</code> into a bounded prompt (<code>Code p_t + State φ̄_p + Rules C_t</code>) inside the parallel search loop; code-diff verified execution records <code>E_v</code> then update <code>K_v → K_{v+1}</code> via <em>Strengthen</em>, <em>Narrow</em>, <em>Retire</em>, <em>Unchanged</em>, and <em>Add</em> so the next turn matches the shifted bottleneck.
    </sub>
  </p>
</div>

<br>

<div align="center">
  <img src="assets/fig_section4_context.png" alt="Pilot Study and Dynamic External Context Evolution" width="100%">
  <p>
    <sub>
      <strong>Pilot study and closed-loop context evolution.</strong>
      (a) Evolving Context surpasses <code>1.0×</code> at Turn 12 (2× faster than Static Context, 0 crashes);
      (b) Live profiling fingerprints retrieve matched rules <code>C_t</code> while verified execution records <code>E_v</code> update <code>K_v → K_{v+1}</code>.
    </sub>
  </p>
</div>

<br>

### 03 · Multi-Layer Performance Fingerprint & Cross-Operator Transfer

Because optimization rules are indexed by physical hardware bottlenecks rather than operator names, lessons transfer across distinct operators that share the same execution regime. As a kernel resolves one bottleneck (e.g., Stage 1 Softmax reduction stall → Stage 2 Cube reuse bottleneck), its profiling fingerprint shifts in the unified multi-layer space and automatically retrieves matching cross-operator mechanisms (such as `GEMM` operand reuse rather than mismatched `FlashAttn` rules).

<div align="center">
  <img src="assets/fig_fingerprint_anatomy.png" alt="Multi-Layer Anatomy and Cross-Operator Transfer of Performance Fingerprint" width="100%">
  <p>
    <sub>
      <strong>Multi-layer anatomy and cross-operator transfer of <code>φ_t(w)</code>.</strong>
      (a) Stage shift from Softmax stall to Cube reuse; (b) Cross-operator physical bottleneck space; (c) Similarity-based retrieval, adaptation under <code>D_t</code>, and diff-verified library update.
    </sub>
  </p>
</div>

---

## 📊 Experimental Highlights

### Ascend 910C · 20-Workload GQA Suite (`CANN-Bench v2.1`)

| Kernel Variant | Short Decode (7/20) | Bandwidth (5/20) | Long Prefill (8/20) | Full-Suite GeoMean (20/20) |
| :--- | :---: | :---: | :---: | :---: |
| `p_short` (Launch-oriented specialist) | **1.49×** | 0.31× | 0.46× | 0.63× |
| `p_joint` (Single jointly tuned kernel) | 1.02× | 0.96× | 0.68× | 0.85× |
| `p_long` (Memory/Compute specialist) | 0.55× | **1.59×** | **1.56×** | 1.09× |
| **KernelBridge (Routed Specialists)** | **1.49×** | **1.59×** | **1.56×** | **1.54×** (+41.5% vs. `p_long`) |

### Cross-Platform & Multi-Model Evaluation (Kimi K3, Budget = 40 Compilations)

| Method | CANN-Bench v1.1 (`R40` ↑) | CANN-Bench v1.1 (`S40` ↑) | CANN-Bench v1.1 (`C40` ↓) | KernelBench CUDA (`C40` ↓) | MultiKernelBench CUDA (`C40` ↓) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| K-Search | 69.2 ± 7.1% | 1.3 ± 0.1× | 18.8 ± 2.1 | 14.9 ± 0.9 | 13.3 ± 0.7 |
| KernelFoundry | 66.7 ± 7.6% | 1.3 ± 0.0× | 20.7 ± 2.7 | 15.1 ± 0.5 | 16.1 ± 0.7 |
| **KernelBridge (Ours)** | **76.1 ± 7.6%** | **1.4 ± 0.1×** | **18.1 ± 2.4** | **10.1 ± 0.7** | **10.1 ± 0.3** |

> Across all five evaluated LLM backbones (**Kimi K3**, **DeepSeek V4.1 Flash**, **GPT-5.6 Sol**, **Claude Opus 4.8**, **GLM-5.3**; 588 total tasks), KernelBridge consistently achieves the highest `R40` pass rate and lowest `C40` compilation cost on CANN-Bench, and cuts CUDA compilation cost by up to **32%**.

---

## 🌐 KernelBridge Core Components

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>📐 Performance Fingerprint</h4>
      <sub><code>Core · Ascend &amp; CUDA</code></sub><br><br>
      Unified 6D static workload vector <code>φ_w</code> paired with a cross-platform 5-group runtime PMU mapper (<code>msprof</code> / <code>ncu</code>) for bottleneck diagnosis and stage similarity matching.
    </td>
    <td width="33.3%" valign="top">
      <h4>🧭 Parallel Search &amp; Router</h4>
      <sub><code>Core · Spatial</code></sub><br><br>
      Roofline gap-guided bucket scheduler with conflict-driven recursive splitting, single-workload-guarded merging, and lightweight shape-aware dispatch with fallback protection.
    </td>
    <td width="33.3%" valign="top">
      <h4>📚 Evolving Context Engine</h4>
      <sub><code>Core · Temporal</code></sub><br><br>
      External prompt reconstruction with Milestone Replay, code-diff gated rule attribution, and selective four-way offline knowledge curation (<code>K_v → K_{v+1}</code>).
    </td>
  </tr>
</table>

---

## 🚀 Quick Start & Usage

KernelBridge is a general-purpose coding and operator-development agent powered by a Pi interactive interface, with session management, tool execution, and recovery handled by KernelBridge. Goal mode, operator evaluation, and NPU tools are enabled on demand.

### Installation

Supports Linux and macOS. Requires **Python 3.11+**, **Node 22.19+** (with Zstd support; Node 22 LTS recommended), and **npm**. Run from a fresh checkout:

```sh
python3 -I -B install.py --verify-only
python3 -I -B install.py \
  --python /absolute/path/to/python3 \
  --node /absolute/path/to/node \
  --npm /absolute/path/to/npm
runtime/venv/bin/python -I -B -m pip install --no-deps --require-hashes \
  -r source/apps/agent/loopx-requirements.txt
./kernelagent --help
```

The installer ([`install.py`](install.py)) verifies the source manifest (`PIN_MANIFEST.json`), installs locked dependencies, builds the Python runtime, and records the install location. First-time installation requires internet access; if an installation attempt fails, retry from a fresh checkout. You can also run `bash restore.sh --install-only` ([`restore.sh`](restore.sh)) to automatically select a compatible Node environment.

### Model Configuration & CLI Launch

Copy the [config template](examples/codegen/config.example.json) to `~/.kernelbridge/config.json` and fill in your API endpoint, model name, and API key environment variable name. For DeepSeek, use the [DeepSeek template](examples/codegen/deepseek.example.json). Store API keys in environment variables rather than inside the repository.

```sh
./kernelagent
./kernelagent -C /absolute/project --config /absolute/model-config.json
./kernelagent --continue
./kernelagent resume
```

Interactive TUI commands: `/help` (show commands), `/model` (switch model), `/resume` (resume session), `/fork` (branch session), `/compact` (compact context), `/agents` (inspect subagents), `/trace` (open execution trace). Press `Esc` to interrupt the current run, and `/quit` to exit.

Run `/goal <objective>` to enable continuous execution and `/goal pause|resume|clear` to manage the goal. Without an explicit budget there is no cap on total tokens, tool calls, or quota; use `--budget` or configure an explicit budget when limits are required.

### Operator Optimization & NPU Tasks

Runtime utilities are organized under `examples/`: `operator_pipeline/` provides task pinning, candidate freezing, evaluation, ABBA paired benchmarking, diagnostics, and promotion; `cann/tools/` provides IR and profiler helpers; `scatter/` provides CPU and NPU drivers. Task directories under `cann/` include editable inputs and native source templates.

```sh
./kernelagent tui --task /absolute/task.json \
  --profile /absolute/npu-profile.json --output /absolute/new-run
```

Device address, interpreter, CANN, Torch/`torch_npu`, and permissions are explicitly configured in the profile. Use the [NPU profile template](examples/cann/profiles/npu.example.json) (`diagnostics: true` enables diagnostic tools). Tasks do not implicitly start a Goal; pass `--goal-from-task` to enable it. When no performance baseline is supplied, KernelBridge first establishes a correctness-passing candidate and benchmarks against it.

### Session Restore

```sh
bash restore.sh --run /absolute/archive/run --output /absolute/new-restored-run
```

The restorer validates both archive and source identity. Add `--profile /absolute/npu-profile.json --continue --mode optimize` to resume an operator optimization session (device execution environment is still provided by the profile).

---

## 📋 Release Checklist

- [x] **Core Framework** — Roofline-guided parallel divide-and-conquer search & 6D/PMU performance fingerprinting
- [x] **Evolving External Context** — Bounded prompt reconstruction, Milestone Replay & diff-verified offline curation (`K_v → K_{v+1}`)
- [x] **Ascend 910C & CANN-Bench SOTA** — 1.54× GQA geometric-mean speedup (20/20 wins) & 76.1% CANN-Bench v1.1 pass rate
- [x] **Cross-Platform CUDA & 5-Model Sweep** — Evaluated across 588 tasks and 5 frontier LLM backbones (up to 32% lower CUDA compilation cost)
- [ ] **Unified L4–L5 & FlashInfer-Bench Full Tables** — Complete six-system cross-platform benchmarks & end-to-end operator trajectory walkthroughs
- [ ] **Full Optimization Sessions on Hugging Face** — Release complete benchmark-scoring optimization sessions, trajectories, and verified kernel artifacts to Hugging Face

---

## 📝 Citation

If you find KernelBridge useful for your research or systems work, please consider citing:

```bibtex
@misc{kernelbridge2026,
  title  = {The SOTA Solution in CannBench: KernelBridge using Roofline-Guided Parallel Kernel Search and Evolving Context},
  author = {KernelBridge Team},
  year   = {2026}
}
```

## 🙏 Acknowledgements

KernelBridge builds upon the open-source AI accelerator and kernel benchmarking ecosystems, including **CANN-Bench**, **FlashInfer-Bench**, **KernelBench**, **MultiKernelBench**, **Ascend C / CANN**, and **CUDA**.
