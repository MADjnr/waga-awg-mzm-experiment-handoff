---
tags:
  - WagaFilterDynamicRangeMatchMZM
  - ExperimentalPlan
  - LabSetup
  - BenchProcedure
  - MicrowavePhotonics
  - MZM
subject:
Mood:
creation-date: 26-06-2026
Note Model:
aliases:
Prompt:
---
## Purpose

This is the operational companion to [[Experimental Plan and Lab Setup for AWG-MZM Filter]]. It is written as a bench procedure rather than a concept note.

The goal is to let someone in the lab answer:

- what gets connected first
- what instrument plays what role
- what settings/sweeps to run first
- what to record at each stage
- how to know whether the setup is healthy before moving to the next phase

The main objective remains the same:

> determine what complex coefficient set is physically reachable with the AWG + per-arm [[Mach-Zehnder]] modulator system, and how closely the measured response matches the target filter model.

## Suggested bench layout

Arrange the bench in five physical zones:

1. optical source zone
2. chip / probe station zone
3. DC bias zone
4. RF measurement zone
5. output detection and logging zone

That arrangement reduces cable confusion and makes it easier to separate optical alignment problems from RF calibration problems.

## Instrument role assignment

### Optical source zone
- tunable CW laser = carrier source
- optical isolator = laser protection
- polarization controller = set chip input polarization
- VOA = launched-power control
- inline power meter or tap = launched-power verification

### Chip / probe station zone
- chip on temperature-controlled stage or stable package mount
- input/output fiber array or lensed fibers
- microscope/camera for alignment
- RF probes or connectorized electrical access to modulator electrodes

### DC bias zone
- low-noise multi-channel DC source or SMU
- use one logged channel per controllable MZM bias input or per representative subset

### RF measurement zone
- VNA for small-signal EO transfer-function extraction
- RF signal generator for simpler single-tone checks
- AWG only when moving beyond simple sinusoidal testing
- bias tees for combining RF and DC at the device electrodes
- RF amplifier only if needed to reach target drive swing
- 50-ohm terminations everywhere appropriate

### Output detection zone
- optical power meter
- OSA
- high-speed photodetector
- ESA and/or VNA receiver
- oscilloscope for time-domain checks

## Pre-power checklist

Before turning anything on, confirm:

- chip mount is mechanically stable
- fibers are clean
- RF probes/contacts are clean and correctly landed
- all RF cables are known-good and labeled
- photodetector maximum optical input is known
- DC source current-compliance limits are set conservatively
- RF amplifier, if used, is initially bypassed
- laser output power starts low
- TEC / temperature setpoint is chosen and logged

Do not begin by maximizing power everywhere. Begin in a safe low-power, low-drive state.

## Step 1: optical chain hookup

Connect in this order:

laser -> isolator -> polarization controller -> VOA -> chip input fiber

chip output fiber -> optical power meter

At this stage, do **not** connect the photodetector yet unless you are sure the output power is below detector limits.

Set initial conditions:
- laser wavelength = chosen nominal operating wavelength near the expected AWG operating region
- laser power = low starting value
- VOA = moderate attenuation
- polarization controller = arbitrary initial state
- chip temperature controller = on and stable

What to do:
1. turn on the laser at low power
2. verify output after isolator
3. verify output after VOA
4. align input coupling into the chip
5. align output collection from the chip
6. maximize stable throughput, not just peak instantaneous throughput

What to record:
- wavelength
- laser output power
- VOA setting
- estimated launched power at chip input
- measured through power at chip output
- temperature setpoint
- qualitative note on alignment stability

Healthy result:
- stable output over minutes, not just seconds
- no sudden drop from tiny table vibration
- throughput reproducible after small re-optimization

## Step 2: passive optical baseline measurement

Keep RF and active modulation off.

Use:
- tunable laser
- optical power meter
- OSA if needed

Procedure:
1. sweep wavelength over a small region around the intended operating point
2. observe output-port power response
3. identify whether the chosen wavelength sits in a sensible operating region
4. adjust polarization for maximum stable and repeatable throughput
5. repeat the short wavelength sweep after polarization optimization

What to record:
- wavelength sweep range
- output power versus wavelength
- best polarization setting
- passive insertion loss estimate
- visible output nonuniformity between channels/ports if measurable

Why this matters:
- this gives the passive baseline that later active measurements must be normalized against

Healthy result:
- repeatable passive trace
- identifiable operating wavelength region
- no obvious instability that would contaminate active tests

## Step 3: DC bias hookup

Connect each target modulator electrode path as:

DC source -> bias tee DC port

Do not connect the RF port yet if you are doing static bias characterization first.

Bias-tee combined port -> device RF/electrode input

If the device uses differential or dual-drive access, document clearly:
- which line is arm 1 electrode A
- which line is arm 1 electrode B
- ground/reference arrangement
- whether you are using single-ended, push-pull, or differential drive

Set initial DC conditions:
- 0 V start or other conservative known-safe start point
- current compliance set low enough to protect device
- ramp voltages slowly rather than stepping aggressively

