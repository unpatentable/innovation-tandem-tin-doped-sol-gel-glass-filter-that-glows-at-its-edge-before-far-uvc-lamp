# Tandem Tin-Doped Sol-Gel Glass Filter That Glows at Its Edge Before Far-UVC Lamps Turn Unsafe

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Optical Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=optical-materials)

---

### Why We Invented This Technology
About 11 million people are in prison on any given day, and an estimated 125,105 of them developed tuberculosis in 2019 (95% credible interval 93,736-165,318; Lancet Public Health 2023): roughly nine times the general-population rate, with only about 53% of cases detected. They cannot open a window, leave a crowded cell or choose their cellmates, so if nothing changes, tens of thousands a year will keep getting a disease that can scar lungs or kill when untreated, and will carry it to families and staff; less crowding, screening and treatment remain essential, and safer air would complement them, not replace them. The problem looks newly approachable because filtered krypton-chloride lamps emitting near 222 nm have moved from labs into commercial products and room-scale studies, but few optical materials work well at that wavelength: the filters that block longer, more harmful UV are typically costly multilayer coatings that lose performance at steep angles, many common plastics and paints absorb the light, and output fades invisibly. Performance against TB in real cells, ozone build-up and long-term exposure safety still need to be proven.

### The Innovation
## Abstract
Krypton-chloride (KrCl) lamps emit germicidal 222 nm light plus a hazardous 230–280 nm tail, usually removed by angle-sensitive multilayer filters that fail invisibly. This concept replaces them with two thin sol-gel silica plates containing divalent tin and germanium centers that absorb the tail while largely passing 222 nm. The absorbed energy re-emerges as violet luminescence, is trapped by total internal reflection, and is converted to visible color at the plate edges. The first plate's green edge shows that the lamp is working. The second plate's red edge brightens when the first begins leaking, while the second still blocks the leak. Diffusion, filtering and self-verification thus share one low-cost cartridge suited to low-ceilinged prison cells.

