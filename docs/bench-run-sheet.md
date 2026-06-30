---
tags:
  - WagaFilterDynamicRangeMatchMZM
  - ExperimentalPlan
  - LabSetup
  - BenchProcedure
  - RunSheet
  - MZM
subject:
Mood:
creation-date: 26-06-2026
Note Model:
aliases:
Prompt:
---
## Purpose

This note is the fillable one-session operator sheet for the AWG-MZM experiment. Use it during an actual bench session together with:

- [[Experimental Plan and Lab Setup for AWG-MZM Filter]]
- [[Bench Procedure for AWG-MZM Filter Experiment]]

The goal is to capture one run cleanly enough that the session can be reproduced later.

---

## Session header

- Date:
- Start time:
- Operator:
- Device / chip ID:
- Package / mount ID:
- Temperature setpoint (C):
- Laser ID:
- Photodetector ID:
- VNA / ESA / RF source used:
- DC source / SMU used:
- Notes:

---

## Today’s objective

- [ ] Passive optical baseline only
- [ ] Single-arm static bias characterization
- [ ] Multi-arm static comparison
- [ ] Single-arm EO frequency sweep
- [ ] Coefficient calibration run
- [ ] Few-arm interference test
- [ ] Reduced-complexity filter demonstration
- [ ] Drift / repeatability check

Short description of today’s primary target:

-

---

## Pre-power checklist

- [ ] Chip mount mechanically stable
- [ ] Fibers cleaned
- [ ] RF probes / RF connectors inspected
- [ ] RF cables labeled and known-good
- [ ] Photodetector max input checked
- [ ] DC current compliance set conservatively
- [ ] RF amplifier bypassed initially
- [ ] Laser starts at low power
- [ ] TEC / temperature control on
- [ ] Data logging path prepared

If anything is unchecked, stop and fix it before proceeding.

---

## Optical hookup confirmation

Connection used:

- [ ] Laser -> isolator -> polarization controller -> VOA -> chip input
- [ ] Chip output -> optical power meter
- [ ] Chip output -> OSA
- [ ] Chip output -> photodetector
- [ ] Photodetector -> VNA receiver
- [ ] Photodetector -> ESA
- [ ] Photodetector -> oscilloscope

Actual hookup notes:

-

---

## Initial optical settings

| Parameter | Value | Notes |
|---|---:|---|
| Laser wavelength |  |  |
| Laser output power |  |  |
| VOA setting |  |  |
| Estimated launched power at chip input |  |  |
| Chip output power |  |  |
| Temperature setpoint |  |  |
| Polarization setting / note |  |  |

Alignment notes:

-

Alignment health:
- [ ] Stable for at least a few minutes
- [ ] Reproducible after small re-optimization
- [ ] Not overly sensitive to tiny vibration

---

## Passive wavelength sweep

Sweep range:
- Start wavelength:
- Stop wavelength:
- Step or resolution:

Result summary:

| Quantity | Value | Notes |
|---|---:|---|
| Best operating wavelength region |  |  |
| Passive insertion loss estimate |  |  |
| Output nonuniformity observed | Yes / No |  |
| Polarization retuned during sweep | Yes / No |  |

Files / trace names:

-

Pass / fail for moving on:
- [ ] Passive trace repeatable
- [ ] Sensible operating wavelength identified
- [ ] No severe instability seen

---

## DC bias hookup map

| DC channel | Device arm / electrode | Polarity / role | Compliance | Notes |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

Drive mode used:
- [ ] Single-ended
- [ ] Push-pull
- [ ] Differential dual-drive

Wiring notes:

-

---

## Single-arm static bias sweep

Representative arm / structure tested:
- Arm ID:
- Electrode path:

Sweep settings:
- Bias start:
- Bias stop:
- Step size:
- Sweep direction(s):

### Extracted static results

| Quantity | Value | Notes |
|---|---:|---|
| Max-transmission bias |  |  |
| Min-transmission bias |  |  |
| Quadrature bias |  |  |
| Extinction ratio |  |  |
| Short-term drift at quadrature |  |  |
| Hysteresis observed | Yes / No |  |

Trace filenames / screenshots:

-

Health check:
- [ ] Transfer curve smooth
- [ ] Quadrature identifiable
- [ ] Drift acceptable for next step
- [ ] No strange current draw

---

## Multi-arm static comparison

Arms tested:
- 

| Arm ID | Quadrature bias | Extinction ratio | Relative insertion loss | Healthy? | Notes |
|---|---:|---:|---:|---|---|
|  |  |  |  | Yes / No |  |
|  |  |  |  | Yes / No |  |
|  |  |  |  | Yes / No |  |
|  |  |  |  | Yes / No |  |
|  |  |  |  | Yes / No |  |

Summary:
- [ ] Arm-to-arm spread looks calibratable
- [ ] Per-arm calibration clearly required
- [ ] One or more suspicious arms identified

Notes:

-

---

## RF hookup confirmation

Connection used:

