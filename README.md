> **Discontinued / archived — this project is no longer maintained. Its transcription work continues in [fretline-transcription](https://github.com/viniciusbregoli/fretline-transcription).**

# urdr

Urdr was a desktop app for practising guitar along with a recording. You could mute the original guitar, slow down a passage and loop it while following or correcting the generated tab.

## How it worked

The SwiftUI app in `app/` used AVAudioEngine for playback and ran the Python engine in `engine/` locally. Demucs split the song into six stems. Beat This! and madmom detected beats and chords in the full mix. Basic Pitch detected notes in the guitar stem, then Urdr chose strings and frets for the melody.

The Rust and egui app in `windows/` could play the same stems and edit the tab. The Python environment targets Apple Silicon, so prepare songs on a Mac first.

## Run on macOS

Use macOS 14 or later on Apple Silicon with Swift 6 and [uv](https://docs.astral.sh/uv/). Start in the repository root.

```sh
cd engine && uv sync
cd ../app && URDR_ENGINE_DIR="$PWD/../engine" swift run -c release Urdr
```

Press `O` to open a recording. The first run downloads model weights. Once the stems are ready, press `T` to generate the tab.

## Run on Windows

Install Rust and LLVM (including libclang). Start in the repository root.

```powershell
cd windows
cargo run --release
```

Copy the entire song folder from the Mac’s Application Support directory under `Urdr/Songs/`. Press `Shift+O` on Windows and select the folder containing `stems/`, `analysis.json` and `tab.json`. See the [Windows guide](windows/README.md) for build options.

The [tab screenshot](assets/tab.png) shows a solo from [GuitarSet](https://zenodo.org/records/3371780) (CC BY 4.0).