What to record:
- channel-to-electrode map
- polarity convention
- compliance settings
- initial voltages

Healthy result:
- no unexpected current draw
- no sudden optical collapse from wiring mistakes
- output changes smoothly with bias changes

## Step 4: single-arm static bias sweep

Objective:
extract the voltage-to-transmission curve for one representative arm or test structure.

Use:
- DC source / SMU
- optical power meter
- optionally OSA

Procedure:
1. isolate one arm or one representative controllable path as much as the hardware allows
2. sweep bias slowly across the intended range
3. monitor optical output power continuously
4. repeat the sweep in reverse direction to detect hysteresis
5. identify:
   - maximum-transmission bias
   - minimum-transmission bias
   - quadrature bias
6. hold at quadrature and monitor drift for a short time

What to record:
- bias voltage sweep range
- step size
- optical output power at each step
- max/min/quadrature bias values
- extinction ratio estimate
- drift at fixed bias over time

What this gives mathematically:
- first estimate of how control voltage maps onto the magnitude part of $c_n$

Healthy result:
- smooth transfer curve
- identifiable extrema and quadrature point
- limited short-term drift

Bad signs:
- strong drift at constant voltage
- poor extinction
- large hysteresis
- discontinuous behavior suggesting contact issues or thermal instability

## Step 5: repeat static bias sweep across several arms

Do **not** assume one arm represents all 127 arms.

Procedure:
1. repeat Step 4 for a representative subset of arms
2. use the same sweep range and step size where possible
3. compare extracted quadrature bias, extinction ratio, and transmission range across arms

What to record:
- arm index
- quadrature bias per arm
- extinction ratio per arm
- insertion loss trend per arm
- any arm that behaves abnormally

Healthy result:
- variations exist but remain calibratable
- no large fraction of unusable arms

Why this matters:
- this determines whether a global coefficient-control law is realistic or whether per-arm calibration is mandatory

## Step 6: RF hookup for small-signal EO measurement

Now connect the RF side:

VNA port 1 or RF signal generator -> RF cable -> bias tee RF port -> device electrode input

chip optical output -> high-speed photodetector ->
- VNA receiver port for magnitude/phase EO sweep, or
- ESA for magnitude-only RF sweep

Important:
- confirm photodetector bandwidth exceeds target modulation band
- confirm detector is not saturated optically
- confirm RF amplifier is off/bypassed unless truly needed
- keep RF power low initially

If using a dual-drive MZM, explicitly decide whether the test is:
- single-arm single-electrode small-signal test
- push-pull test
- differential phase test

Document that choice because it changes the physical meaning of the response.

## Step 7: VNA-based EO transfer-function measurement

Preferred method for a clean first dynamic measurement.

Procedure:
1. bias the chosen arm at quadrature
2. set low RF power from the VNA source
3. connect photodetector output to the VNA receiver path
4. calibrate the RF path as far toward the device as practical
5. run a frequency sweep over the intended measurement band
6. repeat at a few bias points around quadrature
7. if needed, repeat at a few RF drive levels to detect nonlinearity onset

What to record:
- RF sweep range
- IF bandwidth / averaging settings
- source power
- bias voltage during sweep
- measured EO magnitude response
- measured EO phase response if available
- cable/probe calibration assumptions

Healthy result:
- smooth EO response with interpretable roll-off
- measurable bias dependence near quadrature
- no obvious compression at low-power test level

What this gives mathematically:
- frequency dependence of the realizable weight response, not just the DC transfer curve
- practical information about how $c_n(\Omega)$ departs from an ideal constant coefficient

## Step 8: simple ESA-based check if VNA phase extraction is not ready

If the VNA setup is difficult initially, do a simpler version.

Procedure:
1. set one RF tone from the signal generator
2. bias one arm near quadrature
3. detect the output on the photodetector
4. view the RF tone on the ESA
5. sweep frequency manually or semi-automatically
6. repeat for a few bias points

What to record:
- RF frequency
- RF input power
- bias voltage
- detected RF output power

This is weaker than a full VNA measurement but still useful for first-pass bandwidth and bias-dependence checks.

## Step 9: reference normalization

Before comparing measured filter responses to theory, obtain a reference.

Possible references:
- detector and RF chain baseline without the device contribution changing
- a known pass-through optical path
- a fixed-bias reference arm

Procedure:
1. measure the RF chain baseline
2. store it with the same sweep settings as the device measurement
3. normalize later device sweeps against that baseline

Why:
- otherwise source roll-off, cable loss, amplifier tilt, and detector response can be mistaken for filter behavior

## Step 10: coefficient calibration experiment

This is the key bridge from instrument controls to the filter model.

For each measured arm, estimate:

$$(V_{bias},V_{RF},\phi_{RF}) \rightarrow c_n^{meas}$$

Practical procedure:
1. fix wavelength and temperature
2. choose one arm
3. sweep bias around quadrature
4. for each bias, measure optical transmission and detected RF response
5. if phase-sensitive data is available, extract relative phase too
6. fit a local map from control values to effective weight
7. repeat for more arms

