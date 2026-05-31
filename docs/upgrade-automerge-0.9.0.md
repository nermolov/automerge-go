# Plan: Upgrade Go wrapper to automerge-rs `rust/automerge-0.9.0`

## Status

- **Done:** `deps/automerge-rs` submodule pointer bumped from `rust/automerge@0.5.0`
  (commit `b79a92a`) to `rust/automerge-0.9.0` (commit `3202266`).
- **Remaining:** Regenerate the C artifacts (header + static libs) on an M1 Mac and
  reconcile the cgo wrapper with the (small) C ABI delta below.

## Background: how the binding is wired

The Go package is a thin cgo wrapper over `automerge-c`:

- `deps/automerge-rs/` — git submodule with the Rust source, incl. `rust/automerge-c`.
- `automerge.h` (repo root) — the **generated** cbindgen header, checked in. It is
  *not* committed in the submodule; `deps/rebuild.sh` copies it out of the CMake
  build dir after building.
- `deps/libautomerge_core_{darwin,linux}_{amd64,arm64}.a` — prebuilt static libs,
  one per target, checked in and linked via cgo.
- `result.go` — holds the cgo directives (`#include "automerge.h"` and the per-target
  `#cgo ... LDFLAGS` lines). This is where the header/libs are consumed.
- `deps/deps.go` — empty package so `go mod vendor` keeps the `.a` files colocated.
- Wrapper surface calling C: `automerge.go`, `changes.go`, `counter.go`, `item.go`,
  `list.go`, `map.go`, `normalize.go`, `path.go`, `result.go`, `sync_state.go`,
  `text.go`, `value.go`.
- Tooling: `deps/rebuild.sh` (must run on an Apple-Silicon Mac; native arm64 build via
  `cmake`, the other three targets via `cross`+nightly, pinned `cross@0.2.4`) and
  `deps/test_all.sh` (runs `go test` across all four GOOS/GOARCH combos via Docker).

## Exact C ABI delta (0.5.0 → 0.9.0)

Derived from diffing the `#[no_mangle] pub extern "C" fn AM*` exports in
`rust/automerge-c/src` between the two tags (161 → 168 exported symbols).

### Added (8) — all the new cursor feature, purely additive
- `AMcursorBytes`, `AMcursorEqual`, `AMcursorFromBytes`, `AMcursorFromStr`,
  `AMcursorStr`
- `AMgetCursor`, `AMgetCursorPosition`
- `AMitemToCursor`
- Supporting: new `AM_VAL_TYPE_CURSOR` item type / `AMcursor` opaque struct.

### Removed (1) — **only potential breaking change**
- `AMsyncMessageChanges` (sync messages no longer expose decoded changes directly).

### Changed signatures
- `AMitemToDoc`: `value: *mut *const AMdoc` → `value: *mut *mut AMdoc`.
- `AMitemToMark`: dropped the explicit `'a` lifetime; C signature is effectively
  unchanged (`item, *mut *const AMmark` -> `bool`).

### Other (internal, watch for enum drift)
- Sizable internal churn in `result.rs`, `item.rs`, `items.rs`, `doc.rs`,
  `cursor.rs` (new). These are mostly internal Rust `From` impls, but the
  regenerated header must be diffed to confirm no `AM_VAL_TYPE_*` / `AM_OBJ_TYPE_*`
  / `AM_STATUS_*` enum integer values shifted (the wrapper hard-codes several:
  `AM_STATUS_OK`, `AM_STATUS_ERROR`, `AM_STATUS_INVALID_RESULT` in `result.go`,
  and item/obj-type constants in `value.go`/`normalize.go`).

## Confirmed impact on the wrapper

Both non-additive symbols **are** referenced by the wrapper (verified by grep):

