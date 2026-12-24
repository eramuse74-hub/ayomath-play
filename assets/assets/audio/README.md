# Audio assets

## Background music

- **`sunny_loop.mp3`** — the song for normal play, "A Sunny Sum" (from Eric,
  2026-12-24). It is not the song as delivered: `tool/audio/make_sunny_loop.py`
  cuts it to a loop of exactly 24 bars (46.8 s; the quiet ending of the song
  is left out), carries the notes still ringing at the end over into the
  start, and adds the first two seconds again at the end so the player in
  `lib/audio.dart` can hand over without a gap. The source file is kept at
  `tool/audio/a_sunny_sum.mp3`.
- If the constants printed by the script change (`LOOP_MS`), update
  `_songLoopMs` in `lib/audio.dart`.
- Mode Cepat's faster track and every sound effect are still **synthesized at
  runtime** (`lib/music_synth.dart`, `lib/sfx_synth.dart`). The synthesized
  calm track remains as the fallback when the song cannot be played.

## To rebuild the loop

    pip install imageio-ffmpeg numpy
    ffmpeg -i tool/audio/a_sunny_sum.mp3 -ac 2 -ar 44100 -f s16le sunny.raw
    python tool/audio/make_sunny_loop.py <path to ffmpeg>

It also writes `three_loops.mp3` and `seam_check.mp3` (the 8 s before and
after the loop point) to listen to the join.
