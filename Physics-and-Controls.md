# Physics and Controls

Physics consumes Controls and the local geometry; it does not interpret audio. The Player supplies musically motivated actions. This separation is important for deterministic replay and training/live parity.

## Mechanical quantities

For the adopted metric $G$, coordinate velocity $v$ maps to momentum $p=Gv$. Conservative potential gradients and explicit control/drag covectors are converted to acceleration by $G^{-1}$. The connection contributes the coordinate correction required by the changing metric. At fixed configuration, an impulse changes momentum by its covector $J$.

The smooth continuous ledger is $\dot E=v^\mathsf{T}Q$ for $E=K+U$, with nonconservative forces only in $Q$. Positive-semidefinite drag cannot add energy in this exact model. An impulse has a separate signed energy contribution. The ledger must account for all active potential terms rather than treating numerical drift as physical work.

## Ordered numerical step

The analyzed baseline updates velocity then position:

$$
v_1=v+hA,\qquad c_1=c+hv_1.
$$

The Controls wrapper's impulse is applied at the updated configuration with its metric. The canonical analysis clock uses 1024 samples at 48 kHz; internal substeps must not create new Player decisions, audio lookahead or extra impulse events. See [Controls/Physics integration Feature #178](https://github.com/rhythmatician/FractalSync/issues/178) and [work-energy ledger #166](https://github.com/rhythmatician/FractalSync/issues/166).

## Two different error certificates

| Certificate | What it measures | What it cannot establish alone |
| --- | --- | --- |
| Energy/work residual | Expected difference between energy change and accounted work along an accepted history. | Accuracy of position/velocity or an ODE solution. |
| Trajectory error | Difference from a specified actual reference ODE, under regional regularity and evaluation/storage error contracts. | Musical fit, true Shore fidelity, or full hybrid-control correctness. |

The current draft research proves finite accumulated energy budgets, and autonomous trajectory-error/domain envelopes with continuous interpolation convergence under explicit shrinking-error hypotheses. Newer results derive actual regional constants and positive local horizons for the operational metric under coefficient and force hypotheses. These do not supply executable IEEE error bounds or convergence for time-dependent Controls and impulses as a complete hybrid system. Treat reference solutions, velocity margins, finite asset halo and numerical evidence as separate obligations.

## What the trajectory certificate covers

The draft research constructs a local autonomous reference trajectory for a finite stored field under explicit bounds on coefficients, the positive floor, force, and clearance from the field's physical halo. Under its stated residual and step-count budgets, it bounds the error of the continuous interpolated numerical trajectory and keeps the queries within the certified region. As the relevant budgets shrink, the bound yields convergence on the specified interval.

This is an exact-real, conditional result. It does not establish the actual machine arithmetic, sample masks, force or residual bounds, ideal distance-field fidelity, or behavior under impulses and time-dependent Controls. Those need their own evidence before applying the result to the running Player. See the [operational trajectory certificate](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/159-operational-trajectory-certificates.md) and its [Lean module](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/formal/FractalSync/OperationalTrajectoryCertificate.lean).

## A worked exact-real trajectory

Draft revision [`23d7624`](https://github.com/rhythmatician/FractalSync/commit/23d7624038e5616fe20cad86f6b5c831232ef9a1) tightens the local certificate for the same quadratic fixture, fixed drive command, Shore and wall forces, and damping. Using local polynomial bounds and cancellations in the inverse metric, Lean constructs the reference solution over $T=1/576$ in model time. For the exact-real velocity-first recurrence with $m$ steps, the continuous interpolant has phase error at most $1/(36m)$ over this interval. The 2048-step result is at most $2^{-16}$. This is not a physical-time conversion or a recommended runtime timestep. See the [local trajectory analysis](https://github.com/rhythmatician/FractalSync/blob/23d7624038e5616fe20cad86f6b5c831232ef9a1/docs/research/159-local-horizon.md).

The same finite run has per-step and accumulated energy Taylor-remainder bounds. The accumulated bound retains the sum of the linear energy changes, so it is not a conservation or total energy-drift claim. See the [energy analysis](https://github.com/rhythmatician/FractalSync/blob/23d7624038e5616fe20cad86f6b5c831232ef9a1/docs/research/159-local-energy-bounds.md).

The formal model reevaluates its fixed-command drive at each phase point; the runtime holds a supplied control covector through Runge–Kutta stages while recomputing drag. The draft bounds the resulting acceleration discrepancy in terms of control-construction error and displacement from the initial state. Applying it to runtime still requires stage displacement and domain bounds, truncation and storage residuals, and arithmetic evidence. Changing commands, impulses, combined steering, and continuation beyond the local interval remain separate. See [held-control residuals](https://github.com/rhythmatician/FractalSync/blob/23d7624038e5616fe20cad86f6b5c831232ef9a1/docs/research/159-held-control-residual.md).

## Steering and visual frames

Covariant steering describes intentional rotation relative to the transported local metric frame, not raw coordinate angle. The existing world-aligned Controls action contract does not require a persistent heading. Consumers that need persistent frames (visual gestures, probe, camera) should share one Rust transport primitive. An endpoint-normalized covariant Euler candidate has checked norm preservation and first-order consistency; a scalar connection-angle method is a candidate for comparison. Angular error and path/epoch validity remain application tests ([#179](https://github.com/rhythmatician/FractalSync/issues/179)).

## Source references

- [Canonical equations](https://github.com/rhythmatician/FractalSync/blob/main/docs/equations.md), [manifold Physics validation](https://github.com/rhythmatician/FractalSync/issues/120), [Rust-first ADR](https://github.com/rhythmatician/FractalSync/blob/main/docs/adr/0001-rust-first-parity.md)
- [Accumulated dynamics and steering](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/159-accumulated-dynamics.md), [trajectory error](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/159-trajectory-error.md), [local trajectories](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/159-local-trajectories.md)
- [Explicit mechanical bounds](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/159-operational-mechanical-bounds.md), [operational trajectory certificates](https://github.com/rhythmatician/FractalSync/blob/57a1650fe5a2d8ce6254434252ecc0ce2e24cdd2/docs/research/159-operational-trajectory-certificates.md)

The research references are pinned draft sources. See [[Research Results]] for proof and application status.
