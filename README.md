# Oxygen-18 Water Sentinels That Prove Dryness in Transformers Built from Oil-Locked Pressboard

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Energy Efficiency](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=energy-efficiency)

---

### Why We Invented This Technology
Docket: open problem #12281 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
Large transformers are dried for days to weeks because thick pressboard dries slowly and nobody can see when its wettest point is done. This design reverses both conditions. Thick parts are dried separately, in parallel with winding, then impregnated with oil so that moisture re-enters only a millimetre-scale skin during assembly. The assembled unit then needs a finishing cycle estimated at about 40 hours. Small sentinels carrying oxygen-18-labelled water sit at the hardest-to-dry sites. The decay of their label in the vacuum exhaust gives the residual moisture at those sites. If any sensor or tag fails, drying continues under today's conservative rule. The method uses existing materials, ovens and instruments, and is published openly.

## Background & Prior Work
Factories use hot-air vacuum, kerosene vapour-phase and low-frequency-heating (LFH) drying. [WO2012031791A1](https://patents.google.com/patent/WO2012031791A1/en) and [US6634117](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6634117) speed heating by combining winding current with hot oil. [US3587168A](https://patents.google.com/patent/US3587168) impregnates an already dry coil, then seals it. ABB's [thermoplastic insulation](https://new.abb.com/news/detail/9891/thermoplastic-insulation-in-power-transformers) reduces drying by replacing cellulose in some parts.

Endpoints are normally judged from total water extraction or pressure rise. These signals sum every source and cannot identify the slowest location. Freeze-drying uses [mass spectrometry of ordinary water](https://www.gea.com/en/products/dryers-particle-processing/lyophilizers/pat-lyoplus/), with the same limitation. Pre-drying and pre-impregnation are not claimed as new individually. The difference here is a labelled-water sentinel whose tail measures moisture at the slowest site, combined with a temperature sequence and trace-steam sweep that make the label readable.

## Competitive Landscape & Strategic Edge
Oven suppliers compete on heating rate and vacuum capacity, insulation suppliers on polymers and aramids, and sensor suppliers on moisture in oil after filling. Each treats the assembled active part as one wet object. The blind spot is that its water has different origins and release rates, yet all of it looks identical at the pump. Borrowing from authentication, this design gives critical water a verifiable identity and requires a correct response before release. A factory keeps its cellulose, oil, oven and acceptance tests. The advantage is twofold: thick parts leave the critical path, and holding time added because of uncertainty can be replaced by a measurement at chosen worst-case sites.

## Core Concept
**1. Oil-locked thick parts.** Clamping rings, blocks and laminated supports thicker than about 8 mm are dried unimpregnated in small batch ovens at 105–115 °C while windings are made. A witness part of the greatest thickness is split, and its mid-plane must read ≤0.35% moisture by Karl Fischer titration. Parts are then vacuum-impregnated with dry, degassed transformer oil and film-wrapped until fitted. Published correlations give water diffusivity as D = D₀·exp[0.5C + Eₐ(1/298 − 1/T)], with C in percent moisture. For oil-impregnated board, D₀ ≈ 1.34×10⁻¹³ m²/s and Eₐ ≈ 8,074 K. For unimpregnated board, D₀ ≈ 2.6×10⁻¹¹ m²/s and Eₐ ≈ 8,140 K. Oil therefore slows moisture movement roughly 200-fold. Ten days unwrapped at 25 °C and ≤50% relative humidity gives an estimated penetration √(Dt) of 0.4–1.5 mm. Windings are pre-dried, sized and pressed as usual, but their thin paper stays unimpregnated so that it re-dries quickly.

**2. Sentinels.** Each sentinel is a 0.5 mm pressboard sheet, about 100 mm × 1.25 m, conditioned to 7% moisture with ≥95% H₂¹⁸O (about 5 g). It is briefly wetted with dry oil and placed between two dried, oil-impregnated 2 mm boards with 20 mm untagged margins. Both faces stay open, giving a diffusion half-path L ≈ 2 mm, deeper than the expected re-wetted skin. Four serialised, weighed sentinels are unsealed just before closing. They are placed at low-electric-stress sites with the poorest heat and vapour access, such as under the bottom ring, beside the core-side duct and near lead exits. Oxygen-18 is stable and non-radioactive. It is preferred over deuterium, which would exchange with cellulose hydroxyl groups.

**3. Why the tag reads moisture.** For linear diffusion with a zero-concentration surface, the operator is self-adjoint. The fraction φ of tag still present after release from point x therefore equals the normalised moisture at x for a uniformly wet part. Allowing for surface equilibrium moisture Cₛ:

C(x,t) ≈ Cₛ + (C₀ − Cₛ)·φ(t)

Late in drying the slowest mode dominates, with rate k₁ = π²D/4L². The tag remaining follows from the tail alone:

M_rem = J*/k₁, and φ = M_rem/M₀

J* is excess H₂¹⁸O flow (g/h), k₁ is the measured slope −d(ln J*)/dt, and M₀ is the total dose. A cold or obstructed sentinel lowers k₁ and raises calculated M_rem, so it delays release. Because one tail combines n sentinels, the rule assumes that all remaining tag sits in one of them and uses nφ in place of φ.

**4. Finishing sequence.** An illustrative active part has 90 t of steel, 30 t of copper, 3 t of thin insulation holding 150 kg of water, and 2 t of locked parts.
- **Strip, about 12 h:** Heat to 80 °C with circulated dry gas, then vacuum, falling from about 30 to 5 mbar. Thin paper releases most of its water. The sentinels, at k₁ ≈ 0.026/h, keep nearly all their label.
- **Ramp, about 5 h:** Raise insulation to 115 °C using oven heat plus LFH. Kerosene vapour is avoided because it would wash oil from locked parts.
- **Prove, about 22 h:** Hold 5 mbar of dry nitrogen containing about 0.3 mbar of natural water vapour, pumped at about 2,000 m³/h. This requires about 350 g/h of metered steam.

Adding steam to a dryer is deliberate. Without it, released label would exchange with residual water in nearby paper and leave very slowly. At 0.3 mbar and 115 °C, equilibrium moisture is only about 0.02%. The roughly 0.6 kg of water held in thin insulation then turns over in about 2 h, and the steam supplies a constant isotopic baseline.

**5. Measurement and release.** A heated, differentially pumped residual gas analyser (RGA) samples upstream of the condenser. It records m/z 18 and 20, using m/z 40 to correct for doubly charged argon. With r the 20/18 ratio and r₀ the steam baseline, J* = (20/18)·J_w·(r − r₀), where J_w is total water flow. Release requires all of the following:
- nφ ≤ (0.5 − Cₛ)/(C₀ − Cₛ), using the upper confidence limit of J* and the lower limit of k₁. For n = 4 and C₀ = 7%, this means φ ≤ 1.5%, or 0.30 g of the 20 g dose.
- k₁ is fitted over at least 5 h and is at least 60% of its predicted 0.21/h.
- Recovered plus remaining tag is at least 85% of M₀, which exposes a missing or sealed sentinel.
- A 0.05 g labelled-water pulse injected just upstream of the sampling port is recovered within ±15%.

**6. Fail-operational logic.** No single fault stops drying or permits early release. If the RGA, pulse or tag response fails, heat and vacuum continue and release reverts to the factory's existing pressure-rise rule and full conventional hold. If steam fails, dry nitrogen continues but tag-based release is disabled. If LFH fails, oven heat continues. A breached oil lock is logged at fitting and triggers the conventional hold. Fail-operational logic cannot accelerate diffusion. Oil locking supplies the speed, and this logic makes the shorter cycle safe to attempt.

## Physics & Logical Feasibility
At 115 °C, D ≈ 9.3×10⁻¹¹ m²/s in oil-impregnated board, so k₁ ≈ 0.21/h. Mid-plane release follows φ ≈ (4/π)e^(−k₁t), reaching 1.5% in about 21.6 h. At that point J* is about 0.06 g/h against a natural background of about 0.83 g/h, a 7% excess that a stable RGA should resolve. Some skin moisture diffuses inward rather than escaping. The estimated added peak is 0.1%, which is why cores must start at ≤0.35%.

Heating the example to 115 °C and evaporating its water needs about 1,770 kWh before losses. LFH voltage must stay below about 250 V peak at low pressure to avoid breakdown. The adjoint relation is exact only for linear, uniform conditions, so moisture-dependent diffusivity requires coupon calibration.

## Implementation Readiness & Key Constraints
All parts are commercially available. A proposed four-stage plan, taking an estimated 12–18 months, is:
1. Calibrate sentinels against Karl Fischer profiles in a laboratory vacuum oven.
2. Test a mock winding with deliberately cold, sealed and missing sentinels.
3. Run sentinels passively during normal production drying.
4. Build one unit with locked parts, keeping the conventional hold as fallback.

The estimated budget is $88,000: RGA and inlet $25,000, labelled water $8,000, sentinels $5,000, mock-up $15,000, moisture tests $10,000, and labour $25,000. This assumes access to an existing oven, vacuum plant and any LFH equipment. Key dependencies are full oil penetration of laminated parts, clean handling of oily components, dimensional stability during clamping and oil-compatible adhesives.

## Utility & Purpose
The design addresses the final drying bottleneck in cellulose-insulated, liquid-immersed power transformers. For the illustrated unit, oven occupancy falls from days or weeks to an estimated 40 hours. That is about one-quarter of a seven-day cycle and one-eighth of a fourteen-day cycle. It shortens drying sharply but does not eliminate it. Transformer manufacturers gain oven capacity, utilities may receive equipment sooner, and repair shops gain a more specific dryness test. Energy savings come mainly from fewer hours of oven loss and pumping. At an assumed 30 kW of standing load, removing eight days saves about 5,800 kWh per unit, less the energy used by component ovens.

## Potential Applications & Impact
Sentinels can be introduced before any design change, as passive monitors in existing non-kerosene ovens. This would show each factory which sites control its cycle and how much holding time is precautionary. Oil-locked parts could follow, starting with new designs that contain large laminated supports. Rebuilt transformers, reactors and instrument transformers are natural extensions.

The broader contribution is an enabling measurement: local moisture inside an inaccessible assembly, inferred from exhaust gas without wires. With suitable exchange checks, it could support vacuum drying of composites, battery electrodes, ceramics and cultural artefacts. Public tail data could also improve drying models and give manufacturers and customers a shared basis for accepting shorter cycles. Wider use would release existing factory capacity without requiring proportional investment in new ovens.

## Market/Adoption Feasibility (If Applicable)
Recurring cost is dominated by 20 g of labelled water, estimated at $2,000 per transformer at $100/g; supplier quotations are needed. One RGA can serve several ovens. Component drying needs small ovens and impregnation tanks, which some factories already have. Adoption can be gradual because existing drying rules remain the fallback and finished units still undergo contractual dielectric tests. The strongest early customers are factories where drying demonstrably limits output. Plants limited by winding labour, core steel or test bays would gain less. Kerosene vapour-phase plants would need a compatible vacuum-oven or LFH route for locked designs.

## Risk & Counterarguments
The main risk is poor sentinel placement: the method proves dryness at chosen sites, not everywhere. Thermal mapping and destructive mock-up trials must justify those locations. Thin winding paper may also dry more slowly than assumed because vapour paths are narrow. Isotope exchange, oil vapour or RGA drift could obscure the tail, although the release rules favour longer drying. Oil-coated parts may slip, attract particles or bond poorly. Foreign boards inside the tank need dielectric review and customer approval. The recovery test has an estimated ±8% uncertainty, so one missing 5 g sentinel should usually, but not always, be detected. Trapped gas in incompletely impregnated laminates could cause partial discharge.

## Open Questions & Future Research Directions
Priority questions are how closely tag decay tracks mid-plane moisture when diffusivity varies, how strongly labelled water exchanges with surrounding paper, and how many sentinels each transformer class needs. Tests should compare mineral oil with natural and synthetic esters, since diffusion and water solubility differ. Researchers should measure re-wetting under real workshop conditions and define exposure limits by part thickness. An optional, higher-risk embodiment would finish the unit inside its own insulated tank, freeing the oven entirely. Its risks are cold spots near the core and tank wall, slower water removal and the need for a full-vacuum-rated tank. Pre-impregnated thick parts might also shorten standing time after oil filling.

## Novelty Threshold Justification
**Classification: Medium Novelty**, a cross-domain synthesis with a distinct measurement mechanism. The nearest process art is [US3587168A](https://patents.google.com/patent/US3587168), which impregnates and seals a dry coil. The nearest sensing art found is [freeze-drying exhaust monitoring](https://eureka.patsnap.com/patent-CN102667467A) and [mass-spectrometric endpoint detection](https://patents.google.com/patent/CN105784289A/en). In the search excerpts, none describes labelled-water sentinels at slow-drying sites. The new elements are:
- calculating local residual moisture from J*/k₁;
- separating bulk and sentinel water by the diffusivity gap at 80 °C;
- adding natural steam to elute the label;
- requiring dose recovery before shortening the hold.

Three searches of excerpts cannot establish absolute novelty, so a full-text patent search remains advisable.

## References & Prior Art Checks
From recall, to be verified before reliance:
- Foss and Savio, IEEE Transactions on Power Delivery, 1993 (field drying, diffusion).
- Fessler et al., IEEE Transactions on Power Delivery, 1989 (moisture equilibrium).

**Prior art searched:**
1. Query: "isotope-labelled water tracer (H2 18O or D2O) mass spectrometer drying endpoint transformer pressboard insulation vacuum drying". No direct match. Used: [keratin hydrogen-exchange study](https://wateriso.utah.edu/waterisotopes/media/PDFs/keratin_2005.pdf), as an analogue for deuterium exchange.
2. Query: "patent power transformer pre-dried pre-impregnated oil insulation components assembled active part shorten or eliminate final drying process". Used: US3587168A, WO2012031791A1, US6634117 and the ABB article, linked above.
3. Query: "patent determine end of drying by placing isotopically labelled water tracer at slowest-drying location, detect label in vacuum exhaust with mass spectrometer, freeze drying or vacuum drying endpoint". Used: CN102667467A, CN105784289A and GEA LYOPLUS, linked above.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/oxygen-18-water-sentinels-that-prove-dryness-in-transformers-built-from-oil-locked-pressboard)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-oxygen-18-water-sentinels-that-prove-dryness-in-transformers-built-from-oil-locked-pressboard)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-oxygen-18-water-sentinels-that-prove-dryness-in-transformers-built-from-oil-locked-pressboard)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Oxygen-18-Water-Sentinels-That-Prove-Dryness-in-Transformers-Built-from-Oil-Locked-Pressboard.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Oxygen-18-Water-Sentinels-That-Prove-Dryness-in-Transformers-Built-fro.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Oxygen-18-Water-Sentinels-That-Prove-Dryness-in-Transformers-Built-f.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/pJLN6MRhkeGBcxwsGnVHYry8LMEFxbqsAVzTH6hmG7o)
- [View Implementation Guide on Arweave](https://arweave.net/2uTBSpo4JFKePEv8W_E4-SL83TofE3mIVi7HC4t7mbo)

**Suggested Citation:**
> Unpatentable.org (2026). *Oxygen-18 Water Sentinels That Prove Dryness in Transformers Built from Oil-Locked Pressboard.* Defensive Publication Series.
> https://unpatentable.org/innovation/oxygen-18-water-sentinels-that-prove-dryness-in-transformers-built-from-oil-locked-pressboard

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Energy Efficiency",
  "published": "2026-12-26",
  "arweave_main_tx": "pJLN6MRhkeGBcxwsGnVHYry8LMEFxbqsAVzTH6hmG7o",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "2uTBSpo4JFKePEv8W_E4-SL83TofE3mIVi7HC4t7mbo",
  "value_unlocked": "$0.15B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
