# EPIC-KITCHENS-100 (CC BY-NC 4.0) Audio-Visual Forecasting Showcase — License & Attribution

## Included Source Media & Attribution
- **Dataset**: **EPIC-KITCHENS-100** (Damen et al., *"Rescaling Egocentric Vision: Collection, Pipeline and Challenges for EPIC-KITCHENS-100"*, IJCV 2022).
- **License**: **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** — <https://creativecommons.org/licenses/by-nc/4.0/> — non-commercial academic research use with attribution.
- **Modifications Notice**: All showcased outputs are **model-generated audio-visual continuations** conditioned on **cropped/resampled** (`512×512` RGB video, `48 kHz` stereo audio) EPIC-KITCHENS-100 source segments.
- **Strict Inclusion Policy**: Every clip, image, audio file, and quantitative evaluation row in this repository is strictly sourced from **EPIC-KITCHENS-100** recordings (`^P\d\d_\d+$`). No non-EPIC media, non-EPIC identifiers, or mixed-dataset evaluations are included.

## Included Scenarios & Verified Split Provenance
All **11 unique EPIC-KITCHENS-100 scenarios** (across **10 unique recordings**) and all **64 `EPIC-eval64` scored clips** (across **28 unique recordings**) have been verified **0-overlap (recording-disjoint)** with both EPIC-KITCHENS-100 fine-tuning splits (`EPIC-20k`: `20,000` clips across `223` train recordings; `EPIC-56k` / `EPIC-1250`: `56,528` clips across `494` train recordings). Participants `P01–P08` appear in separate training recordings of EPIC-KITCHENS-100; `Pretrained-0` and `Ego4D-1250` are evaluated zero-shot / cross-domain on all EPIC clips.

| Section | Recording(s) | Scenarios | Models Compared | Split Status |
|---|---|---:|---|---|
| **1. Hero Conditioning & Zero-Shot Ablation** | `P04_30` (*close container*) | 1 | `GT`, `Pretrained-0` (`vs2vs` seeds 42/43 & native `v2av` seed 42), `EPIC-20k`, `Ego4D-1250`, `AVAE-Oracle` + cross-linked `EPIC-1250` 3-arm view | Recording-disjoint from `EPIC-20k` & `EPIC-56k` |
| **2. Manipulation Acoustic Diagnostics** | `P01_11`, `P08_09`, `P08_17`, `P07_18` (+ `P04_30` cross-linked to Section 1) | 4 new (+1 linked) | `GT`, `EPIC-20k`, `EPIC-1250`, `Ego4D-1250`, `AVAE-Oracle` | Recording-disjoint from `EPIC-20k` & `EPIC-56k` |
| **3. `EPIC-eval64` Benchmark** | `P03_23`, `P08_17`, `P04_29`, `P08_16`, `P04_27`, `P07_12` (6 showcased of 64 scored across 28 recordings) | 6 | `GT`, `EPIC-20k`, `EPIC-1250`, `Ego4D-1250` | Recording-disjoint from `EPIC-20k` & `EPIC-56k` |

## Model Checkpoints Evaluated
- **`Pretrained-0`**: Released Cosmos3-Nano base checkpoint (`net.*`, zero-shot, evaluated in both `vs2vs` and native `v2av` `condition_frame_indexes_sound=[]` modes on `P04_30`).
- **`EPIC-20k`** (`20k-1250`): Cosmos3-Nano full fine-tune (`net_ema`, `1,250` H100 steps on `20,000` EPIC-KITCHENS-100 clips across `223` train recordings).
- **`EPIC-1250`** (`EPIC-56k`): Cosmos3-Nano full fine-tune (`net_ema`, `1,250` H100 steps on `56,528` EPIC-KITCHENS-100 clips across `494` train recordings).
- **`Ego4D-1250`** (`Ego-1250`): Cosmos3-Nano full fine-tune (`net_ema`, `1,250` H100 steps on a separate egocentric dataset; evaluated strictly cross-domain / zero-shot on EPIC-KITCHENS-100 clips here — no external dataset media is included).
- **`AVAE-Oracle`**: Frozen 48 kHz stereo Audio VAE encode-decode codec ceiling (Sections 1–2).
