# mujica-studio/midi (`mujica_midi`)

Zero-dependency pure **Pion** music data model, Standard MIDI File (SMF Type 0/1) binary codec, immutable undo/redo editor, real-time playback/sustain scheduler, and classical piano repertoire fixtures.

## Features

- **Pure Pion, zero dependencies**: No UI, GPU, or platform host requirements — runs natively, on `wasm32`, or inside deterministic tests.
- **SMF Type 0 / Type 1 Codec**: Binary MIDI parser & serializer supporting VLQ delta times, running status, tempo meta events, CC 64 damper pedal, and multi-track split.
- **Immutable Editing & History**: Add/delete notes, transpose, quantize, track mute/solo, hand-split pitch, and multi-step `EditorHistory` undo/redo.
- **Playback Scheduler**: Tick↔second conversion, active note lookup, sustain state queries, and frame-step `SynthEvent` collection.
- **Cinema Stage Palettes**: Curated `Obsidian`, `Concert`, `Ember`, and `Aurora` palettes plus RGBA color helpers.

## Usage (`pion.toml`)

```toml
[dependencies]
mujica_midi = { git = "https://github.com/mujica-studio/midi.git", tag = "v0.1.0" }
```

## Test

```bash
pionc2 test .
```
