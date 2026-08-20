# Stacked Wafer Architecture for a Woven-Domain Crystal Drive

**License:** CC0 1.0 Universal (public domain dedication)
**Status:** Conceptual. Companion to [woven-ferroelectric-domain-fabric.md](woven-ferroelectric-domain-fabric.md), which covers the material. This document covers the machine built around it.
**Confidence:** The stack geometry is forced by the material and I am confident in it. The head placement is a real three-way trade with a clear answer. Two-photon writing is the load-bearing proposal and it is well-precedented but untested here. Volumetric density is well behind tape today and the gap is worked out below — but the limit is a crystal-growth parameter nobody has tried to minimise, not a physical wall, which is a materially different situation from where optical storage stalled. Durability is entirely unmeasured and is the question that decides whether any of this is an archival medium at all.

---

## The Questions

Everything below is justification. The material-level questions are in [woven-ferroelectric-domain-fabric.md](woven-ferroelectric-domain-fabric.md) and should be answered first; these are the ones that only appear once you try to build a machine.

| # | Question | Why it decides everything | Cost |
|---|---|---|---|
| 1 | **Is there an intensity threshold below which illumination does nothing?** | The medium is cumulative, so writing a deep layer deposits charge in every layer above it. A threshold means a bonded stack can be focus-stacked like Blu-ray; no threshold forces a head between every sub-stack, a 3× density penalty, and makes every *read* cost budget too. | Same experiment as material question 2. |
| 2 | **Is two-photon disentangling reachable at ~1030 nm?** | The whole interleaved-head architecture depends on a depth-confined write. 1040 nm at SHG powers is known not to disentangle, which is exactly the transparent-on-the-way-in condition two-photon needs. | Raise peak power well above SHG conditions at fixed average power; look for disentangling. Days. |
| 3 | **How fine can the striation period be driven?** | Sets the lattice pitch, which sets areal density. Optics already reach ~130 nm with a solid immersion lens; the material stops at ~1 µm. Bounded below by solute transport in the diffusion boundary layer, not by anything optical. | Growth runs at varied rotation rate and modulation. |
| 4 | **Written-state retention versus woven-state retention.** | Unwoven is the lower-energy state, so written bits may outlive blank media — inverted from every other storage medium, and it would let error correction assume a one-directional channel. | Falls out of the material's Arrhenius series if written regions are tracked separately. |

---

## Scope

The material document establishes: the writable unit is a thread segment, erase is a whole-crystal thermal cycle, the medium is cumulative rather than threshold, and the identity channel is stronger than the storage channel. This document takes those as given and asks what hardware follows.

---

## Why a Stack Is Forced

Three independent constraints all point the same way, which is unusual enough to be worth stating plainly.

1. **Erase granularity.** Format is a thermal cycle through *T*_C at under 0.4 K/min. It cannot be localised. The only way to have more than one erase block is to have more than one crystal.
2. **Thread length.** A thread cannot cross a crystal boundary, so die size hard-bounds the worst-case cut. If cuts unzip rather than terminating, small dies are the only mitigation available.
3. **Growth.** KTN:Li is grown by top-seeded solution from a boule. The published sample is 3.4 × 2.1 × 0.52 mm. There is no wafer-scale path here; you get small pieces whether you want them or not.

So the medium is intrinsically many small units. The question is only how to arrange and address them.

**Thin is better on every axis.** The paper reports weaving in samples from 24 to 500 µm, so 25 µm is the demonstrated floor. Thin wafers mean: shorter optical path for the write, less depth gradient, less material between a head and the far face, better thermal coupling for the format cycle, and more independent erase blocks per unit volume. Nothing argues for thick.

---

## The Head Problem

This is the actual design decision and it has three answers.

### Why focus-stacking does not work here

Blu-ray already solved multi-layer optical storage without interleaved heads: BDXL puts four layers in 100 µm and refocuses one external head at depth. Copying that is the obvious move and it fails on the material's defining property.

**The medium is cumulative, not threshold.** Writing layer 5 sends the beam through layers 1–4, and in a photorefractive medium every pass deposits space charge along its path. Phase-change media get away with this because sub-threshold passage does literally nothing; photorefractive build-up has no such floor, it just accumulates. A thousand writes to deep layers will erase the shallow ones.

