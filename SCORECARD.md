# Scorecard (honest, Dec 5 to Dec 7, 2026)

Editor v2 is an AI video editor for a locked-camera green-screen fragrance review channel. These are our own measurements; they will change as builds land.

## MVP baseline (3-minute test clip, Dec 5)
| Item | Result |
|---|---|
| Scorecard | **15 PASS / 2 FAIL / 3 N/A** (both fails are caption timing: onset p95 95 ms and all-edges p95 121 ms against an 80 ms bar) |
| Cut | 184.4 s down to 142.7 s (24 operations), 0 clipped words, 0 flash frames, 0 dead air over 0.8 s |
| Audio master | -14.1 LUFS, true peak -1.6 dBTP, AV sync worst window 5.6 ms (this clip; see below for the clips where audio fails) |
| Render | exact frame count (4,276 of 4,276); two fresh renders gave identical decoded-frame hashes; a killed render resumed and finished the remaining segments; a one-clip edit re-rendered 1 of 25 segments in 2.7 s |
| Tests | 28 unit tests pass |
| Cost | CPU only, no GPU, free licences (FFmpeg, OpenTimelineIO, faster-whisper, OpenCV) |

## Head-to-head against paid and free tools (frozen bars)
| Layer | Bar | Today |
|---|---|---|
| Caption timing | cue onset p95 and end p95 <= 80 ms and below the best paid tool; word errors below the best paid tool; brand names exact; no cue spans a jump cut | **FAIL.** Dev clip: onset p95 543 ms, end p95 168 ms, 7 of 13 brand names correct, 19 of 49 cues span a cut. Held-out clip: onset p95 710 ms, 4.7% word errors. Recut: onset 122 ms, end 977 ms, 3.8% word errors (it fails our bar too) |
| Audio cleanup | -14 LUFS +/- 0.5, true peak <= -1.0 dBTP, median pause level down at least 6 dB, DNSMOS OVRL >= 3.0 and +0.30 over raw, beat the best paid enhancer | **FAIL.** Our master raises pauses and lowers speech quality (OVRL 2.62 raw to 1.76 on one clip), hits -0.0 dBTP, and lags 5 ms. A free open noise-reduction reference reaches OVRL 3.18 and 3.34 and fails two rows narrowly |
| Filler and retake removal | remove listed fillers, no clipped words | **FAIL.** v0 misses 17 of 17; Recut's GUI also missed 17 of 17. On pause cuts only: 0 false cuts and 1 clipped word, against 11 false cuts and 110 clipped words for Recut's default |
| Keying (green screen) | spill, fringe, flicker, skin color within frozen limits | In progress. A tuned FFmpeg chromakey beat our own keyer on leak, fringe and skin color, so we use the best free primitive where it wins |

## Latest: Grok Build cloud builds, Dec 7 morning (dev clips, scored on our own box)
| Build | Layer | Result |
|---|---|---|
| `451ee20` | detector | **FAIL**; not deterministic (16 cuts on one run, 13 on the next) |
| `941b104` | detector | **FAIL** on the dev bar; determinism fixed (three bit-identical runs) |
| `3c83cfd` | captions | **FAIL, 17 of 20 rows pass.** Onset p95 52.3 ms, end p95 39.4 ms (bar 80 ms), 0 cues span a cut. Fails: one edge 858 ms off (bar 200 ms), 2.93% word errors (bar 2.0% and below the best paid tool's 3.8%), 9 of 12 brand mentions exact |
| `824aa60` | audio | **FAIL** on the clean-speech dev clip |
| `93ec7e8` | detector | **FAIL, 7 of 16 dev bars.** Deterministic over 3 runs. 7.72 cuts/min. 10 clipped words (bar 0). The cloud claim (7.92 cuts/min, no cut inside a word) did not reproduce |
| `1edc63b` | captions | **FAIL, 17 of 20 rows.** Onset p95 52.3 ms. WER 2.93% against a 2.0% bar. Output identical to `3c83cfd` |
| `3f6e46e` | audio | **FAIL.** Every floor row passes except the clean-speech WER change, +2.78 pp against a +0.5 pp bar. The cloud-claimed 2.35% WER and 176.9 ms did not reproduce |

Held-out clips: 0 of 3 submissions used. A build is scored on held-out only after it passes every dev row.

## The learning loop
On 10 owner-flagged regions from three review rounds, our checks agreed with the owner at review time on **2 of 10**, and on 4 of 10 after adding checks afterwards. Two checks built from his feedback still false-passed the next render. We track this because it says whether the loop works.

## Method
Pass bars are frozen with a checksum before any candidate is scored. Scorers ship with positive and negative controls (the caption scorer has 2 positive and 10 negative) so we know they can fail. Held-out clips stay private and scoring of them is capped at 3 submissions.
