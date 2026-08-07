# Microplastic Capture: Flocculant Delivery into a Yield-Stress Gel

**License:** CC0 1.0 Universal (public domain dedication)
**Status:** Conceptual. Not built. The flocculation half is published and proven; the capture half is not.
**Confidence:** The capture physics is sound and quantifiable. The contactor geometry, gel persistence under flow, and the economics are all unresolved, and any one of them could sink it.

---

## The Idea in One Paragraph

Two mechanisms that look opposed are actually a delivery system and a net. Bridging flocculation, already demonstrated with plant polysaccharides, makes microplastic fines large enough to move. A yield-stress gel then holds whatever arrives, permanently, because a gel with a yield stress above the particle's buoyant stress does not let it move at all. The counterintuitive part is that flocculation does not make the trapping harder, because flocs are fractal and mostly water, so growth in size is cancelled by loss in density. What you get is a particle that arrives far faster and is no harder to hold.

---

## Part 1: Flocculation as Transport

Plant-derived polysaccharides are effective microplastic flocculants. Okra and fenugreek extracts remove roughly 77 to 89 percent of microplastics depending on water source, at about 1 g/L with 30 to 60 minutes of contact time, matching or beating polyacrylamide. The mechanism is bridging: high molecular weight polymer chains, above roughly 100 kDa, span between particles and pull them into aggregates. This is confirmed by zeta-potential measurement rather than assumed, and it works within existing water treatment infrastructure.

Flocculation is a *transport* intervention. It does not destroy or bind plastic chemically. It makes particles bigger so they settle.

The reason this matters is that unaided fines do not settle at all on any useful timescale. Stokes settling for polyethylene terephthalate against water:

| Particle radius | Settling velocity | Time to fall 1 m |
|---|---|---|
| 50 µm | 2.07 mm/s | 8 minutes |
| 0.5 µm | 0.21 µm/s | 56 days |

A 1 µm particle is not slow to settle. It effectively does not settle. It is also, not coincidentally, near the classic minimum in collector capture efficiency, where the particle is too large for Brownian diffusion to help and too small for interception and sedimentation to help. Fines in this band are the hardest fraction for any physical removal process, and they are the plausible explanation for the shortfall in the published flocculation results.

---

## Part 2: Why Flocculation Does Not Break the Trap

A rigid sphere in a yield-stress fluid does not settle at all when the dimensionless yield number exceeds a critical value:

```
Y = τ_y / (Δρ · g · R)
```

Beris et al. (*Journal of Fluid Mechanics* 158, 219-244, 1985) computed a critical value near 0.143 for a sphere in a Bingham fluid, confirmed experimentally, with reported values across real materials spanning roughly 0.05 to 0.3. Taking the conservative end:

```
τ_y > 0.3 · Δρ · g · R
```

For a 50 µm radius PET fragment (`Δρ = 380 kg/m³`), `Δρ·g·R ≈ 0.19 Pa`, so `τ_y > 0.06 Pa`. Dilute Carbopol, xanthan at fractions of a percent, and okra mucilage all exceed this by one to three orders of magnitude. **The capture requirement is easy.**

Naively, flocculation should ruin this, since `R` grows and the required yield stress grows with it. It does not, because flocs are fractal aggregates that are mostly entrained water. For fractal dimension `d_f` and primaries of radius `R_p`, solid volume fraction goes as `(R_f/R_p)^(d_f−3)`, so the effective density contrast falls as the floc grows:

```
Δρ_f = Δρ_p · (R_f/R_p)^(d_f − 3)
```

Substituting into the buoyant stress term:

```
Δρ_f · g · R_f = Δρ_p · g · R_p · (R_f/R_p)^(d_f − 2)
```

**The exponent is `d_f − 2`, so size gain and density loss very nearly cancel.** The same substitution into Stokes settling gives `v ∝ (R_f/R_p)^(d_f − 1)`, an exponent one higher. Growing a floc therefore buys a full factor of `(R_f/R_p)` in arrival speed at almost no cost in holding difficulty:

| `d_f` | Required τ_y, 100x growth | Settling speed, 100x growth |
|---|---|---|
| 1.8 | ×0.40 | ×40 |
| 1.9 | ×0.63 | ×63 |
| 2.0 | ×1.00 | ×100 |
| 2.1 | ×1.58 | ×158 |
| 2.2 | ×2.51 | ×251 |

Bridging flocculation produces open, stringy aggregates, typically `d_f ≈ 1.8` to `2.1`. In that band, flocculation is free or better than free: at `d_f = 1.9` a 100x floc is 37 percent *easier* to hold and 63 times faster to arrive. Even at an unfavourable `d_f = 2.2`, the requirement rises only from 0.06 Pa to 0.15 Pa, still trivially achievable.

