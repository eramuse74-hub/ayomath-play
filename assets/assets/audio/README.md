# Audio assets

## Background music: seven recorded songs, by moment

| Moment | File | Song | Loop |
| --- | --- | --- | --- |
| Normal play, light theme | `sunny_loop.mp3` | A Sunny Sum | 24 bars, 46.8 s |
| Normal play, light theme | `abacus_loop.mp3` | The Sunny Abacus | 32 bars, 61.9 s |
| Normal play, dark theme | `lamp_loop.mp3` | Learning by the Lamp | 20 bars, 50.0 s |
| Normal play, dark theme | `moonlight_loop.mp3` | Moonlight at the Desk | 20 bars, 52.2 s |
| Mini-games | `number_line_loop.mp3` | The Happy Number Line | 32 bars, 61.9 s |
| Mode Jenius, Jenius side-boss | `open_window_loop.mp3` | Open Window Light | 28 bars, 89.6 s |
| Mode Jenius, Jenius side-boss | `sunlight_loop.mp3` | Patterns of Sunlight | 32 bars, 102.4 s |

- The table the game uses is `musicTable` in `lib/audio.dart` (asset and
  `loopMs` per song). `test/music_moments_test.dart` fails when a file, its
  `loopMs` or `tool/audio/loops.json` no longer agree.
- Where a moment has two songs, the game starts on the other one than last
  time (remembered per moment) and changes after 3 passes. A long press on the
  home music button changes the song at once.
- Changing theme changes the song of normal play. Leaving a mini-game or
  Mode Jenius gives back the music of normal play.
- Mode Cepat's faster track and every sound effect are still **synthesized at
  runtime** (`lib/music_synth.dart`, `lib/sfx_synth.dart`). The synthesized
  calm track remains as the fallback when a song cannot be played.
- No file is the song as delivered. Each is cut to a loop of whole bars (the
  fade-out at the end of the song is left out), the notes still ringing at the
  loop point are carried over into the start, and the first two seconds come
  again at the end so the player in `lib/audio.dart` can hand over to a second
  player without a gap. The sources are kept in `tool/audio/`.

## Size and bitrate

- The six songs added on 2026-12-29 are **80 kbps** stereo MP3, 44.1 kHz:
  4.30 MB together (0.52 to 1.04 MB each). `sunny_loop.mp3` (2026-12-24) is
  128 kbps, 0.78 MB, and was left as it is.
- Why 80 kbps is enough here: these recordings have almost no energy above
  2 kHz (soft, low instruments), and what an MP3 at a low bitrate loses first
  is the top of the spectrum, which these songs do not use. The game also
  plays them quietly, under the sound effects. At 192 kbps, as delivered, the
  same loops would be about 10 MB.
- To judge by ear, `make_loops.py` writes the same 20 s twice into its
  listening folder: `compare_abacus_original_192k.mp3` and
  `compare_abacus_game_80k.mp3`.

## To rebuild the loops

    pip install imageio-ffmpeg numpy
    python tool/audio/make_loops.py <path to ffmpeg> <folder for listening files>

Run it from the repo root. For every song it

- measures the beat from the audio and prints it, with the checks of the join
  (rhythm still in the same place in the bar at the end, level before the loop
  point, harmony across the join, no step at the seam),
- writes `assets/audio/<name>_loop.mp3` and `tool/audio/loops.json`,
- writes `seam_check_<name>.mp3` (the 8 s before and the 8 s after the loop
  point) into the listening folder: **listen to these**, the numbers cannot
  say whether a join sounds right.

If `loop_ms` changes, update `loopMs` in `musicTable` (`lib/audio.dart`); the
test says so. To add a song: put the source in `tool/audio/`, add a row to
`SONGS` in the script (with a rough `beat_s`), run it, add the track to
`musicTable`.

"A Sunny Sum" has its own older script and is not rebuilt by `make_loops.py`:

    ffmpeg -i tool/audio/a_sunny_sum.mp3 -ac 2 -ar 44100 -f s16le sunny.raw
    python tool/audio/make_sunny_loop.py <path to ffmpeg>

It also writes `three_loops.mp3` and `seam_check.mp3`. Its `LOOP_MS` is the
first `loopMs` of `musicTable`.
