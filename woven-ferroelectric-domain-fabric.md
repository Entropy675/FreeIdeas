# Woven Ferroelectric Domain Fabric as a Storage Substrate

**License:** CC0 1.0 Universal (public domain dedication)
**Status:** Response to a published experimental result. Not built, not simulated.
**Confidence:** The substrate is real and the paper is solid. Random-access memory does not work here. Write-once storage might: the bit is woven-versus-unwoven, monotone and non-destructively readable, but the laser cuts *threads* rather than points, so the writable unit is a line segment and every crossing along it is consumed. Capacity therefore hinges entirely on the shortest cuttable segment, which is unmeasured and spans four orders of magnitude. The applications that do not depend on that number — an unclonable identity with a rotation primitive, and a tamper-evident seal — are the solid part.

---

## The Questions

Everything below is justification. If you have a KTN:Li sample and a confocal rig, these are the four things worth measuring, in order. Each is answerable on equipment that already exists.

| # | Question | Why it decides everything | Cost |
|---|---|---|---|
| 1 | **Does a laser cut terminate where the beam stops, or unzip along the thread?** | Sets the minimum cuttable segment *s*. Capacity is *WH*/(*p·s*), so this moves storage density across four orders of magnitude and decides whether tighter optics buy anything at all. | Shrink the scan region below one lattice period and image where the cut ends. An afternoon. |
| 2 | **What is the minimum write fluence, and is it fluence- or intensity-limited?** | The demonstrated exposure sits ~10¹³ above the thermodynamic floor, and the floor is 10⁴ *below* NAND. Also decides whether many sites can be written in parallel at reduced power. | Walk intensity and dwell down in decade steps until disentangling stops. An afternoon. |
| 3 | **What is the Arrhenius barrier for the woven state?** | Six hours of aging is the only retention data in existence. Every storage or key claim here rests on it. | Stepped hold temperatures, periodic imaging, a few weeks. |
| 4 | **Can *T*_C be moved above room temperature without losing the striations?** | An 11–17 °C window means the device is a refrigerator. *T*_C is compositionally tunable, but the striations that seed the fabric are what a composition change would perturb. | A growth run. Weeks to months. |

A fifth, lower priority: does a sub-threshold bias field applied during exposure select which diagonal survives? It would buy a second bit per site. It does not decide whether the device works.

---

## The Substrate

