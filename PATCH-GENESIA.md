# Genesia patch of bevy_audio

Origin: bevy_audio 0.20.1 from crates.io (MIT OR Apache-2.0), copied unchanged,
then patched. The root `Cargo.toml` redirects it with
`[patch.crates-io] bevy_audio = { path = "vendor/bevy_audio" }`.

## Why

Upstream opens the default output sink with no buffer size:
`AudioOutput::default` calls `DeviceSinkBuilder::open_default_sink()`, and rodio
picks its own heuristic — 50 ms of audio, rounded to a multiple of two, which is
2048 frames at 48 kHz (`rodio/src/stream.rs`, `from_device`). cpal drives an ALSA
ring of two periods, so the audible tolerance is about 85 ms. Any main-thread
stall longer than that underruns the stream: Genesia copies hundreds of MiB
through the Nanite pool, which stalls the frame for more than 85 ms and cuts the
sound. `AudioPlugin` exposes no buffer size, and `AudioOutput` is private, so the
game cannot widen the ring from outside.

## What

- `src/lib.rs`: `AudioPlugin` carries `output_buffer_size_frames: Option<u32>`,
  `None` by default, which keeps today's behaviour exactly. `build` inserts
  `AudioOutput::open(self.output_buffer_size_frames)` instead of
  `init_resource::<AudioOutput>()`.
- `src/audio_output.rs`: `Default for AudioOutput` becomes
  `AudioOutput::open(pOutputBufferSizeFrames)`. `None` calls
  `DeviceSinkBuilder::open_default_sink()` as before. `Some(frames)` opens the
  default device through `from_default_device()` with
  `with_buffer_size(rodio::cpal::BufferSize::Fixed(frames))`, and falls back to
  `open_default_sink()` when the device refuses that size, so a rejected buffer
  never costs the sound entirely.
- Unchanged: public API, every system, every other line.

## Latency

At 48 kHz, `n` frames are `n / 48000` s per period and twice that on the two
periods cpal asks ALSA for. Upstream's 2048 frames are 42.7 ms per period and
85.3 ms of ring; Genesia's 4096 frames are 85.3 ms per period and 170.7 ms of
ring, twice the tolerance for twice the latency.

## Fork

Published as <https://github.com/CharifMah/bevy_audio-genesia> (public, MIT OR
Apache-2.0 as upstream, licence files kept). Commit 1 is bevy_audio 0.20.1 exactly as
crates.io ships it, commit 2 is this patch, so `git log -p` shows the Genesia change
alone. The vendored copy also carries the workspace lint allowances in `Cargo.toml`
(`non_snake_case = "allow"`, `missing_docs = "allow"`), which land in that same
commit.

## Updating

When moving to a new bevy_audio version, check first whether `AudioPlugin`
carries a buffer size itself. If not, copy the new version, reapply the field
and the `AudioOutput::open` change above, and keep the `open_default_sink`
fallback.

To move the fork itself: unpack the new `.crate` from crates.io on a scratch branch,
commit it as `upstream: bevy_audio <version>`, replace the tree with the new vendored
copy (`rsync -a --delete --exclude=.git vendor/bevy_audio/ <fork>/`) and commit the
replayed patch. `diff -ru --exclude=.git <fork> vendor/bevy_audio` must come back
empty before pushing.
