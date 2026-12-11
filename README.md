# Cosmos3-Nano Audio-Visual Forecasting — EPIC-KITCHENS-100 Showcase

Interactive static showcase comparing **Cosmos3-Nano** 48 kHz stereo audio-visual forecasting checkpoints on a recording-disjoint **EPIC-KITCHENS-100** clip (`P04_30`, *close container*):

- **`Pretrained-0`** (`net.*`, zero-shot released base checkpoint; both `vs2vs` and native `v2av` `condition_frame_indexes_sound=[]` A/B modes)
- **`EPIC-20k`** (`net_ema`, 1,250 H100 steps, in-domain on EPIC-KITCHENS-100, recording-disjoint from `P04_30`)
- **`Ego4D-1250`** (`net_ema`, 1,250 H100 steps, cross-domain fine-tune evaluated zero-shot on this clip)
- **`AVAE-Oracle`** (frozen 48 kHz stereo Audio VAE encode-decode codec ceiling)

## Features
- Source-verified Cosmos3-Nano Audio-to-Audio Config Audit table (`normalize_volume`, `sound_generation_mode`, `condition_frame_indexes_sound`, `causal`, `shift`, `guidance`)
- Synchronized 4-panel playback with `OBS → GEN` + `GT Onset` scrubber, `1–4` / `M` solo 48 kHz stereo audio switcher, rendered 4-panel compare MP4 toggle, lossless 48 kHz `.wav` players, and 48 kHz log-mel / causal PCEN diagnostic spectrograms
- Seed switcher (`Seed 42` | `Seed 43`) and labeled `Pretrained-0 (v2av)` A/B config switcher

## License & Attribution
- **Source Clip Attribution**: Clip `P04_30` (*close container*) is from **EPIC-KITCHENS-100** (Damen et al., *"Rescaling Egocentric Vision: Collection, Pipeline and Challenges for EPIC-KITCHENS-100"*, IJCV 2022), licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**.
- Non-commercial academic research demonstration with attribution. See `LICENSE_AND_SHARING.md` for full details.