Xin et al., *Spontaneous formation and optical manipulation of a woven domain fabric in a ferroelectric crystal*, **Light: Science & Applications 15, 315 (2026)**, [10.1038/s41377-026-02374-7](https://doi.org/10.1038/s41377-026-02374-7), open access.

In potassium lithium tantalate niobate — average composition K₀.₉₉₇Ta₀.₆₂Nb₀.₃₈O₃:Li₀.₀₀₃, Curie point *T*_C = 292 K — ferroelectric domains spontaneously self-assemble into a *woven* three-dimensional fabric. Threads running along the 45° and 135° diagonals interlace, passing over and under each other. Each crossing carries a linking number *L*_K = ±1 in the knot-theory sense: +1 for over, −1 for under.

The facts that matter for anything downstream:

| Property | Value |
|---|---|
| Weave exists over | *T*_C − 2 K > *T* > *T*_C − 8 K, i.e. 284–290 K (11–17 °C) |
| Formation requires | slow cooling through *T*_C, α < 0.4 K/min. Faster cooling gives no weave. |
| Lattice constant | 10 µm, set by twice the growth striation period |
| Striation period tunable | 0.5 to 10 µm via crystal rotation rate / chamber airflow |
| *L*_K distribution | **random and history-dependent**, different on every cooldown |
| Manipulation | 514 nm at 6.3×10⁶ W/cm², 0.8 µm spot, 1 s per 0.5 µm step |
| Effect of that laser | **disentangles** the weave into an unwoven layered state |
| Which threads survive | **random per realisation** — one diagonal, unpredictably chosen |
| 1040 nm fs pulses | leave the weave intact |
| Electrical erase | begins above 200 V/mm; coercive peak near 250 V/mm |
| Mechanism | photorefractive space charge screening the bound charge on charged domain walls. **Cumulative in exposure, not threshold.** |
| Retention measured | 6 hours at fixed temperature |

The woven state is a *higher* free-energy local minimum, held up by its own topology and paying an electrostatic cost for the charged domain walls locked into it. The unwoven state is lower. Everything below follows from that asymmetry.

---

## Why This Is Not RAM

The intuitive reading — a 3D lattice where each crossing is a bit you can flip at will with a laser — fails. But it fails in the specific way that flash memory "fails," which is to say it lands on a different and entirely workable model. The distinction matters, so it comes first.

### 1. The writable unit is a thread segment, not a crossing

The laser does not flip *L*_K from +1 to −1. It cuts threads, and every crossing that thread passes through goes with it. In the paper's 20 × 20 µm scan, one whole diagonal family is removed and the other is left untouched.

This is the fact that determines everything downstream, and it is easy to miss because the *L*_K notation is per-crossing and invites a per-crossing model. The crossing is not a cell. It is the place where two threads happen to be simultaneously visible. **The register is the thread.**

There is still a storable bit, and it is not the one the linking number suggests:

> **woven = 0, unwoven = 1.** The *L*_K value is a don't-care for storage.

That bit is monotone, deterministic, high-contrast, and readable non-destructively without disturbing it. But the operation that sets it is:

```
cut(thread, segment)   →  all crossings on that segment become 1
```

not `program(site)`. Whether these differ by a factor of ten or a factor of a thousand depends entirely on the shortest segment the optics can remove, which nobody has measured. See §"The Segment Length Problem" below — it is the single most important unknown about this material and it displaces everything I previously ranked above it.

The NAND analogy still holds at the level of the operation *set* — one-way program plus a coarse bulk erase, so flash translation layers, log-structured writes, copy-on-write and garbage collection all transfer. But the coding theory does not transfer cleanly. Rivest and Shamir's WOM codes (*Information and Control* 55, 1982) assume **independent cells**, and these cells are not independent: writing one commits every other cell on the same line. The achievable write patterns are unions of line segments on a grid, which is a covering-design problem rather than the standard WOM setting, and the log₂(*t*+1) bits per cell figure is an upper bound this geometry will not reach. I quoted it earlier in this document's history as though it applied directly. It doesn't.

**Erase granularity is structural and coarse.** Reformatting requires a pass through *T*_C at under 0.4 K/min, and faster cooling produces no weave at all. A locally heated spot in a bulk thermal bath re-equilibrates in milliseconds — four to five orders of magnitude too fast. Local reformat is not an engineering problem awaiting a solution but something the material forbids: **the erase block is the entire crystal.**

So: not RAM. Write-once, read-many, with line-granular writes and a device-wide format costing at least 20 minutes that wipes everything including the identity in §A below.

### The Segment Length Problem

Let *p* be the lattice pitch and *s* the shortest cuttable segment. Total crossings in a crystal of area *W* × *H* is *WH*/*p*². Independent write operations is smaller by the number of crossings each cut consumes:

```
usable bits  ≈  (WH / p²) · (p / s)  =  WH / (p·s)
```

The derating factor is **p/s**, and it spans two orders of magnitude across the plausible range:

| Minimum segment *s* | Bits, 3.4 × 2.1 mm at *p* = 10 µm | Notes |
|---|---|---|
| Full thread (~3 mm) | ~10³ | ≈ 130 bytes for the whole crystal |
| 100 µm | ~7 × 10³ | ~900 bytes |
| 10 µm (= *p*) | ~7 × 10⁴ | full areal density, ~9 kB |

At the top row the device is not a storage medium in any sense — a 3.4 × 2.1 mm crystal holds less than a tweet. At the bottom row it is a modest but real archival medium. Nothing else about the material moves the answer; this one parameter does.

It also inverts the density argument I made earlier in this document. Finer pitch buys areal crossings quadratically but buys *bits* only linearly, because each cut then ruins proportionally more crossings. Meanwhile PUF entropy, which is genuinely per-crossing, keeps its quadratic scaling. **Shrinking the pitch shifts the crystal toward being an identity token and away from being a storage device.** That is the opposite of the conclusion in the density section as first written, and it is correct.

Two things have to be true for short segments to work, and neither is tested:

1. **The cut must terminate.** A thread is a continuous domain. There is no obvious reason a partial disentanglement stays where the beam put it rather than unzipping along the thread to the nearest pinning site. If it unzips, *s* is set by pinning-site spacing regardless of how tight the focus is, and better optics buy nothing.
2. **Pinning sites must exist at useful spacing.** The compositional striations are the natural candidate, since they already template the lattice. If they pin, *s* quantises to the lattice constant and the bottom row of the table is achievable. This would be a very fortunate coincidence and should not be assumed.

The paper's scan was 20 × 20 µm on a 10 µm lattice, two periods across. Nobody has probed below that. The experiment is to shrink the scan region toward a single period and image where the cut actually stops — same rig, same afternoon as the fluence walk-down.

### 2. The write is cumulative, which costs latency and buys parallelism

The disentangling is photorefractive space-charge build-up, accumulating with exposure rather than firing at a threshold. Write time is an integral, not a cycle, and no pipeline should expect fixed-latency writes from it. The paper's 1 s per 0.5 µm step was set by Raman integration rather than by the physics, so the true floor is unmeasured — but serial scanning at anything near that rate is hopeless for bulk data.

The same property is the escape, but the escape is a source array rather than a mask. A cumulative mechanism is plausibly **fluence-limited rather than intensity-limited**, in which case many sites can be written at once at proportionally lower intensity each. Brute-force parallelism at the demonstrated intensity is not an option — 6.3×10⁶ W/cm² over 1 mm² is 63 kW — so everything depends on how far intensity can be traded down against time. Which is the question below.

### Write energy per bit

Write energy per bit, from the paper's own numbers:

```
power at the spot   = 6.3e6 W/cm² × π(0.4 µm)²        ≈ 32 mW
energy per step     = 32 mW × 1 s                      ≈ 32 mJ
20 × 20 µm scan     = 1600 steps × 32 mJ               ≈ 51 J
crossings cleared   = 4  (at the demonstrated 10 µm pitch)
                                                       ≈ 13 J per bit
```

Thirteen joules per bit is about 10⁹ times worse than a NAND program at ~10 nJ. Taken at face value the device is dead on arrival.

It should not be taken at face value. The 1 s exposure was a Raman integration time, chosen so the spectrometer could collect, not a write parameter. The physics floor is the energy needed to build a space-charge field to the ~250 V/mm coercive point over a crossing volume:

```
½ · ε_r ε_0 · E²  =  ½ · 1e4 · 8.85e-12 · (2.5e5)²    ≈ 2.8 kJ/m³
× crossing volume (10 × 10 × 2 µm = 2e-16 m³)          ≈ 0.5 pJ per bit
```

**The demonstrated exposure sits roughly 10¹³ above the thermodynamic floor, and the floor sits 10⁴ below NAND.** Write energy lives in that gap, and the position within it is set by one unmeasured quantity: the quantum efficiency of carrier photogeneration from the deep in-band impurity levels that drive the photorefractive response.

Measuring it is trivial — second only to the segment length question above. Repeat the disentangling scan while walking exposure down — decade steps in intensity, decade steps in dwell — and find where the effect stops. If the product is conserved across those steps the mechanism is fluence-limited and parallel writing works; if it collapses below some intensity, dark decay is winning and that intensity is the hard floor for both parallel writing and dark storage. Either outcome is worth having and it is an afternoon on the existing rig.

### Two write architectures, both worth building

**Modulator array (preferred).** A DMD or LCoS panel reflecting one high-power source, or a VCSEL array with one emitter per site. Arbitrary patterns, full parallelism, no moving parts. This is the right primary instrument and it is the one a data-storage device needs, because the pattern *is* the data and changes on every write. A fixed photomask cannot do this job; masks are for replicating an unchanging pattern, which in storage terms is stamping rather than recording. The cost is the source: total optical power scales with the number of sites written simultaneously, so the array size is set directly by the energy-per-bit figure above.

**Fixed photomask (special case).** Only sensible for mass-replicating identical content — the pressed-disc analogue to the modulator's burned disc. One mask, one flood exposure, one plane, arbitrarily many crystals. Cheap per unit at volume and useless for anything written once per device. Worth keeping as an option because archival distribution is a real use case and it is the cheapest possible path to it.

Reading is already parallel and I initially understated this. The paper images the fabric with polarised white-light microscopy — wide-field, camera-based, no scanning. Telling woven from unwoven does not require SHG; SHG was used for the finer *L*_K and domain-wall work. A filtered NIR wide-field exposure reads a whole plane at once, and staying off the visible band avoids erasing what is being read. Where that band edge sits is unmeasured and is the same unknown as everywhere else in this document.

The catch is that photorefractive build-up races dark decay, so there is some intensity floor below which the space charge never saturates and nothing is written. That floor is unmeasured. It is the same unknown as open problem 2, and it is now load-bearing twice: it sets both whether masked parallel writing works and whether the medium can be handled in a lit room.

### 3. Photon momentum cannot be the write vector

A tempting hypothesis is that the laser's radiation pressure pushes a thread to reform on the other side, giving a directional write by choosing the angle of incidence. The numbers rule it out.

At the paper's stated intensity, treating the beam as fully absorbed:

```
P_rad = I / c = 6.3e10 W/m² / 3.0e8 m/s ≈ 210 Pa
```

The stress scale needed to drive a domain wall is roughly `2·P_s·E_c`. Taking *E*_c = 250 V/mm from the paper's I–E loop and *P*_s ≈ 0.1 C/m² for KTN near *T*_C:

```
2 · 0.1 C/m² · 2.5e5 V/m = 5e4 J/m³ = 50 kPa
```

Radiation pressure is **~240× too small**, and that's the generous bound. KTN's band gap sits near 400 nm, so the crystal is largely transparent at 514 nm and absorbs only at impurity levels; the actual momentum delivered is a small fraction of the full-absorption figure, pushing the shortfall past 10⁴. The momentum is also along the beam axis, whereas the relevant polarisation components *P*_x and *P*_y are in-plane. And PFM shows no detectable deformation of the crystal under weaving, so there is no compliant free body for momentum to act on.

Meanwhile the paper's own control experiment settles the question: **a static bias field above 200 V/mm produces the same disentangling with no photons at all**, and the effect is wavelength-selective in a way that tracks charge photogeneration rather than momentum. The light works, but it works by liberating carriers that screen the charged domain walls. Electrostatics, not mechanics.

### 4. "The structure is the address" is not true here

The appeal of a physical hash map is eliminating the layer between an address and a location. But the crossing lattice is **inherited from periodic growth striations** — it is a regular grid, exactly the geometry a conventional memory array already has. Nothing about it is content-addressed. The map from an address to a physical site still has to be computed and executed by whatever steers the beam. The abstraction layer isn't removed; it's relocated into a galvanometer, which is a strictly worse place for it.

### Density, for completeness

Two different reads have two different resolution requirements, and conflating them was an error in the first draft of this document.

**Reading the data channel** — woven versus unwoven — needs only lateral contrast, which polarised wide-field imaging already delivers at ~0.9 µm. **Reading the PUF channel** — which thread is above which — needs axial resolution to resolve the crossing, and the paper's multifocus imaging manages ~2.1 µm. So the pitch floor differs by channel: roughly 1 µm for storage, set by the finest achievable striation period, and roughly 2 µm for identity, set by axial optics.

Storage capacity is *WH*/(*p*·*s*) from the section above, not *WH*/*p*². Per cm² at the 1 µm floor:

```
s = p = 1 µm     →  1e8 bits/cm²  ≈ 12 MB/cm²     (requires clean short cuts)
s = 100 µm       →  1e6 bits/cm²  ≈ 125 kB/cm²
s = full thread  →  ~1e4 bits/cm² ≈ 1 kB/cm²
```

The top row is roughly 10³ below planar flash and an order below M-DISC, which claims century-scale archival retention at ~10⁹ bits/cm². The bottom row is not a storage medium. Since *s* is unmeasured, the honest statement is that this substrate's storage density is unknown to within four orders of magnitude, and that no other parameter in the material comes close to mattering as much.

PUF entropy is unaffected by any of this, since it is genuinely per-crossing: 2.5 × 10⁷ crossings/cm² at the 2 µm axial floor. Even the worst case for storage leaves entropy density four orders of magnitude in excess of what a key needs.

A volumetric read through a transparent crystal is a line integral along the beam anyway, not a voxel read, so recovering a 3D map means tomography rather than addressing — which is a further argument for treating this as a surface-ish medium and putting the effort into array count rather than depth.

---

## What Actually Survives

Strip out the memory framing and the remaining properties are unusually well matched to hardware security. Every item on the "fatal flaw" list above is a virtue here.

### A physically unclonable function with key rotation

A PUF needs to be random, unclonable, stable, and cheaply readable. This substrate is all four:

- **Random.** The *L*_K distribution is history-dependent and differs on every cooldown. The paper states this explicitly and demonstrates it across multiple thermal cycles.
- **Unclonable.** You cannot grow a crystal to a target weave. The pattern is produced by spontaneous symmetry breaking, seeded by frozen-in compositional disorder in the Nb/Ta and K/Li substitution. There is no manufacturing path to a chosen realisation — which is precisely the property that makes it useless as memory.
- **Readable without destroying it.** 1040 nm femtosecond SHG imaging leaves the weave stable, while 514 nm destroys it. That is a clean read/write wavelength separation, and it comes for free from the material's band structure rather than needing to be engineered.
- **Dense enough by orders of magnitude.** The paper's 3.4 × 2.1 mm sample at 10 µm pitch holds ≈ 71,000 crossings ≈ 71 kbit of entropy. A 256-bit key needs a 160 µm square.

The genuinely unusual property is the last one, and it isn't shared by any common PUF:

> **Thermal cycling through *T*_C regenerates the identity.** SRAM PUFs, arbiter PUFs, and optical scattering PUFs are all fixed at manufacture — the device has exactly one identity for life. This substrate has a `rotate()` primitive: heat it above 292 K, cool it slowly, and it acquires a new unclonable identity with the old one unrecoverable.

That maps directly onto key rotation and onto revocation. A root of trust that can prove it has *stopped* being a particular root is hard to build; here it is a thermal cycle. The old key is not deleted from a store that might be imaged — the physical structure that constituted it no longer exists, and the erase is a phase transition rather than an overwrite.

### A tamper-evident seal that destroys itself under exactly the right attacks

Consider what an attacker must do to extract the weave:

- **Look at it in visible light** — visible illumination disentangles it, cumulatively.
- **Probe it electrically** — anything above 200 V/mm disentangles it.
- **Warm it above ~17 °C or cool it below ~11 °C** — outside the window the fabric doesn't exist.
- **Cycle the temperature at all** — the identity is replaced by a different random one.

The medium is fragile against the precise operations an attacker needs and robust against the one channel the legitimate reader uses. Most tamper-evidence has to be bolted on as a mesh or a potting compound; here it's the same physics as the storage. The failure mode is also the right one: an attack destroys the secret rather than leaking it.

The honest cost is that this fragility applies to the owner too. The device needs opaque packaging, a ±1 K thermal envelope inside a 6 K window, and it holds nothing through a power failure that takes the cooler down.

### The two channels share sites, and spending one spends the other

A single crossing carries two quantities: its *L*_K value, which is random and unclonable, and its woven/unwoven state, which is deterministic and writable once. They are not separable resources, and the reason is structural rather than incidental.

The site's state space fibers. The base is {woven, unwoven}; the fiber {+1, −1} exists only over "woven." The data channel is the base, the identity channel is the fiber, and writing a data bit collapses the fiber over that point. So **every data bit written destroys a bit of PUF entropy at that site**, necessarily — not because the two uses compete for space but because they are the base and fiber of one projection.

This also explains the monotonicity without appealing to free energy. Rank can be lowered locally; raising it means restoring a fiber, which requires re-running the symmetry breaking, which is global by construction. `format()` is global because that is what restoring a degree of freedom costs.

That makes the crystal a single budget rather than two overlapping devices, which is a design constraint but a mild one given the numbers. The paper's 3.4 × 2.1 mm sample holds ≈ 71,000 crossings at the demonstrated 10 µm pitch. A 256-bit key needs 256 of them plus margin for read errors and whitening — call it a few thousand. The remaining ~95 % is available as write-once storage. Reserving a region for identity and treating the rest as data is the obvious partition, and unlike a normal storage device the reserved region is not merely policy: writing into it is physically irreversible and the loss is detectable.

A less obvious consequence is that a full data write eventually consumes the identity. A device written to capacity has no unspent crossings left to read a key from, so capacity planning and key lifetime are the same variable.

### Entropy source

The randomness has two independent taps: the *L*_K distribution set by each cooldown, and the random choice of surviving diagonal each time a site is disentangled. The second is per-operation, which is the more useful of the two. Neither has been characterised for bias or spatial correlation, and the striation periodicity that seeds the fabric is an obvious correlation risk — whitening would be mandatory and the raw min-entropy per crossing is unmeasured.

---

## Array Architecture

The drive built around this material is worked out separately in [woven-crystal-stack-architecture.md](woven-crystal-stack-architecture.md). This section covers only what the material itself forces.

A single crystal is not a useful device, for the same reason a single NAND die is not: the erase block is too coarse relative to the medium. The response is the same — build an array — but the constraint that sets its shape is different, and the difference is the interesting part.

In NAND, dicing finer buys finer erase granularity directly, because erase is an electrical operation applied per block. Here **erase is a thermal cycle through *T*_C, so erase granularity is set by the number of independently controlled thermal zones, not by the number of crystals.** Dicing a crystal into ten pieces inside one thermal enclosure buys parallelism in writing and reading, and buys nothing at all in granularity: formatting still wipes all ten.

That gives a four-level hierarchy with a sharp cost break in the middle:

| Level | Set by | Cost to add one |
|---|---|---|
| Zone — erase granularity | Independent thermal control | A Peltier stage, its driver, and its enclosure |
| Crystal — parallel access, yield unit | Dicing and mounting | Boule growth and a die |
| Plane — depth, if addressable at all | Optics, unproven (see open problem 8) | Nothing |
| Crossing — the bit | 10 µm now, ~2 µm at best | Nothing |

The zone boundary is where the money goes. Everything above it is cheap and everything at it is an entire thermal control loop holding ±1 K inside a 6 K window, which is a real per-zone bill of materials and a real power draw. A design will therefore group many crystals per zone and accept coarse erase, exactly the trade NAND made when erase blocks grew from kilobytes to megabytes as dies got denser.

### Dicing bounds thread length, which is a second reason to build the array

The segment length problem has a packaging answer that costs nothing. A thread cannot extend past the edge of the crystal it lives in, so **die size is a hard upper bound on cut granularity**, independent of optics.

If the worst case turns out to be true — cuts unzip and *s* is the full thread — then a 3 mm die loses ~99% of its crossings per write, while a 100 µm die loses only the ~14 crossings on one thread. Dicing to 100 µm recovers most of the areal density that unbounded unzipping would destroy, at the price of more dies to mount and align.

This is worth stating separately because it changes what the array is *for*. Parallelism and thermal zoning were the reasons to build one; bounding write granularity is a third, and unlike the others it is a hedge against an unmeasured parameter rather than an optimisation of a known one. If the segment-length experiment comes back favourable the argument weakens, but the array is still worth having. If it comes back unfavourable, dicing is the only mitigation available and the die size becomes the primary design variable.

The floor is set by how small a crystal can host the fabric at all. The paper reports weaving in samples from 24 to 500 µm thick, which bounds one dimension but says nothing about lateral extent, and the fabric emerges from striations that need enough periods to template a lattice. Somewhere below a few tens of microns there is presumably nothing left to weave. Unmeasured, and it caps the mitigation.

 These are top-seeded-solution boule-grown single crystals, roughly 3.4 × 2.1 × 0.5 mm in the paper, not wafer-scale material — cost per die is closer to an optical component than to a chip, and yield is a growth problem rather than a lithography problem. And the fabric depends on the growth striations, so die-to-die variation in the striation period is variation in the bit pitch itself. That last point cuts both ways: it is a manufacturing headache for the storage channel and free additional entropy for the PUF channel.

The upside is that the modulator array and the crystal array compose cleanly. One modulator panel, one thermal zone, many crystals tiled in its field — write many dies in a single exposure, read them in a single camera frame, format them together. The optics amortise across the array rather than scaling with it, which is the opposite of the per-die cost structure in NAND and is the strongest argument for building the array in the first place.

---

## The Experiments, In Priority Order

Three tests, all on the rig that produced the paper, in the order their answers matter.

### 1. Minimum cuttable segment — the gating measurement

Shrink the confocal scan region from the paper's 20 × 20 µm toward a single lattice period and image where the cut actually terminates. Then vary focus tightness independently of scan extent, to separate "the beam only illuminated this much" from "the disentanglement propagated this far."

The two outcomes are not close:

- **Cuts terminate where the beam stops.** *s* → *p*, full areal density, and the substrate is a real archival medium. Better optics buy proportional capacity, so laser precision becomes the development axis.
- **Cuts unzip to pinning sites.** *s* is set by the material and no laser helps. Capacity is bounded by die size and the array has to carry the whole mitigation. If the pinning sites turn out to be the compositional striations themselves, *s* quantises to the lattice constant and this outcome collapses back into the first — which would be a fortunate accident worth checking for specifically.

Everything else in this document is downstream of the answer, including whether "storage medium" is an appropriate phrase at all.

### 2. Minimum write fluence

Walk exposure down in decade steps of intensity and dwell until disentangling stops, per §"The one measurement that decides the device." Settles energy per bit within the 10¹³ span between the demonstrated 13 J/bit and the 0.5 pJ/bit floor, and settles whether parallel writing through a modulator array is possible. Independent of experiment 1 and can run alongside it.

### 3. Field-biased diagonal selection

Disentangling picks one diagonal at random. A DC bias above 200 V/mm also disentangles. **Does a sub-threshold bias applied during 514 nm exposure select which diagonal survives?** If the photoinduced space charge screens charged domain walls until one thread set relaxes, a field breaking the in-plane symmetry between the 45° and 135° populations should bias the outcome. That is a genuine symmetry-breaking term in the right coordinate — what the photon-momentum hypothesis was reaching for and could not supply.

Protocol: repeat the 20 × 20 µm scan at 150, 175, and 200 V/mm in-plane along *x*, then with the field reversed, ~30 realisations each, scoring which diagonal survives. Zero field is the control and should give 50/50.

This is the least important of the three and I ranked it first in earlier versions of this document, which was wrong. It buys a second bit per site and makes a written site readable rather than merely absent, which helps error detection. It does not change whether the device works. Worth running only because the equipment is already set up.

---

## Open Problems

1. **Minimum cuttable segment length.** Whether a cut terminates where the beam stops or unzips along the thread to a pinning site. Sets storage capacity across four orders of magnitude and determines whether laser precision is a useful development axis or irrelevant. Nothing else in this list matters as much.
2. **Retention.** Six hours is the only aging data. A storage or key claim needs months, and needs an Arrhenius barrier measurement rather than a single hold. Broken out into its five separate decay channels in [woven-crystal-stack-architecture.md](woven-crystal-stack-architecture.md).
3. **Dark stability against ambient light.** The erase is cumulative, so there is presumably an intensity below which dark conductivity wins and the weave survives indefinitely. That threshold is unmeasured and it decides whether the device can be handled in a lit room or must live sealed.
4. **Fluence-limited or intensity-limited.** Whether exposure trades against time at constant product, or collapses below some intensity where dark decay wins. Determined by the same experiment as item 10 and decides whether a modulator array can write many sites at reduced per-site power.
5. **Moving *T*_C.** An 11–17 °C operating window needs active cooling. *T*_C in KTN is set by the Nb/Ta ratio and is compositionally tunable over a wide range, so a composition with *T*_C near 340 K would put the window comfortably above ambient. The risk is that the fabric is seeded by growth striations in *T*_C(*x*), so changing composition may perturb the very disorder the effect depends on. This is the most valuable open question in the list — a room-temperature-plus window changes the engineering entirely.
6. **Read band edge.** Wide-field polarised imaging reads woven/unwoven in one exposure, but 514 nm erases and 1040 nm does not. Where the boundary sits determines the read wavelength and whether reading is truly non-destructive. Unmeasured, and it also decides whether the medium survives ambient light (item 3).
7. **Cycle endurance.** How many thermal formats before the striation structure or the trap population degrades. Unknown.
8. **Entropy characterisation.** Min-entropy per crossing, spatial correlation length, and bias from the underlying periodic striations.
9. **Is 3D addressable at all.** The fabric forms at a random history-dependent depth near the surface. Multi-layer addressing may simply not be a thing you get to choose.
10. **Energy per bit.** Where in the 10¹³ span between the demonstrated 13 J/bit and the 0.5 pJ/bit thermodynamic floor the real minimum fluence lands. Decides whether parallel writing works and whether the device beats NAND on write energy. Cheapest experiment in this document.
11. **Practical erase granularity.** The <0.4 K/min requirement appears to forbid local reformat outright, but this is an inference from the cooling-rate data rather than something the paper tests. If some intermediate geometry — a thermally isolated island, a slow local anneal — could reform a weave in a sub-region, the erase block shrinks and the device becomes far more useful. Worth checking before accepting whole-crystal granularity as fixed.
12. **Minimum viable lateral die size.** Dicing bounds thread length and is the only mitigation if cuts unzip, but the fabric needs enough striation periods to template a lattice. The paper bounds thickness (24–500 µm) and says nothing about lateral extent. This caps the mitigation.

---

## Relationship to Prior Work

- **Xin et al. 2026** (above) is the source and demonstrates the substrate, the optical manipulation, and the randomness. It proposes topologically protected photonic memory and neuromorphic computing as applications. This document argues the memory framing is the weaker of the two readings and that hardware security is the stronger one, which the paper does not discuss.
- **Ferroelectric domain wall memory** (Sharma et al., *Sci. Adv.* 3, e1700512, 2017) is the established route: conductive domain walls written and erased in a controlled, reversible way. That is a real memory and this is not competing with it.
- **Optical PUFs** (Pappu et al., *Science* 297, 2026–2030, 2002) use light scattering from a disordered token. Same idea, fixed identity, no rotation primitive.
- **SRAM PUFs** derive identity from threshold-voltage mismatch at power-up. Cheap and deployed, but the identity is permanent and the token is not tamper-evident.
- **WOM codes** (Rivest & Shamir, *Information and Control* 55, 1982; capacity results in Heegard, *IEEE Trans. Inf. Theory*, 1986) are the coding theory for exactly this write model and are directly applicable. Nothing needs inventing here.
- **NAND flash** is the closest architectural relative: one-way program plus coarse bulk erase. The entire flash translation layer and log-structured storage literature applies unchanged, with the caveat that this device's erase block is the whole crystal and takes 20+ minutes rather than milliseconds.
- **PROM and fusible-link ROM** are the historical write-once precedent, and worth noting because they were commercially successful despite having no erase operation at all. One-wayness has never been the thing that kills a storage medium.
- **Core rope memory** is the tempting analogy — data encoded in physical over/under threading — but core rope was woven deliberately at manufacture and was ROM. Here the threading is spontaneous, random, and not chooseable, which inverts the property that made core rope useful.
- **Photorefractive holographic storage** in LiNbO₃ and related crystals is the closest engineering precedent for the volumetric-optical-storage ambition, and its history is instructive: the destructive-readout and dark-decay problems that killed it commercially are the same two problems in items 1 and 2 above.

---

## Honest Assessment

The claim that doesn't survive contact with the methods section is *random-access* memory, and only that. Photon momentum is not a candidate write mechanism and is off by orders of magnitude in the wrong axis. The lattice is a plain periodic grid inherited from growth striations, so it confers no addressing advantage and the "structure is the address" framing is empty.

But the weaker claim survives easily. Woven/unwoven is a real, monotone, deterministically readable bit, and a medium that programs one way and erases in bulk is not exotic — it is flash, and it is PROM, and both have decades of coding theory and systems software behind them. Dismissing this substrate on the grounds that the laser only erases was my error and it was a bad one.

What makes it interesting is not the storage, which is unremarkable and beaten on density by tape. It is that the same crystal, in the same operation, gives an unclonable identity that can be regenerated on demand, read non-destructively in one band and destroyed in another, in a stability window narrow enough that any physical attack on it erases the secret rather than leaking it. A write-once archival medium with a rotatable unclonable serial, where the erase is a phase transition rather than an overwrite, is a device with no close substitute.

The revision that mattered most in writing this was recognising that the crossing is not the cell. The laser cuts threads, a thread runs through every crossing along its length, and so the writable unit is a line segment whose minimum length nobody has measured. That single parameter moves storage capacity across four orders of magnitude, inverts the density argument — finer pitch helps identity quadratically and storage only linearly — and decides whether better optics are the development axis or a waste of money. It is measurable in an afternoon on the rig that produced the paper and it should be measured before anything else.

Retention is second, because six hours is not a number. Moving *T*_C above room temperature is third, because an 11–17 °C window means the device is a refrigerator, and because the striations that seed the weave are the same thing a composition change would perturb.

The storage case is genuinely uncertain and I would not defend it hard. The identity case does not depend on any of the above: crossings are randomly linked per cooldown, unclonable by construction, readable without disturbance, destroyed by exactly the probes an attacker would use, and regenerable on demand by a thermal cycle. That is a device with no close substitute, and it survives every unfavourable answer to every question in this document.

---

## Licence

Dedicated to the public domain under CC0 1.0 Universal. Note that CC0 waives copyright and does not waive patent rights; the function of publishing is defensive, establishing dated prior art so the disclosed ideas cannot easily be patented by someone else.

The underlying experimental work is not mine and is cited above; it is published open access under CC BY 4.0. The analysis, the refutations, the proposed applications, and the proposed experiment are dedicated to the public domain.

Copy it, build it, sell it, improve it. No permission needed and no credit required.
