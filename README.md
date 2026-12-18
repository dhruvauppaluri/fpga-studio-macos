# FPGA Studio

A native macOS app for writing, simulating and programming FPGA designs on Apple-silicon
Macs. It supports VHDL, Verilog and SystemVerilog, and its first hardware target is the
Terasic Cyclone V GX Starter Kit (`5CGXFC5C6F27C7`).

## Why

Intel's Quartus, the standard tool for Cyclone V boards, does not run natively on macOS. The
open-source alternatives (Yosys, nextpnr, openFPGALoader, Icarus, GHDL) do, but they are
separate command-line tools that each need installing, configuring and chaining together.
I built FPGA Studio so that a Mac user can download one app and go from HDL source to a
simulated waveform to a programmed board, without Homebrew or a terminal.

## Demo

https://github.com/dhruvauppaluri/fpga-studio-macos/raw/main/Documentation/media/fpga-studio-demo.mp4

GitHub does not play video inline in READMEs: open the link above, or download
[`Documentation/media/fpga-studio-demo.mp4`](Documentation/media/fpga-studio-demo.mp4), to see
the editor, simulation and board-programming flow.

## What it does

- **One download, whole toolchain.** Yosys, nextpnr-mistral, openFPGALoader, Icarus Verilog,
  Verilator, GHDL and the GHDL-Yosys plugin ship inside the app as a signed archive, which is
  verified and installed on first launch.
- **Editing:** a TextKit source editor with syntax coloring, line numbers, bracket matching,
  search and clickable diagnostics.
- **Simulation and waveforms:** Verilog/SystemVerilog simulation with Icarus, VHDL with GHDL,
  lint with Verilator, and a built-in VCD waveform viewer.
- **Synthesis and programming:** mixed-language synthesis through the GHDL-Yosys plugin,
  place-and-route with nextpnr-mistral, and board programming over JTAG.
- **Pin assignment checks:** catches duplicate pins, unknown pins, missing ports, wrong I/O
  standards and port-direction mistakes before a build.
- **Hardware safety:** volatile SRAM programming by default; writing to persistent flash is a
  separate guarded flow with artifact hashing and post-write detection.
- **Three workspace profiles** (Beginner, Hobbyist, Professional) over the same features,
  with a welcome tour and a plain-language Learn Center for newcomers.

## Download

Get **FPGA Studio.dmg** from [Releases](../../releases/latest), open it, and drag the app to
Applications. Requires an Apple-silicon Mac (M1 or later) on macOS 15 or newer.

The build is ad-hoc signed and not yet notarized, so on first launch right-click the app,
choose **Open**, then **Open** again.

## Status

- **Verified:** software build, simulation, synthesis and Cyclone V place-and-route on arm64
  macOS. The release script re-runs simulation, synthesis and place-and-route from the
  bundled toolchain with Homebrew removed from `PATH` before it publishes a DMG. The test
  suite has 55 tests covering project files, path safety, pin validation, port directions,
  diagnostics, VCD parsing, templates, shell-injection resistance and real Icarus
  simulation.
- **On hardware:** the demo video shows the full flow on a Terasic C5G board: check,
  simulate, build, detect the board, and program a blinking-light design into SRAM.
  Writing to persistent EPCQ flash still needs validation on a real board.
- **Limits:** Cyclone V support in nextpnr-mistral is experimental upstream, so v1 maps
  memories and multipliers to logic and does not use hard blocks (M10K, DSPs, PLLs,
  transceivers). Mixed-language simulation is not offered in v1.

## How it's built

The app is split into a SwiftUI/AppKit interface (`FPGAStudio`) and a platform-independent
core library (`FPGAStudioCore`) that owns the project model, build orchestration and
subprocess execution. The interface never runs tools directly.

```mermaid
flowchart TD
    subgraph UI["FPGAStudio (SwiftUI / AppKit)"]
        WelcomeView["WelcomeView\nproject creation"]
        WorkspaceView["WorkspaceView / WorkspaceController\nnavigator, tabs, inspector, logs"]
        CodeEditor["CodeEditor\nTextKit source editing"]
        WaveformView["WaveformView\nVCD viewer"]
        BeginnerExperience["BeginnerExperience\nguide / Learn Center"]
    end

    subgraph Core["FPGAStudioCore"]
        ProjectIO["ProjectIO\nproject model, templates, manifest I/O"]
        Pipeline["Pipeline\nbuild/simulate/program orchestration"]
        Toolchain["Toolchain\nlocator + sandboxed subprocess execution"]
        Validation["Validation\nQSF / port / diagnostics checks"]
        HardwareSafety["HardwareSafety\nSRAM/flash guard rails"]
        VCD["VCD\nwaveform parsing"]
    end

    subgraph Tools["Bundled toolchain"]
        Yosys["Yosys"]
        NextpnrMistral["nextpnr-mistral / Mistral"]
        OpenFPGALoader["openFPGALoader"]
        Icarus["Icarus Verilog"]
        Verilator["Verilator"]
        GHDL["GHDL"]
        GHDLYosys["GHDL-Yosys plugin"]
    end

    Board["Cyclone V GX Starter Kit\n(JTAG / USB-Blaster)"]

    WelcomeView --> ProjectIO
    WorkspaceView --> Pipeline
    WorkspaceView --> Validation
    CodeEditor --> ProjectIO
    WaveformView --> VCD
    BeginnerExperience --> Pipeline

    Pipeline --> Toolchain
    Pipeline --> HardwareSafety
    Toolchain --> Yosys
    Toolchain --> NextpnrMistral
    Toolchain --> OpenFPGALoader
    Toolchain --> Icarus
    Toolchain --> Verilator
    Toolchain --> GHDL
    Toolchain --> GHDLYosys

    OpenFPGALoader --> Board
```

Design decisions:

- **Bundle the toolchain instead of depending on Homebrew**, so users need no terminal
  commands.
- **Run every tool with an explicit argument list and a sanitized environment**, never a
  shell string. This rules out shell injection and keeps builds reproducible.
- **Keep projects as ordinary folders**: a versioned `fpga-project.json`, QSF constraints, HDL
  sources and tests, with build outputs under `.fpga/build`.

Built with Swift 6 (strict concurrency), SwiftUI, and AppKit/TextKit.

## Build from source

Requires an Apple-silicon Mac on macOS 15 or newer and Xcode 16 or newer.

```sh
swift run FPGAStudio
swift test
./scripts/package-app.sh
open "dist/FPGA Studio.app"
```

Packaging the signed toolchain and publishing a release are covered in
[Documentation/Releasing.md](Documentation/Releasing.md). Interface guidelines are in
[Documentation/DesignSystem.md](Documentation/DesignSystem.md).

## Contributing and license

Bug reports, feature requests and help with hardware acceptance testing are welcome as GitHub
issues. See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

FPGA Studio's own source is under the [MIT License](LICENSE). The bundled tools keep their own
open-source licenses; their authors, source revisions and the small macOS patches used here
are listed in [Third-Party Software Notices](THIRD_PARTY_NOTICES.md).
