# Blue

A compiler and interpreter for Blue, the language SofTech proposed in 1978 for
the US Department of Defense "Ironman" requirements.

- `bluec` compiles Blue to BIR, an intermediate representation
- `birrun` runs BIR

This is an early, binary-only release. The source is not published yet.

## Requirements

Apple Silicon Mac, macOS 15 or later. Nothing else to install.

## Hello, Blue

Download the archive from Releases, unpack it, and in that folder:

    xattr -dr com.apple.quarantine .
    bin/bluec hello.blue -o hello.bir
    bin/birrun -I lib hello.bir

The first line is needed because the binaries are not notarized by Apple.

Run `bluec` by its path, as above. If you run it through `PATH`, set `BLUE_LIB`
to the `lib` folder. The library is built for the default 32-bit integers.

## License

See LICENSE.
