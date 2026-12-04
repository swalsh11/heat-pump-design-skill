---
name: heat-pump-monitoring
description: Heat pump monitoring and diagnosis tools and data sources — ESPAltherma, emoncms, Daikin Onecta API, Home Assistant Altherma sensors, independent flow/return verification, and a short-cycling diagnosis method. Companion to the heat-pump-design skill (sizing/radiators/pipework) — use this one for "how do I get data off my heat pump," "what does this register mean," "is my sensor accurate," or "diagnose this cycling/efficiency problem from logged data."
---

# Heat pump monitoring tools

Companion to `heat-pump-design` (generation/emission/load sizing, radiators,
pipework). This skill is the *operate/diagnose* half: how to get data off a
running heat pump, which tool to reach for, and how to turn logged data into a
diagnosis. See `heat-pump-design` for the physics/mechanisms a diagnosis is
checked against (ΔT-starvation cycling, weather-comp curve tradeoffs, etc.).

## Relevant projects and data sources

- **[raomin/ESPAltherma](https://github.com/raomin/ESPAltherma)** (and my
  fork, [swalsh11/ESPAltherma](https://github.com/swalsh11/ESPAltherma),
  plus [swalsh11/ESPAltherma-Template](https://github.com/swalsh11/ESPAltherma-Template)
  for the HA template sensor/COP config) — the register-reading firmware, see
  below.
- **emoncms** — readkey and feed IDs are account-specific (treat your own
  readkey as sensitive, don't paste it into any shared/public doc). Typical
  feeds: a compressor-on proxy (electrical power), outdoor temp, setpoint,
  flow temp, DHW state, room temp.
- **Daikin Onecta API** — OAuth2 cloud-side alternative/supplement to
  ESPAltherma for pulling Altherma history. Check whether your Home
  Assistant gateway integration's `sensor.altherma_*` entities (e.g.
  `heating_yearly_electrical_consumption`) already cover what's needed before
  building a full Onecta OAuth flow — less setup for the same data in some
  cases.
- **Home Assistant** — if you already have a gateway integration exposing
  live Altherma sensors, check those first before standing up new
  infrastructure.
- **[OpenEnergyMonitor heatpumpmonitor.org](https://heatpumpmonitor.org)** —
  a public dataset of real, independently-monitored heat pump installs (Heat
  Geek is among the contributors); useful as an external benchmark for a
  measured PR/COP figure, alongside the design skill's own cited field data.
- **[swalsh11/heat-pump-anti-cycling](https://github.com/swalsh11/heat-pump-anti-cycling)**
  — a HACS/AppDaemon app that automates the diagnosis method below: watches
  ESPAltherma's `INV frequency 1 (rps)` live for short-cycling, excludes DHW
  runs, and nudges a weather-comp curve offset entity in small, bounded,
  cooldown-gated steps when it crosses a threshold (reverting once cycling
  settles). Ships with an offline backtest (`tests/replay.py`) that replays
  the same detection logic against emoncms history — a good way to sanity-
  check the method below without touching live hardware first. Starts in
  dry-run by default.

## ESPAltherma

ESP32/ESP8266 on the Altherma's X10A serial port (or X12A if a bi-zone module
is present), speaking the Daikin I-protocol (older units: S-protocol). Polls
selected registers (`def/ALTHERMA(...).h` label-definition files pick what's
queried) and publishes JSON over MQTT (`espaltherma/#`), auto-discovered into
Home Assistant as `sensor.althermasensors`, each register an attribute.

Gives access to things emoncms doesn't have off the shelf: flow sensor l/min,
inverter primary current + voltage, leaving/inlet water temps (R1T/R4T),
operation mode, freeze protection, DHW tank temp — i.e. actual compressor/
refrigerant-side signals, not just electrical power.

Documented HA-template COP formula:
`COP = (flow_l/min × 0.06 × 1.16 × ΔT(R1T−R4T)) / (INV_primary_current_A × Voltage_V / 1000)`
— an independent instantaneous measurement from the refrigerant/water side,
useful as a sanity check against any PR/SCOP figure calculated from
heat-meter + electricity-meter data (see "Independent verification" below;
this formula is itself only as good as R1T/R4T's calibration).

Other capabilities: can drive a relay as an external on/off thermostat
(overrides the unit's own thermostat input), SG-Ready smart-grid contact
control (SG1/SG2, 4 modes incl. forced-on/off and boosted DHW/flow setpoints),
OTA updates. Cannot *change* Daikin's own configuration registers directly —
for that, [P1P2Serial](https://github.com/Arnold-n/P1P2Serial) (Arnold
Niessen) is the project that reverse-engineers the digital-thermostat
protocol rather than the raw monitoring port; consider it if a future need is
*control*, not just monitoring.

Troubleshooting flags from the upstream README: `0x15 0xea` reply = wrong
protocol selected (try S-protocol on pre-~2010 units); wrong-CRC/timeout
errors are almost always a GND wiring fault or a bad Dupont cable, not a
software issue — check those first.

## Independent flow/return temp verification

A second, separate ESP32 with its own clamp-on/pocket probes (DS18B20 or
similar) on the flow and return pipes can cross-check the Altherma's own
R1T/R4T thermistor readings that ESPAltherma reports. Worth doing because
short-cycling diagnosis (see below, and the `heat-pump-design` skill) hinges
on ΔT values in the 2.5-5°C range — a sensor calibration error of even
0.5-1°C at that scale changes a reading from "healthy" to "about to
false-trigger a shutdown." Don't trust a single sensor chain for a borderline
ΔT without a second, independent measurement confirming it.

This is independently corroborated by Michael de Podesta's "Protons for
Breakfast" blog (multi-year metered monitoring of his own Vaillant Arotherm,
a different brand, using a dedicated heat meter rather than a register read):
he found the heat pump's own manufacturer-reported figures ran ~11% low on
heat delivered and ~3% low on COP versus his independent heat meter —
in-app/manufacturer figures are useful but "cannot be considered definitive."
Same lesson, arrived at independently on different hardware by a different
method.

## Diagnosing short cycling from logged data

A reusable method, whatever logging stack you have:

1. Define compressor "on" from total electric power > a threshold (tune per
   unit, e.g. >500W) rather than trusting a reported status flag.
2. Build runs as (start, duration, is_DHW, outdoor_temp) and **exclude DHW
   cycles** from space-heating cycling stats — different, usually-fine profile.
3. Classify "short" as ≤5 min; report daily short-run count and mean run
   length, **and bucket starts by 3-hour block** — this reveals time-of-day
   drivers (solar-gain afternoons, setback-recovery mornings) that a daily
   average hides.
4. Cross-reference against a dated change log of curve/setback changes —
   change one thing at a time, 3-4 days each, before concluding anything.
5. Typical findings this method turns up: lowering the weather-comp curve
   increases short cycling at matched outdoor temps; a tight setback band
   (room hovering right at setpoint) produces many short calls because demand
   drops below the compressor's minimum modulated output; afternoon
   solar/internal gains do the same regardless of setback. None of these are
   "faults" — they're demand falling below minimum turndown (see
   `heat-pump-design`'s ΔT-starvation mechanism for *why* that causes a
   shutdown, not just that it correlates).

## Calibrating heat-loss assumptions from monitored data

A method from Urban Plumbers (YouTube, "Heat Loss: Why Everyone Gets It
Wrong & How To Fix It"), complementary to `heat-pump-design`'s heat-loss
calc: log heat pump electrical input, heat output, indoor and outdoor temp
over time (they cite using Open Energy Monitor hardware for this), then plot
heat output against measured ΔT (indoor − outdoor). This produces a clean
diagonal line whose slope, read at the design ΔT, is the building's *real*
heat-loss figure — independent of whatever the original heat-loss calc
assumed (CIBSE's own ACH tables are explicitly labelled "worst case," so a
calc-only figure tends to run high). Feed the measured slope back to correct
future heat-loss assumptions on the same house, or use it as a direct sanity
check against the figure the `heat-pump-design` sizing calc produced.
Same spirit as the ESPAltherma-vs-second-sensor and Protons-for-Breakfast
points above: don't trust a single, un-cross-checked number when a cheap
second measurement can confirm or correct it.

## Reading the Madoka / room-feedback offset from logs

The offset the room controller applies is recoverable without any extra sensor: `offset = logged flow setpoint - curve(outdoor)`, using the
curve parameters in force at each timestamp (clamp outdoor to the curve end points; exclude DHW hours). Worked example (Altherma, Nov 2026):
mean -0.5 K, 5th-95th percentile -2.7 to +1.7 K, at the +/-5 K limit about 1% of the time, and no useful correlation with daily start
counts (r 0.12). So check this first before assuming raised max modulation or the controller's trim explains cycling. Also from that
work: a setback only ~1 K below the room's natural overnight level makes the room hover on the thermostat threshold and *increases* short
cycling (1 -> ~15 short starts a night); a deeper setback gives clean idle hours but can move the cycling to the evening. Always compare
cycling in matched outdoor-temperature bins and keep a dated change log. Full write-up and tables:
https://github.com/swalsh11/heat-pump-anti-cycling/blob/main/docs/field-notes-curve-and-setback.md

## Division of labour across tools

| Need | Tool |
|---|---|
| Long-baseline trend/cycling analysis (weeks-months) | emoncms (or similar long-retention time-series store) |
| Live, high-resolution compressor-internals debugging (why *this* cycle was short) | ESPAltherma/HA, checking ΔT or inverter Hz at the moment |
| Ground-truth heat delivered (kWh), independent of any formula | a dedicated MID-certified heat meter |
| Pulling history without touching the unit's serial port | Onecta API or existing HA gateway sensors — check gateway sensors first |
| Cross-checking R1T/R4T calibration | a second independent ESP32 + clamp-on probes |
| Automatically correcting short-cycling live, not just diagnosing it | [heat-pump-anti-cycling](https://github.com/swalsh11/heat-pump-anti-cycling) |
