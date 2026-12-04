---
name: heat-pump-design
description: Heat pump design and efficiency expertise combining the Heat Geek method (generation/emission/load matching, low flow temps, weather compensation, ΔT-based diagnosis), a worked home case study (Daikin Altherma, DEAP/SEAI heat loss and radiator calcs), and Leon Domoney's CATE 2024 field-trial paper. Covers sizing, radiator/pipe design, and the mechanisms behind short cycling. Use when the user asks about heat pump sizing, radiator/emitter sizing, flow temperature, SCOP/COP, short cycling causes, weather compensation curve theory, buffer tanks/LLH, room heat loss (HLI), or wants a design reviewed. For monitoring tools, data sources, or diagnosing a specific cycling/efficiency problem from logged data, see the companion heat-pump-monitoring skill.
---

# Heat pump design & efficiency

Three layers, in order of trust: **measured data** (your own logged runs, or a
specific case study) > **Heat Geek method** (the design discipline below) >
**general heat pump theory**. When they conflict, prefer what's actually measured.

## Core principle: match generation, emission and load

The single biggest determinant of real-world efficiency is whether the heat pump's
output, the emitter's output, and the building's heat loss are matched *at the same
flow temperature*, across the whole outdoor-temperature range — not just at design
conditions. Get this wrong and the symptom is short cycling, which:

- Wastes energy on startup (compressors run up to ~50% less efficiently during
  startup than steady-state — Bagarella 2016, cited in the Domoney paper below).
- Is often mis-diagnosed as a refrigerant/controls fault when it's actually an
  oversized unit, undersized emitters, or too low a ΔT (see Diagnosis below).

Design order (Heat Geek method):
1. **Load** — room-by-room heat loss, not a whole-house rule of thumb.
2. **Emission** — size radiators/UFH to deliver that load at the *lowest*
   practical flow temp (ideally ≤45°C flow, ΔT 5°C, biasing toward oversized
   emitters rather than oversized generation).
3. **Generation** — pick the heat pump to match load + emission, not to have
   headroom "just in case." Oversizing the compressor is the most common and
   most damaging mistake (see Domoney paper below: 9kW on a 1.5-1.9kW load).

**Nameplate kW is not the number to size against.** Per Urban Plumbers'
field experience (YouTube, see below): a unit's EN14825 rated output excludes
defrost losses, so real mean output is meaningfully lower than the headline
figure — their rule of thumb is to deduct ~20-30% from the EN14825 figure at
design conditions for a realistic mean output, and in specific field cases
they measured a "7kW" Vaillant Arotherm (8.5kW EN14825-rated at -2°C/35-40°C
flow) delivering only ~5.5kW mean once defrost was accounted for, vs. a
"12kW" NIBE S2125-12 delivering ~7.3-7.4kW mean at -3°C. **This is the other
half of the oversizing risk**: a design that looks correctly matched against
a manufacturer's EN14825 kW figure can still be mismatched once defrost
derating is applied — check the real mean output, not the box label, before
calling a design "matched." (It also means a 2026-vintage, more-accurate
ventilation heat-loss calc — see below — can expose this gap where it was
previously masked by an over-conservative heat-loss figure that happened to
roughly cancel out an over-stated generation figure.)

**Minimum modulated output is as important a spec as maximum output** for
avoiding shoulder-season cycling — it's the practical number behind the
ΔT-starvation mechanism below. Field comparison cited by Urban Plumbers: the
NIBE S2125-12 modulates down to ~300W input vs ~900W minimum on comparable
Vaillant/Daikin units of similar headline size — in one case the NIBE ran
continuously for ~2 days at 10°C outdoor without a single cycle, where a
higher-minimum unit would have hit its turndown floor and started
short-cycling. When comparing units for a mild-climate/low-load property,
weigh minimum modulation at least as heavily as rated output.

Avoid buffer tanks / low-loss headers on modulating heat pumps feeding radiators —
they decouple the heat pump's flow/return ΔT from the actual emitter ΔT, which is
exactly the signal the compressor uses to judge whether load has been met (see
Diagnosis). Direct pumping through the emitters, with the heat pump's own
weather-compensated flow temp as the only control variable, keeps that signal
honest. Per heatgeek.com/Renewable Heating Hub discussion of the Heat Geek
position: a buffer/LLH is legitimate only when calculated load can genuinely
fall below the compressor's minimum modulated output — it should be the *output*
of that calculation, not a default line item copied onto every schematic. If
system volume is uncertain, a volumiser is the lighter-touch fix Heat Geek
favours over a full buffer/LLH.

Numeric targets corroborated externally (heatgeek.com, OpenEnergyMonitor
heatpumpmonitor.org — same design philosophy as this skill, independent sources):
radiators should be checked against room heat loss at a 50°C flow temp as the
baseline test; design flow temp target ≤42°C, ideally closer to 37°C, for high
seasonal performance; Daikin's own rule of thumb is that heat-pump radiators
need roughly **2.5x the surface area** of a radiator sized for a gas boiler at
the same room. Manufacturer radiator catalogue outputs are rated at ΔT50 (mean
water temp − room temp) — always re-correct with the radiator-exponent formula
below before comparing to a heat-pump-era ΔT, never read catalogue kW directly.

**Heat Geek's own explicit rule of thumb**: for every 1K hotter the heat pump
has to run, you lose **~2.5% efficiency** — the practical, quotable form of the
radiator-exponent (n=1.3) relationship above. Worked example from their own
material (zoning article): closing a zone forces the curve ~3°C hotter to
compensate for the lost emission area, COP drops 2.6→2.3 and electrical draw
rises 769W→815W for the same heat delivered — a measured, not just modelled,
instance of the 2.5%/K rule. Quote this number directly when a client asks
"does it really matter" about a curve change, zoning, or a few degrees of
flow-temp margin.

