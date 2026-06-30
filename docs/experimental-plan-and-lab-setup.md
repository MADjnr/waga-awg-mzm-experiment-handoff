---
tags:
  - WagaFilterDynamicRangeMatchMZM
  - ExperimentalPlan
  - LabSetup
  - MicrowavePhotonics
  - FIR
  - MZM
subject:
Mood:
creation-date: 26-06-2026
Note Model:
aliases:
Prompt:
---
## Purpose

This note translates the mathematical model already used in [[Networking Node]] into a physical lab experiment for the AWG + per-arm MZM architecture represented in [[Codes From Waga Interconnect.md]]. The goal is to make clear:

- what each block in the model corresponds to in the lab
- what equipment is needed
- how the equipment should be connected
- what should be calibrated first
- what should actually be measured to extract useful results

The main question is not just whether the chip produces an output. The real question is whether the chip can physically realize the intended coefficient set with enough repeatability, dynamic range, and phase control to behave like a useful [[FIR]] / matched-filter / microwave-photonic filter engine.

## Mathematical object we are trying to realize physically

The architecture is already being interpreted locally as a weighted-delay system:

$$y(t)=\sum_n c_n x(t-\tau_n)$$

and in microwave-photonic language as:

$$H(\Omega)=\sum_n c_n e^{-i\Omega\tau_n}$$

where physically:

- $x(t)$ = optical/RF-modulated input launched into the chip
- $\tau_n$ = delay associated with arm $n$ from the AWG/path-length ladder
- $c_n$ = complex weight realized by the arm MZM bias + RF drive + nonideal loss/phase behavior
- coherent recombination at the output star coupler performs the weighted sum

So the experiment must identify, arm by arm and then collectively:

1. what delay each arm contributes
2. what complex weight each MZM can actually realize
3. how stable those weights are over time
4. how the recombined output compares to the target filter response

## Physical interpretation of the existing Interconnect model

From [[Codes From Waga Interconnect.md]], the present simulation scaffold already assumes:

- one CW laser input
- input star coupler
- 127 arms
- one dual-drive [[Mach-Zehnder]] modulator per arm
- internal biasing in the model
- nominal `pi dc voltage = 4`
- nominal `extinction ratio = 30`
- nominal `insertion loss = 6`
- progressive arm-length increase
- output observation using optical spectrum analyzers and power meters

That means the lab experiment should be organized around the same block decomposition:

1. optical source block
2. chip coupling block
3. electrical control block for MZM bias and RF drive
4. output measurement block
5. control-and-extraction software block

## Equipment to use

### 1. Optical source and conditioning

Use:
- narrow-linewidth tunable CW laser
- optical isolator
- polarization controller
- variable optical attenuator
- optical power meter
- fiber array or lensed-fiber coupling setup for chip I/O
- microscope / camera / alignment stage for coupling

Why:
- the laser provides the coherent optical carrier
- the polarization controller is needed because MZM/AWG response is polarization sensitive in practice
- the VOA prevents detector saturation and allows controlled launched power
- the power meter is needed during alignment and insertion-loss calibration

What this block controls/measures:
- launched wavelength
- launched optical power
- launched polarization state
- chip insertion loss during alignment

### 2. Electrical bias and modulation equipment

Use:
- low-noise multi-channel DC source or SMU for MZM bias control
- RF signal generator for single-tone tests
- vector network analyzer for electro-optic frequency-response measurement
- arbitrary waveform generator if non-sinusoidal drive or multi-tone coefficient programming is needed
- RF amplifiers if required to reach useful drive swing
- bias tees if RF drive and DC bias must be combined onto each modulator electrode
- RF probes or packaged RF connectors depending on the chip interface
- matched 50-ohm terminations / probe station microwave environment

Why:
- the DC source sets the operating point of each MZM
- the RF generator or AWG provides modulation to probe how each arm behaves dynamically
- the VNA is the cleanest instrument for extracting small-signal electro-optic transfer functions versus frequency
- bias tees are the physical bridge between static coefficient setting and dynamic RF probing

What this block controls/measures:
- bias voltage per arm
- RF amplitude per arm
- RF phase per arm
- small-signal S21-like electro-optic response
- practical voltage-to-weight mapping for each MZM

### 3. Optical output measurement equipment

Use:
- high-speed photodetector
- optical spectrum analyzer
- electrical spectrum analyzer
- oscilloscope
- optical power meter
- optionally coherent receiver / optical hybrid if direct recovery of optical field phase is needed

Why:
- the OSA checks whether optical carriers/sidebands/output channels are where they should be
- the photodetector converts optical recombined output into an RF/electrical signal for microwave-photonic filter measurement
- the ESA measures RF output power versus frequency after photodetection
- the oscilloscope is useful for time-domain verification, transient checks, bias drift observation, and simple modulation-depth checks

What this block measures:
- output optical power by channel
- optical sideband content
- detected RF transfer magnitude
- optionally time-domain impulse-like or pulse-response behavior

### 4. Mechanical and thermal stability equipment

Use:
- temperature-controlled stage or TEC controller
- probe station or stable packaged mount
- vibration-stable fiber positioners