## Background & Prior Work
Multilayer filters are angle-limited: one Ushio application reports 222 nm transmission falling from roughly 70% at 0° to a few percent at 30° ([US 2019/0321499](https://patents.justia.com/patent/20190321499)). Absorptive approaches already exist. [US 11651950](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11651950) uses a fused-quartz lamp envelope absorbing at 240–260 nm, and a 2023 paper proposes [Bi³⁺-doped orthoborate phosphors](https://ui.adsabs.harvard.edu/abs/2023OptMa.14013866K/abstract) that pass 222 nm and block 235–280 nm. The luminescence of twofold-coordinated Si, Ge and Sn in silica is also established ([Skuja, 1992](https://www.sciencedirect.com/science/article/abs/pii/002230939290056P)).

Absorptive filtering and defect luminescence are therefore not claimed as new. The difference lies in dividing the absorber between two optically isolated plates with different dopants, then comparing their edge-guided emissions to detect filter failure while protection remains.

## Competitive Landscape & Strategic Edge
Lamp makers such as Ushio compete mainly on lamp output and multilayer filter performance. Dose cards and UVC radiometers verify irradiance, but a broadband reading cannot readily distinguish useful 222 nm light from a small hazardous leak. The blind spot is treating the filter as a passive part whose absorbed light is waste. Here that waste light is the diagnostic signal. A second advantage is optical order: a diffuser placed before a multilayer filter spoils its performance, whereas oblique rays through an absorbing plate travel farther and lose more of the tail. Light can therefore be spread first and filtered afterward, leaving a smooth, wipeable outer face.

## Core Concept
**Cartridge architecture.** From lamp to room, a 60 × 60 mm sealed cartridge contains:

1. a sol-gel silica diffuser bonded to Ply A;
2. Ply A, 1 mm silica containing Ge²⁺ and Sn²⁺ centers;
3. a 0.5 mm air gap with opaque edge gaskets;
4. Ply B, 1 mm silica containing Sn²⁺ centers only;
5. a second air gap, then a plain fused-silica cover that takes the dust and cleaning.

An anti-ligature steel housing with an open guard (about 80% open area) protects the assembly.

**Spectral design.** Ge centers absorb near 5.14 eV (241 nm; FWHM ≈0.48 eV). Sn centers absorb near 4.9 eV (252 nm; FWHM ≈0.4 eV, from recall). Peak decadic absorbances are set at:

- Ply A: A_Ge = 1.5, A_Sn = 2.0
- Ply B: A_Sn = 2.0

Assuming Gaussian bands, calculated internal transmission of the pair is:

| Wavelength | Transmission |
|---|---|
| 222 nm | 72% |
| 235 nm | 2% |
| 240 nm | 0.1% |
| 258 nm (Cl₂* band) | 0.03% |
| 265 nm | 3% |
| 270 nm | 22% |

Protection fades above 265 nm, so each lamp type must be screened for emission there. With an oscillator strength of 0.10–0.15, Smakula's equation gives about 80–120 ppm of active Sn²⁺ across the 2 mm total. The Ge requirement is about 50 ppm active in Ply A.

**Why two plates.** A single thick absorber gives poor warning: losing half of an absorbance of 3.5 changes absorbed tail power by under 2%. In tandem, Ply B receives only what Ply A misses. Ply A also absorbs about 28% of the 222 nm light through the Ge band wing, so its glow tracks lamp output. Ply B contains no Ge and is nearly blind to 222 nm.

For 150 mW raw lamp output and an assumed 3% tail, estimated absorbed power is about 40 mW in Ply A and 0.3 mW in healthy Ply B. If Ply A loses half its centers, Ply B's signal roughly doubles while Ply A's roughly halves. Their ratio therefore rises about fourfold, yet calculated 258 nm transmission of the pair is still only 0.3%. If Ply A is missing, Ply B's signal rises over tenfold.

**Edge readout.** The centers emit near 400 nm. A plate with air on both sides traps about 73% of isotropic emission; Ply A, with its low-index backing, traps about 58%. Lamp light entering through parallel faces is not trapped, so each edge preferentially collects light generated inside its own plate. Two phosphors excitable at 400 nm coat the edges outside the beam:

- **Ply A:** green (Ba,Sr)₂SiO₄:Eu behind a bar-shaped window.
- **Ply B:** red CaAlSiN₃:Eu behind a triangular window with a 10% grey filter.

Assuming 20% luminescence yield and 50% guiding loss, the green edge reaches hundreds of cd/m². The red window should rise from about 0.2 to 3–4 cd/m² on gross failure. Pulsing green means operating, a visible red triangle means unsafe, and no light means no disinfection.

**Interlock.** Early failure is judged electronically. Two silicon photodiodes, one per edge, sample during lamp pulses (6 s on, 4 s off):

R = (B_on − B_off)/(A_on − A_off)

On−off subtraction rejects steady room light. With R₀ recorded at commissioning:

- 0.7R₀ ≤ R ≤ 1.5R₀: normal
- R outside that band for 10 pulses: service lamp
- R > 2R₀, or A_on − A_off < 50% of its initial value: latch lamp off

The lower limit catches Ply B losing its own absorber. Substitution with undoped glass also trips the interlock.

**Sol-gel transition, plates.** Gelation isolates the dopants before they cluster.

1. Prehydrolyze TEOS (30 mol% of total Si) in ethanol with HCl at pH ≈2.
2. Add tetraethoxygermane (0.5–1.5 mol% Ge, Ply A only) and dibutyltin diacetate (0.04–0.12 mol% Sn).
3. Disperse low-iron fumed silica as the remaining 70 mol% Si, then raise pH to 5–6 with dilute ammonia so gelation occurs within 5–20 minutes. This locks Sn into the network before SnO₂ nuclei, which would absorb at 222 nm, can grow.
4. Age for 48 h, dry slowly, and burn out organics in air at 500–600 °C.
5. Reduce the still-porous body in 2–5% H₂/N₂ at 600–800 °C, outgas under vacuum at 900 °C, then sinter to full density at 1,200–1,400 °C.

Full densification matters because a reported Ge-center band near 5.43 eV, probably from surface sites, would absorb strongly at 222 nm. Iron should stay below 2 ppm. These ranges are starting points for optimization.

**Sol-gel transition, diffuser.** First, a 1–2 µm nanoporous silica layer (about 62% porosity, n ≈1.2) preserves light guiding in Ply A. Next, a TMOS/poly(ethylene oxide) sol undergoes phase separation, and gelation freezes the 0.5–2 µm domains into a 20–60 µm scattering layer. Firing at 600 °C removes the polymer.

**Dust check.** Two small glass tabs carry matched Tb³⁺-doped silica films, which glow green under 222 nm. One sits inside the cover and one outside. If the outer tab looks dimmer, staff wipe the cover.

**Room dosing.** For mean delivered power P, mean path L and room volume V, average fluence rate is E = PL/V. Two fixtures each delivering 59 mW at 60% duty give P ≈72 mW. With L ≈2.2 m and V = 30 m³, E ≈0.53 µW/cm².

## Physics & Logical Feasibility
Energy flows downhill: absorbed UV photons become lower-energy violet, then green or red photons, with the balance lost as heat. The two design equations below set the operating window.

- **Disinfection:** equivalent air changes per hour = 3.6ZE. For an assumed tuberculosis susceptibility Z = 1.5 cm²/mJ, this gives about 2.9/h.
- **Ozone:** using an O₂ cross-section near 4 × 10⁻²⁴ cm², production is about 7E ppb/h. With total ozone removal of 1/h, the steady increase is about 4 ppb.

On-axis irradiance is approximately P/(πr²). Each fixture gives about 0.5 µW/cm² at 1.5 m, below the 0.8 µW/cm² average implied by a conservative 23 mJ/cm² eight-hour limit. Overlap must be measured. The centers also emit weakly near 300 nm, so acceptance testing must include that band.

## Implementation Readiness & Key Constraints
The concept is untested as an assembly; its constituent processes are established. A roadmap for a university glass laboratory and lighting partner is:

1. **Months 0–6:** cast coupons; measure 200–400 nm transmission and emission. Proceed if 222 nm internal transmission is ≥65% and 240–260 nm is ≤0.5%.
2. **Months 6–14:** age plates under a KrCl lamp and deliberately bleach, crack and swap them to validate the interlock.
3. **Months 14–24:** build five fixtures; test photobiological safety, ozone and dust in an unoccupied mock cell.

An estimated $45,000 covers materials and furnace time ($14,000), lamps and electronics ($11,000), spectroscopy ($10,000), and safety pre-testing ($10,000). This assumes access to existing furnaces and excludes salaries and full certification. The hardest dependency is reproducible Sn²⁺ yield without clusters or metallic tin.

## Utility & Purpose
The design addresses tuberculosis transmission in crowded cells where ventilation upgrades are slow, ceilings are too low for conventional 254 nm upper-room systems, and no specialist is available to check lamps. Staff can see from the doorway whether a fixture is operating or grossly unsafe, without handling a meter or entering the cell. A 12.8 V, 20 Ah lithium iron phosphate battery would run two 12 W lamps at 60% duty for roughly 14 hours, covering most overnight outages. Beneficiaries include detained people, officers, health workers and the communities they return to. It supplements ventilation, screening, reduced crowding and treatment; it replaces none of them.

## Potential Applications & Impact
The same cartridge could serve shelters, clinics, buses, mines and classrooms. Manufacturers could use it as a drop-in filter behind existing KrCl modules, while laboratories could use tin-only plates as inexpensive leak detectors that largely ignore 222 nm light.

The wider principle is a divided absorber that reports its own depletion. It could extend to laser-safety windows, UV-curing equipment, water-disinfection sleeves and protective covers, using dopants matched to each hazardous band. If adopted, safety standards could move from replacing filters on assumed service hours toward continuous evidence of filter condition. Open publication would let regional glass and lighting workshops adapt the design, although existing far-UVC patents may still govern lamps or methods of use.

## Market/Adoption Feasibility (If Applicable)
Each plate weighs about 8 g, so raw dopant and silica costs are small; furnace yield and finishing will dominate. A plausible volume target is $15–30 per cartridge, an estimate requiring supplier quotations. The lamp module and battery remain the larger expenses. Adoption fits existing infrastructure: surface mounting, 12 V supply, ordinary cleaning rounds and annual checks. Lamp-safety assessment under IEC 62471, applicable electrical and ozone rules, and local device registration still apply. Prison health programs and tuberculosis funders are likely first buyers, while clinics and shelters could provide the volume needed to reduce costs.

## Risk & Counterarguments
The greatest risk is solarization: 222 nm exposure may create silica defects that reduce transmission or bleach the centers. Published work also questions whether 400 nm emission reliably tracks 5 eV absorption, so every glass batch needs calibration. The ratio could miss an emission change that affects both plates equally, making annual spectral measurement necessary. Phosphors and photodiodes can age, and a bypassed interlock leaves only the visual warning. Exposure limits differ between jurisdictions, and detained people cannot simply leave the room. Deployment therefore requires independent health oversight, clear information, meaningful consultation, eye and skin complaint reporting, and a commitment not to justify overcrowding.

## Open Questions & Future Research Directions
Priority questions are the true shape of the Sn²⁺ absorption wing at 222 nm, its luminescence yield, and its stability over at least 8,000 lamp-hours. Researchers should compare Ge/Sn plates with tin-only pairs, which might transmit more 222 nm light but leave a gap at 230–240 nm. Another absorber is needed for 265–280 nm if lamps emit there. Red luminescence from oxygen-related silica defects might provide a separate solarization signal. Airborne mycobacterial testing should determine Z under realistic humidity and mixing. Field studies should assess whether staff interpret the symbols correctly and whether dust checks change cleaning behavior.

## Novelty Threshold Justification
**Medium Novelty.** The closest art is [US 11651950](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11651950), which already discloses absorptive fused quartz for KrCl filtering, together with Skuja's luminescence work. The claimed novelty is narrower: two optically isolated absorbing plates, with Ge/Sn upstream and Ge-free Sn downstream, whose separately guided edge emissions form a failure ratio. That arrangement converts an insensitive single-filter signal into an early warning while the second plate still protects. Neither reference, as seen in the retrieved excerpts, describes this handover or a pre-filter diffuser combined with edge readout. Three searches of limited scope do not establish patent-level novelty.

## References & Prior Art Checks
- [US 11651950](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11651950), absorptive quartz envelope
- [US 2019/0321499](https://patents.justia.com/patent/20190321499), filter angle dependence
- [Bi³⁺ orthoborate bandpass filter, 2023](https://ui.adsabs.harvard.edu/abs/2023OptMa.14013866K/abstract)
- [Skuja, 1992](https://www.sciencedirect.com/science/article/abs/pii/002230939290056P)
- [Surface and interior Ge centers](https://www.sciencedirect.com/science/article/abs/pii/S0022309305002620)
- [Ge absorption versus luminescence](https://www.sciencedirect.com/science/article/abs/pii/S0022309302018136)

Search excerpts, not full texts, were reviewed. Uncited spectroscopy, process and exposure-limit values come from recall.

**Prior art searched:**
1. "222 nm KrCl excimer lamp absorptive filter glass doped silica blocks 235-280 nm angle independent alternative to dielectric multilayer filter patent": used US 11651950, US 2019/0321499 and the Bi³⁺ paper.
2. "twofold coordinated Sn Ge oxygen-deficient centers sol-gel silica 5 eV absorption band 400 nm luminescence ultraviolet filter germicidal far-UVC": used Skuja and the two Ge papers. The tool reported omitting the final filter and germicidal terms.
3. "far-UVC lamp filter degradation detection luminescent filter plate edge emission photodiode filter failure visible indicator 222 nm patent": no direct match. Closest results were [US 11929248](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11929248) (internal filter coating) and [US 11020498](https://patents.google.com/patent/US11020498B2/en) (visible aiming light).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/tandem-tin-doped-sol-gel-glass-filter-that-glows-at-its-edge-before-far-uvc-lamps-turn-unsafe)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-tandem-tin-doped-sol-gel-glass-filter-that-glows-at-its-edge-before-far-uvc-lamps-turn-unsafe)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-tandem-tin-doped-sol-gel-glass-filter-that-glows-at-its-edge-before-far-uvc-lamps-turn-unsafe)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Tandem-Tin-Doped-Sol-Gel-Glass-Filter-That-Glows-at-Its-Edge-Before-Far-UVC-Lamps-Turn-Unsafe.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Tandem-Tin-Doped-Sol-Gel-Glass-Filter-That-Glows-at-Its-Edge-Before-Fa.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Tandem-Tin-Doped-Sol-Gel-Glass-Filter-That-Glows-at-Its-Edge-Before-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/KI0K97_ucmdktC6WSJqcrFfkPekJ2uQXW2ulUNW1HWM)
- [View Implementation Guide on Arweave](https://arweave.net/eVQI4wUdpAt04SD9CqwOc4309TfpSwxBQ58B6mNbvt0)

**Suggested Citation:**
> Unpatentable.org (2026). *Tandem Tin-Doped Sol-Gel Glass Filter That Glows at Its Edge Before Far-UVC Lamps Turn Unsafe.* Defensive Publication Series.
> https://unpatentable.org/innovation/tandem-tin-doped-sol-gel-glass-filter-that-glows-at-its-edge-before-far-uvc-lamps-turn-unsafe

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Optical Materials",
  "published": "2026-12-26",
  "arweave_main_tx": "KI0K97_ucmdktC6WSJqcrFfkPekJ2uQXW2ulUNW1HWM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "eVQI4wUdpAt04SD9CqwOc4309TfpSwxBQ58B6mNbvt0",
  "value_unlocked": "$0.7B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
