<p align="center">
  <img src="https://raw.githubusercontent.com/GGadash/HBKG/main/assets/images/hbkg_logo.png" alt="HBKG Studio Logo" width="420" />
</p>

# HBKG Sound Level Meter Studio — Official Wiki

Welcome to the official documentation hub for **HBKG Studio (v2.0.0)** — a cross-platform Windows desktop and Android remote studio engineered for the open **Web-XI** interface of **HBK 2255** and **B&K 2245** Class-1 Sound Level Meters.

> ⚠️ **Important Safety Notice:** HBKG is an independent auxiliary field/laboratory tool created by **Gadash (Akila DJ)**. It is not affiliated with or certified by Hottinger Brüel & Kjær A/S (HBK). Always cross-check statutory measurements directly on your calibrated instrument. Read the **[Legal, Licensing & Disclaimers](Legal-Licensing-Credits-and-Support)** page before field deployment.

---

## Wiki Navigation Hub

| Wiki Page | What You Will Find |
| :--- | :--- |
| **[Installation & Builds](Installation-and-Builds)** | System requirements, Windows Portable ZIP setup, Android APK installation, building from source, FFmpeg Opus support, and Android release keystore setup. |
| **[Operator Guide & Screens](Operator-Guide-and-Screens)** | Step-by-step walkthrough of Dashboard, Mirrored SLM LCD Console, 1/3-Octave Frequency Analysis, Time History/Log, ISO 1996 Markers, Multimedia Field Annotations, Device Files, GPS/BLE Provisioning, and Demo Audio Studio. |
| **[Acoustic Metrology & Parameters](Acoustic-Metrology-and-Parameters)** | IEC 61672-1 / IEC 61260-1 / ISO 1996 physics, detector time constants (`F`, `S`, `I`, `Leq,1s`, `Leq Total`, `Lpeak`), and the Web-XI master parameter mapping catalog. |
| **[Architecture & Specifications](Architecture-and-Specifications)** | Codebase layout, Web-XI REST/WebSocket protocol endpoints, binary `.bkc`/`.enp` container notes, and links to deep-dive specs in `docs/`. |
| **[Legal, Licensing, Credits & Support](Legal-Licensing-Credits-and-Support)** | MIT License, third-party attributions, Freesound CC0/CC-BY audio credits, experimental feature disclaimers, related `GGadash` GitHub projects, and Ko-Fi sponsorship. |

---

## Visual Preview

| Live Dashboard & Broadband HUD | Mirrored SLM LCD & Remote Keypad | 1/3-Octave Multi-Weighting Spectrum |
| :---: | :---: | :---: |
| ![Dashboard](https://raw.githubusercontent.com/GGadash/HBKG/main/screenshots/01_dashboard_measuring_live.png) | ![SLM Screen](https://raw.githubusercontent.com/GGadash/HBKG/main/screenshots/03_slm_screen_live_remote.png) | ![Frequency Analysis](https://raw.githubusercontent.com/GGadash/HBKG/main/screenshots/07_frequency_analysis_measuring.png) |

---

## Related Open-Source Tools by Gadash (`GGadash`)

* **[`GGadash/HBKG`](https://github.com/GGadash/HBKG)** — Cross-platform Windows & Android SLM Remote Studio *(this repository)*
* **[`GGadash/BnKG`](https://github.com/GGadash/BnKG)** — Earlier Windows SLM remote studio prototype for HBK 2255 / B&K 2245
* **[`GGadash/GDTT`](https://github.com/GGadash/GDTT)** — Offline-first Data Transform Tool for verifiable environmental time-series processing
* **[`GGadash/AirGradient-Test-API-App`](https://github.com/GGadash/AirGradient-Test-API-App)** & **[`GGadash/OpenAQ`](https://github.com/GGadash/OpenAQ)** — Air quality API explorers & environmental telemetry utilities

---

## Fuel Open-Source Acoustic Tooling ☕

HBKG Studio has **zero telemetry, zero ads, and zero paywalls**. If it helps your field surveys or laboratory acoustic work, you can support ongoing development here:

* ☕ **Sponsor Project HBKG directly:** [ko-fi.com/s/06caf1c2f0](https://ko-fi.com/s/06caf1c2f0)
* 💛 **Gadash (Akila DJ) Creator Page:** [ko-fi.com/gadash](https://ko-fi.com/gadash)
* 🐛 **Report Bugs or Request Features:** [GitHub Issues](https://github.com/GGadash/HBKG/issues)