Why:
- the filter depends on stable interference
- MZM bias points drift thermally
- coupling drift can be mistaken for coefficient drift if the mount is unstable

What this block controls:
- chip temperature
- repeatability of coupling
- long-term stability during sweeps

### 5. Data extraction and control

Use:
- PC with instrument control software
- Python/MATLAB/LabVIEW style control scripts
- automated logging of voltage, wavelength, RF frequency, optical power, and detected RF power

Why:
- this experiment becomes too ambiguous if settings are not logged alongside measurement outputs
- later coefficient fitting requires synchronized instrument metadata

What this block extracts:
- bias-to-transmission curves
- bias-to-phase or effective complex-weight maps
- measured transfer function versus target transfer function
- repeatability and drift data

## Minimum hookup for a first serious experiment

A practical first setup is:

laser -> isolator -> polarization controller -> VOA -> chip input

chip RF/DC electrodes -> bias tees -> DC supplies + RF/VNA source

chip optical output -> splitter
- path A -> optical power meter / OSA
- path B -> high-speed photodetector -> VNA or ESA / oscilloscope

This gives two simultaneous views:
- optical-domain behavior
- detected RF-domain behavior

That matters because a microwave-photonic filter can look reasonable in one domain while still hiding bad biasing, weak extinction, phase errors, or sideband asymmetry in the other.

## Recommended experiment sequence

## Phase 1: passive/coupling baseline

Before driving any MZM, measure:
- fiber-to-chip coupling loss
- total insertion loss through representative paths
- wavelength dependence of passive transmission
- polarization sensitivity
- output channel baseline uniformity

Equipment used:
- tunable laser
- VOA
- polarization controller
- OSA
- optical power meter

Why this matters:
- if passive loss or AWG channel nonuniformity is not known first, later weight-extraction results will mix passive errors with modulator behavior

Output of Phase 1:
- passive baseline transmission matrix or at least per-output reference levels
- chosen operating wavelength region
- chosen polarization state for the rest of the measurements

## Phase 2: single-arm MZM static characterization

Turn on one arm at a time as much as the hardware allows, or isolate a representative arm/device structure if separate test structures exist.

Measure versus DC bias:
- output optical power
- extinction ratio
- bias point for max, min, and quadrature transmission
- hysteresis or drift over time

Equipment used:
- DC source / SMU
- optical power meter
- OSA
- oscilloscope for slow drift monitoring if useful

What is being extracted physically:
- the mapping from voltage to transmission
- the practical linear region around quadrature
- the reachable attenuation range
- evidence of asymmetry / imperfect extinction

This is the experiment that begins to answer the dynamic-range question from [[Networking Node]].

## Phase 3: single-arm dynamic electro-optic characterization

At the chosen bias points, measure the frequency response of a representative MZM arm.

Use:
- VNA or RF signal generator sweep
- high-speed photodetector
- VNA receiver or ESA

Measure:
- EO response magnitude versus frequency
- if possible EO phase versus frequency
- response at different bias points
- response at different RF drive amplitudes

Physical meaning:
- this is the experimental counterpart of the Zhu-thesis logic in [[Thesis Context Recommendation for Experimental Plan]]
- it tells you whether the modulator remains usable as a weighting element over the target frequency range

What to extract:
- effective modulation bandwidth
- roll-off
- bias dependence of response
- evidence of amplitude-phase coupling
- whether nominal $V_\pi$ and small-signal response are consistent with the compact model

## Phase 4: arm-to-arm variability characterization

Because the real filter uses many arms, repeat the static and limited dynamic measurements across multiple arms, not just one.

Measure:
- bias voltage for quadrature per arm
- extinction ratio per arm
- insertion loss per arm
- small-signal response variation per arm

Why:
- the key implementation problem is not only single-device behavior
- it is the distribution of reachable $c_n$ across the whole arm set

What to extract:
- mean and spread of arm parameters
- whether one global control law is plausible or each arm needs calibration
- whether coefficient synthesis must include per-arm correction

## Phase 5: coefficient-to-weight calibration

This is the most important bridge from math to hardware.

For each arm, build a calibration map:

$$(V_{bias},V_{RF},\phi_{RF}) \rightarrow c_n^{meas}$$

where $c_n^{meas}$ is the measured effective complex contribution of that arm.

In practice, this may need to be approximated in stages:
- voltage -> optical intensity transmission
- voltage -> detected RF amplitude
- bias setting -> phase-sensitive operating region
- normalized arm response -> effective weight estimate

If full complex field recovery is not available, start with:
- magnitude calibration first
- then relative phase calibration using interference against a reference arm or reference path

Equipment used:
- DC sources
- RF source/AWG
- photodetector
- VNA/ESA
- optional coherent measurement hardware if available

Output of Phase 5:
- lookup table or fit model from control voltages to achievable weights
- feasible coefficient region rather than ideal unconstrained coefficients

## Phase 6: full filter transfer-function measurement

After calibration, program a small set of known coefficient patterns:
- flat weights
- simple taper
- alternating phase sign
- one-hot or sparse arm patterns
- target microwave-photonic filter shape

