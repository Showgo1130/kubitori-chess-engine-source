# Kubitori Chess — engine corresponding source

This repository provides the complete corresponding source code for the
chess engine binary distributed with the **Kubitori Chess** app
(Android / iOS, by goshow studio), as required by the GNU General
Public License version 3 (GPLv3).

It contains engine source only. It does not contain the Kubitori Chess
application source, and no application license is granted by this
repository.

## What is shipped in the app

The app bundles the **lite, single-threaded WebAssembly build of
Stockfish.js 19.0.1**, unmodified, as two files:

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `stockfish-19-lite-single.js` | 28,360 | `2ecba87750dc4dbd47085c1975610980f0cedba87ebab2e47a91f43ba5c3404c` |
| `stockfish-19-lite-single.wasm` | 1,845,971 | `ee4f115bdb2d32cadf96cada104a05b5ec257d7ad6f57582190b49bc71f096de` |

The `.wasm` file is byte-for-byte identical to the official release
asset of the upstream project (see below). The `.js` glue file carries
the upstream license header; its code is otherwise the release build.

The engine runs as a **separate program** in its own Web Worker inside
the app's board page. The app communicates with it only through UCI
text messages. No app code is linked or compiled into the engine, and
no closed-source SDK is combined with it.

## Upstream provenance

- Project: **stockfish.js** by Nathan Rugg / Chess.com, LLC
  - Repository: https://github.com/nmrugg/stockfish.js
  - Release: **v19.0.1**
    (https://github.com/nmrugg/stockfish.js/releases/tag/v19.0.1)
  - Source commit: `0d5dd7944f88c817c07a26bc4fb1905d5f9c46d6`
  - npm package: `stockfish@19.0.1`
- Based on **Stockfish** © T. Romstad, M. Costalba, J. Kiiski,
  G. Linscott and other contributors
  (https://github.com/official-stockfish/Stockfish)
- Embedded NNUE evaluation network (lite):
  **`nn-61e7af4bb97d.nnue`** by Chris Bao (sscg13)
  - SHA-256: `61e7af4bb97d51eeeb25d322916f86513b5cd3a827ce189c98c6e31946f99e5b`
    (the file name is the first 12 hex digits of its SHA-256)
  - Provenance: https://tests.stockfishchess.org/nns?network_name=nn-61e7af4bb97d
  - Download: https://tests.stockfishchess.org/api/nn/nn-61e7af4bb97d.nnue
  - Declared as `EvalFileLiteName` in `upstream-stockfish.js/src/evaluate.h`

## Contents of this repository

- `upstream-stockfish.js/` — the complete upstream source tree at tag
  `v19.0.1` (commit above): Stockfish C++ source, Emscripten glue,
  `build.js`, `package.json`, AUTHORS, etc.
- `COPYING.txt` — the GPLv3 license text, as shipped in the app bundle.
- `BUILD.md` — how to rebuild the exact engine flavor.
- `nn-61e7af4bb97d.nnue` — the lite NNUE evaluation network embedded
  in the shipped wasm. The network file is not stored in the upstream
  git tree (upstream fetches it at build time), so it is included here
  at the repository root to make the corresponding source complete
  offline. Its SHA-256 matches the value above.
- `SHA256SUMS` — hashes of the shipped engine files and the network.

## License

The engine is licensed under the **GNU General Public License version
3** (see `COPYING.txt`); individual Stockfish source headers allow
GPLv3 or later. The NNUE network is distributed under the same terms.

Kubitori Chess is not affiliated with or endorsed by the Stockfish
project, Chess.com, or Nathan Rugg.
