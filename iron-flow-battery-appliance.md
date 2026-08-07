# All-Iron Flow Battery as a Domestic Appliance

**License:** CC0 1.0 Universal (public domain dedication)
**Status:** Conceptual architecture. Nothing here has been built or measured.
**Confidence:** The chemistry is well established and commercially deployed at grid scale. The domestic form factor and every number below are speculative, and are order-of-magnitude starting points rather than specifications.

---

> *The design goal is an appliance. It should be as unremarkable to install and own as a water heater. The grid benefits are a side effect of people buying it for their own reasons.*

---

## Overview

An all-iron flow battery sized and packaged for domestic installation, working simultaneously as a household backup supply, a peak-shaving device that exploits time-of-use tariffs, and a distributed grid-stabilising asset as an emergent consequence of the first two.

The chemistry is not novel. The contribution, if any, is the argument that iron flow chemistry is the right chemistry for a *consumer appliance* rather than a container-scale industrial asset, plus an honest accounting of what stands in the way.

---

## Motivation

Lithium dominates residential storage and has real disadvantages in that role: thermal runaway risk in an occupied building, degradation that proceeds invisibly whether or not the unit is used, strained supply chains, and difficult end-of-life handling.

All-iron flow chemistry has the opposite profile. The active materials are iron salts in dilute acid, there is no thermal runaway pathway, and because both electrolytes are the same solution at zero state of charge, crossover between half-cells does not permanently destroy capacity the way it does in vanadium or zinc-bromine systems. Materials are cheap enough that economics are dominated by hardware.

What has kept it out of homes is that it has been engineered as a shipping-container product. This document asks what changes if you engineer it as a water heater instead.

---

## Chemistry

All-iron flow batteries are *hybrid* flow batteries: one half-reaction is a plating reaction, not a soluble redox couple. This single fact drives most of what follows.

**On charge:**

- Negative electrode (plating): `Fe²⁺ + 2e⁻ → Fe⁰`
- Positive electrode (soluble redox): `Fe²⁺ → Fe³⁺ + e⁻`

Both reverse on discharge. Nominal cell voltage is around 1.2 V. Note the stoichiometry: three iron atoms are consumed per two electrons stored.

**Electrolyte:** iron sulfate or chloride in water, acidified, typically with a chelating agent (citrate, glycine) to suppress Fe(OH)₃ precipitation as pH drifts.

**pH is not free.** Published work runs the two electrolytes at different pH: the negative side higher (roughly 3 to 4) to suppress hydrogen evolution during plating, the positive side lower (below 2) to keep ferric iron in solution. A single fully mixed reservoir is therefore not straightforwardly correct even though the electrolytes are identical at zero state of charge. Plan for two reservoirs plus a controlled rebalancing path, and treat one tank as a simplification to be earned.

---

## The Constraint That Governs Everything Else

The usual flow battery headline is that power and energy are independent: stack sets power, tank sets energy. **For all-iron hybrid chemistry that is only half true, and the false half is the important one.**

The negative electrode stores energy as metallic iron plated onto the electrode, bounded by area times areal plating capacity:

```
E_negative ≈ A_electrode × q_areal × V_cell
```

`q_areal` is a property of the electrode felt and how hard you push it, not of the tank. Reported values span roughly 0.02 to 0.3 Ah/cm² depending on felt thickness and how much dendrite formation and efficiency loss you tolerate. Measure it for your own electrode rather than taking a number from a paper.

Worked example: 10 kWh at 1.2 V needs about 8,300 Ah. At 0.15 Ah/cm² that is roughly 5.6 m² of electrode area; at 0.02 Ah/cm² it is 42 m². The difference between a large appliance and a non-starter is set entirely by electrode engineering.

**Consequences:**

1. Tank volume beyond what matches plating capacity buys nothing. The tank sizes the positive side, the stack sizes the negative side, and the two must be balanced.
2. The stack must be sized for energy as well as power.
3. Deep plating is where the engineering risk lives: dendrites, uneven deposition, and coulombic efficiency all degrade as areal capacity rises.