Then measure the full response:
- optical output distribution with OSA
- detected RF transfer function with photodetector + VNA/ESA

This is where the system-level result is extracted:

$$H_{meas}(\Omega) \quad \text{vs} \quad H_{target}(\Omega)$$

What to compare:
- passband shape
- notch depth
- sidelobe level
- center frequency shift
- free spectral range / periodicity where relevant
- phase consistency if measurable

## What to measure, explicitly

For the note to stay practical, the primary observables should be:

### Per arm
- optical transmission versus bias
- extinction ratio
- insertion loss
- quadrature bias voltage
- drift of quadrature bias over time
- EO response versus frequency

### Whole chip / recombined output
- total output optical power by output port
- output spectrum / sideband structure
- detected RF transfer magnitude versus frequency
- response change when programmed weights are changed
- repeatability after re-biasing

### Calibration and stability
- launched power stability
- polarization sensitivity
- temperature sensitivity
- bias drift rate
- arm-to-arm variability

## How the equipment maps onto the mathematics

### Laser
Implements the coherent carrier required for interference. Without a stable coherent source, the weighted-sum model does not hold cleanly.

### Polarization controller
Makes sure the optical state entering the chip matches the mode/polarization in which the intended MZM and AWG transfer functions apply.

### DC bias source
Controls the operating point of each MZM, which determines where the arm sits on its transfer curve and therefore what weight region is accessible.

### RF generator / AWG / VNA source
Applies the modulation used either to probe the arm or to implement dynamic microwave-photonic behavior.

### Bias tee
Physically combines the DC operating point and RF modulation onto the same electrode path.

### Photodetector
Converts the recombined optical field into an electrical signal so the microwave-photonic transfer function can be measured.

### OSA
Checks whether the optical-domain behavior is consistent with the intended carrier/sideband/channel picture.

### ESA / VNA
Extracts the actual filter response in the electrical domain after photodetection.

## Calibration steps that should not be skipped

### 1. Wavelength calibration
Choose and document the exact operating wavelength. Recheck whether the AWG output pattern shifts noticeably with wavelength before starting filter measurements.

### 2. Polarization optimization
Optimize polarization for maximum stable throughput and record the chosen state or controller setting. Otherwise later sweeps become irreproducible.

### 3. Power calibration
Measure launched power, reflected/through power where possible, detector responsivity assumptions, and photodetector saturation limits.

### 4. RF path calibration
Calibrate cable losses, probe losses, amplifier gain, and VNA reference planes as far toward the device as practical.

### 5. Bias calibration
For each arm or representative subset, locate:
- minimum transmission bias
- maximum transmission bias
- quadrature bias

Record these values explicitly rather than assuming the same bias works everywhere.

### 6. Drift check
Hold an arm at quadrature and monitor output over time. If it drifts significantly, the final experiment may need active bias control rather than static biasing.

### 7. Reference normalization
When measuring the full filter, normalize the system response against a reference path or reference instrument baseline so the extracted filter shape is not dominated by source/detector roll-off.

## What success would look like experimentally

A successful experiment should produce more than a pretty spectrum. It should yield:

1. a measured map from control settings to achievable per-arm weights
2. a measured arm-delay / output-response interpretation consistent with the AWG structure
3. a measured microwave-photonic transfer function close to the intended filter shape
4. quantified deviations explained by:
   - limited extinction ratio
   - insertion loss
   - bias drift
   - finite bandwidth
   - arm nonuniformity
   - imperfect phase control

## Immediate practical recommendation

The first lab implementation should **not** begin with all 127 arms fully programmed. It should proceed in this order:

1. passive optical baseline
2. one-arm static MZM calibration
3. one-arm dynamic EO measurement
4. few-arm interference test
5. reduced-complexity programmed filter
6. only then larger-scale coefficient programming

That order is important because it separates:
- passive AWG effects
- single-MZM physics
- multi-arm interference behavior
- full system programmability

## Links

- [[Networking Node]]
- [[Codes From Waga Interconnect.md]]
- [[Correlator and Optical DAC Idea Node]]
- [[Thesis Context Recommendation for Experimental Plan]]
- [[Xiaofeng_Zhu_PhD_Dissertation_2024 OPT_250106_135318.pdf]]
- [[PhD_Thesis_Final.pdf]]
- [[Thesis Photonics_for_Microwave_Radiom.pdf]]
- [[AWG_MZM_JM (1).pdf]]
- [[SPCC-AWOGBAMI.pdf]]
- [[edX-MZI.pdf]]
- [[Lecture3_optical_modulators_241216_232130.pdf]]
- [[Lecture4_optical-modulators_II_241216_232020.pdf]]
- [[Chaudhuri R Simulation Techniques in Microwave Ph_251106_213846 (1).pdf]]

## Short bottom line

The physical lab setup should be built to answer one central question:

> given the AWG-imposed delays and real MZM nonidealities, what complex coefficient set is actually reachable and how closely does the measured recombined response match the target filter response?

That is the real experimental translation of the mathematics already sitting behind Waga’s architecture.