Related, on system durability rather than efficiency: corrosion rate in a
heating system roughly **doubles for every 10°C rise** (cited figures: ~10 mpa
at 50°C vs ~20 mpa at 60°C) — one more reason low flow temps are a win beyond
COP alone. Open-vented systems see corrosion drop again above ~80-90°C as
dissolved oxygen escapes, but sealed systems (the norm on a heat-pump retrofit)
never get that relief, so this cuts only one way for a heat pump: lower flow
temp is better for the pipework, not just the COP.

## Regulatory standards: EU, Ireland, UK

The room-by-room method below isn't just Heat Geek practice — it's what the
actual regulatory/grant frameworks in each jurisdiction require. Worth citing
the specific standard when a design needs to hold up to an assessor, grant
scheme, or installer sign-off, not just "best practice."

**EU-wide (both Ireland and UK build on these):**
- **EN 12831** — "Method for calculation of the design heat load": the
  underlying room-by-room heat-loss calculation standard both Irish (via
  NSAI as IS EN 12831) and UK (via BSI as BS EN 12831, referenced directly by
  MCS MIS 3005-D) frameworks are built on. This is the rigorous version of
  the HLI shortcut used above — reach for it directly when a job needs a
  defensible, standards-compliant heat loss calc rather than the SEAI-style
  area×HLI shortcut.
- **EN 14825** — heat pump performance testing/rating standard, source of
  the SCOP and Tj (-7/+2/+7/+12/TOL) Ecodesign data tables already used
  throughout this skill.
- **EN 16147** — DHW heat pump testing standard (ηdhw, reference profiles),
  source of the DHW-mode performance figures manufacturers publish.
- **Ecodesign Directive (EU 2016/2281) / Energy Labelling Regulation (EU
  811/2013)** — minimum efficiency and the ErP data-sheet/label requirements
  behind the manufacturer Ecodesign tables used for sizing cross-checks.
- **F-Gas Regulation (EU 2024/573)** — refrigerant GWP phase-down, driving
  the ongoing shift from R32 to R290 (propane) units; worth a mention when
  discussing unit choice/future-proofing, since it affects charge-size limits
  and which units remain available to spec over a design's service life.
  R290's GWP is ~3 vs R410A's ~2000. Practical install consequence: a 1m
  ignition-source exclusion zone is required around an R290 outdoor unit —
  Vaillant's aroTHERM pro addresses this with a "Flexible Space Function"
  (continuous low-speed fan) that shrinks the exclusion zone to directly
  under/around the unit itself, worth checking for on other R290 units if
  siting space is tight.

**Ireland:**
- **SEAI Domestic Technical Standards and Specifications (DTSS)** — the
  mandatory design/installation document for SEAI-grant-funded heat pump
  installs (current: v2.0 2024, section 6.8.3 for heat pumps). Requires
  CE marking + EU Declaration of Conformity, listing on SEAI's Triple E
  register, EN14825/EN16147-based performance data, and installation per the
  DTSS + the Contractors' Code of Practice. This is the document a grant-
  funded Irish install is actually audited against.
- **DEAP** (Dwelling Energy Assessment Procedure) — Ireland's National
  Calculation Methodology for BER; source of the HLI figure used throughout
  this skill's sizing method, and of the -3°C default design external temp
  referenced in the worked case study below.
- **Building Regulations Part L / TGD L** (Conservation of Fuel and Energy —
  Dwellings) — the regulatory backstop DEAP compliance demonstrates against.
- **HPAI** (Heat Pump Association Ireland) Code of Practice — industry trade
  body guidance, referenced alongside DTSS for installation practice.

**UK:**
- **MCS MIS 3005-D** (design) **and MIS 3005-I** (installation) — the
  Microgeneration Certification Scheme standards an MCS-certified installer
  must work to; MIS 3005-D requires a room-by-room heat loss calc in line
  with BS EN 12831, which is the same standard underpinning the Irish/EU
  method above. MCS certification is the prerequisite for Boiler Upgrade
  Scheme (BUS) grant funding.
- **MCS 031** — "Heat Pump Pre-Sale Information and Calculations": an
  EPC-based, degree-day-method pre-sale estimate (W/K), distinct from and
  less rigorous than the full MIS 3005-D room-by-room design calc — don't
  confuse a pre-sale MCS 031 estimate with an actual MIS 3005-D design.
- **SAP 10** — the UK's National Calculation Methodology (England/Wales),
  playing the same role DEAP plays in Ireland.
- **Building Regulations Part L** (England/Wales; separate Scotland/NI
  equivalents) — the regulatory backstop SAP compliance demonstrates against.
- **BS 7593** — code of practice for treatment of water in domestic hot
  water/heating systems; relevant to inhibitor/system-water-quality
  requirements on a heat pump retrofit, distinct from the sizing standards
  above.

(Versions/issue numbers above checked Nov 2026 via web search, not read in
full — verify the current issue on mcscertified.com or seai.ie before citing
a specific clause to a client or assessor.)

## Room heat loss & radiator sizing calc

