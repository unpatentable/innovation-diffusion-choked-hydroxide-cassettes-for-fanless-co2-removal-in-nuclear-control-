# Diffusion-Choked Hydroxide Cassettes for Fanless CO2 Removal in Nuclear Control Rooms

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Air Quality](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=air-quality)

---

### Why We Invented This Technology
Docket: open problem #12270 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
A passive carbon dioxide scrubber is disclosed whose removal rate is fixed by drilled-plate geometry, not by sorbent chemistry. Thin lithium hydroxide slabs sit behind perforated "diffusion orifice" plates that deliberately dominate mass-transfer resistance. Uptake therefore follows Fick's law, scales linearly with room concentration, and needs no fan, power, instrumentation or software. The safety claim reduces to three inequalities, each checked with methods nuclear plants already use: dimensional inspection, weighing and titration of a stored chemical inventory, and tracer-gas decay testing. A manometric respirometry test borrowed from environmental biotechnology measures conductance and capacity with a pressure gauge and a clock. Cylinder banks shrink to oxygen-makeup and pressurisation duty.

## Background & Prior Work
Passive plants such as AP1000 hold the control room habitable for 72 hours with stored compressed air (the VES system, from recall). Submarines and mine refuges use lithium hydroxide curtains (ExtendAir, named in [US 7,533,942](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7533942)) or fan-driven soda lime beds ([US 8,506,681](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8506681); [GB2482454A](https://patents.google.com/patent/GB2482454A/en)). In all of these the removal rate depends on sorbent kinetics, which vary with humidity, carbonate crusting and age ([Sodasorb manual](https://www.shearwater.com/wp-content/uploads/2012/08/Sodasorb_Manual.pdf); [US 5,214,019](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5214019)). Proof of performance therefore needs testing across the whole environmental envelope, and fans add active failure modes.

Gas-phase diffusion limits are known, but as a nuisance in air capture ([US 7,655,069](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7655069)). No source found makes an inspectable diffusion resistance the dominant, licensed rate-setting element of a life-support scrubber. That is the difference here.

## Competitive Landscape & Strategic Edge
Suppliers of submarine, mine-refuge and spacecraft scrubbers optimise for kinetics, capacity per kilogram and compactness. Nuclear HVAC vendors optimise filtration trains and cylinder banks. Both treat mass-transfer resistance as a loss to minimise. The blind spot is that a nuclear regulator values provability over compactness. A scrubber three times larger than a bare curtain, but whose rate follows from hole diameter, hole count and a textbook diffusivity, is easier to license than a compact one whose rate depends on chemistry. The design also removes fans, power supplies, sensors and software, which are the items that trigger the heaviest qualification burdens. A sibling approach attests sealed soda lime canisters by control-loop probing. This design needs no control loop at all.

## Core Concept
**Principle statement.** Quantum frustrated tunnelling cannot solve this problem. CO2 at 300 K has a thermal de Broglie wavelength of about 0.015 nm, so no tunnelling contributes to kilogram-scale mass transfer. Photon tunnelling (frustrated total internal reflection) could only act as an instrument, which would add an item needing qualification. The nearest principle that works is classical barrier-limited diffusion, where transmission across a region closed to convection is set by barrier geometry alone. The inversion is to throttle the sorbent on purpose instead of maximising its kinetics.

**Cassette construction.** Each double-sided cassette is 0.6 m × 0.6 m (0.72 m² of active face) and about 20 mm thick. From the outside in, each face has:
- **Orifice plate:** 316L stainless steel, thickness t = 1.0 mm, round holes d = 2.00 ± 0.02 mm on a 7.1 mm square pitch. Open fraction φ ≈ 0.063, about 20,000 holes per m².
- **Plenum:** 4 mm, held by an open spacer mesh, so CO2 spreads laterally.
- **Liner:** expanded PTFE membrane, 0.2–1 µm pores, to retain caustic dust. Its diffusion resistance is negligible (estimate: under 0.3 mm gas-equivalent).
- **Sorbent:** a central 8 mm slab of anhydrous LiOH granules or sheet, bulk density about 0.45 g/cm³ (estimate), giving 4 mm per face.

A glass-filled PPS plate is a lighter option. Aluminium is excluded because hydroxide corrodes it.

**Rate law.** Resistances add as equivalent stagnant-gas lengths:

G = D·A / (L_p + L_s + L_x)

- L_p = (t + πd/4)/φ is the plate term, including the aperture end-correction. It is about 41 mm here.
- L_s = z/ε_eff is the spent-layer term, where z is the reaction-front recession depth and ε_eff ≈ 0.35 is the effective gas fraction of the bed (estimate).
- L_x = D/k_x is the external natural-convection film, bounded at 16 mm for k_x ≥ 1 mm/s.
- D = 1.6×10⁻⁵ m²/s for CO2 in air at 25 °C.

The formula is for design. The licensed value is the measured conductance.

**Worked sizing.** The source gives no targets, so these are illustrative assumptions: 10 occupants, 2.6×10⁻⁴ mol/s CO2 each (about 1 kg/day, estimate), a 0.5 vol% limit (0.2045 mol/m³) and a 72 h mission.
- Required conductance: G = 2.6×10⁻³ / 0.2045 = 12.7 L/s of equivalent CO2-free air.
- Total CO2 removed: 674 mol, or 13.5 mol per m² of face.
- With volumetric capacity of about 7,000 mol/m³ (estimate), z ≈ 1.9 mm and L_s ≈ 5.5 mm at end of mission. The plate holds at least 85% of the internal resistance.
- Face area: A = 0.0127 × 0.063 / 1.6×10⁻⁵ ≈ 50 m², which is 70 cassettes.
- Sorbent: about 90 kg of LiOH, roughly 2.8 times stoichiometric.
- Racking: vertical cassettes with 50 mm gaps occupy about 2 m³ (estimate).

**Self-limiting behaviour.** The room balance is V·dc/dt = N·S − G·c. Concentration approaches N·S/G monotonically with time constant V/G (about 22 h for 1,000 m³) and cannot overshoot. Sorbent consumption equals the integrated source whatever the conductance, so any convective enhancement only lowers concentration. Because no bulk flow passes through the bed, there is no channelling, bypass or dust entrainment.

Heat and moisture exchange are choked by the same plates. Carbonation releases about 94 kJ per mol CO2 (from standard enthalpies), or 245 W in the example. Hydration of excess anhydrous LiOH adds roughly 0.7–1.5 kW (bounding estimate) and dries the room. Both must enter the room heat-up analysis. Pre-hydrated LiOH·H2O removes the hydration term but releases three moles of water per mole of CO2. This is an optional embodiment with a humidity penalty.

**Qualification route.** The safety claim is three inequalities:
1. **Rate:** G_min ≥ N·S/c_lim. It is verified by pin-gauge inspection of hole diameter, hole count and plate thickness, exactly as flow-restricting orifices are accepted.
2. **Inventory:** hydroxide moles ≥ 2·N·S·τ with margin. It is verified by cassette mass and two-endpoint acid titration of sacrificial coupons, which separates hydroxide from carbonate. This mirrors the weighing and sampling surveillance of ice-condenser baskets and sump buffer baskets (from recall).
3. **Choke fraction:** L_p/(L_p + L_s) ≥ 0.85 at end of mission, from 15–40 °C and 20–90% relative humidity.

The third is verified by manometric respirometry, the method biochemical oxygen demand respirometers use with a hydroxide trap. The steps are:
1. Seal a coupon in a stirred isothermal vessel of volume V_t, with humidity fixed by a saturated salt reservoir (for example magnesium nitrate, about 53% RH at 25 °C).
2. Dose 1–2% CO2 and record the pressure decay: Δp(t) = p₀·[1 − exp(−G_c·t/V_t)].
3. Fit the exponent to obtain conductance. Cumulative pressure drop over repeated doses gives capacity.
4. Accept if fresh conductance is 0.85–1.1 times the geometric prediction and end-of-mission conductance is at least 0.85 times fresh.

Installed performance, including the external film, is confirmed during the existing envelope tracer-gas test (ASTM E741 under Regulatory Guide 1.197). Bottled CO2 is co-released with the standard tracer, and G_room = (λ_CO2 − λ_tracer)·V.

**Standby and deployment.** Cassettes are stored in aluminium-laminate pouches. A mass gain above about 3 g on a roughly 7 kg cassette (estimate) flags ingress equal to 1% of inventory. Operators deploy by tearing pouches and slotting cassettes into seismically restrained racks at three or more locations. With the example occupancy, a 1,000 m³ room takes about 20 h to reach 0.5% unscrubbed, so this is a credited manual action with wide margin.

Cylinders remain for oxygen makeup and envelope pressurisation only. In the example, the CO2-dilution duty is about 3,600 m³ of free air over 72 h. The oxygen duty is at most about 1,400 m³ before crediting room volume (estimates).

## Physics & Logical Feasibility
Molecular diffusion through 2 mm holes is continuum transport, because the mean free path is about 65 nm. The holes are too small for internal convection. At fixed mole fraction, the product D·c is independent of pressure and rises roughly as T^0.75. Performance is therefore insensitive to altitude and improves slightly in a warming room.

The mass balance closes. A flux of 5.2×10⁻⁵ mol/m²/s over 50 m² equals the 2.6×10⁻³ mol/s source. The reaction heat is 4.9 W/m², too low for hot spots.

Critical assumptions are:
- The sorbent's intrinsic uptake stays much faster than the plate conductance at low humidity. The choke-fraction test checks this directly.
- Occupant and equipment thermal plumes keep the room mixed.
- Holes stay unblocked.

The 0.5% limit, occupancy and mission time are parameters. Area scales linearly with N/c_lim.

## Implementation Readiness & Key Constraints
Every component is commercial: drilled plate, ePTFE membrane, LiOH, laminate pouches and pressure transducers. No testing has been performed for this report. The proposed route to TRL 5 is:
- **Months 0–6:** build prototype cassettes and the manometric rig, and confirm the conductance formula.
- **Months 6–12:** run a sealed chamber of about 30 m³ with CO2, heat and humidity simulators across the environmental envelope.
- **Months 12–18:** pouch ageing, rack seismic analysis to IEEE 344 practice, and a commercial-grade dedication plan listing critical characteristics.
- **Months 18–24:** topical report or safety-case submission.

Estimated cost is under $1,000,000.

Constraints are the rack footprint near the breathing zone, a deployment burden of about 70 cassettes at 7 kg each, the added heat load, and caustic handling at disposal. In the United States a technical-specification change is still required, but it rests only on established methods.

## Utility & Purpose
Operators must remain in the control room when ventilation is lost, and exhaled CO2 is the binding habitability limit. Stored air handles this by dilution, which needs thousands of cubic metres of free air, high-pressure vessels, pipework and periodic pressure-vessel inspection. The cassettes replace the dilution duty with about 90 kg of sorbent per ten occupants, in a form that is passive and immune to single active failures. Beneficiaries are operating plants seeking to retire or downsize cylinder banks, small modular reactor designers short of building volume, and regulators who gain a claim checkable by gauge, balance, burette and manometer.

## Potential Applications & Impact
The same cassettes suit other enclosures where proof matters more than compactness:
- emergency response centres and remote shutdown stations;
- fuel-cycle facility control rooms;
- chemical-plant shelter-in-place rooms;
- mine refuges and disabled-submarine compartments.

Extending the mission means adding cassettes, with no redesign.

The wider effect is methodological. Dominating an uncertain chemical resistance with a certain geometric one turns "prove the chemistry" into "inspect the geometry". This could carry over to passive iodine or acid-gas getters, to humidity buffering, and to the qualification of other consumable sorbents. The manometric conductance test could become a consensus standard for passive scrubbers, giving regulators outside nuclear a common acceptance metric expressed as equivalent clean-air flow.

## Market/Adoption Feasibility (If Applicable)
Hardware cost is dominated by drilled plate and assembly, not by sorbent. Plates are reusable and only the slabs are replaced at end of shelf life. A ten-occupant set should cost far less than the cylinder bank, compressors and inspection regime it displaces (estimate, no quotation obtained). Adoption is helped by existing commercial-grade dedication practice, existing tracer-gas test campaigns, and familiar inventory-surveillance precedents. The barriers are utility conservatism, the first-of-a-kind licensing submission, and lithium price volatility. Calcium hydroxide slabs are a cheaper alternative, but they need moisture retention and carry a higher risk of rate loss in dry rooms.

## Risk & Counterarguments
- **Hole fouling.** Dust, paint or condensate could block holes. This is mitigated by pouch storage, inspection and spare cassettes.
- **Dry rooms.** Low humidity early in an event could slow LiOH below the choke assumption. It must be bounded by test.
- **Stratification.** Poor mixing could starve the racks. Distributed placement and the installed tracer test address this.
- **Latent pouch leaks.** These are detectable by mass, but need a defined sampling plan.
- **Deployment burden.** Manual deployment during an emergency loads the operators.
- **Limited cylinder saving.** Oxygen and pressurisation duties may cap the saving at around 60% in leaky envelopes.
- **Regulatory acceptance.** Regulators may still demand full-scale manned demonstration.
- **Caustic hazard.** LiOH requires controlled handling and disposal.

## Open Questions & Future Research Directions
Open items are:
- array end-corrections for finite plenum depth, and the tolerance stack on conductance;
- the lower bound of the external film coefficient in real room geometries;
- the humidity threshold below which the choke fraction fails;
- long-term membrane and pouch ageing, and radiation tolerance of the polymers;
- the optimum hydration state to balance heat against moisture release;
- co-location of a matched oxygen source so that cylinders are needed for pressurisation only;
- whether a tear-strip rack cover could deploy all cassettes in one action;
- drafting the manometric method as a consensus standard.

## Novelty Threshold Justification
**Medium Novelty.** The chemistry is old. The closest prior art is passive LiOH curtains ([US 7,533,942](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7533942)) and fan-driven soda lime units ([US 9,162,176](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9162176)), where sorbent kinetics set the rate. Diffusion-limited regimes appear in air-capture patents ([US 7,655,069](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7655069); [US20110056382](https://patents.google.com/patent/US20110056382)) only as an analysed limit. Three things are new:
- a deliberately dominant, dimensionally inspectable diffusion-orifice plate as the licensed rate-setting element;
- a three-inequality proof structure mapped onto existing nuclear surveillance methods;
- humidity-buffered manometric respirometry as the acceptance test.

Three searches found no publication of this mechanism. Three searches cannot rule out unpublished or unindexed work.

## References & Prior Art Checks
From recall:
- NRC Regulatory Guides 1.196, 1.197 and 1.52
- ASTM E741 and ASTM D3803
- AP1000 VES
- EPRI NP-5652
- IEEE 323 and IEEE 344
- Palmes diffusion tubes
- passive autocatalytic recombiners
- NRC Standard Technical Specifications (ice-bed and buffer-basket surveillances)

**Prior art searched:**
1. Query: `passive CO2 scrubber no fan "diffusion" limited perforated plate barrier lithium hydroxide curtain uptake rate set by geometry refuge chamber submarine`. Used: [US 7,533,942](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7533942); [US 9,162,176](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9162176); [US20110056382](https://patents.google.com/patent/US20110056382); [ICES-2018-175](https://ttu-ir.tdl.org/server/api/core/bitstreams/a738b213-1626-4f91-b999-4bc96162516e/content).
2. Query: `nuclear main control room habitability passive carbon dioxide removal sorbent soda lime lithium hydroxide instead of compressed air cylinders patent`. Used: [GB2482454A](https://patents.google.com/patent/GB2482454A/en); [US 8,506,681](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8506681); [US 7,326,280](https://patents.google.com/patent/US7326280B2/en). No nuclear control room hit.
3. Query: `carbon dioxide absorbent "rate-limiting" diffusion aperture OR orifice OR "perforated cover" absorption rate independent of sorbent activity passive enclosure hydroxide "diffusion-limited" control room OR shelter`. Used: [US 7,655,069](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7655069); [Sodasorb manual](https://www.shearwater.com/wp-content/uploads/2012/08/Sodasorb_Manual.pdf); [US 5,214,019](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5214019). No direct hit.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/diffusion-choked-hydroxide-cassettes-for-fanless-co2-removal-in-nuclear-control-rooms)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-diffusion-choked-hydroxide-cassettes-for-fanless-co2-removal-in-nuclear-control-rooms)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-diffusion-choked-hydroxide-cassettes-for-fanless-co2-removal-in-nuclear-control-rooms)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Diffusion-Choked-Hydroxide-Cassettes-for-Fanless-CO2-Removal-in-Nuclear-Control-Rooms.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Diffusion-Choked-Hydroxide-Cassettes-for-Fanless-CO2-Removal-in-Nuclea.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Diffusion-Choked-Hydroxide-Cassettes-for-Fanless-CO2-Removal-in-Nucl.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/tkipW2eY9yAhT3Z30AGGK8S-PlWxNO2Aszydg88ZcK8)
- [View Implementation Guide on Arweave](https://arweave.net/yj1RMpD9E8Si5fLg7HpxaCrfZR3BOFddHeoBzShYxKk)

**Suggested Citation:**
> Unpatentable.org (2026). *Diffusion-Choked Hydroxide Cassettes for Fanless CO2 Removal in Nuclear Control Rooms.* Defensive Publication Series.
> https://unpatentable.org/innovation/diffusion-choked-hydroxide-cassettes-for-fanless-co2-removal-in-nuclear-control-rooms

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Air Quality",
  "published": "2026-12-20",
  "arweave_main_tx": "tkipW2eY9yAhT3Z30AGGK8S-PlWxNO2Aszydg88ZcK8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "yj1RMpD9E8Si5fLg7HpxaCrfZR3BOFddHeoBzShYxKk",
  "value_unlocked": "$11.8B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
