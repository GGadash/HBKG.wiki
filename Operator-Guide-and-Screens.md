# Operator Guide & Application Screens

HBKG Studio organizes instrument monitoring, real-time visualization, field annotations, and reporting across dedicated desktop tabs and a responsive 5-destination mobile navigation bar (`Dashboard`, `SLM`, `Spectrum`, `Connection`, `More`).

---

## 1. Connection & Hardware Discovery
* Supports **Instrument AP**, **Mobile/PC Hotspot**, and **Shared Wi-Fi / Ethernet LAN** topologies.
* Includes a local `/24` subnet scanner to locate active HBK 2255 / B&K 2245 units via `GET /webxi/device`.
* Continuously polls hardware battery level (%), current (mA), and voltage (V) from `/WebXi/Device/Battery`.
* **Bluetooth Low Energy (BLE) & Wi-Fi Provisioning**: Pair over BLE to transmit Assisted-GPS (A-GPS) or provision Wi-Fi SSID/passphrase credentials directly to the meter.

---

## 2. Live Dashboard & Parameter Customization
* **Broadband Readout HUD**: Displays $L_{\text{AF}}$, $L_{\text{AS}}$, $L_{\text{AI}}$, $L_{\text{eq},1\text{s}}$, $L_{\text{eq}}$ (Total), $L_{\text{Cpeak}}$, impulsive prominence ($L_{\text{AIeq}} - L_{\text{AFeq}}$), and low-frequency balance ($L_{\text{Ceq}} - L_{\text{Aeq}}$).
* **Mobile 4-Part HUD**: High-contrast $L_{\text{Aeq}}$ hero card alongside 6 customizable single-row metric cards, hardware-ordered transport controls (`Lock`, `Stop`, `Pause`, `Start`), and an interactive **Display All Parameters** screen with font-size stepper and pinch-to-zoom.
* **SLM 'About Data' & Internal GPS Card**: Shows transducer serial/sensitivity, calibration date, firmware/hardware revisions, meter clock, and internal GPS status (Sequences 141 & 142) strictly separated from Host/Phone GPS.

---

## 3. SLM Screen (Mirrored LCD & Media Capture)
* **Real-Time Screen Mirroring**: Streams `GET /display/tmp/screenDump.png` (up to ~4 Hz native instrument cadence).
* **Zoom & Scaling Modes**: `25%` to `400%` (`200%` default) with raw 1:1 pixel bypass at `100%` and selectable interpolation (`Nearest Neighbor`, `Sharper Lanczos`, `Anti-Aliased`, `Bilinear`, `Smart Auto`).
* **Safety-Guarded Remote Keypad**: Authentic 7-button layout (D-Pad `↑`/`↓`/`←`/`→`, Center Menu `☰`, Stop `■`, Start/Pause `◉`) with keyboard shortcuts and protective keyguard interlocks. Destructive actions (factory reset, mic calibration) are excluded.
* **Screen Snapshot & Video Studio**: Captures uncompressed PNGs or MP4/MKV/MOV H.264 recordings (10-preset x264 effort slider defaulting to `6: Slow`, `-tune stillimage`, silent `-an` default or AAC/Opus/FLAC audio multiplexing).

---

## 4. 1/3-Octave Frequency Analysis
* **Band Ranges**: Normal (33 bands: `12.5 Hz–20 kHz`), Extended default (36 bands: `6.3 Hz–20 kHz`), and Infrasound (44 bands: `1 Hz–20 kHz`).
* **Three Operational Modes**:
  1. **Live Mode**: Real-time short-term $L_{\text{eq},t}$ in bars and instantaneous $L_F / L_S / L_I$ in caps. Cumulative totals are grayed out.
  2. **Measuring Mode**: Cumulative $L_{\text{eq}}$ (`LAeq`, `LCeq`, `LZeq`) and percentiles (`L10`, `L50`, `L90`) in bars; short-term $L_{\text{eq},t}$ or $L$ in caps.
  3. **Saved Mode**: Inspects loaded `.bkc` binary files or saved JSON measurements.
* **Multi-Weighting & Reversal Highlighting**:
  * Overlapping bars draw strictly **Z behind → C middle → A on top** (or grouped side-by-side).
  * When an acoustic inversion occurs (e.g. A-weighting exceeds Z/C around `2–4 kHz`), contrasting outlines highlight the overlap automatically.
* **Tonal Detection**: Built-in ISO 1996-2 / DIN 45681 tone prominence indicator card.

---

## 5. Time History / Log & Event Markers
* **Reordered Ergonomic Plot**: Summary Noise Value Bar above plot (`LAeq (Total)`, `LAeq,1s`, `LCpeak (Total)`, `LCpeak,1s`, `LAFmax`, `LAFmin`), concrete trace checkboxes with inline color/thickness/dash swatches, and Auto/10–90/0–150 dB vertical scaling.
* **Dual Total Benchmarks**: Compares certified hardware **`Total (SLM)`** dashed lines against workstation linear-energy **`Total (Calc)`** dotted lines (excluding pause intervals cleanly with blank waveform gaps).
* **ISO 1996 Acoustic Markers (`M1–M4`)**: 4 customizable non-occluding timeline lanes with 5s pre-delay / post-delay buffering, scoped measurement lifecycle, and standalone interactive SVG/HTML + PNG + CSV bundle exports.

---

## 6. Metadata, Field Annotations & Device Files
* **Multimedia Field Annotations**: Record **Text Notes**, **Voice Memos** (2-digit sequential naming e.g. `voice_mic_01.m4a`), **Photos**, and **Videos**, backed by 10 quick-select acoustic source presets, GPS tags, accurate local-time timeline placement, and Web-XI `/AppData/Attached` / `/UnAttached` sync.
* **Device Files & Export Center**: Browse instrument folders, download `.bkc`/`.wav`/`.csv`, apply optional in-place `.bkc` GPS patching, and generate PDF, Word (`.docx`), Excel (`.xlsx`), CSV, JSON, interactive HTML reports, or experimental `.enp`/`.np` archives.

---

## 7. Demo Studio & Real Audio Playback
* Select **Custom Actual Audio File / Playlist** (first option) or synthesized acoustic profiles (`Event-Based`, `Realistic`, `Brown`, `Grey`, `Pink`, `Blue`, `White`, `1 kHz Tone`).
* Supports **Opus, MP3, AAC, WAV, and FLAC**, loading the bundled [`audio/`](https://github.com/GGadash/HBKG/tree/main/audio) folder by default with drag-and-drop playlist reordering, shuffle, `Loop Playlist` (default) / `Loop Track` / `No Loop`, volume + SPL gain calibration ($\pm 20\text{ dB}$), physical speaker routing toggle in Settings, and automatic Windows FFmpeg Opus-to-WAV caching.
