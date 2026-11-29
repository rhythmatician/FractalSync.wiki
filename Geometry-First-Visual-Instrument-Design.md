# Geometry-first visual instrument design

A visual instrument has an organized space of possible visual phenomena and transformations a performer can use. Geometry-first design studies that space: its regions, landmarks, boundaries, symmetries and dynamics. The aim is to make those relationships playable, so a human or learned Player can create visual phrases, develop motifs, anticipate a reveal or return to an earlier idea.

This is a design hypothesis, informed by the authored Lateralus rehearsal, not a universal theory of visualization. The artistic and perceptual value of these correspondences, and autonomous performance with them, still need validation. Other approaches to visualization can also succeed.

## FractalSync as an instrument

The Mandelbrot Map organizes the quadratic Julia family: a position $c$ selects a Julia set. Nearby positions can produce changes with very different visual effects depending on where they lie. A direct mapping of bass and treble to the real and imaginary parts of $c$ therefore has little knowledge of what its movements will produce.

FractalSync instead treats $c$ as a position in a structured world. The Map distinguishes visual regimes and supplies landmarks and relationships; the scale-relative geometry conditions motion; Physics gives movement continuity and character. Hierarchy and conjugate symmetry offer ways for forms to recur and transform. The Lateralus rehearsal explores these possibilities through a Fibonacci-related traversal, a conjugate reprise and a spiral reveal. These are authored examples of compositional choices, not evidence that a learned Player can reproduce them or that an audience will perceive the intended relationships.

| Object | Question |
| --- | --- |
| Structural map | What visual phenomena exist, where do they occur, and how are they related? |
| Expressive metric | How does the visible result change as the performer moves? |

A structural map can support composition. A metric can help a performer control movement through it. Neither guarantees an interesting performance.

## Visual sensitivity and geometry

For a differentiable visual representation $F: \mathcal{P} \to \mathcal{V}$, a small displacement near $p$ gives $\delta V \approx DF_p\,\delta p$. Given a positive semidefinite weighting $W$ on visual changes, a candidate pullback metric is

$$G(p) = DF_p^{\mathsf T} W DF_p, \qquad v_{\mathrm{visual}} = \sqrt{\dot p^{\mathsf T}G(p)\dot p}.$$

$F$ might represent perceptually relevant features rather than pixels. This construction can be degenerate, anisotropic or singular; differentiability and a useful weighting cannot be assumed everywhere. FractalSync's scale-relative manifold metric is a geometry-motivated way to condition navigation. It has not been established as a perceptual pullback metric. Local sensitivity alone also cannot say which destinations are interesting or which transitions have artistic meaning. See [[Intrinsic Geometry and Navigation]] and the sensitivity research linked from [[The Player and Audio]].

## Musical relationships and gestures

Music offers relationships at several timescales. Rhythm might correspond to periodic motion, polymeter to interacting cycles, a motif to a recognizable form, and recapitulation to its return. Transposition might correspond to a structure-preserving transformation; modulation to movement between visual regimes. These are possibilities to test, not universal perceptual laws. A strong correspondence draws on structure present in both domains, as the rehearsal attempts with musical and bulb-period relationships.

A useful planning abstraction separates a visual path $\gamma:[0,1]\to\mathcal{P}$ from its execution $p(t)=\gamma(s(t))$. The path describes visual development; $s(t)$ describes progress, timing and phrasing. Different performances can vary the timing while retaining a recognizable gesture. This is a conceptual separation, not a claim that FractalSync can directly command arbitrary paths or timing: the Player acts through bounded controls and Physics. Planning a reveal and working backward can help an author choose a trajectory through the Map.

## Beyond the Julia family

The same approach may help design other instruments, provided their expressive spaces can be explored and controlled:

- **Reaction-diffusion:** map pattern-forming regimes and transitions among spots, branches and dissolution.
- **Coupled oscillators:** explore phase locking, traveling waves and relationships between interacting populations.
- **Resonant geometry:** vary a surface or its boundary conditions and track modes and nodal patterns, including near degeneracies.
- **Other candidates:** flow regimes in fluids, collective states in particle systems, symmetries in tessellations, transitions in implicit surfaces, or controllable features in learned generative models.

Each system needs its own equivalent of the Map. It might be a manifold, a graph of reachable regimes or a collection of attractors, rather than a two-dimensional picture. Some systems retain state: their current appearance depends on history as well as parameters. A more general model is

$$\dot x=f(x,p), \qquad \dot p=g(x,p,a), \qquad V=R(x,p),$$

where $x$ is internal state, $p$ parameters and $a$ performer controls. For such instruments, reachable states, transition times and path dependence matter alongside parameter geometry. The architecture discussion in [#289](https://github.com/rhythmatician/FractalSync/issues/289) considers separating musical intelligence, visual instruments and their integrations; these examples are research directions, not commitments to implement them.

## A practical design process

1. Select a generative system with rich, organized behavior.
2. Map its regimes, landmarks, boundaries, symmetries and reachable transitions.
3. Study sensitivity and develop useful notions of distance, direction, speed and control.
4. Make gestures repeatable and playable, then evaluate them with people.
5. Explore musical relationships that have meaningful counterparts in the visual system.
6. Investigate whether a causal Player can select and develop those gestures in performance.

One useful test comes before audio analysis: can a person intentionally develop a theme, repeat a gesture with variation, or prepare a reveal? A mathematical map alone does not establish playability, and a playable instrument does not by itself establish musical or artistic success. The importance of the mapping layer in electronic instruments has earlier precedent in [Hunt, Wanderley and Paradis, *The Importance of Parameter Mapping in Electronic Instrument Design*](https://nime.org/proc/nime2002_hunt/). Geometry-first design extends that concern to the structure and reachable behavior of a visual generator.

See [[Artistic Vision and Design Philosophy]] for the project's artistic aims and [[The Player and Audio]] for causal performance and evaluation.
