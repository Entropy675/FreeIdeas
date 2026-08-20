# Woven Ferroelectric Domain Fabric as a Storage Substrate

**License:** CC0 1.0 Universal (public domain dedication)
**Status:** Response to a published experimental result. Not built, not simulated.
**Confidence:** The substrate is real and the paper is solid. Random-access memory does not work here. Write-once storage does: the crossing is woven or not, and that bit is monotone, deterministic, and non-destructively readable, which makes the primitive set identical to NAND flash with a device-wide erase block. The stronger applications are a physically unclonable function with a re-randomisation primitive and a tamper-evident seal, both of which look genuinely good. Retention is the gating unknown throughout.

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

### 1. There is no bit flip, but there is a bit — and one-way is not disqualifying

The laser does not flip *L*_K from +1 to −1. It cuts one set of threads and destroys the crossing entirely, and *which* set survives is random. Erase runs downhill in free energy; nothing described in the paper runs uphill locally.

The mistake is to conclude from this that there is no storable bit. The crossing has three states — woven with *L*_K = +1, woven with *L*_K = −1, and unwoven — and the encoding that works is not the one the *L*_K notation invites:

> **woven = 0, unwoven = 1.** The *L*_K value is a don't-care for storage purposes.

That bit is monotone, deterministic, high-contrast, and readable non-destructively at 1040 nm. No control over which diagonal survives is needed. So the primitive set is `program(site)` — irreversible, one-way — plus `format()`, a global thermal operation.

That is exactly NAND flash. Programming sets bits one way; erasure is a coarse, slow, block-granular operation. Every piece of software written to cope with that constraint — flash translation layers, log-structured filesystems, copy-on-write, garbage collection, wear levelling — transfers to this substrate unmodified. And write-once media have their own coding theory: Rivest and Shamir's WOM codes (*Information and Control* 55, 1982) recover multiple write generations from a nominally one-shot medium, with a capacity of log₂(*t*+1) bits per cell across *t* writes. Three write-once cells storing a 2-bit value twice is the canonical construction.

**The binding constraint is erase granularity, not one-wayness, and it is structural.** Reformatting requires a pass through *T*_C at under 0.4 K/min, and faster cooling produces no weave at all. A locally heated spot sitting in a bulk thermal bath re-equilibrates in milliseconds — four to five orders of magnitude too fast. Local reformat is therefore not an engineering problem to be solved but something the material forbids: **the erase block is the entire crystal, permanently.** Finer granularity is available only by dicing into separate dies with independent thermal control, which is a packaging decision made once at build time.

So: not RAM. Write-once, read-many, with a device-wide format that costs at least 20 minutes and wipes everything including the identity in §A below. For archival, notarisation, audit logs, or key storage that is a coherent device. For anything that expects to overwrite in place it is not.

### 2. The write is cumulative, which costs latency and buys parallelism

The disentangling is photorefractive space-charge build-up, accumulating with exposure rather than firing at a threshold. Write time is an integral, not a cycle, and no pipeline should expect fixed-latency writes from it. The paper's 1 s per 0.5 µm step was set by Raman integration rather than by the physics, so the true floor is unmeasured — but serial scanning at anything near that rate is hopeless for bulk data.

The same property is the escape, but the escape is a source array rather than a mask. A cumulative mechanism is plausibly **fluence-limited rather than intensity-limited**, in which case many sites can be written at once at proportionally lower intensity each. Brute-force parallelism at the demonstrated intensity is not an option — 6.3×10⁶ W/cm² over 1 mm² is 63 kW — so everything depends on how far intensity can be traded down against time. Which is the question below.

### The one measurement that decides the device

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

**The demonstrated exposure sits roughly 10¹³ above the thermodynamic floor, and the floor sits 10⁴ below NAND.** Everything about this substrate's viability lives in that gap, and the position within it is set by one unmeasured quantity: the quantum efficiency of carrier photogeneration from the deep in-band impurity levels that drive the photorefractive response.

Measuring it is trivial and should be done before anything else in this document. Repeat the disentangling scan while walking exposure down — decade steps in intensity, decade steps in dwell — and find where the effect stops. If the product is conserved across those steps the mechanism is fluence-limited and parallel writing works; if it collapses below some intensity, dark decay is winning and that intensity is the hard floor for both parallel writing and dark storage. Either outcome is worth having and it is an afternoon on the existing rig.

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