1. **`AMsyncMessageChanges` — REMOVED. This is a real compile break.**
   - Used at `sync_state.go:105` in `func (sm *SyncMessage) Changes() []*Change`.
   - 0.9.0 sync messages no longer expose decoded changes off the message object.
   - This public method is **not exercised by the test suite** (the `.Changes()`
     calls in `automerge_test.go` are `Doc.Changes`, a different method), so the
     break is compile-time only, not test-coverage-protected.
   - **Remediation options** (pick during step 3):
     a. Remove `SyncMessage.Changes()` entirely (it's a niche inspection helper).
        This is an API removal from automerge-go's public surface — call it out in
        release notes.
     b. Re-implement it on top of what 0.9.0 still exposes. Inspect the new
        `sync/message.rs` (the diff shows ~20 lines removed there) and
        `rust/automerge-c` headers for a replacement accessor; if none exists,
        option (a) is the pragmatic choice.
   - Recommended: **option (a)** unless a consumer depends on it, since upstream
     deliberately dropped the capability.

2. **`AMitemToDoc` — signature changed, but likely no Go change needed.**
   - Used at `item.go:173`: `C.AMitemToDoc(i.cItem, &d.cDoc)` where `d.cDoc` is
     `*C.AMdoc` (`doc.go:36`).
   - The change was `*mut *const AMdoc` → `*mut *mut AMdoc`. cgo represents both
     `const AMdoc*` and `AMdoc*` as Go type `*C.AMdoc`, so `&d.cDoc` (a
     `**C.AMdoc`) should still type-check. **Verify at compile time**; only touch
     `item.go` if cgo complains.

Net: the upgrade is **"regenerate header + libs, rebuild, fix `SyncMessage.Changes`,
re-test"** — a small, well-scoped change rather than a sweeping rewrite.

## Step-by-step plan

### 1. Regenerate the C artifacts (on an Apple-Silicon Mac)
- Toolchain: `cargo`, `cmake`, Rust `nightly`, `cross@0.2.4`, Docker running.
- Run `deps/rebuild.sh` (full cross build) or `deps/rebuild.sh local` for a fast
  arm64-only iteration loop.
- This overwrites repo-root `automerge.h` and the four `deps/libautomerge_core_*.a`.

### 2. Diff the regenerated header
- `git diff -- automerge.h`. Confirm the cursor additions, the `AMsyncMessageChanges`
  removal, the `AMitemToDoc` qualifier change, and — importantly — that **no enum
  integer values shifted**. Reconcile any shifted constants in `result.go`,
  `value.go`, `normalize.go`.

### 3. Make it compile
- `go build ./...`, then the GOOS/GOARCH matrix.
- Fix `sync_state.go:105` (`SyncMessage.Changes`) per the chosen remediation above
  (recommended: remove the method, since `AMsyncMessageChanges` is gone upstream).
- Re-check `item.go:173` (`AMitemToDoc`); adjust only if cgo flags the pointer type.

### 4. Test
- `go test ./...` locally (arm64), then `deps/test_all.sh` for the full matrix
  (darwin amd64 + linux amd64/arm64 via Docker).
- Run `example_test.go`, `normalize_test.go`, `path_test.go`, `automerge_test.go`,
  and exercise `cmd/`.

### 5. (Optional) Expose the new cursor API
- After parity, optionally add Go bindings for cursors (`AMgetCursor`,
  `AMgetCursorPosition`, `AMcursorFromStr`/`Str`, `AMitemToCursor`) — e.g. a
  `Cursor` type plus `List`/`Text` methods to obtain/resolve stable positions.
  Keep this in a separate commit from the parity fix.

### 6. Land it
- Commit the regenerated `automerge.h` + the four `.a` files together with any
  wrapper fixes so no intermediate commit has a header/lib/wrapper mismatch.
- Update `README.md`/`doc.go` if a version is referenced.

## Risks / notes
- `rebuild.sh` hard-requires an Apple-Silicon Mac + Docker + network; it cannot be
  reproduced in the Linux CI/planning container, so step 1 is a manual prerequisite.
- The header is build-generated, so the authoritative breaking-change list only
  fully materializes after step 1; treat step 3 as iterative against the compiler.
- Keep regenerated binaries and wrapper changes in a single commit.
