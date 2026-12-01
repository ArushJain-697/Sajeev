# SAJEEV (सजीव)

*Seen live, then stored.* Face liveness and spoof detection for the MOSIP Desktop and Android Registration Clients (MOSIP Decode 2026, problem statement 4).

A face is only stored if the person was judged live and the captured face is the same one that was seen live.

![Architecture: capture device, Registration Client, liveness engine, store or refuse](docs/design/architecture.svg)

| For the submission | Where |
|---|---|
| Summary (1–2 pages) | [docs/SUBMISSION.md](docs/SUBMISSION.md) |
| Architecture, user flows, wireframes, screens | [docs/design/](docs/design/README.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/UIUX/](docs/UIUX/README.md) |
| API | [docs/API.md](docs/API.md) |
| Test data (no accounts needed) | [docs/TEST_DATA.md](docs/TEST_DATA.md) |
| Test cases and results | [docs/TEST_CASES.md](docs/TEST_CASES.md), [docs/TEST_RESULTS.md](docs/TEST_RESULTS.md) |
| Installing the client patches | [docs/INSTALL.md](docs/INSTALL.md) |
| Everything else | [docs/TD_INDEX.md](docs/TD_INDEX.md) |

## What I've built (28 Oct 2026)

- **Engine** (`liveness-core`, Java 11, runs on Android too). Six checks vote: texture CNN, moiré, flatness, frame edge, reflection and eyelid motion. A passive pass only counts positive signs of life (texture, flatness, eyelids). There are ten randomised challenges, and it makes sure the face, timing and geometry all belong to the same person. I tested the safety rules with property and mutation tests (`BUILD_LOG.md` #31). Settings follow the client's configuration for residents, operators and supervisors.
- **Devices** (`devices`): SBI 1.0 and 0.9.5 adapters, tested against MOSIP's mock devices. Android frame-feed, capture-only (labelled LIMITED) and CameraX sources.
- **Desktop client** (patches `0001`, `0005`; fork branch `sajeev/release-1.2.0.x`): resident capture, operator and supervisor face checks, config, English/French/Arabic text, audit. Built and unit-tested with JDK 11. **I've never run it on a screen.**
- **Android client** (patches `0006`, `0007`; fork branch `sajeev/liveness`; `integrations/engine-android`): the engine as an AAR, Pigeon bridge, Flutter liveness widget, resident capture check, face login and approval for operators and supervisors (off by default), config, six languages, audit. The engine runs on an emulator and the debug APK builds. **I've never run it against a MOSIP server.**
- **Mock devices** (patches `0002`–`0004`): frame feed for MOSIP's mock camera app and a replay mode for MockMDS. Both say `mock: true`.
- Benchmark (`bench/run.sh`), evaluation tool (`eval/`, APCER/BPCER) and interoperability tests (`interop/`).

## What doesn't work yet (read this first)

- **I have very little real data.** One person, one room, one webcam: 2 real clips and 4 attack clips (a phone showing a photo, and a phone playing a video three times). No printed-photo attack yet. The numbers in `BUILD_LOG.md` show behaviour, not rates you should quote. Thresholds aren't tuned.
- **A video on a phone can fool it.** In the resident flow, a video of the person passed the passive check **6 times out of 24**. A video has a real moving head and eyelids, and the texture CNN isn't stable across frame rates and compression. Operators and supervisors always get an active challenge. Setting `policy.mode.resident=ACTIVE_ALWAYS` does the same for residents. A replayed recording still passed the challenge by chance about 2% to 5% of the time.
- I haven't run either client end to end: no real phone, Windows machine or MOSIP login. Android settings, frame rates and screens were only checked with unit tests, an emulator and compiling.
- Hindi, Kannada and Tamil text is machine translated and not reviewed. French and Arabic are unreviewed drafts.
- The MiniFASNet weights have no stated licence, and I haven't checked the MediaPipe model card terms (`DISCLOSURES.md`). The signing key is a development key.
- CoreML and NNAPI acceleration are turned off because neither matched the CPU's scores. The low-resource timings are from a Mac and an emulator.

## Install and use

You need JDK 17, Maven 3.9, `curl` and about 40 MB for models. I tried macOS and Linux, not Windows.

1. Get the code:
   ```
   git clone https://github.com/ArushJain-697/Sajeev.git && cd Sajeev
   ```
2. Download the models (signed and SHA-256 pinned, release `models-0.1.0`):
   ```
   scripts/fetch_models.sh
   export SAJEEV_MODELS=$PWD/liveness-models/models
   ```
3. Build and test (276 tests; 5 are skipped unless MockMDS is running on port 4501):
   ```
   mvn -pl liveness-api,liveness-core,devices,bench,eval test -Dsajeev.models=$SAJEEV_MODELS
   ```
4. Try it on a picture, frames folder or M-JPEG stream:
   ```
   bench/run.sh --clip testdata/fixtures-faces/one_face.jpg
   bench/run.sh --clip testdata/recorded-095/stream-face.mjpeg --workflow OPERATOR
   ```
   Both should print `verdict: ATTACK_SUSPECTED error=PAD_FAIL reason=frozen_stream`. A single picture never changes, and no live person looks like that.
5. Test your own recordings (see `eval/RECORDING_PROTOCOL.md`):
   ```
   eval/ingest.sh mysession s1 mycamera ~/clips
   eval/run_eval.sh --manifest eval/clips/mysession/manifest.csv --clips eval/clips/mysession --out metrics.json
   ```
   `metrics.json` has every verdict and vote, plus APCER and BPCER with 95% intervals.
6. Add it to a Registration Client. Desktop: apply patches `0001` and `0005` to `registration-client` `release-1.2.0.x`, or use my fork branch. Android: build the AAR and apply `0006` and `0007`, or use `sajeev/liveness`. Commands are in [docs/INSTALL.md](docs/INSTALL.md), settings in [docs/CONFIG.md](docs/CONFIG.md).

Without the models, tests that need them are skipped and say so. Details for each ticket are in `BUILD_LOG.md`, and the four forks are explained in `integrations/README.md`.

Licence: MPL-2.0. Third-party list in `DISCLOSURES.md`.
