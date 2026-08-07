# Microplastic Capture in a Suspended Yield-Stress Gel

**License:** CC0 1.0 Universal (public domain dedication)
**Status:** Conceptual. Not built.
**Confidence:** The capture mechanism is sound and quantifiable. Throughput, harvesting, and cost are unresolved, and the honest scope is much narrower than "clean the ocean."

---

## The Idea in One Paragraph

Microplastics are small, and that is the exploitable property. A fluid with a yield stress holds a particle motionless indefinitely if the yield stress exceeds the particle's buoyant stress, and buoyant stress scales linearly with particle radius. For particles in the tens of microns the required yield stress is hundredths of a pascal, trivially achievable with a dilute polysaccharide gel. Push contaminated water through such a gel and dense plastics that would otherwise sink and light plastics that would otherwise float both stop where they enter and stay there. The gel is then harvested as a concentrated sludge.

---

## The Capture Mechanism

A rigid sphere in a yield-stress fluid does not settle at all when the dimensionless yield number exceeds a critical value:

```
Y = τ_y / (Δρ · g · R)
```

Beris et al. (*Journal of Fluid Mechanics* 158, 219-244, 1985) computed a critical value of about 0.143 for a sphere in a Bingham fluid, since confirmed experimentally, with reported values across real materials spanning roughly 0.05 to 0.3. Taking the conservative end and rearranging:

```
τ_y > 0.3 · Δρ · g · R
```

**Worked example, PET fragment.** PET is about 1380 kg/m³ against water at 1000, so `Δρ = 380`. For a 50 µm radius particle:

```
Δρ · g · R = 380 × 9.81 × 5×10⁻⁵ ≈ 0.19 Pa
τ_y > 0.3 × 0.19 ≈ 0.06 Pa
```

Six hundredths of a pascal. Dilute Carbopol, xanthan solutions at fractions of a percent, and okra mucilage all reach yield stresses one to three orders of magnitude above this. **The capture requirement is easy.** Floating plastics such as polyethylene and polypropylene are easier still, since their density contrast with water is smaller.

The scaling is the interesting part. Required yield stress goes as `R`, so a particle ten times smaller needs ten times less yield stress. **This mechanism gets better as particles get smaller,** which is the exact opposite of filtration. Nanoplastics, where filtration fails completely, are the regime where a yield-stress trap is most comfortable.

**Caveats that need measurement:**

- Real microplastics are irregular fibres and flakes, not spheres. High aspect ratio particles have different critical yield numbers and the fibre case is not well characterised. Treat the sphere result as an order-of-magnitude guide.
- Thixotropy cuts both ways. A shear-thinning gel disturbed by flow may temporarily lose its yield stress and release what it caught. Recovery kinetics after shear matter as much as static yield stress.
- Below roughly a micron, Brownian motion can let particles creep through a yield-stress medium over long timescales even when gravitational settling is arrested.

---

## Architecture: Contain It

The gel cannot position or hold itself in open water. Density contrast across a freshwater thermocline is on the order of 0.1 to 0.3 kg/m³, so any scheme relying on the gel finding a depth of neutral buoyancy requires controlling gel density to something like 0.01 percent, which is not achievable when polymer content varies, the gel is still hydrating, and it is accumulating plastics denser than itself. The equilibrium is also not meaningfully stable, since the restoring force from such a weak gradient is negligible against added mass. In practice the gel floats or it sinks. Contain it instead.

**Contactor.** A flow-through column, curtain, or cartridge holding the gel, with contaminated water pumped or gravity-fed through it. Coarse mesh at both ends retains the gel; the mesh does not need to catch the plastics, only the bulk gel. That is the whole trick: "filter 10 µm particles" becomes "retain a bulk gel," and pressure drop and fouling behaviour change completely as a result.

**Loading.** Plastics accumulate throughout the gel volume rather than blinding a surface, because capture happens wherever a particle enters rather than at a face. Loading is limited by when accumulated plastic alters the gel rheology or channels the flow.

