# FractalSync

FractalSync is a live generative music visualizer. The Player listens to music in real time and performs through a scale-aware physical world whose motion determines the Julia set rendered on screen. The aim is a continuous, musically specific visual performance rather than a bank of beat-reactive presets.

This wiki is the project's **curated knowledge base**: a guide to the ideas, established results, architectural boundaries, and the evidence supporting them. It is not the source of truth for executable behavior, proof statements, or outstanding work.

## Start here

- [[Project Overview]] — what the system is trying to accomplish and how the components fit together.
- [[Artistic Vision and Design Philosophy]] — what the performance should reveal and how to judge its artistic success.
- [[Glossary]] — domain vocabulary and distinctions that matter across the project.
- [[Mathematical Foundations]] — the local ruler, metric, and mechanical model.
- [[Intrinsic Geometry and Navigation]] — distance, Shore crossings, target sets, and local charts.
- [[Physics and Controls]] — force semantics, integration, and numerical guarantees.
- [[GeometryProvider and Numerical Accuracy]] — the geometry authority, operational field, and error certificates.
- [[The Player and Audio]] — causal musical perception, visual gestures, navigation, and training research.
- [[Research Results]] — concept-based index of proved and unresolved results, with exact source links.
- [[Development and Documentation]] — where information belongs and how to maintain it.

## Sources of truth

| Need | Start here |
| --- | --- |
| Domain intent and vocabulary | [Domain contract](https://github.com/rhythmatician/FractalSync/blob/main/docs/DOMAIN_CONTRACT.md) and [CONTEXT.md](https://github.com/rhythmatician/FractalSync/blob/main/CONTEXT.md) |
| Canonical equations | [Equation catalog](https://github.com/rhythmatician/FractalSync/blob/main/docs/equations.md) |
| Architecture decisions | [ADRs](https://github.com/rhythmatician/FractalSync/tree/main/docs/adr) |
| Executable semantics | [runtime-core](https://github.com/rhythmatician/FractalSync/tree/main/runtime-core) and its parity tests |
| Outstanding work | [Issues](https://github.com/rhythmatician/FractalSync/issues) |
| Mathematical evidence | [Research results](Research-Results), [draft PR #164](https://github.com/rhythmatician/FractalSync/pull/164) |
| Agent instructions | [AGENTS.md](https://github.com/rhythmatician/FractalSync/blob/main/AGENTS.md) and [docs/agents](https://github.com/rhythmatician/FractalSync/tree/main/docs/agents) |

The initial research index is pinned to a reviewed draft-PR snapshot; it does not claim those proofs or application changes are merged. Follow the live PR and relevant issues for current status.
