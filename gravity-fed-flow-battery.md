# Domestic Flow Battery Appliance for Grid Stabilization

**Author:** Sibte Kazmi / Anticurrent Entropy Inc.  
**License:** Creative Commons CC0 1.0 Universal (Public Domain Dedication)  
**Date:** June 2026  
**Status:** Conceptual specification — open for implementation, derivation, and improvement by anyone.

---

> *This unit is designed as an appliance. It should be as unremarkable to install and own as a water heater, and as invisible in operation. The grid benefits are a side effect of people buying it for their own reasons.*

---

## Overview

This document describes an iron-sulfate flow battery architecture designed for domestic installation as a self-contained appliance — roughly the footprint of a water heater or home HVAC unit. It is intended to function simultaneously as:

- A household UPS (uninterruptible power supply)
- A grid-stabilizing distributed storage asset
- A peak-shaving device that reduces time-of-use electricity costs

The design is intentionally open. The enabling substrate — the DIY ion exchange membrane developed by [Rowow](https://www.youtube.com/channel/UCKLQPOyfOBf6SQQcPzSVMkg) — is itself open source, and this architecture is released into the public domain to prevent any patent thicket from forming around the system as a whole. The membrane must remain open. Everything above it should also remain open.

---

## Motivation

Flow batteries have been understood for decades. Vanadium redox systems exist at grid scale. The barrier to domestic deployment has always been membrane cost and fabrication complexity.

Rowow's DIY ion exchange membrane — derived from off-the-shelf resin beads pressed into fabric — collapses that barrier. The membrane can now be produced in bulk for cents per square inch by anyone with basic materials. This changes the maintenance model from "replace an expensive component on failure" to "swap a consumable on a schedule," which is the difference between an industrial system and a home appliance.

This document describes the rest of the architecture that follows from that unlock.

---

## Core Architecture

### Physical Form Factor

The unit is designed as a self-contained appliance comparable in footprint to a residential water heater or HVAC unit:

- **Footprint:** approximately 60–90 cm diameter or equivalent rectangular cross-section
- **Height:** approximately 120–180 cm
- **Weight (full):** estimated 150–400 kg depending on reservoir size — floor-mounted, not wall-mounted
- **Installation:** utility room, basement, or garage; requires electrical connection to panel and grid-tie inverter, plus a floor drain or spill containment tray as a precaution

The reservoir volume determines energy capacity. A unit with ~100–150 litres of active electrolyte volume is estimated to provide 5–10 kWh usable storage, sufficient for overnight backup of a typical household. Larger reservoir variants scale linearly.

### Cell Stack

The cell stack is the durable capital asset. It houses:

- Graphite felt electrodes (conductive, non-reactive)
- DIY ion exchange membranes separating the two half-cells
- Manifolds for electrolyte circulation
- Current collectors connected to the inverter

The stack is sized for **peak power delivery rate**, not energy capacity. Power and energy capacity are independent parameters in a flow battery — this is a fundamental architectural advantage over lithium chemistry, where they are coupled at the cell level. A fat stack (multiple cells in parallel) is specified to ensure discharge rate is not the limiting factor for household loads.

### Electrolyte

Iron sulfate with citric acid as stabilizer. Cheap, low-toxicity, stable. The active chemistry occurs at the electrodes; the electrolyte is a bulk fluid that does not meaningfully degrade under normal cycling.

- **Charged state:** Fe²⁺/Fe³⁺ differential maintained across the membrane
- **Discharged state:** differential collapsed
- Electrolyte volume remains in a single integrated reservoir — no bulk fluid movement between tanks is required

Charging regenerates the ionic differential **electrochemically in place**. The electrolyte does not need to physically move between reservoirs during charge or discharge cycles. This eliminates pumps, gravity-feed plumbing, and the associated failure modes entirely. The reservoir is static; only ions move, through the membrane, driven by the electrochemical reaction.

**Capacity is set by reservoir volume.** A larger tank means more stored energy with no other changes to the system. This is the hydraulic variable — not fluid movement, but fluid mass.

### Membranes

DIY ion exchange membranes per Rowow's method. Key properties relevant to this design:

- The membrane does not collect deposited material (iron deposits on the electrode, not the membrane)
- Degradation is gradual and schedule-predictable, not failure-mode-sudden
- Swap procedure is non-destructive to the cell stack
- Cost: dollars to cents per square inch at small batch scale

**Membranes are hot-swappable.** The cell stack is designed so membranes can be replaced without draining the electrolyte or disassembling structural components. Maintenance cadence is scheduled, not reactive — closer to replacing an air filter than servicing a battery.

### Grid Interconnect

Standard grid-tie inverter. No custom interconnect hardware.

The regulatory and certification pathway for grid-connected residential storage is already established by the solar industry. This design deliberately uses that existing pathway. The novel chemistry and hydraulics are entirely behind the inverter interface. From the utility's perspective, this is a standard residential storage asset.

---

## System Properties

### As a Home Appliance

This is the primary framing. The unit installs like a water heater — a tradesperson hooks it up once, and the homeowner never thinks about it except to swap a membrane on a reminder schedule. The maintenance model is:

- **Membranes:** swap every N months on schedule (cost: cents to dollars per swap)
- **Electrolyte:** top off occasionally, does not degrade
- **Electrodes:** likely don't need to be replaced, as the iron buildup can be dissolved fully.
- **Electronics/inverter:** standard residential storage lifetime

No lithium. No thermal runaway risk. No toxic or exotic materials. The electrolyte is iron dissolved in acid — handled safely at the same level of precaution as a car battery, and less hazardous than many household chemicals.

### As a UPS

- Discharge rate is determined by cell stack size (independently tunable from capacity)
- Discharge duration is determined by reservoir volume (independently tunable from power rate)
- The system is actively cycling during normal grid-connected operation, so its actual condition is continuously verified — not inferred after years of float charge degrading silently
- Estimated 5–10 kWh usable at base reservoir size; scales with tank volume

### As a Grid Stabilization Asset

- Distributed units collectively smooth demand variance across the grid
- Peak shaving reduces the economic justification for peaker plant infrastructure — the units charge on cheap off-peak power and discharge during expensive peaks
- Grid stabilization is an emergent property of individual units operating for selfish reasons (backup power, lower bills) — no altruism or regulatory mandate required for adoption
- Aggregate response across a distributed mesh is more forgiving than a single centralized asset with a hard deadline

---

## What This Is Not

- This is not a complete engineering specification. Bill of materials, exact cell geometry, membrane swap mechanism, precise reservoir sizing calculations, electrolyte concentration, and inverter integration details are left to implementers.
- This is not a commercial product. It is a conceptual architecture released for anyone to build, improve, or commercialize.
- This is not novel chemistry. Iron-sulfate flow battery chemistry is well-established. The novelty here is the combination of the DIY membrane accessibility, the in-place electrochemical regeneration (no pump, no gravity plumbing, single static reservoir), the fat stack for appliance-grade power delivery, and the domestic product framing that makes the grid benefit an emergent property of consumer adoption.

---

## Prior Art and Credits

- **Ion exchange membrane:** Rowow — DIY membrane fabrication from resin beads and fabric, derived from open scientific literature. This is the enabling substrate for the entire architecture.
- **Iron-sulfate flow battery chemistry:** Demonstrated by NightHawkInLight (YouTube, June 2026), building on Rowow's membrane work.
- **In-place electrochemical regeneration, single reservoir, appliance form factor:** Original to this document.
- **Domestic UPS / grid stabilization framing:** Original to this document.

---

## License

This document and the architectural concepts it describes are dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

No rights reserved. Copy it, build it, sell it, improve it. The only request — not a condition — is that the membrane fabrication method remain open, because it is the root that makes everything else possible.
