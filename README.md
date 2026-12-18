# bobnet

**bobnet — the networking category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/asio | chriskohlhoff/asio | 18358e8d8161f7f998f8c495b1c32976f035bc81 |
| libs/libuv | libuv/libuv | 3d2c5a560f3a20c56a88efdcac93be21fe740596 |
| libs/curl | curl/curl | 86f88d4e0323930ddc5cc46c9c12f2588f3edb8e |
| libs/libzmq | zeromq/libzmq | 46493370217ac135246617fa2f6ac819d8b61bfc |
| libs/grpc | grpc/grpc | 8e8e22762b4c4969d5819a079d9d911dafd9adbe |
| libs/omnimesh | robertpelloni/omnimesh | b3ddc792569f591442525e61a219af59f845bf05 |

omnimesh is the in-house line (Dec 16 split).
