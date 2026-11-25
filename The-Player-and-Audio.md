# The Player and Audio

The Player learns how to perform with the visual world. Audio processing estimates musical evidence and timing; it does not dictate the trajectory directly. The intended experience is context-sensitive musical choreography rather than maximal synchronization or a direct audio-to-shader rule set.

## Musical time

[ADR 0003](https://github.com/rhythmatician/FractalSync/blob/main/docs/adr/0003-predictive-cycle-bank.md) establishes the causal predictive CycleBank as sparse ridge/mode tracking in a multiscale analytic representation. A mode carries phase, continuous frequency, strength and confidence. Beat, bar, phrase and polymeter are interpretations of the detected modes, not fixed foundational estimator types. ADR 0002 is superseded. The shared sample clock, not render cadence, determines analysis time.

## Observation and control

The destination contracts combine AudioActivation, compact local geometry and Physics evidence, and Julia presentation state. PlayerObservation is causal. New diagnostics or Map windows become model inputs only after explicit contract decisions and evidence. Controls remain bounded and mechanically interpretable; the Player cannot directly overwrite $c$ or independently control the derived Mandelbrot scale. See [#108](https://github.com/rhythmatician/FractalSync/issues/108), [#109](https://github.com/rhythmatician/FractalSync/issues/109) and [#104](https://github.com/rhythmatician/FractalSync/issues/104).

## Intrinsic visual gestures

Intrinsic speed is $u=\sqrt{2K}$. When speed and geometry support it, the trajectory's tangent, covariant turn rate, longitudinal/lateral acceleration and log-scale rate describe the gesture. The transported visual phasor $u e^{i\Theta}$ provides a phase-bearing representation within a valid epoch. Phase and logarithmic rates require validity gates near zero speed or invalid geometry. A frame can be valid even when the velocity-derived gesture phase is not.

A phase-harmonic statistic comparing audio and actual-path transported visual modes is a research hypothesis about musical fit. The covariant-statistics result shows why another identical connection correction would be redundant and why arbitrary pairwise transport or cross-epoch pooling can be invalid. This is a mathematical implementation constraint, not proof of perceptual alignment. See [#124](https://github.com/rhythmatician/FractalSync/issues/124), [#126](https://github.com/rhythmatician/FractalSync/issues/126), [#170](https://github.com/rhythmatician/FractalSync/issues/170) and [#128](https://github.com/rhythmatician/FractalSync/issues/128).

## Comparing gestures along a trajectory

For one specified trajectory and one valid gesture epoch, the research shows that the proposed transport-aware phase-harmonic statistic equals the ordinary statistic of the existing parallel-transported phasor. It is therefore not a separate ablation. Arbitrary pairwise geodesic transport can instead produce an invalid similarity matrix: the research gives cases where a supposed squared coherence becomes negative. Independently chosen phases at epoch starts also make a pooled cross-epoch phase moment unidentifiable without an alignment rule.

These conclusions do not establish that the resulting statistic measures musical fit. The note separates conventional proofs, numerical examples, and the subset checked in Lean; it also identifies prior work for the phase-harmonic bound. See [covariant phase harmonics](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/163-covariant-phase-harmonics.md) and the proposed [audiovisual fit probe](https://github.com/rhythmatician/FractalSync/issues/126).

## Learning and validation

The navigation-first separation is drive, navigate, then choreograph ([#138](https://github.com/rhythmatician/FractalSync/issues/138)). It prevents initial policy training from conflating controllability, cartography and music interpretation. Offline teachers may supply structural readiness or affect targets, but their future-aware outputs must not be live observations. Reward and auxiliary-head proposals require downstream behavioral evidence; a well-conditioned mathematical metric or a statistically correct coherence measure is not sufficient for human-perceived fit.

- [Equation catalog](https://github.com/rhythmatician/FractalSync/blob/main/docs/equations.md): audio, gesture, observation, reward and training-only contracts.
- [Sensitivity measurement](https://github.com/rhythmatician/FractalSync/issues/150) and [frozen-state probe](https://github.com/rhythmatician/FractalSync/issues/151): test whether geometry conditions actual Julia changes.
- [Covariant phase-harmonics research](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/163-covariant-phase-harmonics.md): equivalences, obstructions and error bounds.
- [Training coordination](https://github.com/rhythmatician/FractalSync/issues/132): consult the live issue for actual readiness and sequencing.

[[Physics and Controls]] and [[Intrinsic Geometry and Navigation]] describe what the Player operates. [[Research Results]] separates the mathematical results from empirical research.
