# Two-Stage Latent Image Volumetric 3D Printing

**License:** CC0 1.0 Universal — No rights reserved. This document is dedicated to the public domain.

---

## Concept Summary

A volumetric additive manufacturing approach that decouples spatial encoding from energy delivery, using a two-stage chemical process: a vector-scanning phase that irreversibly converts target voxels to a chemically distinct "activated" species, followed by a global flash exposure that polymerizes only that species.

---

## Background

Computed Axial Lithography (CAL) projects tomographically computed 2D images into a spinning vat of oxygenated photoresin, using oxygen as a radical scavenger to create a polymerization threshold. Only voxels receiving a cumulative light dose above that threshold — the interior of the target geometry — solidify. The result is a layer-free, isotropic part with O(1) print time complexity relative to geometric complexity.

The core insight of CAL is the oxygen inhibition threshold: a non-linear dose-response curve that separates "cured" from "uncured" regions without requiring physical masking. This document proposes extending that insight into a two-stage process that achieves sharper boundary definition and decouples the spatial encoding pass from the energy delivery pass.

---

## Proposed Architecture

### Stage 1 — Latent Image Encoding (Vector Scan)

Two orthogonal laser beams of distinct wavelengths intersect inside a vat of specially formulated resin. Neither beam alone triggers polymerization. At the intersection point, a combined photochemical reaction irreversibly converts the local resin to a chemically distinct "activated" species — a third molecular state separate from both the unactivated bulk and the final cured solid.

The scan follows a pathfinding constraint: beams must always travel through unconverted liquid to reach their target coordinate. This enforces an outside-in or bottom-up scan order and is solvable at the slicer level as a constrained vector generation problem.

### Stage 2 — Global Flash Polymerization

Once the full latent image of the object has been encoded into the vat, a global flood exposure at a third wavelength — one to which the unactivated bulk is essentially transparent — triggers rapid polymerization exclusively in the activated volume. The object develops in place, simultaneously across the entire geometry.

---

## Key Properties

**Boundary sharpness from irreversibility.** Because Stage 1 creates a permanent, chemically distinct species rather than a metastable excited state, molecular diffusion does not degrade edge definition. The boundary is wherever the conversion occurred, and it does not drift. This inverts the diffusion problem faced by reversible dual-beam activation schemes.

**Flash selectivity from spectral separation.** The flash wavelength is chosen to be absorbed only by the activated species, not the bulk. This is a selectivity problem rather than an intensity-threshold problem, and it is substantially easier to engineer: instead of requiring a precise energy floor between "activated" and "unactivated," you require only that the two molecular species have non-overlapping absorption bands at the flash wavelength.

**No beam-path accumulation artifacts.** Because neither scanning beam individually triggers the conversion, sweeping them through the bulk to reach interior coordinates does not leave solid trails. The AND-gate condition is only satisfied at the intersection.

**Print time.** Stage 1 scales with the surface area / complexity of the geometry (vector scan of boundary voxels). Stage 2 is effectively O(1) — the flash develops the entire volume simultaneously regardless of complexity.

---

## Resin Requirements

This architecture places its primary demands on chemistry, not optics.

- **Three spectrally orthogonal absorption bands:** one for each scanning beam wavelength, one for the flash. Absorption curves must have sufficiently narrow profiles that cross-activation ("bleed") between channels is negligible.
- **Irreversible conversion in Stage 1:** the activated species must be a genuinely distinct molecule, not merely an excited state, to prevent thermal relaxation and diffusion from washing out the latent image.
- **Transparency of bulk to flash wavelength:** the unactivated resin must have near-zero absorption at the flash wavelength so the global exposure reaches the interior without attenuation artifacts.
- **Steep dose-response at Stage 2:** the activated species should polymerize with a sharp, non-linear response to the flash to preserve edge definition at the boundary between activated and bulk material.
- **Adequate dark stability:** the activated species must persist long enough for Stage 1 to complete encoding of the full object before Stage 2 is triggered.

Candidate chemical mechanisms worth investigating include photo-de-inhibition (using the intersection beams to destroy a localized inhibitor), photo-base generators, or metal-organic complexes with narrow, tunable absorption profiles. Thixotropic base resins may help suppress Brownian diffusion of activated initiators without introducing the drainage problems of highly viscous systems.

---

## Open Problems

- Identifying or synthesizing resin formulations with sufficient spectral orthogonality across three channels.
- Characterizing the dose-response steepness achievable at Stage 2 and its relationship to edge resolution.
- Slicer-level pathfinding algorithms that guarantee beam transit only through unconverted volume.
- Flash uniformity and attenuation compensation for objects with large interior volumes.
- Thermal management during simultaneous volumetric polymerization (exothermic spike, same concern as CAL).

---

## Relationship to Prior Work

- **CAL (Computed Axial Lithography):** uses oxygen inhibition threshold for volumetric selectivity; this proposal replaces the continuous rotational encoding with a discrete two-stage write/develop cycle.
- **Two-Photon Polymerization (2PP):** uses nonlinear absorption at a single focal point; this proposal uses two-beam AND-gate chemistry to achieve intersection selectivity without requiring femtosecond pulses or nanoscale focal points.
- **Xolography:** uses two wavelengths (primer + trigger) with a translating light sheet; closest prior art, but uses a reversible priming state and projects 2D images rather than scanning intersection points.
- **Dual-Beam Photo-Inhibition:** experimental systems using orthogonal beams and short-lived activation states; this proposal extends that concept by targeting irreversible conversion to eliminate diffusion-driven edge degradation.

---

*Originated in conversation, June 2026. Released to the public domain under CC0.*
