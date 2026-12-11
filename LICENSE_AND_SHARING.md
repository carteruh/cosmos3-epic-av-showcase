# EPIC-KITCHENS-100 (CC BY-NC 4.0) Audio-Visual Forecasting Showcase — License & Attribution

## Included Source Media & Attribution
- **Dataset**: **EPIC-KITCHENS-100** (Damen et al., *"Rescaling Egocentric Vision: Collection, Pipeline and Challenges for EPIC-KITCHENS-100"*, IJCV 2022).
- **Clip**: `P04_30` (*close container*, 65 frames @ 29.97 fps, 48 kHz stereo audio, recording-disjoint from the `EPIC-20k` fine-tuning split).
- **License**: **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** — non-commercial academic research use with attribution.

## Model Rollouts
- `Pretrained-0` (`net.*`, zero-shot released Cosmos3-Nano AV checkpoint, evaluated in both `vs2vs` and native `v2av` `condition_frame_indexes_sound=[]` modes)
- `EPIC-20k` (`net_ema`, 1,250 H100 steps, in-domain on EPIC-KITCHENS-100, recording-disjoint from `P04_30`)
- `Ego4D-1250` (`net_ema`, 1,250 H100 steps, cross-domain fine-tune evaluated zero-shot on this clip)
- `AVAE-Oracle` (frozen 48 kHz stereo Audio VAE encode-decode codec ceiling)
