# Lateralus studio choreography

The studio rehearsal is an authored visual score for Lateralus. It is a proof of concept for a future Player that follows the form of a known song and interprets its choreography in a live performance. The rehearsal uses studio timestamps and precomputed audio features. Live recognition and timing across performances remain research work.

## Musical cues

The intro uses sparse Julia dust and bass-driven movement in `c`. The approach to the real axis follows the guitar swell into the first instrumental chorus. The verses move between Mandelbrot bulbs associated with lyric syllable counts, with smooth transfers during the rests. Verse 2 uses bass-driven scaling and upper-band turning within the active bulb.

Pre-chorus 1 uses high-frequency attacks to move `c`. Pre-chorus 2 uses low-frequency energy for `c` and a separated guitar envelope for Julia zoom. The connected instrumental lead-ins retain their palette while its phase shifts. Low-frequency hits punch the zoom, and cymbal energy helps drive the subsequent chorus breakup.

Successive choruses use closer views. The second chorus tracks a dense feature around a Julia fixed point, then smoothly pulls back into Guitar Solo 1. Post-choruses add an optional luminance-keyed video echo with progressively larger, fading copies.

The quiet polymetric bridge travels along the real axis. The first kick drives a visible pulse in the connected Julia body. Later, the sawtooth passage follows the bass slides and the spiral passages use camera motion to reveal nested structure.

## Spiral export

The interactive rehearsal uses a browser-rendered close-up. The offline version reaches 10 million times magnification and uses a separately tracked camera. The approved export joins the offline shot to the full song with matched position, velocity, and acceleration for `c`, camera target, zoom, rotation, and palette. The endpoint derivatives were estimated from the render track. Rendering precision and iteration limits differ between the browser and offline shot, so the join remains a visual evaluation as well as a parameter check.

The rehearsal score, audio-band preparation, and browser presentation are in [`scripts/lateralus`](https://github.com/rhythmatician/FractalSync/tree/main/scripts/lateralus). The [saved score](https://github.com/rhythmatician/FractalSync/blob/main/docs/research/lateralus/choreography-snapshot.json) captures the live rehearsal. Local audio and rendered videos are kept outside the repository.

## Continuing work

The exterior texture in the chorus follows the same Julia orbit as the foreground. Reproducing the dense multiscale blue spirals in the reference remains open research in [issue #180](https://github.com/rhythmatician/FractalSync/issues/180). The rehearsal supplies concrete examples for evaluating how a future Player could follow a setlist and perform a score across different takes.

## Point-of-interest tracking research

A camera can follow an algebraically defined point of interest as the Julia parameter $c$ changes. In the recovered Lateralus rehearsal, Chorus 2 uses a weighted fixed-point landmark and Human uses a period-two landmark. The recovered processor applies a landmark displacement to the recorded camera center when $c$ is edited. It preserves the unchanged recorded center and explicitly rejects invalid inputs and poorly conditioned branch points. The recovery reproduces 957 Chorus 2 frames exactly and 117 held-vocal and 24 release frames within $1.25 \times 10^{-16}$ in the reported tests. This establishes reproduction of those recorded passages and their specified landmark rules. [Recovery notes at 2931464](https://github.com/rhythmatician/FractalSync/blob/2931464/docs/research/lateralus/point-of-interest-processors.md)

The deeper spiral reveal uses a 250-level inverse-branch chain. An offline reconstruction follows the recorded trajectory backward and agrees with a captured reference to $8.36 \times 10^{-15}$ maximum complex-coordinate error. An experimental forward continuation starting from a complete shot-specific cached chain also follows the recorded trajectory and one small perturbation closely. That cache was constructed using the future trajectory. Naive forward initialization diverged in the recorded experiment, and a rounded endpoint alone did not retain the chain reliably at double precision. These are numerical results for the tested paths. [Recovery and experimental results at 2931464](https://github.com/rhythmatician/FractalSync/blob/2931464/docs/research/lateralus/point-of-interest-processors.md)

A newer draft establishes conditional results for continuing an **already chosen** noncritical inverse chain, including local continuation, nearest-root uniqueness under stated conditions, and causality from the same supplied initial state. It does not yet select the intended visible spiral for a new performance or provide the numerical certificates needed for general live use. Initialization, visual validation, loss and reacquisition, and behavior across seeks remain research work. [Draft proof and experiments at c80a7d6](https://github.com/rhythmatician/FractalSync/blob/c80a7d6/docs/research/322-causal-spiral-tracking.md), [draft PR #324](https://github.com/rhythmatician/FractalSync/pull/324), [research issue #322](https://github.com/rhythmatician/FractalSync/issues/322).
