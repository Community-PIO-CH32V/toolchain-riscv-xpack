# toolchain-riscv-xpack

PlatformIO packages of the [xPack GNU RISC-V Embedded GCC](https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack) (`riscv-none-elf`), for [platform-ch32v](https://github.com/Community-PIO-CH32V/platform-ch32v) with `board_build.toolchain = xpack`.

The release archives are the unchanged xPack archives (their SHA-256 checksums are verified against xPack's `.sha` files) with a `package.json` added at the root. The package is named `toolchain-riscv-xpack`, so that it can be installed next to WCH's toolchain (`toolchain-riscv` in platform-ch32v); the version encodes the GCC version, e.g. xPack `15.2.0-1` becomes `1.150200.1`.

| PlatformIO system | xPack archive |
|---|---|
| `windows_amd64` | `win32-x64.zip` |
| `linux_x86_64` | `linux-x64.tar.gz` |
| `linux_aarch64` | `linux-arm64.tar.gz` |
| `darwin_x86_64` | `darwin-x64.tar.gz` |
| `darwin_arm64` | `darwin-arm64.tar.gz` |

## New release

Run the *Package xPack RISC-V GCC* workflow (Actions tab) with the xPack release, e.g. `15.2.0-1`. It downloads the five archives, verifies them, adds `package.json` and publishes them as release `v<xPack release>`.

## License

The toolchain is GPL-3.0-or-later (GCC, binutils) with the licenses of its other components (newlib, ...); see the xPack project for the sources.
