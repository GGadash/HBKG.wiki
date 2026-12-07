# Architecture, Web-XI Protocol & Technical Specifications

---

## 1. Application Architecture

HBKG Studio separates presentation widgets, reactive application state (`AppState`), and hardware/media services cleanly across desktop and mobile targets:

* **`lib/core/app_state.dart`**: Central `ChangeNotifier` managing Web-XI connections, measurement lifecycle, Time History ring buffers, markers, annotations, and persistent settings.
* **`lib/core/network/webxi_client.dart`**: RESTful HTTP & WebSocket client for HBK 2255 / B&K 2245.
* **`lib/core/parsers/bkc_parser.dart`**: Native parser for binary `.bkc` measurement containers.
* **`lib/core/services/`**: Modular services for `demo_audio_service`, `video_encoding_service`, `time_history_service`, `tonal_detection_engine`, `marker_bkc_service`, `gps_geotag_service`, `enp_project_export_service`, `html_report_service`, `ble_service`, `wifi_provisioning_service`, and `slm_display_control_service`.
* **`lib/features/`**: Cross-platform UI modules with responsive breakpoints (`< 600` mobile, `600–950` tablet, `>= 950` desktop).

---

## 2. Key Web-XI Open Interface Endpoints

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/webxi` & `/webxi/device?recursive` | `GET` | Root discovery, instrument model, serial, and firmware version |
| `/WebXi/Device/Battery` | `GET` | Battery percentage, current (mA), and voltage (V) |
| `/WebXi/Applications/SLM/State` | `GET` | Instrument state (`Idle`, `Measuring`, `Paused`, `ResultMeasured`) |
| `/WebXi/Applications/SLM/Outputs?recursive` | `GET` | Broadband & 1/3-octave spectrum outputs (`CPBLZF250ms`, etc.) |
| `/WebXi/Applications/SLM?Action=<key>` | `PUT` | Guarded controls (`StartPause`, `Stop`, `keyUp/Down/Left/Right/Menu`) |
| `/WebXi/Applications/SLM/AppData/Attached` & `/UnAttached` | `POST` / `GET` | Multimedia field survey annotation & marker attachment sync |
| `/display/tmp/screenDump.png` | `GET` | Mirrored 240x320 instrument LCD display frame |

---

## 3. Repository Documentation Index

Full technical specifications live inside the [`docs/`](https://github.com/GGadash/HBKG/tree/main/docs) folder:

* **[System Architecture](https://github.com/GGadash/HBKG/blob/main/docs/ARCHITECTURE.md)** & **[Codebase Structure Map](https://github.com/GGadash/HBKG/blob/main/docs/STRUCTURE.md)**
* **[Data Flow & Telemetry Sequences](https://github.com/GGadash/HBKG/blob/main/docs/DATA_FLOW.md)**
* **[Acoustic Parameters & Metrology KB](https://github.com/GGadash/HBKG/blob/main/docs/ACOUSTIC_PARAMETERS_AND_SLM_KNOWLEDGE_BASE.md)**
* **[Frequency Analysis Specification](https://github.com/GGadash/HBKG/blob/main/docs/FREQUENCY_ANALYSIS_SPECIFICATION.md)**
* **[Tonal Detection Spec (v1.1)](https://github.com/GGadash/HBKG/blob/main/docs/specs/SLM_Tonal_Detection_v1_1.md)**
* **[Display Power Web-XI Spec (v1.1)](https://github.com/GGadash/HBKG/blob/main/docs/specs/HBK_2255_Screen_On_Off_WebXI_Specification_v1_1.md)**
* **[GPS Web-XI Integration](https://github.com/GGadash/HBKG/blob/main/docs/specs/HBK_2255_GPS_WebXI_Integration.md)**
* **[Web-XI Quick Guide](https://github.com/GGadash/HBKG/blob/main/docs/specs/SLM_WEBXI_PARAMETERS_FILES_AND_SAFE_CONTROLS_QUICK_GUIDE.md)**
* **[Security Policy](https://github.com/GGadash/HBKG/blob/main/SECURITY.md)**
