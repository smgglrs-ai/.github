<p align="center"><strong>smgglrs ai</strong></p>
<p align="center">Verified Rust systems software — from silicon to agents.</p>
<p align="center">Every trust boundary is either open Rust with machine-checked proofs,<br/>or explicitly trusted and validated differentially.</p>

---

We build an AI stack the way systems software should be built:

```
agents             noren    — secure MCP gateway, IFC-enforced
serving            tempura  — bit-replayable LLM inference engine
harness            konro    — the hearth: wave orchestration, personas, leases
training           dashi    — bit-reproducible training rig
GPU toolchain      cuda-oxide → the Nova play (open Rust GPU stack)
device drivers     zeolite (Intel NPU) / nova (NVIDIA)
operating system   synthos  — formally-verified microkernel
firmware + silicon          — the trusted base
```

**Determinism is the product**: same input + seed = bit-identical result —
a training run, a forward pass, a served token, a compiled blob, a booted
OS. Every observation is a fact about the artifact, not the run.

| | |
|---|---|
| [tempura](https://github.com/smgglrs-ai/tempura) | LLM inference engine + server — the verified-native llama.cpp / vllm alternative |
| [dashi](https://github.com/smgglrs-ai/dashi) | deterministic training rig for interpretability research |
| [zeolite](https://github.com/smgglrs-ai/zeolite) | Intel NPU stack — byte-identical Rust compiler + Level Zero driver |
| [noren](https://github.com/smgglrs-ai/noren) | secure agentic AI framework — gateway, agent SDK, flow engine |
| [konro](https://github.com/smgglrs-ai/konro) | the agent harness — wave orchestration, personas, the board bus |
| [synthos](https://github.com/smgglrs-ai/synthos) | formally-verified microkernel OS — capabilities, IFC, verified drivers |
| [org](https://github.com/smgglrs-ai/org) | roadmap, publications, lab docs — the institutional channel |

Roadmap: [the Smgglrs AI stack roadmap](https://github.com/smgglrs-ai/org/blob/main/roadmap/stack-roadmap.md) ·
[The Nova play: toward a 100% Rust GPU stack](https://github.com/smgglrs-ai/org/blob/main/roadmap/rust-gpu-stack-nova-play.md)

---

<p align="center">Built in Rust · proofs alongside production code · per-project licenses in their repositories</p>