If genuine power/energy decoupling matters more than iron's cost and safety advantages, use a chemistry where both half-reactions are soluble (iron-chromium, vanadium, or an iron-organic couple). That is a different document.

---

## Fluid Handling

**Pumps are required.** It is tempting to try to delete them by leaving the electrolyte static and letting only ions move through the separator. That does not work. Diffusion over distance L takes roughly `L²/D`, and with `D ≈ 10⁻⁹ m²/s` transporting ions one metre by diffusion alone takes on the order of 10⁹ seconds. Without forced convection, only the electrolyte physically inside the stack participates and the reservoir is inert ballast.

This is not a serious cost. Circulation runs at low head and low flow, comparable to a hydronic heating system. It does add a maintenance item, a parasitic load of a few percent, a seal-leak failure mode, and audible noise in a house. Budget for all four.

**Hydrogen evolution is unavoidable.** Proton reduction competes with iron plating at the negative electrode; published all-iron systems report hydrogen generation at roughly 1 to 10 percent of nominal operating current.

- **Safety.** Hydrogen accumulating in a sealed enclosure in a basement is an explosion hazard. The unit needs passive venting to outside or an active recombiner. This is certification-relevant, not a detail.
- **Balance.** Every hydrogen molecule evolved removes protons from the negative electrolyte, raising its pH out of the operating window. Real systems use a rebalancing reactor that oxidises evolved hydrogen back to protons while reducing Fe³⁺ on the positive side. A domestic unit needs one, as a component rather than an afterthought.

**Self-discharge is significant.** Plated iron corrodes in acid: `Fe⁰ + 2H⁺ → Fe²⁺ + H₂`. A charged unit sitting idle loses capacity continuously, which is a real problem for a backup framing that assumes energy is there after weeks of not being needed. This design suits a unit that cycles daily on a maintained top-up charge, not one held at full charge for months. Quantifying the idle loss rate is probably the first thing to measure.

---

## Separator

Because both half-cells share the same iron electrolyte, crossover is chemically harmless in a way it is not for vanadium. **An expensive ion-selective membrane is therefore likely unnecessary and a cheap microporous separator can work.** Membrane cost, which is the binding constraint for vanadium, was never the binding constraint here.

Acceptance criteria for any candidate separator are measurable:

- **Area-specific resistance.** Published work notes that above roughly 0.8 Ω·cm² efficiency becomes unacceptable; at 200 mA/cm² that alone puts voltaic efficiency below 75 percent. Measure this first.
- **Proton transport rate,** high enough for the rebalancing scheme to actually equalise pH between electrolytes.
- **Chemical stability** in acidified iron solution over hundreds of cycles, measured rather than assumed.
- **Mechanical integrity** under the pressure differential the pumps produce.

A separator demonstrated to work in a benchtop cell is not the same as one characterised against those four numbers, and the gap between them is where projects like this usually die.

**Servicing.** Replacing a separator means opening the stack, which means draining the stack. It does not require draining the main reservoirs if the stack has isolation valves and a drain-back path, and designing for that is worthwhile. But this is a trained installer working with acidic electrolyte, not a homeowner changing an air filter. For genuine appliance-grade serviceability the right target is a sealed cartridge stack swapped whole and remanufactured off-site.

---

## Sizing and Form Factor

Practical energy density is roughly 10 to 25 Wh per litre of electrolyte. Theoretical is around 32 Wh/L at 1.5 M iron and 1.2 V, with utilisation and efficiency taking it down from there.

| Target capacity | Electrolyte volume | Approximate fluid mass |
|---|---|---|
| 2 kWh | 80 to 200 L | 80 to 200 kg |
| 5 kWh | 200 to 500 L | 200 to 500 kg |
| 10 kWh | 400 to 1000 L | 400 to 1000 kg |

A 10 kWh unit holds roughly as much fluid as a large hot tub, which makes the water heater analogy harder than it first looks.

- **Floor loading.** 1000 kg on a 0.8 m² footprint is about 12 kPa. Residential floors are typically designed for around 1.9 kPa live load. This is a slab installation or it needs engineered support. It is not going on a wooden upper floor.
- **Spill containment.** Several hundred litres of acidified iron solution needs a bund sized to the full reservoir volume. Iron sulfate solution stains permanently.

