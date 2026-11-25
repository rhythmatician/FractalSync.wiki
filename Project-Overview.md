# Project Overview

## The intended experience

The audience sees a continuous Julia-set performance that appears to respond to musical structure, dynamics and timbre. A human performer could steer the system with plausible Controls; the learned Player should eventually perform that role, with access only to causal observations. The physical model is an internal mechanism for expressiveness, continuity and learnability, not a literal simulation of skateboarding.

The Mandelbrot parameter $c$ selects the Julia dynamics $z_{n+1}=z_n^2+c$. Moving near The Shore can produce dramatic changes in the Julia set. Euclidean parameter displacement is not a good universal measure of that change, motivating the local-ruler geometry described in [[Mathematical Foundations]]. Comparable visual change is an empirical hypothesis, not a proved consequence of the metric.

## Responsibility boundaries

```mermaid
flowchart TD
    A[Live audio] --> B[AudioActivation]
    M[Map and Physics state] --> O[PlayerObservation]
    B --> O
    O --> P[Player policy]
    P --> C[Controls]
    C --> H[Physics]
    H --> M
    H --> J[Julia presentation and rendering]
    C --> J
```

This diagram describes the destination architecture, not the completion status of every contract. AudioActivation represents musical evidence; PlayerObservation selects what the Player can perceive; the policy decides which Controls to apply; Physics interprets motion actions. Julia presentation also has independently controlled state. Offline training/evaluation may use additional evidence, but future audio must not enter a live observation.

## Software boundaries

| Component | Responsibility |
| --- | --- |
| `runtime-core` (Rust) | Deterministic domain behavior and semantics shared between live operation and training. |
| `backend` (Python) | Training, models, optimization, datasets, experiment orchestration and export. Differentiable mirrors are explicit parity-tested exceptions. |
| `frontend` (TypeScript/React) | Browser audio acquisition, rendering, UI, lifecycle and inference orchestration. |
| `wasm-orbit` | Thin WebAssembly bindings to the Rust authority. |
| `formal` (draft research package) | Development-time mathematical verification, not a replacement runtime. |

Read [ADR 0001](https://github.com/rhythmatician/FractalSync/blob/main/docs/adr/0001-rust-first-parity.md) before changing a shared semantic boundary. The [domain contract](https://github.com/rhythmatician/FractalSync/blob/main/docs/DOMAIN_CONTRACT.md) defines the intended behavior; the [equations](https://github.com/rhythmatician/FractalSync/blob/main/docs/equations.md), accepted ADRs, current code and scoped issue decisions distinguish mathematical design from current implementation.

## Reading next

[[The Player and Audio]] explains the musical side. [[GeometryProvider and Numerical Accuracy]] and [[Physics and Controls]] describe the engine. [[Development and Documentation]] explains how to find the canonical sources and active work.
