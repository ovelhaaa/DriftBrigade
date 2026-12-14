# DRIFT / BRIGADE

**Four bands. Independent motion. Organic stereo drift.**

DriftBrigade is a multiband modulation instrument that explores the space between chorus, ensemble and evolving short-delay textures. Instead of moving the entire signal with a single periodic oscillator, it gives four overlapping frequency bands their own delay trajectories, with continuously adjustable coherence, stochastic movement and stereo decorrelation.

Designed for guitars, vocals, electric pianos, synthesizers and sound design, DriftBrigade aims to add motion that feels integrated with the source rather than simply placing a conspicuous chorus on top of it.

[![Build and validation](https://github.com/ovelhaaa/DriftBrigade/actions/workflows/build.yml/badge.svg)](https://github.com/ovelhaaa/DriftBrigade/actions/workflows/build.yml)
![C++17](https://img.shields.io/badge/C%2B%2B-17-555555)
![JUCE](https://img.shields.io/badge/JUCE-7-e87524)
![VST3](https://img.shields.io/badge/format-VST3%20%2F%20Standalone-555555)
![Beta](https://img.shields.io/badge/Friends%20Beta-0.2.0--beta.1-F36B2B)

**[Build artifacts](https://github.com/ovelhaaa/DriftBrigade/actions/workflows/build.yml)** ·
[Friends Beta guide](docs/mvp_beta_test_guide.md) ·
[Musical architecture](docs/m3_1_musical_architecture.md) ·
[Research and validation](docs/README.md)

> **Development status:** Friends Beta 0.2.0-beta.1 (plugin version 0.2.0). The public sound engine is frozen to DigitalFractional / Wander / Gentle for musical evaluation. A separate clocked BBD model remains an internal research backend, not a selectable feature of the distributed beta.

---

## Motion that follows the music

DriftBrigade is built around three ideas: frequency-dependent movement, adjustable relationships between the moving voices, and a wet field that responds to the source.

| Musical territory | How to approach it |
| --- | --- |
| **Subtle animation** | Short delays, restrained Depth and high Coherence can add gentle movement without separating the source into obvious voices. |
| **Wide ensemble** | Lower Coherence and increased Width let the bands and stereo channels move differently. |
| **Organic drift** | Increase Chaos and slow Motion to move away from the regular sweep of a conventional LFO. |
| **Expressive texture** | Explore the interaction of Dynamics, Feedback and Depth to shape how the wet field responds to attacks and sustains. |

These are sound-design intentions rather than claims of an acoustically transparent or artifact-free effect at every setting. Differential delay deliberately changes spectral cancellation; that interaction is part of the instrument.

## Nine controls, three dimensions

| MOVEMENT | SPACE | CHARACTER |
| --- | --- | --- |
| **Motion** — speed of movement | **Center** — central delay time | **Dynamics** — input-dependent response |
| **Depth** — delay excursion | **Coherence** — shared versus independent band motion | **Feedback** — short-delay recirculation |
| **Chaos** — regular versus wandering modulation | **Width** — stereo control decorrelation | **Mix** — dry/wet balance |

Center spans 0.3–30 ms; the public Feedback control spans 0–65%. The core bounds effective feedback and delay trajectories separately from the front-panel values. Width controls the relationship between left and right modulation, not the width of the incoming dry signal.

### Three Quick Starts

The beta offers three complete, host-automatable parameter snapshots:

| | SUBTLE | WIDE | DRIFT |
| --- | ---: | ---: | ---: |
| Motion | 0.45 Hz | 0.85 Hz | 0.28 Hz |
| Depth | 35% | 62% | 78% |
| Chaos | 30% | 45% | 82% |
| Center | 6.50 ms | 11.50 ms | 18.00 ms |
| Coherence | 70% | 30% | 20% |
| Width | 45% | 90% | 80% |
| Dynamics | 20% | 25% | 45% |
| Feedback | 8% | 18% | 38% |
| Mix | 35% | 50% | 58% |

Start with SUBTLE on a vocal or electric piano, WIDE on a sustained pad, or DRIFT on an evolving synthesizer sound. Adjust by ear: the snapshots are starting points, not fixed instrument presets.

## Motion Field — a window into the modulation

The interface follows a contemporary precision-instrument aesthetic: warm off-white chassis, graphite modules and a single orange accent. The default editor measures 960 × 600 pixels and supports resizing.

The Motion Field is an interactive parametric visualization of the four stereo band trajectories, with continuous left-channel and segmented right-channel traces, an orbital stereo display and a logarithmic delay window. It responds to the host sample rate and displays the estimated excursion rather than inventing spectral or loudness measurements.

LIVE animates the trajectories; HOLD freezes their visual motion while parameter readouts and the delay window remain responsive. HOLD is a display function, not an audio freeze.

The nine rotary controls support host automation, readable units, fine adjustment and double-click reset. Quick Starts apply complete snapshots through the host-notification path.

[Interface and beta design report](docs/m3_2_mvp_beta.md) · [Motion Field source](Source/ui/MotionField.cpp)

## Engineering the drift

### Four bands, eight delay paths

```mermaid
flowchart LR
    IN["Mono / stereo input"] --> BANK["Complementary<br/>four-band split"]
    BANK --> B1["LOW · L/R delay"]
    BANK --> B2["LO-MID · L/R delay"]
    BANK --> B3["HI-MID · L/R delay"]
    BANK --> B4["HIGH · L/R delay"]
    B1 --> SUM["Wet recombination"]
    B2 --> SUM
    B3 --> SUM
    B4 --> SUM
    SUM --> MIX["Dry / wet mix"]
    IN --> MIX
    MIX --> OUT["Mono / stereo output"]
    IN --> ENV["Linked input envelope"]
    ENV --> MOD["Organic control field<br/>shared / independent / stereo"]
    MOD -.-> B1
    MOD -.-> B2
    MOD -.-> B3
    MOD -.-> B4
```

*Conceptual stereo signal flow. Each band delay also has its own contained feedback path.*

The frozen Gentle bank uses complementary first-order TPT low-pass sections at 250 Hz, 1 kHz and 4 kHz. Differences between adjacent low-pass outputs form four overlapping bands whose sum reconstructs the input with only floating-point rounding error. This is a deliberately gentle crossover, not a brick-wall frequency separator.

Four paths per channel use cubic Hermite fractional-delay interpolation. The delay boundary applies a slew cap of 0.25 sample per sample and interpolation margin; feedback writes are bounded, and a 5 Hz DC blocker follows the feedback tap.

The plugin reports zero processing latency: the dry path is not delayed to compensate for the intentional short wet delays. This is not a claim that an audio interface or DAW has zero round-trip latency.

### Organic modulation

Wander blends a continuous sinusoid with a smooth random control trajectory. Random targets are joined with raised-cosine interpolation, providing continuous first derivatives at the transition endpoints. Variance normalization helps keep the long-term modulation scale consistent as Chaos changes.

Coherence blends shared and independently seeded band sources. Width then controls partial decorrelation between the left and right trajectories rather than using a simple antiphase LFO. Dynamics introduces envelope-aware behavior.

The result is a controllable movement field across frequency and stereo, not four unrelated effects stacked together.

[Architecture and equations](docs/architecture.md) · [Engine](Source/dsp/DriftEngine.cpp) · [Organic modulator](Source/dsp/OrganicModulator.cpp) · [Filterbank](Source/dsp/MultiscaleBank.h)

### Realtime discipline

The C++17 DSP is independent of JUCE. The host prepares all delay storage, then passes parameters into the engine using cached atomic values; smoothing and processing happen without routine allocation, logging, filesystem access or locks in the audio callback.

The plugin supports mono and stereo processing, including mono-to-stereo routing. Modulation is deterministic for a fixed seed, input and sample-timed parameter schedule in a given toolchain. Block-quantized host automation and floating-point implementations can still affect cross-host or cross-platform comparisons.

## Beyond the public engine — BBD research

The name DriftBrigade reflects a broader investigation into bucket-brigade delay behavior. The research branch of the architecture includes clocked charge transport, asynchronous resampling, device-character approximations, nonlinear transfer, filtering, companding and gain staging.

```mermaid
flowchart TB
    DSP["Shared multiband / modulation engine"]
    DSP --> D["DigitalFractional<br/>Public Friends Beta"]
    DSP -.-> B["Clocked BBD model<br/>Internal qualification only"]
    B --> C["Bounded clock / admission"]
    C --> OK["Balanced1024<br/>Eligible research configuration"]
    C --> FAIL["Digital fallback<br/>Unsupported configuration"]
```

The internal Balanced1024 profile uses a bounded clock ceiling of min(384 kHz, 8 × sample rate, requested ceiling) and at most 16 clock events per sample per voice. Admission depends on the rate and requested delay envelope; an unsupported configuration falls back to DigitalFractional instead of silently exceeding the model's budget.

At the documented product-admission milestone, 44.1, 48 and 88.2 kHz were eligible subject to the remaining checks; 96, 176.4 and 192 kHz were not admitted for BBD. The separate research plugin is excluded from the Friends Beta package.

These models combine literature-backed ideas and explicit engineering approximations. They are not claims of measured equivalence to a particular analog BBD chip or commercial pedal.

[Research ledger and references](docs/research_notes.md) · [Clocked transport](docs/m2_0_bbd_transport.md) · [Device character](docs/m2_2_bbd_device_character.md) · [Compander](docs/m2_5_bbd_compander.md) · [Admission and fallback](docs/m3_1c_bbd_product_admission.md)

## Listening is part of the development process

The research workflow generates blind audio comparisons in both raw and level-matched versions, with separate answer keys and structured scorecards. The goal is to evaluate the musical contribution of a design change before adopting it.

The documented listening decisions favor the frozen DigitalFractional / Wander / Gentle configuration as the public foundation. The BBD experiments remain valuable in some wider pad and texture scenes, but were not promoted to the beta. Comparisons include alternate modulation and filterbank designs.

The available listening record is limited in listener count and source material; it is not a broad consumer preference study.

| Documented evidence | Result |
| --- | --- |
| **Blind voice retest** | Six candidates across two Chaos settings; 13 WAV hashes matched on repeated generation in the same toolchain. |
| **Numerical retest** | 26/26 DSP CTest passes, 1/1 plugin state/routing test and 5/5 Node Listening Lab tests in the documented M3.1B.1 run. |
| **Frozen Digital identity** | Cross-toolchain contraction discrepancy reproduced and addressed with explicit floating-point contraction policy; corrected Ubuntu CI reported 26/26 passes. |
| **Internal BBD voice retest** | Zero hidden clamps, guards or tracked processing allocations in the documented six-candidate fixture. |
| **Product freeze** | Nine existing parameter IDs, ranges, smoothing and state schema preserved in the M3.2 beta. |

[Listening decisions](docs/m3_1_listening_decisions.md) · [Voice retest](docs/m3_1b_organic_voice_retest.md) · [Numerical admission report](docs/m3_1c_bbd_product_admission.md) · [Beta report](docs/m3_2_mvp_beta.md)

These results describe specific historical revisions, fixtures and machines. They do not establish current-HEAD performance, universal DAW compatibility or realtime BBD readiness.

### Reproduce the blind comparisons

From a Release DSP build:

```sh
build-dsp/drift_bbd_listening_bakeoff output/m30
build-dsp/drift_bbd_listening_bakeoff output/m30-repeat
python tools/verify_bbd_listening_bakeoff.py output/m30 --compare output/m30-repeat
python -m http.server 8080 --bind 127.0.0.1 --directory tools/listening-lab
```

Open `http://127.0.0.1:8080` and select the generated package. On Windows append `.exe`; multi-configuration builds may place executables under Release.

The [Listening Lab](tools/listening-lab/README.md) is a browser-based tool for auditioning pre-rendered WAVs and recording blind preferences. It is not a live WebAssembly port of the plugin. Follow the [listening protocol](docs/m3_0_listening_guide.md) and score candidates before revealing their identities.

## Build and try DriftBrigade

Requires CMake 3.22+ and a C++17 compiler.

```sh
git clone https://github.com/ovelhaaa/DriftBrigade.git
cd DriftBrigade
```

### 1. DSP library and regression tests

```sh
cmake -S . -B build-dsp -DDRIFT_BUILD_PLUGIN=OFF -DCMAKE_BUILD_TYPE=Release
cmake --build build-dsp --config Release --parallel 2
ctest --test-dir build-dsp -C Release --output-on-failure
```

For sanitizer validation use a separate Debug build with `-DDRIFT_SANITIZE=ON` and a GCC/Clang installation with the required runtimes. See the [validation index](docs/README.md) for focused tests and BBD host qualification.

### 2. VST3 and Standalone

```sh
cmake -S . -B build-plugin -DDRIFT_BUILD_VST3_HOST_TESTS=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-plugin --config Release --parallel 4
ctest --test-dir build-plugin -C Release --output-on-failure
```

CMake fetches a pinned JUCE 7.0.12 checkout; use `FETCHCONTENT_SOURCE_DIR_JUCE` for an existing checkout. Windows MSVC users can add `-A x64`. MinGW users can choose Ninja with `-DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++` and ensure the runtime is on PATH.

macOS requires Xcode command-line tools. Linux requires JUCE's ALSA, X11/Xrandr/Xinerama/Xcursor, FreeType and OpenGL development libraries. These build instructions do not imply certification across all OS and DAW combinations.

Artifacts are under `build-plugin/DriftBrigade_artefacts/`.

### 3. Visual validation and Friends Beta package

```sh
./build-plugin/drift_plugin_tests --visual-suite output/visual-suite
python tools/verify_visual_suite.py output/visual-suite
python tools/package_beta.py --build-dir build-plugin --output-dir output/beta --config Release --version 0.2.0-beta.1
```

Adjust the executable path for your generator and platform. The packaging script creates the Windows x64 VST3/Standalone ZIP and verifies version consistency and exclusion of the internal BBD host-test plugin.

The [Friends Beta guide](docs/mvp_beta_test_guide.md) describes installation, DAW evaluation and bug reporting. The beta is unsigned. Check the [Actions workflow](.github/workflows/build.yml) for generated artifacts from completed runs; artifact availability depends on retention and build success.

## Repository map

| Location | Purpose |
| --- | --- |
| [Source/dsp](Source/dsp) | Portable multiband DSP and experimental BBD models |
| [Source/params](Source/params) | Stable parameter definitions and host mapping |
| [Source/ui](Source/ui) | Precision-instrument interface and Motion Field |
| [Source](Source) | JUCE processor and editor integration |
| [tests](tests) | Numerical references, regression and host tests |
| [tools](tools) | Analysis, blind listening, packaging and qualification |
| [docs](docs) | Research ledger, architecture, evidence and milestone decisions |

## Direction

The immediate priority is musical evaluation of the frozen Friends Beta in real sessions: source-dependent character, usability, automation, state recall, CPU cost and DAW behavior. The BBD backend remains an independent research path until its operating envelope, callback performance and audible benefits justify inclusion.

## License

No project-wide license file is currently present. Public repository access does not itself grant reuse or redistribution rights. JUCE's commercial/GPL licensing applies to JUCE; any future project license is an explicit author decision.

---

**DriftBrigade** is an independent audio DSP project by [Alexandre Lunelli da Silva](https://github.com/ovelhaaa), Brazil.

Built to explore modulation as a living, frequency-dependent field. Musical feedback, technical discussion and reproducible bug reports are welcome through [GitHub Issues](https://github.com/ovelhaaa/DriftBrigade/issues).
