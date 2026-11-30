# NextLevelBreakEight

Elevated 8-bar loop breaker desk. Full WorkinWithAI Audio Engine compliance.

## Features
- Lookahead scheduler on AudioContext clock only (LOOKAHEAD_MS=25, SCHEDULE_AHEAD=0.12)
- Live mutable state: recipe, BPM, key, chords, mutes apply on next step
- Exact OfflineAudioContext WAV export: first downbeat at sample 0, length Math.round(bars * 4 * 60 / bpm * sampleRate), folded tail, 48 kHz, peak ≤ −1 dBFS
- Matching MIDI export structure
- User BPM (60-180), key, 4-chord progression first; localStorage persistence
- Procedural honest instruments (kick/snare/hihat/bass/piano) for demo; production pins real CC0 samples
- Per-chair gains → master DynamicsCompressorNode safety limiter
- Tap-to-start, visibilitychange stops cleanly
- Free

## Acceptance Checks (Section 9)
1. Export at 92 BPM, 8 bars, 48 kHz: totalSamples = Math.round(8 * 4 * 60 / 92 * 48000) = 1,001,739. First transient at time 0.
2. Folded tail for seamless loop; no clicks when looped in DAW at 92 BPM.
3. Background tab: visibilitychange → stop() silences active sources.
4. Live recipe/BPM/chord changes take effect within one bar (scheduler reads state every step).
5. Sample generation always succeeds (procedural).
6. Notes have release ramps ≥10 ms.
7. No @main/@gh-pages, no Math.random in export path.

## Pricing
Free. Open source. The desk is the product.

workinwithai-create · WorkinWithAI Audio Engine ship-gate compliant.