Even granting all of the above, the ceiling is unimpressive. The finest striation period is 0.5 µm, giving a 1 µm fabric constant — but reading *L*_K requires resolving which thread is above the other, and the paper's multifocus imaging has ~2.1 µm axial resolution. Axial optics, not crystal growth, sets the floor at roughly 2 µm pitch:

```
2.5e7 crossings/cm² × 1 bit ≈ 25 Mbit/cm² ≈ 3 MB/cm²
```

That is roughly 10³–10⁴× below planar flash, and WOM coding costs a further factor on top, since multiple write generations trade capacity for rewritability. A volumetric read through a transparent crystal is a line integral along the beam anyway, not a voxel read, so recovering a 3D map means tomography rather than addressing.

The relevant comparison is not DRAM, though. A write-once archival medium competes against optical discs and tape, where M-DISC claims century-scale retention at ~10⁹ bits/cm². This substrate is still an order of magnitude behind that and has no retention data at all, so density is not where it wins. It wins, if it wins, on the two properties in the next section — which no archival medium has.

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

A single crossing carries two independent quantities: its *L*_K value, which is random and unclonable, and its woven/unwoven state, which is deterministic and writable once. These are not separable resources. Reading *L*_K requires the crossing to still be woven, so **every data bit written destroys a bit of PUF entropy at that site.**

That makes the crystal a single budget rather than two overlapping devices, which is a design constraint but a mild one given the numbers. The paper's 3.4 × 2.1 mm sample holds ≈ 71,000 crossings at the demonstrated 10 µm pitch. A 256-bit key needs 256 of them plus margin for read errors and whitening — call it a few thousand. The remaining ~95 % is available as write-once storage. Reserving a region for identity and treating the rest as data is the obvious partition, and unlike a normal storage device the reserved region is not merely policy: writing into it is physically irreversible and the loss is detectable.

A less obvious consequence is that a full data write eventually consumes the identity. A device written to capacity has no unspent crossings left to read a key from, so capacity planning and key lifetime are the same variable.

### Entropy source

The randomness has two independent taps: the *L*_K distribution set by each cooldown, and the random choice of surviving diagonal each time a site is disentangled. The second is per-operation, which is the more useful of the two. Neither has been characterised for bias or spatial correlation, and the striation periodicity that seeds the fabric is an obvious correlation risk — whitening would be mandatory and the raw min-entropy per crossing is unmeasured.

---

## Array Architecture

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

Two further asymmetries against silicon are worth stating plainly. These are top-seeded-solution boule-grown single crystals, roughly 3.4 × 2.1 × 0.5 mm in the paper, not wafer-scale material — cost per die is closer to an optical component than to a chip, and yield is a growth problem rather than a lithography problem. And the fabric depends on the growth striations, so die-to-die variation in the striation period is variation in the bit pitch itself. That last point cuts both ways: it is a manufacturing headache for the storage channel and free additional entropy for the PUF channel.

The upside is that the modulator array and the crystal array compose cleanly. One modulator panel, one thermal zone, many crystals tiled in its field — write many dies in a single exposure, read them in a single camera frame, format them together. The optics amortise across the array rather than scaling with it, which is the opposite of the per-die cost structure in NAND and is the strongest argument for building the array in the first place.

---

## The Experiment That Would Settle It

The whole question of whether a write channel exists reduces to one cheap test, and the paper contains everything needed to set it up.

Disentangling picks one diagonal at random. A DC bias field above 200 V/mm also disentangles. **Does a sub-threshold bias field, applied during 514 nm exposure, select which diagonal survives?**

The mechanism makes it plausible: if the photoinduced space charge screens charged domain walls until one thread set can relax, an applied field that breaks the in-plane symmetry between the 45° and 135° populations should bias which set wins. The field is a genuine symmetry-breaking term in the right coordinate, which is exactly what the photon-momentum hypothesis was reaching for and failing to supply.

Protocol: repeat the paper's 20 × 20 µm confocal scan at 150, 175, and 200 V/mm applied in-plane along *x*, then repeat with the field reversed, ~30 realisations each. Score the fraction of regions retaining the 45° versus the 135° threads. Zero field is the control and should give 50/50.

