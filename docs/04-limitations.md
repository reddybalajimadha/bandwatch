# 04 — Limitations

This is the most important document in the repository. A coexistence pre-screening is only honest
if it is explicit about what it cannot measure. Everything below is a constraint of the
$50-bench approach; none of it is hidden, and none of it is worked around with hand-waving.

## What the hardware fundamentally cannot do

### No calibrated absolute power

The RTL-SDR Blog V4 reports power in arbitrary, uncalibrated units. There is no factory
calibration tying its reported level to an absolute dBm at the antenna connector, and no
documented gain-vs-frequency calibration table traceable to a standard. Every "power" number this
project produces is **relative** — useful for comparing channel A to channel B in the same
capture, useless as an absolute field-strength claim. A statement like "the interferer was
−62 dBm" is not defensible with this hardware; "the interferer was ~14 dB above the noise floor in
this capture" is.

### Limited dynamic range (~60 dB usable)

The receiver uses an 8-bit ADC. After accounting for the noise floor and the onset of
gain compression, the usable instantaneous dynamic range is roughly 60 dB — and considerably less
once the AGC or a strong nearby emitter is in play. A real spectrum analyzer or coexistence
receiver offers 90–120+ dB. The practical consequence: a strong Wi-Fi access point a few metres
away can desensitize the receiver and mask weaker signals that a proper instrument would resolve.
Weak-signal claims near a strong emitter are therefore unreliable here.

### No phase coherence, single channel

The dongle is a single-channel receiver. It cannot do phase-coherent multi-antenna capture, so
direction finding, beamforming, and any MIMO-aware coexistence analysis are out of scope.
Frequency hoppers (BLE, frequency-hopping ISM devices) can only be observed statistically across
many captures, not tracked coherently in real time across the full hop set.

### Tuner artifacts: DC spike and image rejection

The R820T2-class tuner front end injects a DC offset that appears as a spike at the centre of
every capture, and its image rejection is finite — strong signals can appear as lower-amplitude
"ghosts" at mirrored frequencies. Both are artifacts of the receiver, not the RF environment.
The pipeline must explicitly exclude the DC bin and be skeptical of suspiciously symmetric
features, or it will report interference that does not exist.

### Frequency accuracy and drift

The reference oscillator on inexpensive SDRs drifts with temperature, especially during the first
several minutes after power-on. The V4 is better than earlier units but is still not a
disciplined reference. Absolute frequency assignments can be off by a small but non-zero amount,
and that offset moves with temperature. Channel-edge claims at the kHz level are not trustworthy
without an external frequency reference.

### Bandwidth ceiling

The instantaneous sample bandwidth is capped (practically ~2.4–3.2 MS/s of reliable throughput).
The full 2.4 GHz ISM band, the 40 Wi-Fi-overlapping BLE channels, cannot be observed in one
instantaneous snapshot — it must be swept in segments. Anything that happens between segments, in
a band not currently tuned, is simply not seen. Occupancy statistics are sampled, not continuous.

## What the antenna situation cannot do

The homemade dipoles are **uncalibrated**. Their gain pattern, impedance match (VSWR), and
frequency response are not characterized against a reference antenna in an anechoic chamber. This
means:

- The antenna imposes its own unknown frequency-dependent response on every measurement, on top
  of the receiver's.
- There is no antenna-factor correction to convert received power to incident field strength.
- Multipath and the indoor environment dominate, and are not controlled or modelled.

In short, the antenna is part of the uncertainty, and its contribution is unquantified.

## What a real test bench would provide

For honest contrast, a formal coexistence measurement setup — the kind a medical-device test lab
operates — would include some or all of:

| Capability | This project | Formal bench (Keysight / R&S / Anritsu) |
|---|---|---|
| Absolute power, calibrated to standard | No | Yes, traceable to NIST |
| Dynamic range | ~60 dB | 90–120+ dB |
| Frequency reference | Free-running TCXO, drifts | Disciplined / OCXO / GPS reference |
| Antenna | Uncalibrated dipole | Calibrated antenna with antenna-factor table |
| Environment | Ambient indoor, uncontrolled | Anechoic / shielded chamber |
| Signal generation | None | Vector signal generator for controlled interferers |
| Multi-channel / phase coherent | No | Yes |
| Traceability | None | Documented calibration chain |

The cost gap between the two columns is roughly three orders of magnitude, and the capability gap
is exactly why formal coexistence testing exists.

## What this project legitimately claims

Given all of the above, BandWatch confines itself to claims the hardware can actually support:

- **Relative occupancy.** Which ISM channels are busy vs. quiet in *this* environment, over time.
- **Device classification.** Detection and identification of BLE / Wi-Fi / 433–915 MHz ISM
  emissions via `rtl_433` and spectral signatures.
- **Relative link quality.** A device-under-test's signal compared to the ambient floor in the
  same capture — not an absolute link budget.
- **Methodology.** A documented, repeatable Tier-3-style pre-screening procedure that could serve
  as the front end to, never the replacement for, a formal test.

## What this project explicitly does not claim

- No result here is admissible for any regulatory submission.
- Nothing here replaces anechoic-chamber or accredited-lab testing.
- No absolute power, field-strength, or calibrated-frequency value should be quoted from this
  work as if it were traceable.

Stating these limits plainly is the point of the exercise — knowing what you cannot measure is
the first skill of a measurement engineer.

---
*Last updated: 2026-05-29. This document is in active development.*