**This is the load-bearing result of the document, and it is the one to attack first.** Everything downstream depends on `d_f` staying below about 2.2 for real okra-bridged microplastic flocs, which has not been measured.

---

## Part 3: The Transport Budget

Capture time is `t = h / v`, where `h` is the distance a particle must travel to reach a collecting surface. Flocculation raises `v`. Distributed gel lowers `h`, because gel can be spread through a packed volume, whereas a sedimentation basin's depth is fixed by its geometry. The combined system attacks both terms, and it needs to, because neither alone is sufficient.

For a 1 µm primary particle at `d_f = 1.9`:

| Floc growth | Velocity | Surface loading equivalent | 1 m | 10 cm | 1 cm |
|---|---|---|---|---|---|
| none | 0.21 µm/s | 0.0007 m/h | 56 days | 5.6 days | 13 hours |
| 100x | 13.1 µm/s | 0.047 m/h | 21 hours | 128 min | 13 min |
| 1000x | 104 µm/s | 0.37 m/h | 2.7 hours | 16 min | 1.6 min |

Read the surface loading column against conventional clarifier practice, which runs around 1 to 2 m/h. **Even flocced a thousandfold, the fine fraction settles too slowly to be captured by a conventional settling basin.** Flocculation alone does not rescue the fines, which is consistent with the removal ceiling in the published work.

The same flocs are captured in under two minutes if the collecting surface is a centimetre away instead of metres. That is the entire argument for the combined system: flocculation makes the fines mobile, and distributed gel shortens the distance they have to be mobile for.

---

## Part 4: Architecture

**Stage 1, flocculation.** Conventional rapid mix and flocculation basin, dosing plant polysaccharide at published rates. Existing unit process technology; nothing here is novel.

**Stage 2, gel capture.** The gel cannot be the flowing phase, since a yield-stress medium that is being forced to flow has by definition yielded and is no longer trapping. The gel must be a stationary phase with water moving past it:

- Gel coated onto or held within a structured packing, with flow through the interstices and capture by interception and sedimentation onto gel surfaces, or
- Horizontal gel layers with shallow spacing in a lamella-like geometry, with flow between them, or
- A gel curtain or cartridge that flow crosses transversely.

In every case, particles cross from moving water into stationary gel over a short distance, and the yield stress converts arrival into permanent retention.

**Retention is the property that distinguishes this from granular filtration.** Conventional depth filters lose captured particles to re-entrainment under shear and to breakthrough during backwash. A yield-stress medium does not release what it holds unless the medium itself is yielded. Floc fragility, normally a problem, is benign here: a floc sheared apart on entry becomes smaller particles, which the trap holds more easily.

**The stages must be spatially separated.** Bridging polymer will bridge the gel's own polymer network as readily as it bridges plastic. Flocculant carried into the gel stage will foul it.

**Harvest.** Loaded gel is removed as concentrated sludge. The gel is enzymatically or thermally degradable and the plastics are not, so separation is straightforward in principle. In practice this step is unquantified and is the likely home of the operating cost.

---

## Part 5: Keeping the Gel There

A stationary gel in a flowing stream erodes. Losing it is not merely a consumable cost: eroded polysaccharide is biochemical oxygen demand in the effluent, and effluent BOD is a permit-limited parameter. Continuous replenishment is therefore mandatory, and how you do it is a real fork in the design.

### Option A: dose from a contained fermenter

Manufacture the polysaccharide by industrial fermentation, as xanthan already is at hundreds of thousands of tonnes per year, and meter it into the contactor to offset erosion.

*Solves:* fully contained biology, existing regulatory category, defined and consistent product, independent control of gel properties and dose rate.

*Weaknesses:* capital and logistics for a supply chain that must run forever. More seriously, **pumping a yield-stress gel shears it**, and thixotropic recovery after shear is often slow and sometimes incomplete. The yield stress you deliver at the contactor may be well below the yield stress you manufactured. Nobody has measured recovery for these materials at these concentrations, and if recovery is poor this option is dead on arrival.

### Option B: engineered organisms producing gel in situ

The obvious idea, and it fails on three independent grounds. Any one is sufficient, so it is recorded here to save someone the derivation.

**Containment cannot be statistical at these counts.** A half-life is decay, not a bound: it sets a median lifetime, not a maximum. From `N₀` cells you need `log₂(N₀)` half-lives before expected survivors drop below one, and a 100 m³ contactor at ordinary bioreactor density holds around 10¹⁷ cells, so that is roughly 56 half-lives. Worse, the design requires continuous replenishment, so the standing population never decays at all and the escape tail is exponential rather than bounded. Layering on kill-switch reliability does not save it: the best published containment, synthetic auxotrophy on non-canonical amino acids (Mandell and Rovner et al., *Nature*, 2015), reached escape below detection near 10⁻¹² per cell, which at 10¹⁷ cells is still 10⁵ escapees continuously. Ordinary kill switches at 10⁻⁸ give 10⁹. **Probabilistic containment fails because the cell counts are astronomical, and no achievable per-cell reliability closes a gap that wide.** Containment here has to be a hard barrier: a physical wall, a nutrient unavailable downstream, or a kill step already in the process train.