This is conditional on open problem 3 in the material document — whether dark decay wins below some intensity, giving an effective threshold. If it does, focus-stacking works, this entire section collapses, and the answer is a bonded stack with one external head. That question should be settled before anyone builds anything here.

### Three architectures

Assume 25 µm wafers, 1 cm² each, at the best-case areal density from the material document (1 µm pitch, clean short cuts): **12.5 MB per wafer**. Head assemblies are ~1 mm — a Blu-ray objective has 0.1–0.3 mm working distance but the mounted assembly with actuator is far thicker.

| Architecture | Layer pitch | Wafers/cm | Density | Notes |
|---|---|---|---|---|
| Head between every wafer | 1.025 mm | 10 | **0.12 GB/cm³** | Max parallelism, mostly empty box |
| Head between sub-stacks of 20 | 1.5 mm | 133 | **1.7 GB/cm³** | Requires depth-selective write |
| Bonded stack, external head | 25 µm | 400 | **5.0 GB/cm³** | Requires an intensity threshold |
| *Blu-ray BDXL, for reference* | — | — | *7.4 GB/cm³* | *100 GB in a 120 mm × 1.2 mm disc* |

A head between every wafer costs a **forty-fold** density penalty against the bonded case, paid entirely to head assemblies. It is the wrong answer despite being the intuitive one.

### The recommended structure: sub-stack comb

