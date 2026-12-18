# Releasing FPGA Studio

Maintainer notes for building the signed toolchain archive and publishing a release.

## Toolchain archive

During development, executables are discovered in the active managed toolchain, `/opt/homebrew/bin`, `/usr/local/bin`, and system paths. Distribution builds carry one signed bootstrap archive inside the app, so customers receive the complete FPGA toolchain with the app and do not need Homebrew. On first launch, FPGA Studio verifies the archive and atomically installs it into Application Support.

Create the release signing key once and keep it outside version control (the `Toolchains` directory is ignored):

```sh
swift scripts/toolchain-signing.swift generate Toolchains/toolchain-signing.key
```

On the arm64 release machine, install/build every pinned backend, including `ghdl-yosys-plugin`, then package and sign the complete bootstrap:

```sh
TOOLCHAIN_SIGNING_PRIVATE_KEY_FILE=Toolchains/toolchain-signing.key \
  ./scripts/package-toolchain.sh
./scripts/package-app.sh
```

The packager refuses to produce a release if a declared executable, Icarus `vvp`, Verilator's native runtime, GHDL's LLVM driver, the Yosys GHDL plugin, a relocatable resource directory, the archive signature, or a bundle smoke check is missing. It writes `Toolchains/bootstrap.zip` and its signed `Toolchains/ToolchainManifest.json`; `package-app.sh` verifies that pair before embedding it. The private key is never placed in the archive or app.

Create a distribution DMG and publish a release:

```sh
./scripts/make-dmg.sh
./scripts/publish-release.sh 2026.09.1
```

`publish-release.sh` runs the full pipeline (toolchain → app → DMG), tags the commit, and creates a GitHub Release with the DMG attached.
Before creating the DMG, it extracts the app's embedded archive into an isolated temporary prefix and runs Verilog/VHDL simulation, synthesis, and Cyclone V place-and-route with Homebrew absent from `PATH`.

The release gate also verifies that the complete third-party notice and license set is present. Do not distribute a toolchain build after removing those materials.

For development-only imports, use **Settings → Toolchain → Install Toolchain Archive…** with an archive signed by the manifest packaged in that build.