**A monoculture cannot be held in wastewater.** The stream is non-sterile, nutrient-rich, and continuously inoculating the contactor with the entire municipal microbiome. A defined strain competes against thousands of organisms already adapted to exactly that niche, and loses. This is not a containment problem with a containment solution; it is a competition problem with no solution short of sterilising the influent.

**Feeding it works against the plant.** EPS production needs a carbon source, so this means dosing fermentable carbon at the tertiary stage, downstream of the secondary treatment whose entire purpose was removing it. Unconsumed substrate goes straight to the discharge as BOD.

### Option C: native biofilm

Let the gel be a biofilm grown in place from the organisms already present in the stream.

*Solves, and it solves quite a lot:*

- **Self-regeneration with no dosing infrastructure, no supply chain, and no shear damage,** since the polymer network is built in place and never pumped. This also sidesteps Option A's recovery problem entirely.
- **Rheology is in range with margin.** Measured biofilm yield stresses run from well under a pascal into the tens: staphylococcal biofilms show a yield transition between 0.5 and 1.0 Pa, and Pseudomonas colony biofilms are characterised over stress sweeps spanning 0.01 to 100 Pa. Against a requirement of 0.06 to 0.15 Pa there is room to spare.
- **Shear adaptation.** Hydrodynamic shear during growth encodes yield-stress behaviour into the developing biofilm, which behaves as a viscoelastic solid below that stress and a fluid above it. A biofilm grown in the contactor's own flow field is mechanically matched to it.
- **Self-repair where it is needed.** Growth concentrates where substrate delivery is highest, which is where flow is strongest, which is where erosion is worst.
- **No engineered organism, no environmental release, and no new regulatory category.** The unit is a biofilm reactor, which treatment plants already operate.

*New weaknesses, which are real and partly replace the ones it removes:*

- **Sloughing replaces erosion, and is worse in one respect.** Biofilms do not erode smoothly; they detach in chunks. Captured plastic then leaves in pulses rather than as a slow leak, and a single sloughing event can discharge a large fraction of the accumulated inventory at once. A slow leak can be tolerated by a downstream polish; a pulse cannot.
- **The BOD objection returns in weaker form.** Biofilm still consumes substrate. Growing it on residual secondary-effluent carbon is very different from deliberately dosing sugar, but it is not nothing, and a biofilm reactor at the tertiary stage competes with the plant's own effluent quality target.
- **Colonisation follows substrate, not design intent.** The biofilm grows where food is, which is not necessarily where you want gel. Coverage uniformity is unpredictable and will vary across the contactor.
- **Overgrowth clogs.** Biofilm accumulation on structured packing is a known cause of channelling and head loss in biofilm reactors, so this makes the throughput problem in open question 2 strictly worse.
- **You lose control of the material.** Yield stress, thickness, and composition now drift with influent chemistry, temperature, and season, and cannot be dialled in. A dosed gel has properties you specify; a biofilm has properties you observe.
- **Attribution becomes hard.** Biofilms already capture particles by adsorption and interception. Separating yield-stress trapping from ordinary biofilm capture requires a controlled comparison, and without one it is impossible to tell whether the yield-stress mechanism is doing any work at all.

Option C is the live candidate, and it turns the design into a biofilm-coated structured packing downstream of flocculation, which is a moving bed biofilm reactor repurposed as a physical trap rather than a metabolic one. That is a far less novel object than a bespoke organism and far more likely to exist.

---

## Scope

Not the open ocean. A 1 cm gel layer over 1 km² is 10,000 m³ of gel, roughly 50 tonnes of polysaccharide per square kilometre at 0.5 percent by mass. Global xanthan production is on the order of 10⁵ tonnes per year, so total world production would treat about 2,000 km² once. The world ocean is 3.6×10⁸ km².

The binding problem is concentration, not polymer supply. Open ocean microplastic runs 0.1 to 1 particle per cubic metre, and any process that must contact that much water for that little material loses on energetics regardless of capture efficiency.

Target streams three to five orders of magnitude more concentrated:

- **Wastewater treatment plant tertiary polishing.** A documented major pathway to surface water, already pumped, with flocculation infrastructure already present.
- **Stormwater and road runoff,** where tyre wear particles dominate by mass.
- **Laundry effluent** at appliance or building scale, catching synthetic fibres at source.
- **Industrial process water** at plastic manufacturing and recycling sites.
- **Marina and harbour basins.**

