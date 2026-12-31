# bale

A small, safe `zip` / `unzip` CLI written in pure [Blood](https://github.com/anomalyco/blood) with sane defaults and zero C FFI dependencies.

## Features

- **Recursive by default** — passing directories packs them deterministically (sorted order) and preserves empty directories without needing `-r`.
- **Smart compression** — uses DEFLATE by default and automatically falls back to `Stored` for empty or incompressible files so archives never bloat (`-0` / `--store` forces `Stored`).
- **Safe extraction** — validates every entry and checks conflicts up front before modifying disk, blocking `..` traversal (Zip-Slip), absolute/drive-prefixed paths, NUL bytes, and symlinked ancestor directories.
- **No silent clobbering** — refuses to overwrite an existing `.zip` or extracted file unless `-f` / `--force` is passed.
- **Self-inclusion guard** — `bale zip out.zip .` stores clean root-relative paths and skips `out.zip` itself.
- **Atomic writes** — writes output archives and extracted files via temp-and-rename so interrupted runs never leave half-written files.

## Usage

```sh
# Pack files and directories (aliases: pack, c)
bale zip release.zip src README.md
bale zip -0 bundle.zip assets/        # store without compression

# Inspect archive contents (aliases: ls, l)
bale list release.zip

# Extract archive (aliases: unpack, x, extract)
bale unzip release.zip                # extract into current directory
bale unzip release.zip -d out/        # extract into out/
bale unzip release.zip src/ -d out/   # selectively extract matching files/prefixes
```

Pass `-v` / `--verbose` to print each entry, `-q` / `--quiet` to suppress summaries, and `-f` / `--force` to allow overwriting existing files.

## Build & Test

Requires the [Blood](https://github.com/anomalyco/blood) toolchain (`v0.0.28`+) and Clang 16+:

```sh
blood test
blood check && blood lint
blood build -o bale
```
