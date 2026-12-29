# Audio assets

## Background music, by moment (Eric, 2026-12-29)

| Moment | File | Song | Length with the breath |
| --- | --- | --- | --- |
| Normal play, the two alternate | `sunny_loop.mp3` | A Sunny Sum | 61 s |
| Normal play, the two alternate | `abacus_loop.mp3` | The Sunny Abacus | 69 s |
| Petualangan, map and levels | `sunlight_loop.mp3` | Patterns of Sunlight | 110 s |
| Mode Jenius, Jenius side-boss | `open_window_loop.mp3` | Open Window Light | 98 s |
| Mini-games | `number_line_loop.mp3` | The Happy Number Line | 70 s |

- The table the game uses is `musicTable` in `lib/audio.dart`.
  `test/music_moments_test.dart` fails when a file, its `loopMs` or
  `tool/audio/loops.json` no longer agree.
- Each song plays whole, to its own ending, then 1.2 s of silence, then the next
  one. The earlier cut loops ended loud and began soft (12-14 dB) and were heard.
- Each launch starts on the other song than last time. The music button is on/off.
- Patterns of Sunlight is low-passed at 3.5 kHz: the recording crackles.
- Learning by the Lamp, Moonlight at the Desk (crackle, rough loop) and A Quiet
  Mind are not in the game; the recordings are kept in `tool/audio/`.
- Mode Cepat's faster track and every sound effect are synthesized at runtime
  (`lib/music_synth.dart`, `lib/sfx_synth.dart`); the synthesized calm track is
  the fallback when a song cannot be played.

96 kbps stereo MP3. Rebuild, from the repo root (listen to the
`ending_and_start_*.mp3` files it writes):

    pip install imageio-ffmpeg numpy
    python tool/audio/make_loops.py tool/audio/cek
