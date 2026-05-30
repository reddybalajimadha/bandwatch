# BandWatch

> *A software-defined radio observatory for medical and IoT wireless coexistence pre-screening,
> adapted from ANSI C63.27 Tier-3 methodology.*

## Why this exists

ANSI C63.27 is the American National Standard for evaluation of wireless coexistence, recognized
by the FDA as a consensus standard for medical-device wireless evaluation. Compliance testing
under C63.27 typically requires anechoic chambers, vector signal generators, and tens of
thousands of dollars of test equipment.

This project asks: *what does a hobbyist-grade, software-defined Tier-3 pre-screening look like
with under $50 of hardware?*

The honest answer: it is **not** a substitute for formal coexistence testing. It is a
*pre-screening exercise* that can flag obvious coexistence risks before formal testing, and a
learning exercise in the methodology a real medical-device measurement engineer would follow.

## What this is

- **Hardware:** RTL-SDR Blog V4 dongle (~$35), homemade dipole antennas for 433 MHz and 2.4 GHz
- **Software:** Python + GNU Radio + `rtl_433` for spectrum capture, occupancy analysis, and
  device identification
- **Methodology:** Adapted from ANSI C63.27 Tier-3 (least rigorous tier, suitable for devices
  where coexistence failure would not cause serious harm)
- **Output:** 24-hour spectrum occupancy heatmaps, BLE link-budget characterization,
  device-classification census, structured pre-screening reports

## Status

🟡 **In progress** — methodology phase, started May 2026

| Milestone | Status | Target |
|---|---|---|
| Hardware acquisition (RTL-SDR + antennas) | ⚪ Not started | Jun 2026 |
| Methodology document (Tier-3 adaptation) | 🟡 In progress | Jun 2026 |
| Python capture pipeline | ⚪ Not started | Jul 2026 |
| Spectrum occupancy heatmap generator | ⚪ Not started | Jul 2026 |
| Device-classification census (rtl_433 wrapper) | ⚪ Not started | Aug 2026 |
| BLE link-budget characterization (for DipScope) | ⚪ Not started | Aug–Sep 2026 |
| Final coexistence pre-screening report | ⚪ Not started | Sep 2026 |

## Documents

- [01 — Methodology: adapting ANSI C63.27 Tier-3 to a hobbyist test bench](docs/01-methodology.md)
- [02 — Test setup: hardware, antennas, calibration approach](docs/02-test-setup.md)
- [03 — Coexistence framework: what we measure and why](docs/03-coexistence-framework.md)
- [04 — Limitations: honest accounting of what this method cannot do](docs/04-limitations.md)

## Honest scope

This project is a *learning exercise* in coexistence-testing methodology, not a formal compliance
tool. The RTL-SDR Blog V4 has approximately 60 dB of usable dynamic range, no calibrated absolute
power measurement, no phase-coherent multi-channel capture, and no certified traceability to NIST
standards. A real coexistence test bench would use Keysight, Rohde & Schwarz, or Anritsu
instrumentation with calibrated traceability.

What this *can* do, defensibly:

- Identify which ISM band channels are heavily occupied vs. quiet in a representative environment
- Detect and classify BLE, Wi-Fi, and 433/915 MHz ISM transmissions
- Estimate relative link quality of a device-under-test vs. ambient interference
- Document the methodology rigorously enough to be a starting point for formal testing

What it explicitly *cannot* do:

- Produce results admissible for any regulatory submission
- Replace anechoic-chamber testing
- Provide calibrated absolute power measurements

This transparency is part of the exercise. The full accounting is in
[04 — Limitations](docs/04-limitations.md).

## Companion project

**[DipScope](https://github.com/reddybalajimadha/dipscope)** — the wireless point-of-care
urinalysis reader whose 2.4 GHz BLE behavior is being pre-screened with this observatory.

## Author

Reddy Balaji Madha · [LinkedIn](https://www.linkedin.com/in/reddy-balaji-madha/) ·
[Scopus](https://www.scopus.com/authid/detail.uri?authorId=57208403897)

## License

MIT
