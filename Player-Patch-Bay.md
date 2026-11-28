# Player patch bay

The Player sets and holds connections from musical sources to visual effects. The sources supply timing, while the Player chooses what to bind, how strongly it acts, and when to develop the gesture. The cockpit is an inspection tool. Mouse and keyboard playability does not constrain the learned controller.

## Scale and turn on the Map Surface

For the marked fixed point of $f_c(z)=z^2+c$, the multiplier is $\lambda(c)=1-\sqrt{1-4c}$. On the repelling branch, the linearized inverse return multiplies displacement by $1/\lambda$. Its log scale is $-\log|\lambda|$ and its turn is $-\arg\lambda$ modulo a full revolution.

- **Cyan contours hold scale fixed.** Follow them to change turn.
- **Magenta contours hold turn fixed.** Follow them to change scale.

The complex differential $-(\lambda'/\lambda)\,dc$ supplies both local rates. The Map Surface metric determines the travel cost and achievable rate. The two contours are perpendicular in regular Euclidean parameter coordinates, but the full surface metric need not preserve the angle. The analytic response describes the deep local spiral. Finite landmark motion can differ, and a residual after fitting common turn and scale measures that difference. The inner and broad bands are diagnostic comparisons, not required patch controls.

[PR #270](https://github.com/rhythmatician/FractalSync/pull/270) shipped both contours and a versioned pre-action location input for ControlsV2 training and ONNX inference. It includes position, planar velocity, scale and turn response on two local intrinsic axes, and a validity flag.

The Lean follow-up covers the marked branch, exact contours, pure-effect headings, and when those headings stay perpendicular in the Map Surface metric. [Issue #271](https://github.com/rhythmatician/FractalSync/issues/271)

## Control contract and teaching order

In **Distinct Directions**, one source drives scale and the other drives turn. The Player holds the gains and can mute either source. In **Rotating Vectors**, the two sources can contribute to both effects through small matrices. Their phases then determine reinforcement and cancellation. Rust translates requested effect rates into Map Surface motion and reports unavailable or limited responses. Reference and realized rates need separate evidence.

1. **Fixed bindings and known phases.** Teach muting, either effect alone, and simultaneous effects. Compare requested and realized rates on held-out replays.
2. **Real CycleBank sources.** Preserve the two bindings while introducing tracker uncertainty. A mode is a recurring pattern, not necessarily a separate instrument. Make loss and reassociation explicit.
3. **Player-selected bindings.** Let the Player choose and hold sources, then change the interpretation deliberately.
4. **Rotating Vectors.** Add matrix couplings to both destinations, while retaining the distinct-direction lessons.
5. **Pair relationships and envelopes.** Test generalized phase as a cue for drift or slips, distinct from ordinary phase difference. Test RMS as an optional strength envelope.

Each stage should preserve the earlier held-out trials. Compare training and ONNX replay, then check what the rendered Julia output actually communicates. The current fixed-binding prototype and reference solver are early steps. Motif and scale selection, authority over Physics, and evidence of generalization remain open.

Related work: [#235](https://github.com/rhythmatician/FractalSync/issues/235), [#251](https://github.com/rhythmatician/FractalSync/issues/251), [#252](https://github.com/rhythmatician/FractalSync/issues/252), and [#263](https://github.com/rhythmatician/FractalSync/issues/263).