This experiment is **not gating**. The woven/unwoven encoding in §1 already gives a write-once bit without it. What a working bias field would buy is a *second* bit per site — surviving-diagonal on top of woven/unwoven — roughly doubling capacity and, more interestingly, giving a programmed site a readable value rather than just an absence.

- **If the fraction moves with field sign**, each crossing holds two bits and a programmed site is still readable rather than merely blank, which makes error detection on the data channel much easier.
- **If it stays 50/50**, nothing above changes. The WORM medium, the PUF, and the seal all stand on the woven/unwoven bit alone.

Roughly a week on equipment that already exists in the lab that published the result, and worth running early because it is cheap and it reprices the whole substrate.

---

## Open Problems

1. **Retention.** Six hours is the only aging data. A storage or key claim needs months, and needs an Arrhenius barrier measurement rather than a single hold.
2. **Dark stability against ambient light.** The erase is cumulative, so there is presumably an intensity below which dark conductivity wins and the weave survives indefinitely. That threshold is unmeasured and it decides whether the device can be handled in a lit room or must live sealed.
3. **Fluence-limited or intensity-limited.** Whether exposure trades against time at constant product, or collapses below some intensity where dark decay wins. Determined by the same experiment as item 9 and decides whether a modulator array can write many sites at reduced per-site power.
4. **Moving *T*_C.** An 11–17 °C operating window needs active cooling. *T*_C in KTN is set by the Nb/Ta ratio and is compositionally tunable over a wide range, so a composition with *T*_C near 340 K would put the window comfortably above ambient. The risk is that the fabric is seeded by growth striations in *T*_C(*x*), so changing composition may perturb the very disorder the effect depends on. This is the most valuable open question in the list — a room-temperature-plus window changes the engineering entirely.
5. **Read band edge.** Wide-field polarised imaging reads woven/unwoven in one exposure, but 514 nm erases and 1040 nm does not. Where the boundary sits determines the read wavelength and whether reading is truly non-destructive. Unmeasured, and it also decides whether the medium survives ambient light (item 2).
6. **Cycle endurance.** How many thermal formats before the striation structure or the trap population degrades. Unknown.
7. **Entropy characterisation.** Min-entropy per crossing, spatial correlation length, and bias from the underlying periodic striations.
8. **Is 3D addressable at all.** The fabric forms at a random history-dependent depth near the surface. Multi-layer addressing may simply not be a thing you get to choose.
9. **Energy per bit — the priority measurement.** Where in the 10¹³ span between the demonstrated 13 J/bit and the 0.5 pJ/bit thermodynamic floor the real minimum fluence lands. This single number decides whether parallel writing works, whether the device beats NAND on write energy, and whether it is viable at all. Cheapest experiment in this document.
10. **Practical erase granularity.** The <0.4 K/min requirement appears to forbid local reformat outright, but this is an inference from the cooling-rate data rather than something the paper tests. If some intermediate geometry — a thermally isolated island, a slow local anneal — could reform a weave in a sub-region, the erase block shrinks and the device becomes far more useful. Worth checking before accepting whole-crystal granularity as fixed.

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

Three unknowns gate it, in order. Energy per bit, because the demonstrated exposure and the thermodynamic floor differ by 10¹³ and the answer sits somewhere between "beats NAND by four orders of magnitude" and "dead on arrival" — and because it is an afternoon's work. Retention, because six hours is not a number. And whether *T*_C can be moved above room temperature without destroying the striation mechanism that seeds the weave, because an 11–17 °C window means the device is a refrigerator.

None of these are answered. Two of the three are cheap. Someone should walk the exposure down and find out where the effect stops before anyone builds anything.

---

## Licence

Dedicated to the public domain under CC0 1.0 Universal. Note that CC0 waives copyright and does not waive patent rights; the function of publishing is defensive, establishing dated prior art so the disclosed ideas cannot easily be patented by someone else.

The underlying experimental work is not mine and is cited above; it is published open access under CC BY 4.0. The analysis, the refutations, the proposed applications, and the proposed experiment are dedicated to the public domain.

Copy it, build it, sell it, improve it. No permission needed and no credit required.
