# 02 — Test Setup

This document will detail the physical bench: the RTL-SDR Blog V4 receiver, the homemade 433 MHz
and 2.4 GHz dipole antennas and how they were built, the host software stack (GNU Radio,
`rtl_433`, the Python pipeline), gain and sample-rate settings, and the pragmatic
"calibration" steps available without lab equipment (noise-floor baselining, DC-spike exclusion,
known-beacon sanity checks). The uncalibrated nature of this setup is accounted for in
[04 — Limitations](04-limitations.md).

Status: planned. Last updated: 2026-05-29.

---
*Last updated: 2026-05-29. This document is in active development.*