- [ ] RF source / VNA port 1 -> bias tee RF port -> device electrode input
- [ ] Bias tee DC port -> DC source
- [ ] Device optical output -> photodetector
- [ ] Photodetector output -> VNA receiver
- [ ] Photodetector output -> ESA

RF chain notes:

-

Detector safety / RF sanity:
- [ ] Detector not saturated
- [ ] RF power started low
- [ ] RF amplifier still bypassed or explicitly documented
- [ ] Cable/probe calibration assumptions logged

---

## Single-arm EO sweep

Measurement mode:
- [ ] VNA magnitude + phase
- [ ] ESA magnitude only
- [ ] RF single-tone spot checks only

Arm tested:
- Arm ID:
- Bias used:
- RF drive mode:

Sweep settings:
- Frequency start:
- Frequency stop:
- IF bandwidth / averaging:
- RF source power:

### EO response summary

| Quantity | Value | Notes |
|---|---:|---|
| EO bandwidth estimate |  |  |
| Bias dependence visible | Yes / No |  |
| Phase data available | Yes / No |  |
| Compression / nonlinearity seen | Yes / No |  |
| Response smooth enough to trust | Yes / No |  |

Trace files:

-

Notes:

-

---

## Reference normalization

Reference used:
- [ ] RF chain baseline
- [ ] Fixed-bias reference arm
- [ ] Pass-through optical path
- [ ] Other:

Reference file / trace name:

-

Normalization notes:

-

---

## Coefficient calibration table

Use this table for the first meaningful map from controls to effective coefficient behavior.

| Arm ID | Wavelength | Temp | Bias V | RF freq | RF power | Optical output | Detected RF amp | Relative phase | Comments |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |

Interpretation note:

- Does this look like a useful $(V_{bias},V_{RF},\phi_{RF}) \rightarrow c_n^{meas}$ calibration basis?
- 

---

## Few-arm interference test

Active arm subset:
- 

Target simple pattern:
- [ ] Equal weights
- [ ] Two-level taper
- [ ] Alternating sign / phase
- [ ] Sparse pattern
- [ ] Other:

Programmed settings summary:

| Arm ID | Bias setting | RF setting | Intended role | Notes |
|---|---:|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

Observed result:
- [ ] Constructive/destructive behavior matches expectation qualitatively
- [ ] Output changed in the expected direction
- [ ] Result unclear because of instability

Notes:

-

---

## Reduced-complexity filter run

Target coefficient pattern:

-

Programmed from:
- [ ] Ideal coefficients only
- [ ] Calibrated nearest-achievable coefficients

### Run summary

| Quantity | Value | Notes |
|---|---:|---|
| Target pattern name |  |  |
| Measured optical output trace file |  |  |
| Measured RF transfer trace file |  |  |
| Match to predicted shape | Good / Medium / Poor |  |
| Match improved by using calibration | Yes / No |  |

Main deviation from target:

-

Likely cause of deviation:
- [ ] Bias drift
- [ ] Passive AWG nonuniformity
- [ ] Incomplete phase control
- [ ] RF roll-off / bandwidth limit
- [ ] Contact / cable issue
- [ ] Alignment instability
- [ ] Other:

---

## Drift and repeatability check

State held constant:
- 

Monitoring duration:
- 

| Quantity | Initial | Final | Change | Notes |
|---|---:|---:|---:|---|
| Optical output power |  |  |  |  |
| Detected RF power |  |  |  |  |
| Temperature |  |  |  |  |
| Bias setting |  |  |  |  |

Repeatability outcome:
- [ ] Same programmed state reproduced same result well
- [ ] Noticeable drift but still usable
- [ ] Too unstable for trustworthy programming

Notes:

-

---

## Stop conditions triggered?

- [ ] Coupling unstable
- [ ] Unexpected DC current draw
- [ ] Detector saturation
- [ ] RF trace changes when cables are touched
- [ ] Quadrature not reproducible
- [ ] Response dominated by drift rather than command
- [ ] No stop condition triggered

If triggered, what was done:

-

---

## End-of-session summary

### What worked
- 

### What failed or remained unclear
- 

### Best data collected today
- 

### Immediate next action for next session
- 

### Confidence level in today’s calibration / measurement
- [ ] Low
- [ ] Medium
- [ ] High

---

## Files and artifacts saved

- Raw optical traces:
- Raw RF traces:
- OSA files:
- Scope screenshots:
- Photos of bench / probe layout:
- Calibration tables:
- Misc notes:

---

## Links

- [[Experimental Plan and Lab Setup for AWG-MZM Filter]]
- [[Bench Procedure for AWG-MZM Filter Experiment]]
- [[Thesis Context Recommendation for Experimental Plan]]
- [[Networking Node]]
- [[Codes From Waga Interconnect.md]]
- [[Correlator and Optical DAC Idea Node]]

---

## Short bottom line

A good run sheet should make it possible to answer later:

- what exact setup was used
- what settings were applied
- what was measured
- whether the observed result reflects device physics or bench instability

If this note is filled properly during each session, the experiment becomes much easier to calibrate, compare, and debug over time.
