# Conceptual Analysis: What the AWG + MZM Experiment Must Prove

## Core question

The key question is not only whether the chip produces an output. The real question is whether the AWG + per-arm MZM architecture can physically realize the intended complex coefficient set with enough repeatability, dynamic range, and phase control to behave like a useful:

- FIR filter
- matched filter
- microwave-photonic filter engine

## Mathematical object being realized

The intended architecture behaves like a weighted-delay system:

- `y(t) = sum_n c_n x(t - tau_n)`
- `H(Omega) = sum_n c_n exp(-i Omega tau_n)`

where:

- `tau_n` is the delay of arm `n`
- `c_n` is the complex weight assigned to arm `n`
- the output star coupler performs the coherent weighted sum

## Physical interpretation of the present scaffold

The current Interconnect scaffold assumes:

- one CW laser input
- one input star coupler
- 127 arms
- one dual-drive Mach-Zehnder modulator per arm
- progressive arm-length increase
- one output star coupler
- output monitoring with optical analyzers and power meters

So the experiment needs to determine:

1. what delay each arm contributes
2. what complex weight each arm can actually realize
3. how stable those weights remain over time
4. how closely the measured response matches the target filter response

## Why the dynamic-range issue is central

The desired filter coefficients do not live only in MATLAB or system equations. They must be implemented by real modulators.

That means each target coefficient must be mapped into a physically reachable optical transfer value. In practice that mapping is constrained by:

- extinction ratio
- insertion loss
- bias point
- Vpi / drive swing
- arm imbalance
- amplitude-phase coupling
- limited linear region
- arm-to-arm nonuniformity

So the real bottleneck is:

> What subset of desired complex coefficient vectors is physically reachable with the available MZM technology and biasing scheme?

## Collaboration value of the experiment

This experiment is valuable because it sits exactly at the interface between:

- target filter mathematics
- physically realizable photonic hardware

The most useful outputs are therefore not just example traces, but:

- voltage-to-weight mapping
- bias-to-transmission curves
- practical attenuation range per arm
- phase purity versus bias and RF drive
- repeatability and drift behavior
- measured transfer function versus target transfer function

## Practical success criterion

A successful experiment should leave us able to answer:

- which coefficient families are actually reachable
- what errors dominate the mapping from target weights to realized weights
- whether the platform is better suited to amplitude-only, phase-only, or coupled complex weighting
- what calibration strategy is required to make the architecture useful in practice
