# Blue

A compiler and interpreter for Blue, the language SofTech proposed in 1978 for
the US Department of Defense "Ironman" requirements.

- `bluec` compiles Blue to BIR, an intermediate representation
- `birrun` runs BIR

This is an early, binary-only release. The source is not published yet.

## Requirements

Binaries are provided for:

- **macOS, Apple Silicon** (`macos-arm64`): macOS 15 or later
- **Linux x86_64** (`linux-x86_64`): glibc 2.38 or later, such as Ubuntu 24.04

Nothing else to install.

## Hello, Blue

Download the archive for your system from
[Releases](https://github.com/woodster015/Blue-Ironman/releases), unpack it, and
in that folder:

    bin/bluec hello.blue -o hello.bir
    bin/birrun -I lib hello.bir

On macOS, first run this once, because the binaries are not notarized by Apple:

    xattr -dr com.apple.quarantine .

Run `bluec` by its path, as above. If you run it through `PATH`, set `BLUE_LIB`
to the `lib` folder. The library is built for the default 32-bit integers.

## License

See LICENSE.