**Gel supply.** Produce the polysaccharide by contained fermentation and deploy the purified product. Xanthan is manufactured this way at hundreds of thousands of tonnes per year. Nothing about the mechanism requires okra specifically; okra mucilage is a reasonable starting point because of its rheology and the existing flocculant literature, but the design question is cost per unit of capture and a commodity hydrogel may win.

**Regeneration.** Spent gel comes out as concentrated sludge. Separating plastics from polysaccharide afterwards is straightforward in principle, since the gel is enzymatically or thermally degradable and the plastics are not, and residual polysaccharide is compostable. This step is unglamorous, currently unquantified, and probably where the operating cost lives.

**The central tension** is that a yield-stress medium resists flow, so yield stress high enough to trap particles fights throughput at acceptable pumping cost. Since the required yield stress is very low there is room here, but the design point has to be found empirically.

---

## Scope: Where This Works

Not the open ocean. A gel layer 1 cm thick over 1 km² is 10,000 m³ of gel; at 0.5 percent polymer by mass that is roughly 50 tonnes of polysaccharide per square kilometre, deployed once. Global xanthan production is on the order of 10⁵ tonnes per year, so total world production would treat about 2,000 km² one time. The world ocean is 3.6×10⁸ km².

The real problem is not polymer supply but concentration. Open-ocean microplastic runs 0.1 to 1 particle per cubic metre, and any process that must contact that much water for that little material loses on energetics no matter how good the capture step is.

**Target high-concentration streams instead,** where concentrations are three to five orders of magnitude higher:

- **Wastewater treatment plant tertiary polishing.** A documented major pathway into surface water, already being pumped, with existing infrastructure to insert a contactor.
- **Stormwater and road runoff,** where tyre wear particles dominate by mass.
- **Laundry effluent** at appliance or building scale, catching synthetic textile fibres at source.
- **Industrial process water** at plastic manufacturing and recycling sites.
- **Marina and harbour basins,** semi-enclosed with elevated concentrations.

Less romantic than cleaning the ocean, and the only place the numbers work. It is also where the marginal tonne is cheapest to intercept, so it is arguably where the effort belongs.

---

## If Anyone Revisits Open-Water Deployment

These need answering first and may be disqualifying:

- **Oxygen demand.** Polysaccharides are readily fermentable. Adding tonnes of digestible carbohydrate to a water body is a large BOD load with hypoxia as the likely result, plausibly doing more ecological harm than the plastics.
- **Vertical migration.** Diel vertical migration moves enormous biomass through the water column daily. A gel layer at depth obstructs it.
- **Non-target capture.** A yield-stress trap does not discriminate. It holds plankton, larvae, eggs, and detritus as well as it holds plastic, and by mass it will mostly hold those.
- **Recovery.** Gel that is not recovered is itself pollution.

The contained architecture avoids all four, which is a further argument for it.

---

## Open Questions

1. Critical yield number for high aspect ratio fibres, a large fraction of real microplastic by count.
2. Yield stress recovery kinetics after shear, which determines whether trapped particles are released during flow.
3. Achievable throughput against pressure drop for a given gel yield stress.
4. Loading capacity before rheology change or flow channelling.
5. Separation and disposal route for loaded sludge, and its cost.
6. Cheapest hydrogel per unit of capture.
7. Behaviour with nanoplastics, where the mechanism should be strongest and where nothing else works well.

---

## Prior Art

- **Yield stress criterion for sphere arrest:** Beris, Tsamopoulos, Armstrong and Brown, *Journal of Fluid Mechanics* 158, 219-244 (1985), with extensive experimental confirmation since.
- **Okra and plant mucilage as flocculants for water treatment:** an established literature, including work on microplastic removal specifically.
- **Yield-stress fluids for particle suspension:** standard in drilling fluids, cement, and food processing. Only the application here is unusual.
- **Contained contactor framing and the small-particle scaling argument:** the contribution of this document.

---

## Licence

Dedicated to the public domain under CC0 1.0 Universal. Note that CC0 waives copyright and does not waive patent rights; the function of publishing is defensive, establishing dated prior art so the disclosed ideas cannot easily be patented by someone else.

Copy it, build it, sell it, improve it. No permission needed and no credit required.