A 1 to 3 kWh unit is genuinely water-heater-sized and a 10 kWh unit is not. The 1 to 3 kWh band may be the interesting product anyway: enough to ride out a short outage and shift a daily peak, small enough to install without structural work.

---

## Grid Interconnect

Standard grid-tie inverter using the interconnection pathway residential solar already established. From the utility's perspective this is an ordinary residential storage asset and the novel parts sit behind the inverter.

That holds for *interconnection* but not for *certification*. Residential storage in North America generally needs UL 1973 for the battery, UL 9540 for the system, UL 1741 SA or SB for the inverter, and compliance with NFPA 855 and local code. A workshop-fabricated separator inside a certified appliance is a serious obstacle. Any commercialisation attempt should treat certification as the long pole, ahead of the chemistry.

---

## Economics

The peak-shaving argument depends on round-trip efficiency, which is where iron flow is weakest. Hydrogen evolution, pumping parasitics, and separator resistance put realistic round-trip efficiency well below lithium's roughly 90 percent; 65 to 75 percent is a reasonable planning assumption pending measurement.

At 70 percent, arbitrage needs a time-of-use spread wider than roughly 1.43x plus amortised hardware cost to break even on energy alone. Whether that clears depends entirely on local tariffs, and in many jurisdictions it does not. Backup value and the avoided cost of not having lithium in the house may matter more.

Grid stabilisation remains genuinely emergent: bought for backup and bill reduction, the aggregate smoothing effect comes free with no altruism or mandate required.

---

## Open Questions

1. Measured areal plating capacity for a candidate electrode felt, and how it degrades with cycle count.
2. Idle self-discharge rate from iron corrosion, which determines whether the backup framing is viable at all.
3. Whether a rebalancing reactor can be made small, passive, and maintenance-free enough for domestic use.
4. Whether a two-reservoir pH-split design can be collapsed to one reservoir at acceptable efficiency cost.
5. Hydrogen venting that satisfies residential code without an active blower.
6. Cartridge stack design allowing whole-unit swap and off-site remanufacture.
7. Realistic installed cost per kWh against lithium at the 1 to 3 kWh scale.

---

## What This Is Not

Not an engineering specification: no bill of materials, cell geometry, electrolyte formulation, or control strategy. Not novel chemistry: all-iron flow chemistry dates to the 1980s and is commercially deployed. Not validated: every number above is a starting point for measurement.

---

## Prior Art

- **All-iron redox flow chemistry:** Hruska and Savinell, *Journal of the Electrochemical Society*, 1981, and the literature following it.
- **Commercial deployment at grid scale:** ESS Tech and others have shipped container-scale all-iron flow systems.
- **Hydrogen rebalancing:** developed by NASA for iron-chromium systems, with subsequent work on capillary-action galvanic reactors and in-tank rebalancing for all-iron.
- **Low-cost separator fabrication:** open and hobbyist work on ion exchange membranes pressed from resin beads and fabric, notably by [Rowow](https://www.youtube.com/channel/UCKLQPOyfOBf6SQQcPzSVMkg), alongside published academic work. This is what prompted the document, though per the caveat above it is more decisive for vanadium than for this chemistry.
- **Accessible demonstration of iron flow chemistry:** NightHawkInLight and others have built benchtop iron flow cells, which is where the plausibility of a small-scale build comes from.
- **Domestic appliance framing and the sizing analysis above:** the contribution of this document, such as it is.

---

## On the Licence

Dedicated to the public domain under CC0 1.0 Universal.

Worth stating plainly: **CC0 does not prevent anyone from filing patents.** It waives copyright in the text and explicitly does not waive patent rights. What publication achieves is *defensive publication*, where a dated enabling disclosure becomes prior art that can block others from patenting what has been disclosed. That only works if the disclosure is specific enough to be enabling and its date is verifiable. Git commit timestamps are weak evidence since history can be rewritten, so archive a copy somewhere with an independent timestamp if you are relying on this.

Copy it, build it, sell it, improve it. No permission needed and no credit required.
