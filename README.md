# WAV Repair & Live Web Audio Mastering Studio

Self-contained 48 kHz WAV repair, 1-Button Auto-Mix, 1-Button Master, and 5-part Web Audio DSP Self-Test Suite.

## Features
- Lossless RIFF WAV parser (8/16/24/32-bit PCM & IEEE Float) and 24-bit / 48 kHz WAV exporter
- Shared `AudioContext` (live playback) & `OfflineAudioContext` (WAV render) node graph
- 24-Band peaking EQ, 10-stage 135 Hz Mid/Side mono-sub matrix (`ChannelSplitterNode` -> `ChannelMergerNode`), DynamicsCompressor, and `-1.0 dBFS` 4x oversampled ceiling shaper
- **RUN LIVE SIGNAL AUDIT**: 5 deterministic node-graph verification tests (Graph Routing, 24-Band EQ FFT, 80 Hz Sub-Mono `<0.001`, +6 dBFS Limiter GR `<-3 dB`, and 1s Offline WAV Bounce Parity `<=0.1 dB`)

## Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit: WAV Repair Studio"
git branch -M main
git remote add origin https://github.com/<YOUR_USER>/<YOUR_REPO>.git
git push -u origin main
```

Includes `.github/workflows/pages.yml` for automatic GitHub Pages deployment.
