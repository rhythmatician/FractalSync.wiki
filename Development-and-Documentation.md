# Development and Documentation

## Information routing

The wiki is the reader-oriented entry point. Keep executable contracts and evidence close to the code, and outstanding work in GitHub issues. This organization avoids copying an ever-growing research history into every Feature specification.

| Location | Purpose |
| --- | --- |
| GitHub Wiki | Explain the system, organize established knowledge, connect concepts, and provide source links. |
| GitHub Issues | Specify outstanding work, priorities, acceptance criteria, blockers and ownership. |
| `docs/research/` | Detailed mathematical derivations, experimental evidence, negative results, and research history. Cite pinned research revisions when describing proof status. |
| `formal/` | Machine-checked definitions, proofs, dependency pins, theorem inventory and proof verification entry points. |
| ADRs | Accepted architectural decisions, rationale, and superseded decisions. |
| Pull requests | Review, integration, exact change evidence and verification. |
| Other repository docs/code/tests | Canonical domain vocabulary, equations, runtime contracts, implementation behavior, usage and reproducibility. |

The wiki can explain an established rule, but it cannot change an ADR, promote a candidate to canonical authority, close a Feature, or certify a runtime implementation by editorial changes alone.

## Writing about mathematics

Write for a reader following an argument, not just an inventory of results. Introduce the question and its significance, define the objects, state useful theorems with their hypotheses, and explain consequences and limitations. Use examples and a few illuminating proofs; most theorems can link to their full proofs in the research notes or Lean package. Distinguish mathematical proof from numerical and empirical evidence.

Link to Wikipedia or other reliable references for established background rather than recreating an entire textbook. Explain what those ideas mean in FractalSync, cite project-specific sources at an exact revision, and avoid implying that a familiar result is a new discovery merely because the project formalized it.

## Status conventions

When summarizing a result, identify its actual evidence:

- **Mathematical:** checked at an exact Lean revision, conventional proof, or unproved hypothesis. State important hypotheses and counterexamples.
- **Integration:** draft branch, merged repository change, or proposed work. A successful proof build is not a merged application feature.
- **Numerical:** exact-real model result, certified executable bound, empirical numerical validation, or unresolved evidence.
- **Behavioral:** empirically measured rendering or human-perceived musical fit, not implied by mathematical correctness.

These dimensions are independent. Link to the exact source and live issue or PR rather than repeating long lists of theorem names and test logs.

## Agent workflow

1. Begin with [AGENTS.md](https://github.com/rhythmatician/FractalSync/blob/main/AGENTS.md), [CONTEXT.md](https://github.com/rhythmatician/FractalSync/blob/main/CONTEXT.md) and the relevant [ADRs](https://github.com/rhythmatician/FractalSync/tree/main/docs/adr). The existing [agent issue workflow](https://github.com/rhythmatician/FractalSync/blob/main/docs/agents/issue-tracker.md) and [triage labels](https://github.com/rhythmatician/FractalSync/blob/main/docs/agents/triage-labels.md) still apply.
2. Read the relevant wiki page for context, then consult the linked authoritative source and actual implementation or proof. Wiki access is not a prerequisite for reading canonical repo files.
3. When research, architecture or implementation materially changes understanding, update the affected wiki concept page or its source links. Update canonical docs/tests in the same code PR where required; put detailed proof or experiment evidence in its research note.
4. When a Feature's acceptance or dependencies change, update the actual issue. Keep the spec focused on what must be implemented and verified, linking to research details instead of appending another full research report.
5. Publish wiki changes through its separate Git history. Cite source revisions; if wiki access is unavailable, leave a precise follow-up pointer rather than inventing publication status.

## Migration policy

Start by indexing existing sources. Do not remove repository documents merely because a wiki page covers the same topic. Later, migrate explanatory-only material if it is stable and not required for builds, parity, source-local research reproducibility or authoritative decisions. Preserve links, provenance, test references and the original authority. For issue cleanup, retain acceptance criteria, dependencies, evidence and meaningful decisions; link to the concept page and pinned notes for exposition. Review each proposed migration separately.

## Developer entry points

- [AGENTS.md](https://github.com/rhythmatician/FractalSync/blob/main/AGENTS.md) and [agent documentation](https://github.com/rhythmatician/FractalSync/tree/main/docs/agents)
- [Testing documentation](https://github.com/rhythmatician/FractalSync/blob/main/docs/TESTING.md) and [Rust-first parity](https://github.com/rhythmatician/FractalSync/blob/main/docs/adr/0001-rust-first-parity.md)
- [Active project issues](https://github.com/rhythmatician/FractalSync/issues), [project wayfinder #77](https://github.com/rhythmatician/FractalSync/issues/77), [training coordination #132](https://github.com/rhythmatician/FractalSync/issues/132)
- [Math research PR #164](https://github.com/rhythmatician/FractalSync/pull/164), [[Research Results]]

For current implementation/version status, inspect the actual repository and issue/PR evidence. Do not turn this wiki into a second live backlog.