What to log in the data table:
- arm ID
- wavelength
- temperature
- bias voltage
- RF frequency
- RF power
- detected optical power
- detected RF amplitude
- relative phase if available
- comments on instability

Healthy result:
- a lookup table or fitted model that maps physical controls to achievable coefficients

## Step 11: few-arm interference test

Do not jump from one-arm tests directly to full 127-arm programming.

Procedure:
1. choose a small subset of arms
2. bias them to known transmission states
3. apply controlled relative phase or relative amplitude states if accessible
4. observe recombined optical output and detected RF response
5. compare with simple expected constructive/destructive patterns

What to record:
- active arm subset
- bias settings per arm
- RF settings per arm if driven
- observed optical output changes
- observed RF output changes

Why this matters:
- it checks whether the coherent recombination logic actually behaves as the model assumes before full-scale programming

## Step 12: reduced-complexity filter demonstration

Use a deliberately simple target first.

Good first targets:
- equal weights
- two-level amplitude taper
- alternating phase sign
- sparse tap pattern

Procedure:
1. choose target coefficients simple enough to understand analytically
2. convert target coefficients into nearest achievable calibrated settings
3. program those settings
4. measure:
   - optical output distribution
   - detected RF transfer function
5. compare measured response to predicted response using calibrated rather than ideal coefficients

What to record:
- target coefficient vector
- programmed voltage settings
- calibrated predicted coefficient vector
- measured response
- deviation from target

Healthy result:
- the calibrated prediction should match the measured response better than the ideal unconstrained prediction

That is a strong sign the calibration model is meaningful.

## Step 13: drift and repeatability check

After a successful reduced-complexity run, test whether the setup is stable enough to trust.

Procedure:
1. leave a known bias/programmed state running
2. monitor output power and/or RF response over time
3. re-run the same programmed state after re-biasing or after a short pause
4. compare results

What to record:
- elapsed time
- temperature
- output drift
- whether reloading the same settings reproduces the same response

Why this matters:
- if drift is large, the practical system may require active bias control or frequent recalibration

## What to save after each session

At minimum save:
- instrument settings
- cable/probe configuration notes
- wavelength and temperature
- polarization setting or procedure note
- arm/electrode channel map
- raw optical power traces
- raw VNA/ESA traces
- extracted quadrature biases
- extracted extinction ratios
- coefficient calibration table
- notes about instability or bad contacts

Without this, later comparison across sessions becomes almost useless.

## Minimal data schema for each run

For each run, store rows with fields like:
- run_id
- date_time
- arm_id or active_arm_set
- wavelength_nm
- chip_temperature_C
- bias_V
- RF_frequency_Hz
- RF_power_dBm
- optical_output_power_dBm
- detected_RF_power_dBm
- EO_phase_deg if available
- polarization_note
- operator_note

## Quick interpretation guide

### If optical power changes with bias but RF response is weak
Likely issues:
- detector bandwidth too low
- RF drive too small
- bad RF probe/contact
- wrong bias point for efficient modulation

### If RF response appears but is unstable
Likely issues:
- bias drift
- thermal drift
- coupling drift
- poor probe contact stability

### If different arms require very different biases
Interpretation:
- per-arm calibration is not optional
- global ideal coefficient programming will be misleading

### If measured filter response misses the target badly even after calibration
Likely issues:
- incomplete phase control
- incorrect arm-delay assumption
- passive AWG nonuniformity not normalized out
- bandwidth roll-off not included in the coefficient model
- amplitude-phase coupling ignored

## Suggested first-day measurement plan

If time is limited, do only this:

1. align optical path and stabilize temperature
2. take passive wavelength sweep
3. static bias sweep on one arm
4. static bias sweep on two or three more arms
5. VNA or ESA dynamic sweep on one arm at quadrature
6. hold quadrature and observe drift

If those six tasks are not clean, do not proceed to full filter programming yet.

## Stop conditions

Pause and fix the setup before continuing if any of these happen:
- coupling is not stable for a few minutes
- DC bias causes unexpected current draw
- detector is saturating
- RF traces change dramatically when cables are touched
- quadrature point cannot be found reproducibly
- measured response depends more on alignment drift than on commanded settings

## Links

- [[Experimental Plan and Lab Setup for AWG-MZM Filter]]
- [[Thesis Context Recommendation for Experimental Plan]]
- [[Networking Node]]
- [[Codes From Waga Interconnect.md]]
- [[Correlator and Optical DAC Idea Node]]
- [[Xiaofeng_Zhu_PhD_Dissertation_2024 OPT_250106_135318.pdf]]
- [[PhD_Thesis_Final.pdf]]
- [[AWG_MZM_JM (1).pdf]]
- [[SPCC-AWOGBAMI.pdf]]

## Short bottom line

This bench procedure is designed to prevent a common failure mode: trying to demonstrate the full filter before the lab has separately validated passive transmission, single-arm bias behavior, dynamic EO response, and calibration stability.

The physical setup should therefore be treated as a staged measurement system, not just a collection of instruments connected to a chip.