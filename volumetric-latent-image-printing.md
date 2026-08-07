# Two-Stage Latent Image Volumetric 3D Printing

**License:** CC0 1.0 Universal (public domain dedication)
**Status:** Conceptual. Not built, not simulated.
**Confidence:** The chemistry requirement is plausible but demanding, and gates everything else. The advantage this buys is real but narrower than it first appears.

---

## Concept Summary

A volumetric additive manufacturing approach that separates *spatial encoding* from *energy delivery*. A first pass writes a stable latent image into a resin by irreversibly converting target voxels to a chemically distinct species. A second global exposure then polymerises only that species, developing the object.

The analogy is photographic: expose the film, then develop it. Existing volumetric methods do both at once.

---

## Background

Computed Axial Lithography (Kelly et al., *Science*, 2019) projects tomographically computed images into a rotating vat of oxygenated photoresin. Oxygen acts as a radical scavenger, creating a dose threshold so only voxels accumulating enough light solidify.

Xolography (Regehly et al., *Nature* 588, 620-624, 2020) uses a dual-colour photoinitiator: a 375 nm light sheet switches a spiropyran moiety into a latent merocyanine state with a lifetime of a few seconds, and an orthogonal projected image at a visible wavelength initiates polymerisation where the two overlap. The vat translates through the sheet.

Both are direct: light arrives and the part forms. This document asks what becomes possible if the writing pass creates something *stable* instead, and development happens separately.

---

## Architecture

### Three chemical states

The system requires three distinct states of the initiator, and being explicit about this is the crux of the chemistry.

1. **Dormant (D).** The bulk resin. Transparent at the development wavelength, unreactive.
2. **Intermediate (I).** Created by beam A. **Must be short-lived.** This is what makes the AND gate work. If I persists, beam A leaves a trail of it along its entire path and beam B then converts everywhere it crosses that trail, producing a swept surface instead of a point. The lifetime of I must be short relative to the time between passes. Xolography's few-second merocyanine lifetime is the relevant precedent, and it is short precisely because it has to be.
3. **Activated (P).** Created where beam B meets I. **Must be long-lived and immobile.** This is the latent image and it must survive until the whole object is written.

Conflating I and P is the easy mistake: irreversibility is necessary for P and fatal for I.

### Stage 1, encoding

Two beams of distinct wavelengths intersect in the vat. Neither alone converts anything. At the intersection D becomes I becomes P, and P accumulates as a latent image.

**Encode with a light sheet and a projector, not a scanned point.** Stage 2 polymerises only where P exists, so a boundary-only latent image would develop into a hollow shell: the latent image must fill the entire solid volume of the part. Filling a volume by scanning an intersection point is O(N³) in linear resolution, which is the exact cost structure volumetric printing exists to escape, and it is far slower than Xolography's O(N) sheet exposures. Borrow Xolography's optical geometry and keep only the part that differs, which is that the sheet plus projection creates a *stable* P rather than initiating polymerisation directly.

### Stage 2, development

A global exposure at a third wavelength, one the dormant bulk does not absorb, polymerises the activated volume.

**Development cannot be instantaneous.** Curing an entire volume at once releases all the reaction enthalpy at once. Acrylate polymerisation enthalpy is roughly 80 kJ/mol; for a 100 cm³ part of neat acrylate at MW ≈ 86 and specific heat ≈ 2 J/g·K:

```
n ≈ 100 g / 86 g/mol ≈ 1.16 mol
Q ≈ 1.16 × 80 kJ ≈ 93 kJ
C ≈ 100 g × 2 J/g·K = 200 J/K
ΔT ≈ 93,000 / 200 ≈ 460 K
```

That boils the resin. Even at 50 percent inert filler the rise exceeds 100 K. Development must be rate-limited: lower flash intensity spread over minutes to let heat conduct out, sequential zones or a slow sweep, dilution with inert filler at a cost in part properties and shrinkage, or small parts, since the thermal load scales with volume while rejection scales with surface area. This is CAL's exotherm problem made sharper, because curing everything at once is the entire point.

---

## Diffusion Is the Binding Resolution Constraint

Irreversibility prevents P from *relaxing*. It does nothing to stop P from *diffusing*, and a small molecule in liquid resin diffuses freely. Stokes-Einstein for a small molecule in a moderately viscous resin (η ≈ 0.1 Pa·s, r ≈ 0.5 nm) gives `D ≈ 4×10⁻¹² m²/s`. Over a ten-minute encoding pass, RMS displacement is `√(2Dt) ≈ 70 µm`, well above any useful print resolution. At η ≈ 1 Pa·s it improves to about 23 µm, still marginal. The first-written voxels are badly blurred by the time the last ones are done.

**Immobilising P is a hard requirement, not an optimisation.** Options:

- Tether the initiator to a polymer backbone or oligomer, dropping its diffusion coefficient by orders of magnitude.
- Have Stage 1 produce a lightly crosslinked or gelled species rather than a free small molecule, accepting some optical scattering.
- Use a solid-like thixotropic or highly viscous base matrix, at a cost in resin handling and part drainage.
- Bound total encoding time, which couples chemistry directly to achievable part size and complexity:

```
t_encode < r_target² / (2D)
```

---

## What This Buys

**Spectral selectivity is easier than dose thresholding.** The development wavelength is chosen so only P absorbs it. This is a selectivity problem rather than an intensity-threshold problem: instead of engineering a precise energy floor between cured and uncured, you need two species with non-overlapping absorption at one wavelength. That is a genuinely easier target and it is the strongest argument for the approach.

**No beam-path accumulation during encoding.** Neither beam alone converts anything, so sweeping them through the bulk leaves no trail. The AND condition is satisfied only at the intersection.

**No solid obstruction during encoding.** Nothing polymerises until Stage 2, so there is never a solid region to refract through or be blocked by.

**Decoupled power budgets.** The encoding pass drives a switching reaction rather than completing a polymerisation, so it can be low-power. All polymerisation energy arrives in development. This is what "latent image" actually buys.

**Inspectability.** Because the latent image is stable and not yet solid, in principle it can be measured, verified, or corrected before development, and a bad write is discarded by simply not developing it. No existing volumetric method offers this, and it may be the most interesting property here.

**The beam path constraint is conditional.** If P is optically benign at the two scanning wavelengths, beams can pass through already-written regions freely and no path constraint exists. If P absorbs or contrasts in refractive index there, the slicer must order the scan so beams travel only through unconverted resin. This is a resin property that determines whether a software problem exists at all.

---

## Resin Requirements

The demands fall on chemistry, not optics.

- **Four spectral channels with minimal overlap:** two scanning wavelengths, the development wavelength, and adequate bulk transparency at all three.
- **Short-lived intermediate I,** comparable to or shorter than Xolography's few seconds.
- **Stable, immobilised activated species P,** with dark stability exceeding total encoding time and a diffusion coefficient satisfying the inequality above.
- **Bulk transparency at the development wavelength.** For dose uniformity within roughly 10 percent across a 10 cm part, bulk absorbance must be under about 0.04 per cm. This is demanding.
- **Steep dose response at Stage 2** to preserve the boundary between activated and dormant material.
- **Optical benignity of P at the scanning wavelengths,** per the path constraint above.

Mechanisms worth investigating: photo-de-inhibition, where the intersection destroys a localised inhibitor; photo-base or photo-acid generators, where the generated species can be made non-volatile and tethered; and metal-organic complexes with narrow tunable absorption. Two-step absorption schemes are already demonstrated in this space (Hahn et al., *Nature Photonics*, 2021).

---

## Open Problems

1. A resin system with the required spectral orthogonality across three channels. This gates everything else.
2. Immobilising P sufficiently, since diffusion is the binding resolution constraint.
3. Thermal management of development and the maximum part volume that follows.
4. Development uniformity and attenuation compensation for thick parts.
5. Refractive index matching at the vat boundary and beam steering correction, shared with all vat-based volumetric methods.
6. Whether inspectability of the latent image can be made practical, since it may be the most defensible advantage.
7. Shrinkage and internal stress when a whole volume cures with no layer-wise relaxation, unstudied for this geometry.

---

## Relationship to Prior Work

- **Computed Axial Lithography** (Kelly et al., 2019): tomographic dose accumulation against an oxygen inhibition threshold. This proposal trades CAL's simple chemistry for harder chemistry in exchange for spectral rather than dose-threshold selectivity.
- **Xolography** (Regehly et al., 2020): the closest prior art by a wide margin, and the right optical architecture to borrow. It uses a *metastable* latent state and polymerises directly at the intersection. The distinction here is a *stable* latent state with a separate development step, and that distinction is the entire contribution.
- **Two-photon polymerisation:** nonlinear absorption at a focal point requiring femtosecond pulses. This proposal uses linear two-colour AND-gate chemistry, as does Xolography, avoiding the pulsed laser requirement.
- **Dual-beam photo-inhibition:** orthogonal beams with short-lived activation. The extension here is stability plus separate development, at the cost of a much harder diffusion problem.
- **Frontal polymerisation** (Robertson et al., *Nature*, 2018): if development could trigger a self-propagating front, a boundary-only latent image would suffice and the front would fill the interior. Confining a front to arbitrary geometry is hard and a runaway front does not respect the intended boundary. Speculative, and a different document.

---

## Honest Assessment

Encoding is not cheaper than Xolography and is probably identical to it once the light-sheet geometry is adopted. Development is not free, because of the exotherm. The speed argument does not survive contact with either constraint.

What remains is narrower: separating the write from the develop makes the latent image an *object* in its own right, enabling a low-power write, inspection before commitment, and possibly graded or multi-stage development. Whether that is worth substantially harder resin chemistry is unresolved and needs someone with a photochemistry lab to answer.

---

## Licence

Dedicated to the public domain under CC0 1.0 Universal. Note that CC0 waives copyright and does not waive patent rights; the function of publishing is defensive, establishing dated prior art so the disclosed ideas cannot easily be patented by someone else.

Copy it, build it, sell it, improve it. No permission needed and no credit required.
