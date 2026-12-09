<div align="center">

<img src="https://deepbluedynamics.com/og-preview.png" width="700" alt="Deep Blue Dynamics" />

<br/>
<br/>

**Assured PNT (APNT / ASPNT) & hull-resident maritime autonomy in deterministic Rust.**

[![SEXTANT](https://img.shields.io/badge/SEXTANT_APNT-0055CC?style=flat-square&logo=googlechrome&logoColor=white)](https://deepbluedynamics.com/sextant)
[![Meridian](https://img.shields.io/badge/Meridian_OS-0055CC?style=flat-square&logo=compass&logoColor=white)](https://deepbluedynamics.com)
[![Toolchain](https://img.shields.io/badge/Engineering_Toolchain-0055CC?style=flat-square&logo=rust&logoColor=white)](https://deepbluedynamics.com/fleet)
[![Signal Log](https://img.shields.io/badge/Signal_Log-0055CC?style=flat-square&logo=rss&logoColor=white)](https://deepbluedynamics.com/blog)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/DeepBlueDynamics)

</div>

---

DeepBlue Dynamics builds deterministic, hull-resident maritime Rust systems for **Assured Positioning, Navigation, and Timing (APNT / ASPNT)**, passive RF spectrum awareness, and autonomous marine navigation — engineered to operate continuously when GNSS and satcom are jammed, spoofed, or dark.

* **[SEXTANT (Commercial & Naval APNT)](https://deepbluedynamics.com/sextant)** &nbsp;·&nbsp; **[Meridian (Autonomous Marine OS)](https://deepbluedynamics.com)** &nbsp;·&nbsp; **[Engineering Toolchain](https://deepbluedynamics.com/fleet)** &nbsp;·&nbsp; **[Signal Log](https://deepbluedynamics.com/blog)**

## Maritime & Assured PNT Platforms

### [SEXTANT](https://deepbluedynamics.com/sextant) — Commercial & Naval Assured PNT (APNT / ASPNT)

Hull-resident, no-GC Rust sensor-fusion and bridge integrity stack for commercial shipping corridors, offshore energy, coast guard, naval patrol craft, and USVs.

SEXTANT cross-validates NMEA 0183 / NMEA 2000 / Signal K buses, gyro/INS dead-reckoning, Doppler/STW logs, radar/bathymetric fixes, precision OCXO holdover timing, passive RF/VHF spectrum monitoring ([`hertz`](https://github.com/DeepBlueDynamics/hertz)), and tamper-evident flight-recorder shards ([`lume`](https://github.com/DeepBlueDynamics/lume)) — 100% air-gapped and EMCON-ready with zero cloud or satnav dependency.

### [Meridian](https://deepbluedynamics.com) — Autonomous Marine OS & 6-DOF Signal K Proving Ground

Local-first marine navigation, polar modeling, ensemble weather routing, and live 6-DOF vessel digital twin running directly on vessel edge hardware.

## Open-Source APNT & Maritime Rust Primitives

Published on GitHub and distributed as prebuilt packages on npm:

### [`lume`](https://github.com/DeepBlueDynamics/lume) — Columnar Time-Series Flight Recorder (`Lume TI`) & Hybrid Retrieval Engine

Minimal-dependency Rust engine combining Apache DataFusion SQL over columnar time-series telemetry, roaring bitmaps, BLAKE3-verified local shards, BM25 + vector search, and an entity graph. Powers SEXTANT's bridge flight recorder and Meridian's on-vessel telemetry and manual store.

Prebuilt CLI & MCP binary on npm:

```sh
npm install -g @deepbluedynamics/lume
```

*(Signal K vessel recorder plugin also available on npm as [`signalk-lume-ti`](https://www.npmjs.com/package/signalk-lume-ti).)*

### [`hertz`](https://github.com/DeepBlueDynamics/hertz) — Multi-Dongle RTL-SDR & Marine VHF Spectrum Receiver Daemon

Scanning RTL-SDR receiver (`hertzd` daemon + `hertz` console) engineered for passive marine VHF and RF environment monitoring, demodulation, squelch, and 100% on-device signal & voice transcription with zero external API calls. Powers SEXTANT's passive RF & VHF Spectrum Guard.

Prebuilt binaries on npm:

```sh
npm install -g @deepbluedynamics/hertz
```

## Open-Source Internal Engineering & Verification Toolchain

Internal multi-agent development, simulation, and hardware-in-the-loop verification toolchain used to build, test, and verify SEXTANT and Meridian:

### [`hyperia`](https://github.com/DeepBlueDynamics/hyperia)

Cross-platform dual-operator & multi-agent terminal surface with structured inter-pane auditability and VHF radio bridge integration.

```sh
# macOS / Linux
curl -fsSL https://deepbluedynamics.com/hyperia/install.sh | sh

# Windows
irm https://deepbluedynamics.com/hyperia/install.ps1 | iex
```

### [`nemesis8`](https://github.com/DeepBlueDynamics/nemesis8)

Containerized multi-harness agent runtime and isolated verification environment backed by Lume TI telemetry.

```sh
# macOS / Linux
curl -fsSL https://deepbluedynamics.com/nemesis8/install.sh | sh

# Windows
irm https://deepbluedynamics.com/nemesis8/install.ps1 | iex
```

---

<div align="center">

`kord@deepbluedynamics.com` &nbsp;·&nbsp; Singapore / U.S. &nbsp;·&nbsp; [About & Corporate Structure](https://deepbluedynamics.com/about)

</div>