Full column-by-column workflow, matching the formulas in
`references/seai_room_radiator_sizing_template.xlsx` in this repo (an
anonymised, from-scratch rebuild of the SEAI/Heat-Geek-style room-by-room
sign-off sheet — live Excel formulas, generic room names/example numbers, no
real address or file metadata). Header inputs, entered once: **HLI**
[W/K/m²], **Design Flow Temp** [°C], **Return Temp** [°C] (their mean minus
room temp drives emitter output below), **External Design Temp** [°C].

Per room, left to right:
1. **Room Area** [m²] and **Design Room Temp** [°C] — input (design room
   temps follow CIBSE Guide A occupancy defaults: ~18°C halls/bedrooms, ~20°C
   living/kitchen, ~22°C bathrooms).
2. **Room Heat Loss** [W] = `HLI × Area × (Design Room Temp − External Design Temp)`.
3. Emitter **Type/Manufacturer/Model** and **Number of emitters/sections** — input.
4. **Heat output from manufacturer** [W] at their stated **ΔT basis** (ΔT30 or
   ΔT50 — record which; never read a catalogue kW figure without its basis).
5. **Radiator Exponent n** — input, 1.3 for panel radiators (lower for UFH/
   low-temp emitters), per manufacturer or CIBSE guidance.
6. **ΔTdesign for heat output** [°C] = `mean(Flow, Return) − Design Room Temp`
   — e.g. mean(45,40)=42.5, minus an 18°C room = 24.5°C.
7. **Conversion Factor** = `(ΔTdesign / ΔT basis)^n` — e.g.
   `(24.5/30)^1.3 ≈ 0.7685`. This is the radiator-exponent calculation the
   spreadsheet is built around: it re-rates the manufacturer's test-condition
   output down (or up) to the actual design ΔT.
8. **Single emitter output at ΔTdesign** [W] = `manufacturer output × conversion factor`.
9. **Total heat emitters output** [W] = `single emitter output × number of emitters/sections`.
10. **Output/Heat Loss ratio** = `Total heat emitters output / Room Heat Loss`
    — check this is ≥1.0 **per room**, not just on the whole-house total (a
    correct whole-house total can still hide one undersized room), and flag
    it if it's *far* above 1.0 (an oversized emitter raising flow temp
    unnecessarily, same waste as an oversized compressor).
11. **UF output** [W/m²] — the underfloor-heating equivalent of steps 4-9 when
    "Type of emitter" is UFH rather than radiator: output is quoted directly
    per m² of floor rather than per manufacturer unit (see the UFH tog/spacing
    notes below for what actually drives that number).

Whole-dwelling summary rows:
- **Total Heat Loss** = Σ(Room Heat Loss), **Total Output** = Σ(Total heat
  emitters output) — cross-check against the heat pump's own output at the
  design outdoor temp (from its EN14825 Ecodesign Tj data table), **after
  applying the defrost-derating note above to that generation figure** —
  should sit close to Total Heat Loss, not comfortably above it.
- **Area of Dwelling** (the official/treated floor area) vs. the simple sum
  of listed room areas — these can legitimately differ (circulation space,
  rooms excluded from the heat-loss schedule) and reconciling the gap is
  worth a sanity check, not just taking the smaller/larger figure.
- **HLI (Design)** = `Total Heat Loss / (Area of Dwelling × (21 − External Design Temp))`.
  Note the **21°C here is a fixed reference mean internal temperature**, not
  each room's own design temp (which varies 18/20/22 above) — this is why a
  computed HLI (Design) figure won't exactly match a naive area-weighted
  average of the per-room HLI inputs, and why it can differ from a BER's
  own reported HLI if that was calculated under a different convention.
- **Heat pump output at design conditions** [kW] — the manufacturer figure
  actually being designed against; compare directly to Total Heat Loss as
  the final sanity check for the whole design.

**Ventilation heat loss — the HLI shortcut vs. the rigorous method.** CIBSE's
2026 update (covered on Urban Plumbers YouTube, see below) replaces the old
practice of assigning a fixed air-changes-per-hour (ACH) value per room type
with one driven from whole-building air permeability (m³/(h·m²) of exposed
envelope at 50 Pa, from a blower-door test or new-build default), corrected
to natural conditions by dividing by a shielding factor (~20 for a typical
suburban house; lower for exposed/tall buildings, higher for sheltered
ones), then multiplied by each room's own exposed surface area — a room with
no exposed walls/floor/roof gets zero calculated infiltration (floored at a
0.5 ACH minimum for any habitable room, since people open windows regardless
of the calc). This matters because CIBSE's own design guide states its old
per-room-type ACH tables are explicitly "worst case" — i.e. the area×HLI
shortcut above is a reasonable fast screen, but a job that needs a
defensible, standards-grade number (see Regulatory standards above) should
use the full EN 12831 / 2026-CIBSE method, not the shortcut. Field example
cited: recalculating one house this way gave 4.7kW vs. the old method's
6.7kW — a 30% reduction that tracked closely with that house's own logged
heat pump output data.

**UFH-specific sizing notes**, since the radiator-exponent formula above
doesn't capture everything UFH-specific: output is capped by a 29°C maximum
floor surface temperature (not just flow temp), narrower pipe spacing gives
higher output per m² at a given flow temp (most overlay/retrofit systems for
timber floors are limited to 150mm spacing; specialist products achieving
125mm can hit the same output ~12°C lower flow temp), and floor-covering
resistance is expressed as a "tog" value (10× R-value): tile/stone ≈ 0 tog
(ideal), timber/carpet ≈ 1-1.5 tog, with roughly +5°C flow temp needed per
+1 tog to hold the same W/m² output. Where one room's covering forces a
higher flow temp than the rest of the system, a single shared flow temp
across radiators+UFH (avoiding mixing-valve/zoning complexity) can be
preserved by retaining one radiator in that room to make up the output
shortfall, rather than running a second, hotter UFH loop.

