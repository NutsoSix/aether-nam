# Aether NAM Tape

A Windows audio effect (VST3, CLAP and a standalone app with ASIO) that runs
[Neural Amp Modeler](https://github.com/sdatkinson/NeuralAmpModelerCore) captures
inside a full analog-style chain: studio preamps, tape machine, cabinet IR,
S-50 / ASR-10 sampler colour, converter models and the Volfsabre FET compressor.
Made for vocals, drums, bass, guitars, buses and whole mixes.

![Aether NAM](docs/screenshot.png)

## Download

Get **AetherNam-0.6.1-Windows-Setup.exe** from the
[latest release](https://github.com/NutsoSix/aether-nam/releases/latest).
It installs the VST3 (folder of your choice) and the standalone app. A portable
zip and the full source are on the same page.

Requirements: Windows 10/11 x64, a CPU with AVX2.

## New in 0.6.1

- **GRU on the GPU**: AIDA-X / RTNeural and GuitarML GRU models (both gate
  styles), stacked RNNs and tanh-head LSTMs run on the graphics card, checked
  against the CPU first. GRU-12 to GRU-40: about 1 ms per 512-sample block on a
  512 MB integrated Radeon.
- **Knob models**: GuitarML files captured at several settings of a knob
  (`"input_size": 2`) load; the new **Model knob** picks the setting.
- **Faster GPU for JSON LSTMs**: about 4x faster than 0.6.0, so 40-unit models now
  fit on small iGPUs (~2 ms per block instead of falling back to the CPU).

## Tested on a real model library (0.6.1)

All **143** GuitarML-format models of the AnalogX Genesis profile library (LSTM,
40 hidden units; 8 of them knob-conditioned) were run through the test suite on a
512 MB integrated Radeon (Ryzen 5 4500U):

| | Result |
|---|---|
| Load and play on the CPU | 143 / 143 (none rejected) |
| Accepted on the GPU | 143 / 143 |
| GPU time per 512-sample block | 1.79 to 2.29 ms, average 1.94 ms (budget 4 ms at 48 kHz) |
| Max difference GPU vs CPU | 1.3e-5 worst case, about 6e-7 typical |
| 0.6.0 GPU LSTM engine on the same models | 0 / 143 (about 8.3 ms per block, too slow: CPU fallback) |

## New in 0.6.0

- **GPU WaveNet**: WaveNet captures (A1 standard / lite / feather / nano, most
  custom WaveNets) and LSTM captures run on the graphics card, each one checked
  against the CPU result before it plays.
- **Small GPUs**: 256 MB is enough, so 400 / 512 MB cards and integrated Radeon /
  Intel graphics qualify. On a 512 MB Ryzen laptop iGPU a WaveNet A1 standard
  takes 1.0 ms per 512-sample block.
- **JSON models**: NAM-format `.json`, AIDA-X / RTNeural and GuitarML models
  (LSTM and GRU).
- **Eco CPU**: fast tanh, a WaveNet A1 standard drops from 19.6% to 5.1% of a core
  (difference about -61 dB).

Full history: [CHANGELOG.md](CHANGELOG.md).

## What's inside

- NAM engine: `.nam`, `.json` (incl. knob-conditioned) and `.wav` linear models, 3-capture morph, up to
  3 bands, 2x / 4x / 8x oversampling, Multi-core, GPU, Eco CPU.
- 13 studio console / mic preamps with their own faceplate skins.
- Tape machine (speed, NAB/IEC, bias, wow & flutter, wear, azimuth, hiss).
- Zero-latency cabinet IR stage.
- S-50 and ASR-10 sampler engines with full faceplate views.
- Volfsabre: gold FET mastering compressor in its own window.

![S-50 page](docs/s50_page.png)

## License

GNU Affero General Public License v3 ([LICENSE](LICENSE)); built with JUCE under
its AGPLv3 option. The complete source of each release is attached to the release
as `AetherNam-<version>-source.zip` (build instructions in its `BUILD.md`).
Third-party components: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
