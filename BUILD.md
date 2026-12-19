# Rebuilding the shipped engine

The app ships the **lite, single-threaded** flavor of Stockfish.js
19.0.1. To rebuild it from the source in `upstream-stockfish.js/`:

## Prerequisites

- Node.js and npm
- GNU Make and a C++ toolchain supported by upstream
- **Emscripten 6.0.9** (the version pinned by upstream `build.js`;
  install with `emsdk install 6.0.9 && emsdk activate 6.0.9`)
- Terser 5.51.2 (pinned in `package.json` devDependencies)

## Steps

```sh
cd upstream-stockfish.js

# 1. Place the lite NNUE network where the build expects it.
#    Download: https://tests.stockfishchess.org/api/nn/nn-61e7af4bb97d.nnue
#    SHA-256 must be:
#    61e7af4bb97d51eeeb25d322916f86513b5cd3a827ce189c98c6e31946f99e5b
cp /path/to/nn-61e7af4bb97d.nnue src/

# 2. Install build dependencies (Terser).
npm ci --ignore-scripts --no-audit --no-fund
#    (or: npm install --ignore-scripts)

# 3. Build the exact flavor shipped in Kubitori Chess.
node build.js --lite --single-threaded --no-split --strict-em-check

# 4. Verify the outputs.
sha256sum src/stockfish-19-lite-single.js src/stockfish-19-lite-single.wasm
```

Expected output hashes are recorded in `../SHA256SUMS`. The `.wasm`
produced by the official release matches
`ee4f115bdb2d32cadf96cada104a05b5ec257d7ad6f57582190b49bc71f096de`.
Byte-for-byte reproducibility across different build environments is
not guaranteed by upstream; the recipe above is the exact source and
build inputs used for this flavor.
