# Gurzil by Benyahya

A browser VST-style synthesizer — a full subtractive synth panel that runs
entirely in your web browser, no install, no plugins. Named after Gurzil,
the ancient Amazigh war god whose image was carried at the front into
battle.

**Play it live:** https://gurzil.aitbenyahya.com
**GitHub Pages mirror:** https://benyahya7.github.io/gurzil/

## Features

- 3 oscillators (saw / square / pulse with width / triangle / sine / noise)
  with 1–10 voice supersaw unison
- Resonant ladder-style filter with its own envelope
- 3 routed LFOs, drawable 16-step tempo-synced trancegate, 4-mode arpeggiator
- Tempo-synced delay, chorus, and generated-impulse reverb
- Realistic hardware panel: machined knobs, LED toggle switches, backlit
  preset LCD, piano keyboard with real key depth
- 23 original factory presets in 8 families (Leads, Basses, Pads, Plucks,
  Gated, Arps, Keys, FX) with browse and prev/next
- Play with touch/mouse, your computer keyboard (A-row / W-row, Z/X octave),
  or a USB MIDI keyboard with pitch bend and mod wheel

## Preset files

Gurzil saves and loads its own shareable preset files (`.gurzil.json`), and
it can also load preset files in the classic VST formats:

- `.fxp` — single preset
- `.fxb` — a whole bank (all presets become browsable)
- `.aupreset` — Audio Unit preset files

Sounds that use waveforms or filter types Gurzil doesn't have are mapped to
the nearest equivalent, and the display tells you when that happens.

## License

All rights reserved — see [LICENSE](LICENSE). © 2026 Gurzil by Benyahya.