---

## Open Questions, Roughly in Order of How Likely They Are to Kill This

**1. Fractal dimension of real flocs.** The entire favourable-cancellation argument rests on `d_f` below about 2.2 for okra-bridged microplastic aggregates. Nobody has measured it. If `d_f` runs high, or if flocs compact under shear as they often do, the required yield stress rises and the throughput tension below gets worse. Measure this before anything else.

**2. Yield stress against throughput.** The structural tension in the whole concept. Yield stress high enough to trap fights flow through the contactor, and biofilm overgrowth under Option C makes this worse rather than better. None of the proposed stationary-phase geometries has been built, and pressure drop, channelling behaviour, and achievable hydraulic loading are all unknown. It is entirely possible that any geometry with acceptable throughput has too little gel surface to capture usefully.

**3. Gel persistence, and specifically sloughing.** Under Option C this is the dominant unknown: how much accumulated plastic leaves in a detachment event, how often, and whether the pulse can be caught downstream. Under Option A it is instead whether a sheared and pumped gel recovers its yield stress at all. There is no demonstrated way to hold a soft yield-stress medium in place against continuous flow for weeks, by either route.

**4. Selectivity, or rather the total absence of it.** A yield-stress trap does not discriminate. In real wastewater it captures suspended solids, organic matter, and biological material at rates that dwarf the microplastic load by mass. The medium will be loaded overwhelmingly with things that are not plastic, driving consumption, harvest volume, and cost. Any capacity estimate based on plastic loading alone is meaningless.

**5. Whether the removal shortfall is actually fines.** The argument assumes the roughly 20 percent flocculation misses is the sub-micron fraction. Plausible and untested. If the shortfall is instead specific polymer types or surface chemistries that resist bridging, a better net does not help and the effort is misdirected.

**6. Competition from existing tertiary processes.** Membrane bioreactors, sand filtration, and dissolved air flotation already achieve high microplastic removal, and DAF in particular suits low-density particles. This must beat installed alternatives on cost per unit removed, not merely work. That comparison has not been attempted and is the first question any operator will ask.

**7. Attribution under Option C.** Biofilms capture particles by adsorption and interception regardless of yield stress. Demonstrating that the yield-stress mechanism contributes anything requires a controlled comparison against a plain biofilm reactor. Without it, the concept may be an elaborate description of something that already exists.

**8. Flocculant carryover into the capture stage,** and how much separation between stages is required in practice.

**9. Loading capacity before rheology change or flow channelling,** and whether loading degrades yield stress enough to release what was captured.

**10. Harvest and separation cost,** currently unquantified and plausibly dominant.

**11. Yield stress recovery kinetics after shear.** A thixotropic medium disturbed during operation may transiently release trapped particles. Static yield stress alone does not characterise this.

**12. Nanoplastic behaviour.** Below roughly a micron, Brownian motion can let particles creep through a yield-stress medium over long timescales even when gravitational settling is arrested. This is the regime where the concept should be strongest, and it is unmeasured.

**13. Cheapest medium per unit of capture.** Nothing in the mechanism requires okra. Okra is the starting point because of the existing flocculant literature, not because it is optimal for trapping.

---

## Prior Art

- **Plant polysaccharide flocculants for microplastic removal:** Srinivasan and co-workers, including *ACS Omega*, 2024, on fenugreek and okra polymers, establishing bridging as the mechanism via zeta-potential and reporting the removal efficiencies and dosages cited above.
- **Yield stress criterion for sphere arrest:** Beris, Tsamopoulos, Armstrong and Brown, *Journal of Fluid Mechanics* 158, 219-244 (1985), with extensive experimental confirmation since.
- **Fractal aggregate structure and settling:** an established literature on floc fractal dimension and its effect on effective density and settling velocity.
- **Collector capture efficiency and the micron-scale minimum:** classical filtration theory, following Yao, Habibian and O'Melia (1971).
- **Biofilm rheology and shear adaptation:** an established literature reporting biofilm yield stresses from below 1 Pa into the tens of Pa, and shear-dependent mechanical properties during growth.
- **Genetic containment limits:** Mandell et al. and Rovner et al., *Nature*, 2015, on synthetic auxotrophy and measured escape frequencies.
- **Biofilm reactors:** moving bed and fixed film reactors are standard wastewater unit processes.
- **Combining flocculation with a yield-stress capture stage, and the fractal cancellation argument:** the contribution of this document.

---

## Licence

Dedicated to the public domain under CC0 1.0 Universal. Note that CC0 waives copyright and does not waive patent rights; the function of publishing is defensive, establishing dated prior art so the disclosed ideas cannot easily be patented by someone else.

Copy it, build it, sell it, improve it. No permission needed and no credit required.
