# Acoustic Metrology & Web-XI Parameter Reference

HBKG Studio enforces strict compliance with **IEC 61672-1:2013**, **IEC 61260-1:2014**, and **ISO 1996-1/2**.

---

## 1. Core Engineering Rules

1. **Direct Hardware Readings**: Z, C, and A values are read directly from the SLM via Web-XI without arbitrary synthetic offsets (such as adding fixed dB constants to synthesize weightings). Whenever an internal calculation is displayed (e.g. `Total (Calc)` during Live Standby), it is explicitly labeled as calculated/derived.
2. **Strict Separation of Temporal Scopes**:
   * **Cumulative / Whole-Measurement (`Total` / `Meas`)**: Integrated over the entire measurement run (`LAeq`, `LCeq`, `LZeq`, `LCpeak (Meas)`). Unavailable in Live Idle standby (sentinel `-32768` → `'---'`).
   * **Short-Term (`1s` / `,t`)**: True linear energy integration over a rolling short interval (`LAeq,1s`, `LCpeak,1s`).
   * **Instantaneous Time-Weighted (`L`)**: Exponential detector outputs (`LAF` 125 ms, `LAS` 1000 ms, `LAI` 35/1500 ms). **Note:** Fast's 125 ms time constant is an exponential filter, *not* a 125 ms $L_{\text{eq}}$ integration.

---

## 2. Detector Physics & Telemetry Cadences

| Parameter Dimension | Standard | Acoustic Physics & Time Basis | Telemetry Cadence |
| :--- | :--- | :--- | :--- |
| **Fast (`F`)** | IEC 61672-1 | Exponential time constant $\tau = 125\text{ ms}$ | `250 ms` (~4 Hz) |
| **Slow (`S`)** | IEC 61672-1 | Exponential time constant $\tau = 1000\text{ ms}$ ($1\text{ s}$) | `250 ms` (~4 Hz) |
| **Impulse (`I`)** | IEC 61672-1 / DIN 45681 | Asymmetric exponential: $\tau_{\text{rise}} = 35\text{ ms}$, $\tau_{\text{fall}} = 1500\text{ ms}$ | `250 ms` (~4 Hz) |
| **Short-Term `Leq,1s`** | IEC 61672-1 | Linear energy integration over rolling $T = 1.0\text{ s}$ | `1.0 s` |
| **Cumulative `Leq (Total)`** | IEC 61672-1 | Continuous linear energy integration over $T = \text{Run}$ | Active run (`---` when idle) |
| **True Peak (`Lpeak`)** | IEC 61672-1 | Absolute peak sound pressure detector ($< 50\,\mu\text{s}$ rise) | Rolling 1s / Run max hold |

---

## 3. Master Parameter Catalog (Selected Key Metrics)

| Symbol | Desktop Label | Web-XI Key / Source | Live Mode | Measuring Mode |
| :--- | :--- | :--- | :--- | :--- |
| **`LAF` / `LCF` / `LZF`** | Fast Level (250ms) | Seq 100/101–103 | Active (~4 Hz) | Active (~4 Hz) |
| **`LAS` / `LCS` / `LZS`** | Slow Level (250ms) | Seq 101/104–106 | Active (~4 Hz) | Active (~4 Hz) |
| **`LAI` / `LCI` / `LZI`** | Impulse Level (250ms) | Seq 101/107–109 | Active (~4 Hz) | Active (~4 Hz) |
| **`LAeq,1s` / `LCeq,1s` / `LZeq,1s`** | 1-Second Live Leq | Seq 101/110–112 | Active 1s rolling | Active 1s interval |
| **`LAeq (Total)` / `LCeq` / `LZeq`** | Total (Cumulative) Leq | `LAeq_Total` etc. | `---` (`-32768`) | Cumulative run Leq |
| **`LCpeak,1s` / `LZpeak,1s`** | 1-Second Live Peak | Seq 101/116–117 | Active 1s peak | Active 1s peak |
| **`LCpeak (Meas)` / `LZpeak`** | Total Cumulative Peak | `LCpeak_Max` etc. | `---` (`-32768`) | Run Peak Hold |
| **`LAFmax` / `LAFmin`** | Total Max / Min Hold | `LAFmax` / `LAFmin` | `---` (`-32768`) | Run Max / Min Hold |
| **`LAF10` / `LAF50` / `LAF90`** | Statistical Percentiles | `LAF10` / `50` / `90` | `---` / Historical | Cumulative distribution |
| **`LAIeq - LAFeq`** | Impulsive Prominence ($K_I$) | Differential | Live differential | Cumulative $K_I$ |
| **`LCFeq - LAFeq`** | Low-Freq Differential | Differential | Live differential | Cumulative balance |

For the complete 182-output reference and equations, see [`ACOUSTIC_PARAMETERS_AND_SLM_KNOWLEDGE_BASE.md`](https://github.com/GGadash/HBKG/blob/main/docs/ACOUSTIC_PARAMETERS_AND_SLM_KNOWLEDGE_BASE.md).
