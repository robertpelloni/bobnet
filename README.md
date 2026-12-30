# bobnet

**BDK category library — networking.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Async I/O, HTTP, messaging, and RPC references. Includes Robert's in-house omnimesh as a member.

## Reference submodules (6)

| Path | Source | Pin |
|---|---|---|
| libs/asio | https://github.com/chriskohlhoff/asio.git | 18358e8d8161f7f998f8c495b1c32976f035bc81 |
| libs/curl | https://github.com/curl/curl.git | 86f88d4e0323930ddc5cc46c9c12f2588f3edb8e |
| libs/grpc | https://github.com/grpc/grpc.git | 8e8e22762b4c4969d5819a079d9d911dafd9adbe |
| libs/libuv | https://github.com/libuv/libuv.git | 3d2c5a560f3a20c56a88efdcac93be21fe740596 |
| libs/libzmq | https://github.com/zeromq/libzmq.git | 46493370217ac135246617fa2f6ac819d8b61bfc |
| libs/omnimesh | https://github.com/robertpelloni/omnimesh.git | b3ddc792569f591442525e61a219af59f845bf05 |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
