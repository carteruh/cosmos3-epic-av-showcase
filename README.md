# Cosmos3-Nano Audio-Visual Forecasting — EPIC-KITCHENS-100 (CC BY-NC 4.0) Showcase

Interactive static GitHub Pages showcase comparing **Cosmos3-Nano** 48 kHz stereo audio-visual forecasting checkpoints across **11 recording-disjoint EPIC-KITCHENS-100 scenarios** (10 unique recordings) plus full **`n=64` `EPIC-eval64`** aggregate metrics:

1. **Hero Conditioning & Zero-Shot Ablation (`P04_30`, *close container*)**:
   - Models: `GT`, `Pretrained-0` (`vs2vs` seeds 42 & 43 + native `v2av` `condition_frame_indexes_sound=[]` A/B seed 42), `EPIC-20k`, `Ego4D-1250`, `AVAE-Oracle`, plus a deduplicated cross-linked **`EPIC-1250` 3-Arm View** (no duplicate `P04_30` card).
2. **Manipulation Acoustic Diagnostics (`4` new EPIC-KITCHENS-100 scenarios + `P04_30` cross-link)**:
   - Recordings: `P01_11` (*take tray*), `P08_09` (*get plastic bag*), `P08_17` (*place sponge*), `P07_18` (*pour cereal into plate*).
   - Models: `GT`, `EPIC-20k`, `EPIC-1250`, `Ego4D-1250`, `AVAE-Oracle`, with 48 kHz log-mel & causal PCEN diagnostic spectrograms, lossless 48 kHz `.wav` players, and 5-clip EPIC-only aggregate AV metrics.
3. **`EPIC-eval64` Recording-Disjoint Benchmark (`6` showcased clips · `n=64` scored)**:
   - Recordings: `P03_23` (*close drawer*), `P08_17` (*shake pan*), `P04_29` (*put chopping board down*), `P08_16` (*wipe off knife*), `P04_27` (*remove pith from chilli*), `P07_12` (*rinse fork*).
   - Models: `GT`, `EPIC-20k`, `EPIC-1250`, `Ego4D-1250`, with full `n=64` (28 unique recordings) bootstrap 95% CI aggregate AV metrics.

## Split Verification
All 11 showcased scenarios (10 unique recordings) and all 64 `EPIC-eval64` scored clips (28 unique recordings) are verified **recording-disjoint (0 overlap)** from both `EPIC-20k` (`223` train recordings) and `EPIC-56k` / `EPIC-1250` (`494` train recordings). Participants `P01–P08` appear in separate training recordings of EPIC-KITCHENS-100; `Pretrained-0` and `Ego4D-1250` are evaluated zero-shot / cross-domain.

## License & Attribution
- **Source Dataset**: **EPIC-KITCHENS-100** (Damen et al., *"Rescaling Egocentric Vision: Collection, Pipeline and Challenges for EPIC-KITCHENS-100"*, IJCV 2022), licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** (<https://creativecommons.org/licenses/by-nc/4.0/>).
- **Modifications**: All generated clips are **model-generated audio-visual continuations** conditioned on **cropped/resampled** (`512×512` RGB, `48 kHz` stereo) EPIC-KITCHENS-100 source segments.
- Non-commercial academic research demonstration with attribution. See [LICENSE_AND_SHARING.md](LICENSE_AND_SHARING.md) for full details.
