# Couchmix release action

Publish a game for [Couchmix](https://github.com/couchmix/couchmix), the living-room console for native Linux ARM64 and AMD64 games. On a tag push, the action checks the built game as the console does, packs it as `SLUG-linux-ARCH.tar.gz`, and publishes it on the tag's GitHub Release, where each console selects its native build.

```yaml
name: Release
on:
  push:
    tags: ['v*']
permissions:
  contents: write
jobs:
  release:
    strategy:
      fail-fast: false
      matrix:
        include:
          - {arch: arm64, runner: ubuntu-24.04-arm}
          - {arch: amd64, runner: ubuntu-24.04}
    runs-on: ${{ matrix.runner }}
    container: ghcr.io/couchmix/sdk:v1
    steps:
      - uses: actions/checkout@v4
      - name: Build
        run: |
          cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
          cmake --build build
          install -D -m 755 build/my-game dist/bin/my-game
      - uses: couchmix/release-action@v1
        with:
          dir: dist
          arch: ${{ matrix.arch }}
```

You rarely write this by hand. `couchmix init` in a game's repository detects the project (the Couchmix starter, CMake, Make, Rust, Go, Zig, Godot 4, Defold, .NET, or a ready-to-run folder) and writes a workflow like this one. `couchmix release v0.1.0` then tags the commit and pushes the tag. The [game guide](https://developer.couchmix.gg/docs/publish/release/) covers the whole process.

## Releasing one game from a monorepo

List all games in one `couchmix.json` at the repository root. Each key is the
game's slug. Each `exec` starts in the game folder inside the archive.

```json
{
  "games": {
    "pong": {"path": "games/pong", "exec": ["bin/play"]},
    "racer": {"path": "games/racer", "exec": ["bin/racer"]}
  }
}
```

For a workflow triggered by `pong/v*`, run the build in `games/pong` and
pass the game key and the build output to the action.

```yaml
- uses: couchmix/release-action@v1
  with:
    game: pong
    dir: games/pong/dist
    arch: ${{ matrix.arch }}
```

On `pong/v1.0.0`, the ARM64 job publishes `pong-linux-arm64.tar.gz` with
only the `pong` entry in the archive's root manifest. To share a release
such as `v1.0.0`, run the action once per game and architecture on that tag.
Select games explicitly in the workflow. The action never infers a game
from the tag.

For a portable web package, give the game an explicit HTML `entry` such
as `"entry": "index.html"` and omit `exec` and `env`. Set `arch: web` in a
single job to publish `<slug>-web.tar.gz`.

## The build container

`ghcr.io/couchmix/sdk:v1` has Debian trixie's development files for every library the console provides, a C and C++ toolchain, CMake, Ninja, and the `couchmix` CLI. Its `linux/arm64` and `linux/amd64` variants build natively on `ubuntu-24.04-arm` and `ubuntu-24.04`, and each also includes a cross compiler and CMake toolchain file for the other architecture. On `linux/arm64`, CMake picks up a toolchain file that links for the Pi's 16 KiB pages; for other ARM64 build systems, link with `-Wl,-z,max-page-size=16384`. Jobs run as root in the container, so a build that needs another package can `apt-get install` it first.

The action is a Docker action that runs in the same image, so it can follow any Linux job, whatever built the game.

## Inputs

| Input | Default | |
|---|---|---|
| `game` | The sole entry or the game at the root | Game key in the repository's required `couchmix.json`. |
| `dir` | The game's folder | Built game directory relative to the repository root. The selected manifest entry always wins. A missing cover is copied from the game's folder. |
| `arch` | `auto` | Detect the target from the native binary or HTML entry, or specify `arm64`, `amd64`, or `web`. |
| `tag` | the pushed tag | The tag to release. |
| `prerelease` | `auto` | `auto` publishes a version with a dash, such as `v0.2.0-beta.1`, as a pre-release, which only players who opt in get. Or `true` or `false`. |
| `generate-notes` | `true` | Let GitHub write the release notes from the changes since the last release. |
| `token` | `github.token` | A token that can write the repository's releases. |

## Outputs

`tag`, `prerelease` (`true` or `false`), `url` (the release page), `asset` (the file name), and `sha256`.

## What it checks

The same things a console checks before it installs a game: the program named by `exec` is a native Linux executable for the target architecture (`arm64` or `amd64`) or a `#!` script, ARM64 native code is aligned for 16 KiB pages, `couchmix.json` is valid, there are no links outside the game, and the archive is within the console's 32,768-entry limit and GitHub's 2 GiB asset limit. A game that fails these is not published.

A published asset is never replaced. Concurrent matrix jobs safely attach their assets to the same release, and re-running a job that failed partway finishes it; shipping a different build takes a new version.

## License

[MIT](LICENSE). Couchmix and the Couchmix logo are trademarks of Weldloop LLC.
