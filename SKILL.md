---
name: heat-pump-design
description: Heat pump design and efficiency expertise combining the Heat Geek method (generation/emission/load matching, low flow temps, weather compensation, ΔT-based diagnosis), a worked home case study, and Leon Domoney et al.'s CATE 2024 field-trial paper. Use when the user asks about heat pump sizing, radiator/emitter sizing, flow temperature, SCOP/COP, short cycling, weather compensation curves, buffer tanks/LLH, room heat loss (HLI), ESPAltherma registers, emoncms feeds, or wants a design reviewed or a cycling/efficiency problem diagnosed.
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
heatpumpmonitor.org — independent sources, same design philosophy as this
skill): radiators should be checked against room heat loss at a 50°C flow temp
as the baseline test; design flow temp target ≤42°C, ideally closer to 37°C,
for high seasonal performance; Daikin's own rule of thumb is that heat-pump
radiators need roughly **2.5x the surface area** of a radiator sized for a gas
boiler at the same room. Manufacturer radiator catalogue outputs are rated at
ΔT50 (mean water temp − room temp) — always re-correct with the radiator-exponent
formula below before comparing to a heat-pump-era ΔT, never read catalogue kW
directly.

## Room heat loss & radiator sizing calc

Standard SEAI/Heat-Geek-style room-by-room method:

- **Room heat loss [W]** = HLI [W/K/m²] × room area [m²] × (design room temp − external
  design temp). HLI (SEAI's Heat Loss Indicator, W/K.m² of total floor area)
  comes from a full DEAP/BER-style fabric assessment, not a guess.
- **Radiator output at design ΔT** = manufacturer-rated output at their test ΔT
  (usually ΔT50 or ΔT30) × conversion factor, where
  `conversion factor = (ΔT_design / ΔT_ref)^n`, `n` = radiator exponent (~1.3,
  1.3–1.4 for panel radiators, lower for UFH/low-temp emitters), and
  `ΔT_design = flow/return mean − room design temp` (e.g. mean of (45+40)/2=42.5
  − 18°C room = 24.5°C).
- Sum emitter output per room must meet or exceed room heat loss at the design
  flow/return pair — check every room individually, not just the whole-house total
  (a correct whole-house total can still hide an undersized room).
- Cross-check: total heat pump output at the design outdoor temp (from its
  EN14825 Ecodesign data table, i.e. the manufacturer's Tj -7/+2/+7/+12/TOL kW
  figures) must sit close to total heat loss at design conditions — not
  comfortably above it.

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

Paper's proposed (not yet implemented) control improvement: let the AWHP
temporarily raise flow temp (lowering instantaneous COP) specifically to break a
low-ΔT short-cycling loop, trading a bit of instantaneous efficiency for much
better overall PR — worth raising if debating a controls/firmware tweak vs. a
hardware re-size.

## Independent field data: Protons for Breakfast

Michael de Podesta (retired NPL physicist) runs a multi-year independent
monitoring log of his own Vaillant Arotherm Plus 5kW ASHP (Teddington, UK) on
his blog protonsforbreakfast.wordpress.com — a different brand and a different
measurement method (dedicated heat meter + electricity meter, not a register
read like ESPAltherma) from everything else in this skill, so it's useful as
an independent sanity check rather than more of the same evidence:

- Multi-year SCOP ~3.52 ± 0.07, space-heating-mode COP ~3.9 vs DHW-mode COP
  ~3.1 (DHW/anti-legionella cycles pull it to ~2.5-3.0) — the same SH-beats-DHW
  pattern as the Domoney paper's Tables 1 & 2, on an entirely different make
  of heat pump, which strengthens that as a general pattern rather than a
  quirk of one install.
- Cold-weather data point: daily-averaged COP ~2.5 at -3°C external (Dec 2022)
  — a rough external benchmark to sanity-check a similar-climate installation
  against.
- Most recent full-winter figure (Nov 2025-Jan 2026): 3,685 kWh heat delivered
  from 975 kWh electricity, COP ≈ 3.8.
- **Directly corroborates this skill's "don't trust a single sensor chain"
  principle** (see ESPAltherma note below): de Podesta cross-checked the heat
  pump's own manufacturer-reported figures against his independent heat meter
  and found the manufacturer's heat-delivered figure read ~11% low and its
  COP figure ~3% low — his conclusion was that in-app/manufacturer figures are
  "indicative... but cannot be considered as definitive." Same lesson as the
  ESPAltherma-vs-second-sensor point below, independently arrived at on a
  different brand of heat pump by a different method.

(Note: this summary is built from search-indexed snippets of the blog, not a
full direct read — the site redirected to a staging host that wasn't followed
for verification. Treat specific figures as reported, and re-check the live
post directly before quoting a number as exact.)

## Key tools: ESPAltherma and emoncms

- **ESPAltherma** ([raomin/ESPAltherma](https://github.com/raomin/ESPAltherma),
  my fork: [swalsh11/ESPAltherma](https://github.com/swalsh11/ESPAltherma)) —
  ESP32/ESP8266 on the Altherma's X10A serial port, speaking the Daikin
  I-protocol (or S-protocol on older units). Polls selected registers
  (`def/ALTHERMA(...).h` label defs) and publishes JSON over MQTT
  (`espaltherma/#`), auto-discovered into Home Assistant as
  `sensor.althermasensors` with each register as an attribute. Gives direct
  access to things emoncms doesn't have off the shelf: flow sensor l/min,
  inverter primary current + voltage, leaving/inlet water temps (R1T/R4T),
  operation mode, freeze protection, DHW tank temp — i.e. the actual
  compressor-side signals, not just electrical power. Its documented HA
  template COP formula:
  `COP = (flow_l/min × 0.06 × 1.16 × ΔT(R1T−R4T)) / (INV_primary_current_A × Voltage_V / 1000)`
  — useful as a sanity check against any PR/SCOP figure calculated from
  heat-meter + electricity-meter data (the Domoney paper's method), since it's an
  independent instantaneous measurement from the refrigerant/water side.
- **emoncms** — a long-history time-series store for heat pump feeds
  (electrical power, outdoor temp, setpoint, flow temp, DHW state, room temp).
  Useful for long-baseline trend/cycling analysis, complementing ESPAltherma's
  live, high-resolution compressor-internals view (confirming *why* a cycle is
  short — e.g. checking actual ΔT or inverter Hz at the moment of a short run).
- **Independent flow/return temp verification** — a second, separate ESP32 with
  its own clamp-on/pocket probes (DS18B20 or similar) on the flow and return
  pipes can cross-check the Altherma's own R1T/R4T thermistor readings that
  ESPAltherma reports. Worth doing because the whole short-cycling diagnosis
  above hinges on ΔT values in the 2.5-5°C range — a sensor calibration error
  of even 0.5-1°C at that scale changes the reading from "healthy" to "about to
  false-trigger a shutdown," so don't trust a single sensor chain for a
  borderline ΔT without a second, independent measurement confirming it.

## Pipe design rules and mass flow rate

Heat output and flow rate are linked by `Power (kW) = flow rate (l/min) × ΔT (°C)
/ 14.33` (from Power(W) = mass flow(kg/s) × 4186 J/kgK × ΔT; 14.33 is the
water-industry rule-of-thumb constant — same relationship ESPAltherma's COP
formula uses in l/min + 0.06 + 1.16 form). This is the lever behind a lot of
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
  publish as a cheat sheet on their own site — not reproduced here per their
  content-reuse terms) rather than assuming an upgrade is needed from the ΔT
  ratio alone. **Microbore (6-8mm) is the real risk category** — their
  separate article on it points to a dedicated microbore capacity table for
  flow problems, and recommends a volumiser on the return pipe specifically
  for *volume* problems (distinct from a flow-capacity problem) rather than a
  wholesale repipe.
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
  distinct from the compressor-side PR discussed above.

## Diagnosing short cycling from logged data

A reusable method, whatever logging stack you have (emoncms, Home Assistant,
ESPAltherma):

- Define compressor "on" from total electric power > a threshold (e.g. >500W,
  tune per unit) rather than trusting a status flag.
- Build runs as (start, duration, is_DHW, outdoor_temp) and **exclude DHW cycles**
  from space-heating cycling stats — they have a different, usually-fine profile.
- Classify "short" as ≤5 min; report daily short-run count and mean run length,
  and bucket starts by 3-hour block (reveals time-of-day drivers like solar
  gain afternoons or setback-recovery mornings that a daily average hides).
- Cross-reference against a dated change log (curve changes, setback changes) —
  change one thing at a time, 3-4 days each, before concluding anything.
- Common findings from this method in practice: lowering the weather-comp curve
  increases short cycling at matched outdoor temps; a tight setback band (room
  hovering right at setpoint) produces many short calls because demand drops
  below the compressor's minimum modulated output; afternoon solar/internal
  gains do the same regardless of setback. None of these are "faults" — they're
  demand falling below minimum turndown, the same mechanism as the Domoney
  paper's stage 1, just triggered by controls/gains instead of static
  oversizing.

## Flow temperature & weather compensation

- Design flow temp should be read off the *installed* weather-compensation curve
  at the DEAP/design external temp, not assumed from a spec sheet — curves get
  adjusted in the field and drift from what was originally designed.
- Flattening the curve (lower flow temps at mild outdoor temps) raises COP but
  narrows the gap to the compressor's minimum output, increasing short-cycle risk
  in shoulder-season/mild weather — check cycling data after any curve change,
  don't assume flatter is strictly better.
- Heat Geek's tuning method (heatgeek.com, "3 steps to maximise your heat pump
  or boiler efficiency"): open TRVs/room stats fully, then lower the curve as
  far as it will go while rooms still hold target temperature — the goal is
  continuous low-flow-temp running rather than on/off cycling against a
  higher curve. They also flag zoning and third-party/smart thermostats as
  working *against* the curve rather than with it. (Rough curve-to-design-flow
  mapping reported secondhand on Renewable Heating Hub, not heatgeek.com
  directly — treat as indicative, not authoritative: curve ~0.5-0.6 ≈ 38-40°C,
  ~0.7-0.8 ≈ 42-45°C, ≥1.0 ≈ 50°C+.)
- SCOP (EN14825) is a standardised annual figure for comparing units on paper;
  PR (cumulative heat/cumulative electrical energy over the period actually
  monitored) is what tells you how a specific installed system is actually
  performing — they are not directly comparable, don't quote a measured PR as if
  it were SCOP or vice versa.

## Worked home case study — design choices

A Daikin Altherma retrofit onto a pre-existing radiator system. Design
choices, each tied to a mechanism above:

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
- **Weather compensation curve + room-controller modulation + setback** — curve
  sets flow temp by outdoor temp, the room controller handles fine modulation
  and setback scheduling. Curve/setback tuning is distinct from the
  stage-1-style mis-sizing in the Domoney paper — don't diagnose cycling on an
  already-correctly-sized system as an emitter/generation mismatch by default;
  check curve and setback first (per Diagnosis above).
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

## Sources

- Domoney, L. et al., "Optimizing Residential Air Source Heat Pump
  Performance: Insights from Generation, Emission and Load Matching," CATE
  2024 (personal copy, not publicly indexed).
- [heatgeek.com](https://www.heatgeek.com) articles: "3 steps to maximise your
  heat pump or boiler efficiency," "Does my pipework need upgrading for a heat
  pump? With cheat sheet," "What to do with microbore pipework on heat pumps,"
  "Balancing heating systems: the ultimate guide," "Do I need to upgrade my
  radiators for a heat pump?"
- [OpenEnergyMonitor heatpumpmonitor.org](https://heatpumpmonitor.org) design
  recommendations.
- [Danfoss](https://www.danfoss.com) on hydronic balancing requirements.
- Michael de Podesta, [Protons for Breakfast](https://protonsforbreakfast.wordpress.com/)
  blog — independent long-run heat pump monitoring.
- [raomin/ESPAltherma](https://github.com/raomin/ESPAltherma).
