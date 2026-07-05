# Building Wargus on macOS

Requires Stratagus to be built first (see Stratagus build docs).

## Prerequisites

```bash
# Install dependencies via Homebrew
brew install libpng sdl2_mixer libogg libvorbis theora
```

## Initialize submodules

```bash
git submodule update --init --recursive
```

## Configure

From the wargus root directory:

```bash
mkdir -p build
cmake -DSTRATAGUS=/path/to/stratagus/build/stratagus \
      -DSTRATAGUS_INCLUDE_DIR=/path/to/stratagus/gameheaders \
      -DCMAKE_BUILD_TYPE=Release \
      .
```

## Build

```bash
cmake --build . -j$(sysctl -n hw.ncpu)
```

Produces three binaries in `build/`:
- `wargus` — game launcher
- `wartool` — data extractor
- `pudconvert` — map converter

StormLib is built automatically from source as a dependency.

## Create .app bundle

```bash
cd mac
STRATAGUS=/path/to/stratagus/build/stratagus bash bundle.sh
```

Creates `Wargus.app` in the `mac/` directory with:
- All three binaries
- Game data (scripts, campaigns, maps, shaders, contrib)
- Icons

## Sign the bundle

```bash
codesign --force --sign - Wargus.app
```

Ad-hoc signing prevents Gatekeeper prompts when opening locally.