Bond wafers into sub-stacks of ~20 (500 µm total, within the paper's demonstrated thickness range as a single crystal, and comfortably within it as bonded thin wafers). Put a bidirectional head in each gap between sub-stacks. Each head serves the ten wafers above it and the ten below.

This keeps the two real advantages of interleaving:

- **Transmission reading.** The paper reads by polarised transmission through the crystal; birefringence contrast in reflection is much worse. Heads above and below a sub-stack give source-and-detector geometry for free. Cost: reading a sub-stack occupies both adjacent heads, so heads must be transceivers and read parallelism halves.
- **Halved write depth.** Each head writes only inward, so maximum write depth is 250 µm rather than 500 µm, and the depth gradient problem is halved before any optics are involved.

And it recovers 14× of the density that per-wafer heads throw away.

**Give the outermost wafers to the identity channel.** Top and bottom of the stack are single-sided and cannot be read in transmission. Identity reads only need one face and do not need depth, so allocate the asymmetric wafers to the channel that does not care. This costs nothing and it is the kind of thing that is annoying to retrofit.

---

## Depth-Selective Writing Is the Enabling Trick

The sub-stack comb only works if one head can write ten wafers without damaging the nine it passes through. That requires the write to be confined in *z*, and the standard answer applies directly.

**Write with two-photon absorption at ~1030 nm rather than one-photon at 514 nm.** Absorption rate scales as intensity squared, so deposition is confined to the focal volume and the beam does nothing on the way in or out. This is the entire basis of two-photon 3D lithography and it is precisely the property the cumulative-medium objection needs.

The paper's own data is encouraging and not conclusive. They report that 1040 nm femtosecond pulses — 100 mW average, 79 fs, 34 MHz — leave the weave intact while 514 nm disentangles it. That establishes no *one*-photon effect at 1040 nm, which is exactly the condition two-photon writing requires: transparent on the way in, active only at focus. Whether the two-photon cross-section is reachable at higher peak power is untested. Their SHG imaging conditions were chosen to image without disturbing, so they were deliberately staying below any such threshold.

Two further gains come free:

- **Axial confinement improves the depth gradient.** One-photon writing at NA 0.80 has a depth of focus around 2 µm and deposits along the whole path; two-photon confines to the focal volume with no out-of-focus deposition at all.
- **Non-destructive read at the same wavelength.** 1040 nm at low peak power reads (they demonstrate it), and at high peak power writes. One laser, one optical path, mode switched by pulse energy.

---

## Improving Spot Size

The pinhole idea does not work, and it fails for two independent reasons worth writing down because the intuition behind it is sound and keeps recurring.

**Bethe's law.** Transmission through a sub-wavelength aperture scales as (*r*/λ)⁴. At λ = 514 nm:

```
r = 200 nm  →  T ≈ 2.3e-2
r = 100 nm  →  T ≈ 1.4e-3
r =  50 nm  →  T ≈ 9.0e-5
```

Against the 13 J/bit demonstrated write energy — 10⁹ times worse than NAND before any losses — throwing away another three to four orders is not survivable.

**Near-field only.** Sub-wavelength confinement past an aperture persists roughly a distance *r* before diffraction takes over. This is why NSOM tips must be held tens of nanometres from the sample and why NSOM images surfaces. Writing 12 µm inside a wafer is deep far field. The small spot does not exist where the work needs to happen.

**The multi-hole intuition is a real effect, in the wrong place.** Surrounding an aperture with periodic structure genuinely does concentrate and beam light — extraordinary optical transmission through hole arrays (Ebbesen et al., *Nature* 391, 667, 1998) and bullseye beaming from a corrugated single aperture into a few degrees (Lezec et al., *Science* 297, 820, 2002). Both are plasmonic and require a metal film. Putting metal against a ferroelectric whose write mechanism *is* photoinduced space charge means putting a charge reservoir against the thing you are trying to charge — the metal screens the field you are building. Plus heat, in a medium with a 6 K stability window. Correct physics, incompatible material.

### What does work

**Solid immersion lens.** KTN's refractive index is ~2.3 at 514 nm. An SIL raises effective NA toward *n*:

```
d ≈ λ / (2·NA) = 514 / (2 × 2.0) ≈ 130 nm
```

against the paper's 800 nm spot. Six times tighter laterally and better than that axially, using an entirely conventional component. The SIL can double as the gap-filling optical contact between head and sub-stack, which suits the geometry.

**Two-photon**, as above, which buys √2 laterally and much more axially.

Between them, ~130 nm spots are reachable with off-the-shelf technique. Note that this exceeds what the medium can use: the lattice pitch floor is ~1 µm from the finest striation period. **Optics stop being the limit well before the material does** — which reframes the precision question. It is a crystal growth problem, not a laser problem, unless the segment-length answer comes back badly.

---

## A Materials Answer to the Segment Problem

If cuts unzip along threads rather than terminating, better optics buy nothing and the segment length is set by wherever the disentanglement happens to stop. The mitigation in the material document is dicing, which is crude.

A better one: **engineer pinning sites deliberately.**

The compositional striations already template the lattice, and the paper notes their period is tunable from 0.5 to 10 µm via crystal rotation rate or periodic airflow during growth — and that the periodicity transfers from the growth axis to a second and ultimately a third crystal axis through the slanted 90° domain walls. That is already a 3D modulation produced by oscillating one scalar during pulling.

If a *second*, finer modulation could be superimposed — a different rotation harmonic, or a deliberate perturbation at a period incommensurate with the first — it would create periodic barriers transverse to the thread direction. Cuts would then quantise to that period regardless of unzipping, converting an unbounded material property into a designed one.

This is speculative and I have not checked whether the two modulations would interfere destructively in forming the fabric at all, which is the obvious failure mode. But it is the only proposal I have that attacks the segment problem at its root rather than working around it, and the growth technique it needs already exists in the same lab.

---

## Thermal Architecture

Format is a bulk thermal cycle, so erase granularity equals thermal zone count, and each zone is a full control loop holding ±1 K inside a 6 K window.

Putting a Peltier per sub-stack inside the drive is expensive, bulky, and permanently powered. **Move the format operation out of the drive.** Wafer cartridges live in a refrigerated passive enclosure; formatting happens at a separate station with its own slow-ramp thermal control; the read/write drive holds temperature but never cycles it. This turns *N* permanent control loops into one shared one and matches the access pattern, since a device whose erase costs 20 minutes and wipes everything is not being formatted often.

It also suggests the right overall shape. Expensive drive, cheap passive medium, cartridges, a picker, archival access patterns — that is the LTO tape library model, and it fits this medium better than a disk or SSD form factor does.

---

## Density Reckoning

Where this sits, against the right competitors:

| Medium | Volumetric density | Note |
|---|---|---|
| CD, 1982 | 0.05 GB/cm³ | 650 MB in a 120 × 1.2 mm disc |
| This design, sub-stack comb | **1.7 GB/cm³** | assumes 1 µm pitch, clean short cuts |
| This design, bonded stack | **5.0 GB/cm³** | requires an intensity threshold to exist |
| Blu-ray BDXL | 7.4 GB/cm³ | 100 GB, same disc geometry |
| LTO-9 tape, in cartridge | 78 GB/cm³ | 18 TB in ~231 cm³ |
| LTO-9 tape, media only | ~245 GB/cm³ | 1035 m × 12.65 mm × 5.6 µm |

Tape is the archival competitor, not Blu-ray, and tape is roughly fifty times denser. Both figures for this design assume 1 µm pitch and clean short cuts, neither measured.

**The gap is real and its cause is not what it looks like.** Optical storage stalled at Blu-ray because it hit a diffraction wall: 405 nm at NA 0.85 is the end of the road and no amount of engineering moves it. This medium is not optically limited. A solid immersion lens reaches ~130 nm spots, per the section above, while the lattice pitch floor is ~1 µm — so the binding constraint is the **striation period**, a crystal-growth parameter that one laboratory has tuned across 0.5 to 10 µm by adjusting rotation rate and periodically blowing air into the growth chamber. Nobody has ever tried to minimise it.

Every order of magnitude off the striation period is two orders on areal density and two on the table above. That is a manufacturing question with an unknown answer, not a wall.

A floor does exist and it is worth naming. Striations arise from solute segregation across the diffusion boundary layer during pulling, so their spacing is bounded below by transport physics rather than by optics. 0.5 µm is already good. Whether 100 nm is reachable is the single number that decides whether this medium is ever density-competitive, and it does not appear to have been asked.

Two asymmetries favour the crystal and are easy to miss:

- **Tape's advantage is largely thinness.** LTO-9 tape is 5.6 µm thick against 25 µm wafers here — and 24 µm is simply the thinnest sample the paper happened to test, not a measured floor. Thinner wafers scale this design linearly.
- **There is no chemistry to fail.** Archival media overwhelmingly dies of chemistry: binder hydrolysis in tape, dye degradation in recordable optical, oxide delamination. A single-crystal oxide has none of these. That is a claim about failure *modes*, not about lifetime, and the durability section below is where the actual lifetime question lives.

**What follows for the design.** Density is not where this competes today and betting the architecture on it would be a mistake. But the properties with no substitute at any density — an unclonable identity per wafer, regenerable by thermal cycle, destroyed by exactly the probes an attacker would use to extract it — are available immediately and gated on none of the unknowns above. Build for those first. If the striation floor turns out to be low, density arrives later as a bonus rather than a prerequisite.

---

## Durability and Duration of Bit Storage

**This is the question that decides whether any of the above describes an archival medium or a laboratory demonstration, and it is completely unmeasured.** The paper reports aging for six hours at fixed temperature. Nothing else. Every retention claim anywhere in these two documents rests on that one number, which is not a number.

It is not a single question. At the system level there are five independent decay channels, and a medium has to survive all of them:

**1. Thermodynamic retention of the woven state.** The fabric is a *higher* free-energy local minimum, held up by topology and paying an electrostatic cost for the charged domain walls locked into it. It is metastable by construction, sitting 2 to 8 K below a phase transition in a relaxor-like system that shows glassy dielectric dispersion. The relevant measurement is an Arrhenius barrier: hold samples at several temperatures within and near the window, measure the decay rate of the *L*_K distribution, and extrapolate. Days of work, and it converts "six hours" into a lifetime with error bars. Until someone does this the honest position is that retention is unknown to within many orders of magnitude.

**2. Retention of the written state.** Separate question, and possibly the easier one. The unwoven state is the lower-energy configuration, so a written bit is thermodynamically downhill and should be the stable half of the pair. If true, this medium has the unusual property that **written data outlives blank media** — the opposite of most storage, and directly useful, since it means an archive degrades toward zeros in a known direction rather than toward noise. Worth confirming, because it would let error correction assume a one-directional error channel, which is far cheaper than a symmetric one.

**3. Read disturb.** The medium is cumulative, not threshold. Every read deposits some space charge, and there is no established floor below which a read is free. Over thousands of reads this integrates. The mitigating hope is dark decay competing with build-up (open problem 3 in the material document), which if real gives an effective threshold and makes reads genuinely free. If not real, this medium has a **read budget**, and the number of times an archive can be read before it erases itself is a specification that has to appear on the datasheet. No mainstream archival medium has this property and no existing tooling expects it.

**4. Format cycle endurance.** How many passes through *T*_C before the striation structure, the trap population, or the crystal itself degrades. Thermal cycling drives ferroelastic domain motion and this is a hard crystal with 90° walls, so microcracking over many cycles is a plausible failure mode. Bounds how often identity can be rotated, which matters because rotation is the feature.

**5. Mechanical and interface aging in the stack.** Bonded thin wafers, adhesive layers, index-matching materials, and heads with sub-micron positioning tolerance, all cycled through 8+ K on every format. The crystal may well outlive the assembly around it, which would be an ironic way to lose the no-failure-chemistry advantage claimed in the density section — the oxide has no chemistry to fail, but the glue does.

### What to measure, and what would be disqualifying

The cheapest useful experiment is a temperature-stepped retention series on the *L*_K distribution: several samples, several hold temperatures spanning the 6 K window and a few K outside it, imaged periodically over weeks. That yields the Arrhenius barrier, which yields room-temperature-equivalent lifetime, which is the number every claim here needs.

Thresholds worth setting in advance, so the result is interpreted honestly rather than rationalised:

- **Under ~1 year extrapolated:** not an archival medium. The identity applications survive, since a key that must be rotated annually is acceptable and rotation is a supported operation, but "storage" should be dropped from the description.
- **1 to 30 years:** competitive with tape, which is generally rated around 30 years and in practice is migrated well before that.
- **Over 100 years:** the interesting regime, and the one where the absence of failure chemistry would actually pay off against M-DISC's century claim.

Note the asymmetry in what a bad answer costs. Poor retention kills the storage case entirely and barely touches the identity case, which is one more reason the architecture should be built around identity first. A root of trust that must re-key every six months is unusual but coherent. An archive that erases itself in six months is not an archive.

---

## Open Problems

1. **Durability and duration of bit storage.** Five separate decay channels, six hours of data, no Arrhenius barrier. See the section above. Nothing else in this list matters if this one comes back badly, and the cheapest version of the experiment is a few weeks of periodic imaging at stepped hold temperatures.
2. **Does an intensity threshold exist?** Decides between the bonded stack and the comb — a factor of three in density — and separately decides whether reads are free or come out of a budget. Material document, open problem 3.
3. **Is two-photon disentangling reachable?** The whole comb architecture depends on it. Test: raise peak power at 1030 nm well above the paper's SHG conditions while holding average power constant, and look for disentangling.
4. **Bonding thin wafers without destroying the fabric.** The weave is sensitive to strain and to anything that perturbs the striation-templated *T*_C(*x*) profile. Adhesive layers add index mismatch on every optical path.
5. **Minimum viable lateral die size,** which caps dicing as a mitigation for unzipping cuts.
6. **Superimposed growth modulation** for engineered pinning, per the section above. Does a second harmonic pin cuts, or does it prevent the fabric forming at all?
7. **Wafer-scale growth.** Everything here assumes 1 cm² wafers; the published sample is 3.4 × 2.1 mm. Top-seeded solution growth at that scale is unaddressed and may simply not be available.
8. **Head positioning tolerance** across a thermally cycled stack, given that formatting moves the whole assembly through 8+ K.
9. **Striation period floor.** How fine solute-segregation striations can be driven before the diffusion boundary layer sets a limit. Decides whether density is ever competitive, per the density section.

---

## Licence

Dedicated to the public domain under CC0 1.0 Universal. CC0 waives copyright and does not waive patent rights; the function of publishing is defensive, establishing dated prior art.

Copy it, build it, sell it, improve it. No permission needed and no credit required.
