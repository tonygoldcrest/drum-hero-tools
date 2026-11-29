# sightkick-tools

Companion tools for [SightKick](https://github.com/tonygoldcrest/sightkick), a drum sightreading game.

## Tools

### demucs-split

Standalone binary that SightKick downloads to split a mixed song into stems (drums, bass, vocals, other) so the recorded drum track can be muted during play. Built from [Demucs](https://github.com/adefossez/demucs) and packaged with PyInstaller. No Python installation required.

**Platforms:** macOS (Apple Silicon), Windows (x64). Linux is not a release
target, but the binary can be built from source — see
[Building on Linux](#building-on-linux).

The binary is downloaded automatically from within the app via **Settings → Get stem splitter**.

## License

This project is licensed under [MIT](LICENSE).

The distributed binary includes [Demucs](https://github.com/adefossez/demucs) by Meta Platforms, Inc., also under the MIT license. See [LICENSES/demucs](LICENSES/demucs).

The binary also bundles FFmpeg shared libraries (pulled in via torchcodec). A
default Homebrew FFmpeg build links GPL-licensed components (e.g. libx264,
libx265), which makes the resulting binary subject to the **GPL**. If MIT-only
distribution matters, build/bundle an LGPL FFmpeg without GPL codecs — stem
splitting only decodes audio (mp3/wav/flac) and encodes mp3 (libmp3lame, LGPL),
so the GPL video codecs are not actually needed.

## Building from source

Requires Python 3.11, a system FFmpeg install (Homebrew `ffmpeg` on macOS), and
the following packages:

```sh
pip install demucs pyinstaller torchcodec numpy
./build.sh
# Output: dist/demucs-split/
```

`numpy` is installed explicitly because `demucs` imports it but only declares it
as a dependency on Intel macOS, so nothing else pulls it in. Without it the
build still succeeds, but the binary fails at startup with
`ModuleNotFoundError: No module named 'numpy'`.

`torchcodec` is installed explicitly because `torchaudio.load()` delegates to it
at runtime but neither `demucs` nor `torchaudio` declare it as a dependency.
`build.sh` passes `--collect-all torchcodec`, which bundles torchcodec, its
native libraries, and — by following their rpath to the system FFmpeg — the
FFmpeg shared libraries, producing a self-contained binary that needs no FFmpeg
or Python on the target machine.

### Building on Linux

**Why:** stem splitting is slow on a CPU. Building on Linux lets you run it on
a separate, faster machine with an NVIDIA GPU instead of the machine you play
on. On the machine this was worked out on, a 3-minute test clip took 16 s on
the GPU against 61 s on its 20 CPU cores.

Tested on Ubuntu 24.04 (arm64) with an NVIDIA GB10 GPU, Python 3.11,
FFmpeg 6.1 and torch 2.15 (CUDA build). Linux x86-64 has not been tested.

```sh
sudo apt install ffmpeg          # shared FFmpeg libraries, bundled into the binary
uv venv --python 3.11            # or: python3.11 -m venv .venv
source .venv/bin/activate
CMAKE_POLICY_VERSION_MINIMUM=3.5 uv pip install demucs pyinstaller torchcodec numpy
./build.sh
dist/demucs-split/demucs-split -o out song.mp3
```

What differs from the macOS and Windows builds:

- **A virtual environment is required.** Debian and Ubuntu refuse system-wide
  `pip install` (`error: externally-managed-environment`, PEP 668), and they
  ship `python3` but no `python`, which `build.sh` calls. An activated venv
  provides `python` and `pyinstaller` on `PATH`.
- **`CMAKE_POLICY_VERSION_MINIMUM=3.5` is needed on arm64.** `sphn`, a `demucs`
  dependency, has no prebuilt Linux arm64 wheel, so it compiles from source
  (this needs a C compiler; the Rust toolchain is fetched automatically). That
  compile builds a bundled copy of Opus whose CMake project is rejected by
  CMake 4 unless this variable is set. Linux x86-64 has a prebuilt `sphn`
  wheel, so the variable should not be needed there.
- **The bundle is large.** On Linux, `torch` installs its CUDA build, so
  `dist/demucs-split` comes to about 5 GB. The GPU is used automatically when
  one is available; pass `-d cpu` to force the CPU.
- **PyInstaller's log is noisy but harmless.** Expect about 70
  `ERROR: Hidden import 'torch.distributed...' not found` lines and about 60
  `Library not found: could not resolve 'libav*.so.N'` warnings. The first are
  deprecated torch aliases that are never used. The second are because
  torchcodec ships one build per FFmpeg major version and only the one matching
  the installed FFmpeg can resolve its libraries.

## Releases

Releases are triggered manually from the Actions tab (provide a version number). The workflow builds both platforms, signs and notarizes the macOS binary, and publishes artifacts to a GitHub release.