**Quick annual-consumption rule of thumb** (heatgeek.com cheat sheet, ballpark
only — not a substitute for proper degree-day/SCOP-based modelling): design
heat loss (kW) × 1500 ≈ annual heating kWh; design heat loss (kW) × 500 ≈
annual DHW kWh. Useful for a fast sense-check against a client's existing
bills before committing to the full room-by-room calc.

## Evidence base: Domoney et al., CATE 2024

Domoney, L., Kinnane, O., Khan, S.A., O'Donovan, A., Colclough, S., Lennon, D.,
O'Sullivan, P. — "Optimizing Residential Air Source Heat Pump Performance:
Insights from Generation, Emission and Load Matching," Comfort at the Extremes
2024 (CATE 2024). (Personal copy from one of the authors; not found publicly
indexed as of 2026 — cite the paper, don't expect an open PDF.)

In-situ field trial, 1989 Irish dwelling, HLI 1.78 W/K.m², same AWHP system
modified in three stages over Nov 2023–Mar 2024:

| Stage | Change | PR (heat out / elec in) | Mean cycle length | Daily cycles |
|---|---|---|---|---|
| 1 | 9kW AWHP, original radiators (oversized vs. ~1.5–3.4kW load) | 1.85 | 20.8 min | 13.2 |
| 2 | Same 9kW unit, radiators upgraded (2.6→3.7kW @ ΔT35) | 3.21 | 22.2 min | 11.6 |
| 3 | AWHP downsized to 4.3kW, matched to emitters+load | 5.02 | 68.2 min | 1.5 |

(SH mode; DHW mode showed the same direction of improvement, Table 2 in the paper.)
**171% PR improvement stage 1→3, purely from right-sizing — no fabric changes.**

Mechanism identified for the short cycling in stage 1: the compressor uses
flow/return ΔT as a proxy for "is the load met." When oversized relative to the
emitters, the AWHP can't sustain ΔT > ~2.5°C even while the room is still below
target — the controller "perceives" load met and shuts down, then restarts when
the thermostat disagrees, repeating. Stage 3's matched system sustained ΔT ~5°C
and ran in long (68 min mean), efficient cycles. This is the same ΔT-starvation
mechanism to check for in any short-cycling complaint.

Field case, same symptom from control settings rather than sizing (Altherma, Nov 2026): lowering the weather curve ~3 K shortened mean runs
~40-50% at the same outdoor temperature, and a setback only ~1 K below the room's natural level caused ~15 short starts a night. Lower flow
targets and shallow setbacks both push demand below the compressor's minimum output. See
https://github.com/swalsh11/heat-pump-anti-cycling/blob/main/docs/field-notes-curve-and-setback.md

Paper's proposed (not yet implemented) control improvement: let the AWHP
temporarily raise flow temp (lowering instantaneous COP) specifically to break a
low-ΔT short-cycling loop, trading a bit of instantaneous efficiency for much
better overall PR — worth raising if a user is debating a controls/firmware
tweak vs. a hardware re-size.

## Field data: Heat Geek's own install base

Heat Geek's fleet-wide analysis of 50 of their own heat pump installs
(Vaillant on-board measurement, 1 year), per heatgeek.com ("The Secret To
High Heat Pump Efficiencies"): heating-only SCOP **4.20** across the fleet
(including pre-1925 properties), **4.48** for their "Elite" installer subset,
4.26 once DHW is included (DHW mode costs ~0.2 off SCOP, matching the
SH-beats-DHW pattern already noted elsewhere in this skill). Their own
pre-install prediction for the fleet was 3.85 — actual measured performance
beat the prediction by 10%+. Benchmarked against the UK's national
Electrification of Heat Project average of 2.8 — **design/commissioning
quality, not property age or fabric, is what separates a 2.8 from a 4.2+**;
their data showed property age doesn't predict efficiency, consistent with
this skill's broader point that matching generation/emission/load beats
insulating first. They also contribute to and cite
[heatpumpmonitor.org](https://heatpumpmonitor.org) as a second public,
independently-viewable performance dataset alongside their own fleet figures.

A concrete single-building example of the same effect (heatgeek.com, "How
Our Heat Pump Runs At Over 600% Efficiency"): Heat Geek's own uninsulated
1960s office — SCOP **3.0** in its first winter (pre-radiator-upsize), rising
to a 42-day average of **5.16** and a peak of **5.9**, achieved purely by
upsizing radiators and dropping the weather-comp curve (0.8→0.6) — **no
insulation or fabric changes**. Same lesson as Domoney stage 1→3 and the
worked home case study below, on a different building type and heat pump.

## Independent field data: Protons for Breakfast

Michael de Podesta (retired NPL physicist) runs a multi-year independent
monitoring log of his own Vaillant Arotherm Plus 5kW ASHP (Teddington, UK) —
a different brand and measurement method (dedicated heat meter, not a
register read) from the Daikin evidence elsewhere in this skill, so it's a
useful independent sanity check: multi-year SCOP ~3.52±0.07, space-heating
COP ~3.9 vs DHW-mode COP ~3.1 (same SH-beats-DHW pattern as the Domoney
paper's Tables 1 & 2, on an entirely different make), daily COP ~2.5 at -3°C
external. Full writeup, including his manufacturer-vs-independent-meter
cross-check, moved to the `heat-pump-monitoring` skill (it's really a
monitoring-methodology point, not a design one) — see that skill for detail.

## Tools and diagnosis — see heat-pump-monitoring

ESPAltherma, emoncms, Onecta API, independent flow/return sensor verification,
and the short-cycling-from-logged-data method are all in the companion
`heat-pump-monitoring` skill now, to keep this one focused on design/sizing.
Load that skill for anything about getting data off a running unit or
diagnosing a specific instance of cycling.

For automating the fix once cycling's diagnosed (rather than just diagnosing
it), see [swalsh11/heat-pump-anti-cycling](https://github.com/swalsh11/heat-pump-anti-cycling)
— a HACS/AppDaemon app that detects short-cycling live and nudges the
weather-comp curve offset in small bounded steps, implementing the exact
trade (raise flow temp to break the ΔT-starvation loop, at a modest
efficiency cost) the Domoney paper above proposes but notes as not yet
implemented.

## Heat Geek YouTube — additional design rules (transcript-sourced, Nov 2026)

Pulled directly from heatgeek.com's YouTube channel (Adam, the presenter).
Cite as "Heat Geek YouTube" since these aren't on the articles already covered.

**Buffers/LLH — "distortion" mechanism** ("Why NOT to use Buffers or Low Loss
Headers"): an LLH is only needed when (a) secondary-side flow rate must exceed
what the generator's own pump/boiler can deliver (classic case: UFH), or (b)
the generator's pump lacks head to reach the furthest emitter — modern
ErP-compliant pumps (~7m head) rarely have this problem. When primary and
secondary flow rates differ across an LLH, the generator ends up running
hotter than necessary ("distortion") — worked example: a 28kW/ΔT20 boiler (20
L/min) feeding a 40 L/min secondary blends to a 60°C primary-side average vs a
55°C emitter-side average (~5°C of wasted temperature); at half the design
secondary flow the distortion roughly doubles. Quantified as a formula
(heatgeek.com, "Distortion Factor"): **DF = (dt1 − dt2) / 2**, where dt1/dt2
are the primary/secondary-side ΔTs — gives the number of degrees hotter the
generator is forced to run, directly from the two ΔTs, without needing the
full worked-example blend calculation above. **This gets worse, not better,
at part load** — exactly where a modulating heat pump spends most of its time
— because the primary-side flow drops faster than the secondary-side demand
does. Industry rule of thumb (SEDBUK-adjacent, cited as "Sipsey" in the
auto-transcript): secondary flow ~30% faster than primary; Viessmann targets
ΔT15 on the secondary/emitter side specifically to limit distortion. Preferred
fix for a UFH-plus-radiators system: a close-coupled tee at the UFH manifold
(isolates distortion to the low-temp UFH loop only) rather than a full LLH —
workable directly, no separation at all, when the UFH load is roughly under
1/3 of the generator's output.

**Radiator sizing cheat sheet** ("Should I Upgrade My Radiators For A Heat
Pump?"): identify radiator type from its two-digit label (first digit =
panels, second = convector fins: Type 11, 21, 22, 33); measure surface area
(height × width, m²); multiply by a W/m² figure for that type at 50°C mean
water temp (cited ΔT30/50°C-MWT figures: Type 11 ≈ 800, Type 21 ≈ 1140, Type
22 ≈ 1500, Type 33 ≈ 2200 W/m²; the corresponding 40°C-MWT table: Type 11 ≈
550, Type 21 ≈ 800, Type 22 ≈ 1050, Type 33 ≈ 1500 W/m² — use whichever
matches the design flow temp actually being targeted).
To size a replacement: required W ÷ W/m² = required m², then ÷ a typical 0.6m
height for required width. Explicitly a ballpark tool, not a substitute for
the full room-by-room heat-loss + radiator-exponent calc above — use it to
sanity-check a quote, not to design a job.

**Pipework — refines the "pipe design rules" section below** ("Do I Need To
Upgrade My Pipework For A Heat Pump Install?"): pipe size is driven by flow
rate (kW ÷ ΔT), not by system temperature as such — a 10kW boiler at 70°C and
a 10kW heat pump at 30°C both need the same ~30 L/min and the same 28mm pipe,
*given the same ΔT*. The real driver of the "heat pumps need bigger pipe"
worry is ΔT (heat pumps ~5-7°C vs a modern boiler's ΔT20, i.e. ~3-4x the flow
for the same kW) — but existing UK pipework is usually fine anyway, because
(a) pre-2005 systems were often designed around ΔT11, i.e. already ~2x modern
boiler-design flow rate, and (b) fabric upgrades since installation have
typically ~halved heat loss, roughly doubling spare pipe capacity relative to
need. Target velocity ~0.9 m/s practical design point (range 0.5-1.5 m/s) —
above it, frictional resistance/pump-head demand rises sharply. Worked
example: 22mm primary at ΔT5 is comfortable to ~6kW, workable to ~7kW (ΔT
drifting to ~6 or velocity to ~1 m/s); 12kW through 22mm would need ΔT to
widen to ~10, which most heat pumps won't run well at or may fault on. Often
only the generator-to-tee run needs upsizing to 28mm; existing 22mm branches
can stay since flow splits between them; 15mm radiator branches are fine to
~3kW per circuit. Plastic pipe: jump one size up vs the copper figures (push-
fit insert restriction); glycol: multiply capacity by ~0.9 (lower specific
heat than water). A volumiser (not a full buffer/LLH) is Heat Geek's preferred
fix when *extra system volume* rather than hydraulic separation is the actual
need.

**Controls for efficiency** ("How To Control Your Heating For Maximum
Efficiency"): DHW cylinder store as low as comfort allows (~50°C typical for
a reasonably sized cylinder, hotter only for small cylinders), plus a weekly
Legionella high-temp cycle; best DHW heat-up time is early afternoon (best COP)
unless a cheap overnight tariff changes the economics. Setback no more than
3°C below comfort setpoint — "trickle" the background heat rather than letting
the building fully cool and forcing a hard recovery ramp; holiday/absence
mode: drop 1°C/day away to a floor of ~15°C (never below 12°C, frost/mould
risk). Lower the weather-comp curve whenever fabric improves (e.g. after a
loft-insulation top-up) — the curve number is standing in for the property's
heat-loss-vs-flow-temp relationship, so an insulation upgrade without a curve
re-tune leaves efficiency on the table. Steady-state running (the point of
all the above) also widens the *comfort* band itself, not just efficiency —
someone who only felt comfortable in a narrow 20-21°C range under on/off
boiler-style cycling often finds 19-22°C comfortable once heating is
continuous and low-flow-temp, attributed to more radiant and less convective
heat transfer. Worth mentioning to a client who's sceptical that a lower
curve will still feel warm enough.

**Heat loss rule-of-thumb bands** ("What Size Heat Pump/Boiler Do I Need?"):
industry-average UK heat loss is ~6-8kW per dwelling (vs. inflated boiler-era
manufacturer sizing charts suggesting 20-40kW) — oversizing from those charts
is exactly the failure mode the Domoney paper measured. Rough W/m² of total
floor area at design outdoor temp, 21°C indoor (ballpark only, not a
substitute for a room-by-room survey): pre-upgrade Victorian/solid-wall
95-110; same era with some glazing/loft upgrades 65-85; further-upgraded
40-65; pre-2006 new build or full renovation 30-50; recent new build 20-40;
low-carbon 10-20; passivhaus <10. A genuine heat-loss survey takes a surveyor
1-2 hours on-site measuring every wall/window/door/insulation depth/radiator
before any calculation — a useful gut-check on whether a quote's design is
real or a guess.

## Pipe design rules and mass flow rate

Heat output and flow rate are linked by `Power (kW) = flow rate (l/min) × ΔT (°C)
/ 14.33` (from Power(W) = mass flow(kg/s) × 4186 J/kgK × ΔT; 14.33 is the
water-industry rule-of-thumb constant). This is the lever behind a lot of
retrofit pipework problems:

- Heat pumps commonly run ΔT 5°C against a boiler-era design of ΔT 20°C for the
  same room — at the same kW, that's **~4x the flow rate** through the same
  pipework, which is the theoretical basis for worrying about pipe capacity.
  **Heat Geek's actual, evidence-based position is more reassuring than the
  naive 4x-flow conclusion**: per heatgeek.com ("Does my pipework need
  upgrading for a heat pump? With cheat sheet") most existing domestic
  pipework (standard 15/22/28mm copper) has enough spare capacity that it
  rarely needs upsizing — "if the pipe can carry way more energy than you
  require, that's just fine." Their method is to check actual pipe bore
  against a pipe-capacity table (kW carryable at a sane velocity, which they
  publish as a cheat sheet — not reproduced here per their content-reuse
  terms; look it up directly if sizing a specific job) rather than assuming
  an upgrade is needed from the ΔT ratio alone. **Microbore (6-8mm) is the
  real risk category** — their separate article on it points to a dedicated
  microbore capacity table for flow problems, and recommends a volumiser on
  the return pipe specifically for *volume* problems (distinct from a flow-
  capacity problem) rather than a wholesale repipe. 12mm microbore is
  reported as generally fine up to ~6kW loads on a well-insulated property —
  and since pipe flow resistance follows a square law (see pump-power note
  below), halving the heat load via a fabric upgrade quarters the resistance
  problem, not just halves it, which one article cites as able to lift a
  struggling microbore system's effective efficiency from ~350% to ~500%.
- Target velocity guidance: ~0.5-1.0 m/s in copper, up to ~1.0-1.5 m/s in
  plastic (PEX/MLCP) — check primary pipe bore against required flow rate at
  design ΔT before assuming existing pipework is fine, especially on a retrofit
  with unchanged primary pipework. Treat this as the first-principles check to
  run before concluding anything — Heat Geek's point above is that it usually
  passes, not that it can be skipped.
- There's a real tradeoff, not a free upsize: a wider bore accommodates higher
  flow at acceptable velocity, but a larger system volume slows response and (per
  the diagnosis above) a *lower* system ΔT narrows the gap to the compressor's
  minimum turndown, raising short-cycle risk. The Domoney paper's own flow data
  shows this directly — stage 2 ran 0.46-0.6 kg/s at ΔT~2.5°C, stage 3 ran
  0.2-0.4 kg/s at ΔT~5°C for a comparable load; the lower-flow/higher-ΔT
  configuration was the one that stopped short-cycling. Don't default to
  "maximise flow rate" as if it were strictly good — size pipe for the ΔT the
  design actually targets, not for the lowest ΔT that's merely possible.
- Pump head/energy follows from flow rate × index-circuit resistance (longest
  run, pipe bore, fittings) — oversized pipe reduces resistance and lets the
  circulation pump run slower for the same flow, which is a real efficiency win
  distinct from the compressor-side PR discussed above. **The pump square
  law** (heatgeek.com): resistance rises with the *square* of flow rate, and
  pump power with resistance × flow, so doubling the required flow rate
  doesn't just quadruple resistance — it takes **~8x the pump power**. Keep
  this in mind before assuming a flow-rate problem is "just" a bigger pump.
- **Balancing target**: per heatgeek.com's balancing guide, the practical
  secondary-side ΔT to balance *to* is roughly **30% of the flow temperature**
  (e.g. ΔT21 at a 70°C flow, ΔT15 at 50°C) rather than a fixed "ΔT20 for
  everything" rule — refines the ΔT5-vs-ΔT20 comparison above, which is about
  heat-pump-vs-boiler flow rate, not the balancing target itself. A practical
  balancing technique that avoids both the unreliable "feel the radiator" method
  and the effort of measuring ΔT at every radiator: **balance on return
  temperature alone** — an 8°C return-temperature error only shifts the mean
  water temp by 4°C, a much smaller error than the same mistake made reading
  ΔT or guessing by feel. System layouts that reduce or remove the need to
  balance at all: deliberately oversized communal/branch pipework, manifold
  ("home run") distribution, and reverse-return ("first in, last out")
  pipework layouts — worth considering at design stage on a job where
  balancing access will be difficult later.

**Index circuit, KV, and a concrete sizing method** (from Urban Plumbers'
walkthrough of Spruce's automated pipe-sizing tool — the actual design
sequence they use is heat loss → generation sizing → emitter sizing →
pipework → circulator, in that order, each step driven by the previous one's
output, not arbitrary rules like a manufacturer's "max 15m pipe run" claim):

- Sizing rule: pick the smallest pipe diameter that keeps pressure drop under
  **350 Pa per metre of run** at the design flow rate — a direct, calculable
  alternative to the velocity-target heuristic above, not a replacement for it.
- **Index circuit** = the single highest-pressure-drop route through the
  whole network (not necessarily the longest physical run) — the circulator
  only has to overcome that one route, since every other route is easier by
  definition. Size/select the pump against the index circuit's calculated
  head loss, then cross-check against the chosen unit's own pump curve (or
  an added circulator's) at the required flow rate — a worked example found
  a 5kW system's index circuit at 20kPa drop / ~800 L/h required flow sitting
  comfortably inside a built-in circulator's ~60kPa available head at that
  flow, confirming no extra pump or buffer was needed.
- **KV** (a fitting's flow-resistance coefficient) matters more than it looks
  — a commonly-bundled 28mm diverter valve with KV=8 was measured costing
  ~0.62m of head on a 12kW circuit on its own; stacking a second KV-8-ish
  fitting (e.g. a strainer) can consume a full metre of head between just two
  components, enough to undermine a marginal circulator choice. Check
  manufacturer KV figures for diverter valves/strainers/plate heat exchangers
  on the index circuit specifically, not just pipe runs.
- **Worked flow-rate example**: ~8kW at ΔT5 needs ≈1,400 L/h by the
  Power/ΔT/14.33 relationship above; add a margin for defrost-recovery demand
  and the practical design target becomes ≈1,500 L/h (~25 L/min) — confirmed
  on one real install via both an inline flow meter (~26 L/min) and separate
  monitoring (~27.9 L/min).
- **No-buffer threshold, as a practical rule of thumb** (not a calculation):
  systems up to ~8kW are reported as easily buffer-free on a single
  circulator (external unit's own, or one added pump) provided the system
  isn't zoned and isn't running microbore/plastic pipework; 10-12kW is where
  it starts getting more complex and a case-by-case calculation (rather than
  the rule of thumb) is warranted. Roughly 99% of systems in this experience
  are fine on a single circulator — consistent with this skill's existing
  "buffer/LLH should be a calculation output, not a default" guidance above.
- System water volume (from total pipe length + any added volume) matters
  for two distinct reasons, not just thermal response time: (1) adequate
  thermal mass to carry the emitters through a defrost cycle without the
  room circuit running short of heat, and (2) more volume reduces
  short-cycling risk at low shoulder-season loads — a legitimate, calculable
  reason to add volume that's distinct from "we always fit a buffer."

## Flow temperature & weather compensation

- Design flow temp should be read off the *installed* weather-compensation curve
  at the DEAP/design external temp, not assumed from a spec sheet — curves get
  adjusted in the field and drift from what was originally designed (one worked
  example: a DEAP entry corrected from 42°C to 44°C after the installed curve
  was found to differ from the as-fitted radiator calc's assumption).
- Flattening the curve (lower flow temps at mild outdoor temps) raises COP but
  narrows the gap to the compressor's minimum output, increasing short-cycle risk
  in shoulder-season/mild weather — check cycling data after any curve change,
  don't assume flatter is strictly better.
- Heat Geek's tuning method (heatgeek.com, "3 steps to maximise your heat pump
  or boiler efficiency"): open TRVs/room stats fully, then lower the curve as
  far as it will go while rooms still hold target temperature — the goal is
  continuous low-flow-temp running rather than on/off cycling against a
  higher curve. They also flag zoning and third-party/smart thermostats as
  working *against* the curve rather than with it, which lines up with the
  no-zones choice below. **Commission the curve on the coldest day available
  (0°C or colder), not a mild day** — a curve set mild-weather-permissive will
  be wrong (too flat) once real cold arrives. Once set, TRVs should be left
  as **limiters, not targeters**: set ~1°C above each room's actual target, so
  they only intervene against overshoot (solar/internal gains) rather than
  doing the day-to-day modulation the curve should be doing. (Rough
  curve-to-design-flow mapping reported secondhand on Renewable Heating Hub,
  not heatgeek.com directly — treat as indicative, not authoritative: curve
  ~0.5-0.6 ≈ 38-40°C, ~0.7-0.8 ≈ 42-45°C, ≥1.0 ≈ 50°C+.)
- **Heat Geek Range Rating Method** (heatgeek.com) — a quick field procedure
  for re-rating a heat pump's output once its actual flow-temp plateau is
  observed on a cold day, without a full recalculation: if the plateau sits
  roughly **halfway** between room temp and the outdoor design temp, double
  the unit's rated power as the real achievable output at that point; if it
  sits about **three-quarters** of the way, add ~20% instead. A ballpark field
  check, not a substitute for the room-by-room calc above — useful for a
  quick "is this unit actually keeping up" read during a cold snap.
- SCOP (EN14825) is a standardised annual figure for comparing units on paper;
  PR (cumulative heat/cumulative electrical energy over the period actually
  monitored) is what tells you how a specific installed system is actually
  performing — they are not directly comparable, don't quote a measured PR as if
  it were SCOP or vice versa.

## Worked home case study — design choices

A Daikin Altherma (EBLA06E3V3) retrofit onto a pre-existing radiator system.
Design choices, each tied to a mechanism above:

- **No zones** — single heating zone, no zone valves. Removes the zone-valve
  cycling mechanism the Domoney paper flags (a zone valve shutting reduces
  emission capacity mid-cycle and shortens runs) and keeps flow rate/ΔT
  predictable at all times, not just when every zone happens to be calling.
- **Larger radiators, sized to room heat loss** — emitters upsized specifically
  so design flow temp can be low (see room-by-room calc above), not sized to
  match old boiler-era flow temps.
- **Smaller heat pump** — same logic as Domoney stage 3: compressor sized to the
  actual (now better-matched) load, not left oversized "for safety."
- **Heat pump sized to be efficient at 10-11°C and still heat at -2°C** —
  deliberately prioritises the compressor's sweet-spot modulation range for the
  outdoor temps the house actually sees most heating-season hours, while still
  confirming full coverage at a cold-but-realistic design temp. This is a
  shallower/milder design external temp than DEAP's standard -3°C used for a
  BER calc — the DEAP figure is a regulatory input, this -2°C is a
  site-specific sizing target. Don't conflate the two.
- **Weather compensation curve + room-controller modulation + setback** —
  curve sets flow temp by outdoor temp, the room controller handles fine
  modulation and setback scheduling. Curve/setback tuning is distinct from
  the stage-1-style mis-sizing in the Domoney paper — don't diagnose cycling
  on an already-correctly-sized system as an emitter/generation mismatch by
  default; check curve and setback first (per Diagnosis above).
- **No buffer** — direct pumped, per the buffer/LLH guidance above.
- **Balanced radiators** — hydronic balancing (lockshield valves) so output is
  even across every room, not just correct in total; Danfoss notes this is a
  legal requirement on a heat pump install in some jurisdictions, and that a
  balanced system reaches comfort at a lower flow temp. Without it, over-flowed
  radiators run low-ΔT/low-output and under-flowed ones can't hit design output
  even though system-wide totals look fine — same failure mode as the per-room
  check note in the sizing-calc section, just caused by flow distribution
  rather than radiator selection. **Per heatgeek.com's own balancing guide**,
  the target to balance *to* is even room temperature across all rooms, not a
  matching ΔT reading per radiator — check the heat source's own flow rate/ΔT
  is roughly right and the pump speed matched first, then balance lockshields
  room-by-room against actual room temperature outcome, TRVs/stats left wide
  open during the process so they don't mask a flow problem as a thermostat
  problem.

## Sources: Urban Plumbers YouTube

Pulled directly from Urban Plumbers' YouTube channel (@UrbanPlumbers),
transcript-sourced, Nov 2026: "New Heat Loss Rules May Change How You Size
Heat Pumps" (2026 CIBSE ventilation method, defrost derating), "Heat Loss:
Why Everyone Gets It Wrong & How To Fix It" (longhand fabric+ventilation
worked calc, OEM calibration method — see `heat-pump-monitoring` skill for
that part), "Pipe Sizing Has Never Been This Easy!" (pressure-drop/KV/index
circuit method), "Do Not Install Underfloor Heating With a Heat Pump Before
Watching This Video" (UFH tog/spacing, real install walkthrough), "Why The
NIBE S2125-12 Heat Pump is Perfect for 7kW Homes" (minimum modulation field
comparison, flow-rate worked example).

## Reference files in this repo

- `references/seai_room_radiator_sizing_template.xlsx` — a working template
  implementing the room-by-room workflow above (live formulas, generic
  example rooms/numbers) — open it directly and adapt for a real job.

## Sources

- Domoney, L. et al., "Optimizing Residential Air Source Heat Pump
  Performance: Insights from Generation, Emission and Load Matching," CATE
  2024 (personal copy, not publicly indexed).
- [heatgeek.com](https://www.heatgeek.com) articles and
  [YouTube channel](https://youtube.com/@heatgeek).
- [Urban Plumbers YouTube channel](https://youtube.com/@UrbanPlumbers).
- [OpenEnergyMonitor heatpumpmonitor.org](https://heatpumpmonitor.org) design
  recommendations.
- [Danfoss](https://www.danfoss.com) on hydronic balancing requirements.
- Michael de Podesta, [Protons for Breakfast](https://protonsforbreakfast.wordpress.com/)
  blog — independent long-run heat pump monitoring.

See the companion `heat-pump-monitoring` skill for tools (ESPAltherma,
emoncms, Onecta API), data sources, and diagnosing a specific logged-data
cycling/efficiency problem.
