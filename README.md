# MPC Mobile

iPhone-first sampler / beat maker prototype (Vite + React + Web Audio API).

## Run
```bash
npm install
npm run dev
```

## Prototype features
- 16 touch pads (sample playback when imported, Web Audio synth fallback)
- Audio import from local file picker (MP3/WAV/M4A when browser decoder supports it)
- Waveform visualization, start/end trim, pad assignment, pitch
- 16-way auto chop of imported file
- 16-track x 16-step sequencer, BPM control
- Low-pass filter and master level
- Project JSON export
- WAV export (renders current assigned pad samples; does not render sequencer arrangement yet)
- Catalog UI with genre filter/search (catalog is metadata-only placeholders; actual recordings need individually verified licensing and source files)

## Rights notes
Public-domain compositions do not automatically make modern recordings public domain. Check recording rights and redistribution permission for each actual audio asset before bundling.

## Planned next
- Populate downloadable public-domain / appropriately licensed recordings and store license/source metadata
- Audio capture from microphone and compatible external inputs
- Time-stretch and stem separation
- Piano roll, arrangement timeline, true effects chain (reverb/compressor/delay)
- Export stems and full sequencer mix
