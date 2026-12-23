<picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg"><img src=".github/assets/banner-light.svg" width="100%" alt="NoiseApp: one song comes apart into vocals, drums, bass and other"></picture>

NoiseApp will take a music file and save its vocals, drums, bass and the rest as separate files, ready for sampling. It is made for personal use, and will run on your own computer, from a web page or from the command line.

<p><a href="docs/PLAN.md"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/plan-dark.svg"><img src=".github/assets/plan-light.svg" height="44" alt="Plan"></picture></a><a href="docs/TASKS.md"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/tasks-dark.svg"><img src=".github/assets/tasks-light.svg" height="44" alt="Tasks"></picture></a><a href="https://github.com/TA2PWD/NoiseApp/issues"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/issues-dark.svg"><img src=".github/assets/issues-light.svg" height="44" alt="Issues"></picture></a></p>

> [!NOTE]
> NoiseApp does not split songs yet. The plan is written and the empty project builds; the features below are what it is going to do.

## What it will do

- **Four or six parts.** Vocals, drums, bass and other. Guitar and piano too, with a second model.
- **Common formats.** Reads WAV, FLAC, MP3, OGG and AAC. Writes WAV and FLAC.
- **Listen first.** Play the parts together in the browser, and solo or mute each one.
- **Cut a region.** Mark a start and an end, and export only that piece.
- **Split once.** The result is kept as a project, so a later export does not run the model again.
- **NVIDIA graphics card or not.** It uses CUDA when it can, and the processor when it cannot.

It will run on Windows and Linux, as two programs or in Docker. The splitting is done by [Demucs](https://github.com/facebookresearch/demucs) models through ONNX Runtime, so you will not need Python.

## The road

| Milestone | What it brings | State |
|---|---|---|
| M0 Foundation | Project skeleton, reading and writing audio files | In progress |
| M1 Model export | The Demucs models as ONNX files, with reference results to test against | Planned |
| M2 DSP | Resampling, and the transforms around the model | Planned |
| M3 Separation | The first real split, from the command line | Planned |
| M4 Runtime | CUDA, progress, cancel, model download | Planned |
| M5 Web UI | Upload, listen, solo, mute, download | Planned |
| M6 Regions | Waveform and region export | Planned |
| M7 Packaging | Downloads for Windows and Linux, Docker images | Planned |
| M8 Processing | Noise reduction, normalize, fade | Planned |

## Build it

You need Rust; `rustup` installs the right version by itself. Until M0 is finished, the code is on the `m0-foundation` branch.

```sh
git clone -b m0-foundation https://github.com/TA2PWD/NoiseApp.git
cd NoiseApp
cargo build --workspace
```

This makes two programs, `noiseapp` for the command line and `noiseapp-web` for the web page. Both are still empty.

## How the code is laid out

Dependencies point inward only: the core knows nothing about audio files, models or the web.

| Crate | Role |
|---|---|
| `domain` | Audio, stems, regions, and the interfaces the rest implement |
| `application` | The use cases: split a track, export its stems |
| `infra-audio` | Reads, writes and resamples audio |
| `infra-demucs` | Runs the Demucs model |
| `infra-storage` | Saves projects |
| `cli` | The `noiseapp` program |
| `web` | The `noiseapp-web` program |

## License

[MIT](LICENSE)
