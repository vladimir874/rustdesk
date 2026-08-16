# RustDesk: where things live and what fans out

Read this before reviewing an idea against this codebase. Everything here has been
verified against the tree; line-level details drift, so confirm the specific symbol
with `Grep` before you cite it.

## Contents

- [Orientation](#orientation)
- [The submodule trap](#the-submodule-trap)
- [Changes that fan out further than they look](#changes-that-fan-out-further-than-they-look)
- [Platform matrix](#platform-matrix)
- [House rules that shape the design](#house-rules-that-shape-the-design)
- [Cost signals](#cost-signals)

## Orientation

| Area | Path | Notes |
|---|---|---|
| Rust core | `src/` | app entry `src/core_main.rs`, `src/lib.rs` |
| Controlled side (server) | `src/server/` | audio, clipboard, input, video, network |
| Controlling side (client) | `src/client.rs`, `src/client/` | ~4.3k lines in `client.rs` alone |
| Connection handling | `src/server/connection.rs` | ~7.4k lines — the busiest file in the repo |
| Signalling / relay | `src/rendezvous_mediator.rs` | protocol with rustdesk-server |
| Platform code | `src/platform/` | `windows.rs`, `linux.rs`, `macos.rs` + `macos.mm`, `windows.cc` |
| Shared UI logic | `src/ui_interface.rs`, `src/ui_session_interface.rs`, `src/ui_cm_interface.rs` |
| Flutter FFI surface | `src/flutter_ffi.rs` | ~330 exported fns; the Rust↔Dart boundary |
| Flutter UI | `flutter/lib/` | `desktop/`, `mobile/`, `web/`, shared in `common/` + `models/` |
| Legacy Sciter UI | `src/ui/` | **deprecated** — don't extend it; new UI work goes to Flutter |
| Translations | `src/lang/` | 52 files, `template.rs` is the master key list |
| Screen capture | `libs/scrap/` | per-platform capture backends |
| Input simulation | `libs/enigo/` | vendored/forked |
| Clipboard | `libs/clipboard/` | |
| Config, proto, shared utils | `libs/hbb_common/` | **git submodule — see below** |

## The submodule trap

`libs/hbb_common` is a git submodule (`.gitmodules` → `rustdesk/hbb_common`) and is
**empty in a fresh clone**. That directory holds `src/config.rs` (every option in the
product) and the protobuf definitions — i.e. the two files most ideas need to touch.

If you go to read them and the directory is empty, that is the cause. Initialise it:

```bash
git submodule update --init --recursive
```

Two consequences worth telling the user about when an idea lands there:

- Changes to config keys or the wire protocol are **changes to a different repository**
  with its own PR and its own review. That is a real cost, and it is invisible from
  this tree. Factor it into the effort estimate.
- Don't infer the contents of `config.rs` from memory. Read it, or say you couldn't.

## Changes that fan out further than they look

These are the four shapes where a "small" idea reliably turns into a ten-file diff.
Spotting the fan-out early is most of the value of the review.

### Adding a user-visible option

An option is never one line. The full path is roughly:

1. Key + default in `libs/hbb_common/src/config.rs` *(submodule — separate PR)*
2. Read/write through `src/ui_interface.rs` (`get_option` / `set_option` /
   `get_local_option`, around lines 163–422)
3. Exposure to Dart in `src/flutter_ffi.rs`
4. The consuming logic, usually in `src/server/` or `src/client.rs`
5. UI control in `flutter/lib/desktop/pages/` and/or `flutter/lib/mobile/pages/`
6. Language keys (below)

Before proposing a new option, check whether an existing key already covers it —
`config.rs` is long and the answer is often yes. Also ask whether the behaviour needs
to be an option at all; every toggle is permanent surface area.

### Touching the Rust↔Dart boundary

`flutter/lib/generated_bridge.dart` is **generated**, not hand-written — produced from
`src/flutter_ffi.rs` by `flutter_rust_bridge_codegen` (pinned at `=1.80` in
`Cargo.toml`; the invocation is in `build.py:178`). Never edit it by hand; add the
function to `src/flutter_ffi.rs` and regenerate.

The catch: **web does not use the generated bridge.** `flutter/lib/web/bridge.dart` is
a separate, hand-maintained JS-backed mirror of the same surface. A new FFI function
that isn't mirrored there breaks the web build. Always call this out when an idea adds
to the FFI surface — it's the single most commonly missed step in this repo.

### Changing the wire protocol

Message definitions live in the `hbb_common` submodule. Any change is a compatibility
question first and a code question second: an old client will talk to a new server and
vice versa. New fields must be optional and degrade cleanly; removing or repurposing a
field is a breaking change. If an idea needs a protocol change, say so in the verdict —
it moves the work from "an afternoon" to "a release cycle".

### Adding UI text

Per `AGENTS.md`: append the key to `src/lang/template.rs` with `""`, then to **every**
`src/lang/*.rs` file (52 of them) — translated where you can, `""` where you can't.
New keys are the English display text in sentence case (`Use ID whitelisting`), so they
usually need no `en.rs` entry; add one only when display text must differ from the key.
Never edit `template.rs` during translation work, and never touch existing non-empty
translations.

## Platform matrix

An idea that works on one platform usually needs an answer for the rest, and "it
doesn't apply there" is a perfectly good answer — as long as it's stated rather than
skipped.

- **Windows** — `src/platform/windows.rs` + `windows.cc`; the service/UAC/session-switch
  logic lives here and is the most intricate platform path.
- **Linux** — `src/platform/linux.rs`, plus `linux_desktop_manager.rs` and
  `gtk_sudo.rs`. X11 vs Wayland is a real fork in behaviour; capture and input differ
  substantially. Assume nothing works on Wayland until checked.
- **macOS** — `src/platform/macos.rs` + `macos.mm` + `delegate.rs`; permission prompts
  (screen recording, accessibility) gate most capabilities.
- **Android / iOS** — gated with `#[cfg(target_os = "android")]` / `"ios"` throughout
  `src/` (400+ sites), UI in `flutter/lib/mobile/`. Mobile is controlling-side-first;
  controlled-side support is limited.
- **Web** — `flutter/lib/web/`, with its own bridge (above). Anything needing native
  APIs simply cannot work here.

Per `AGENTS.md`, platform-specific logic belongs in `src/platform/`, in self-contained
functions with `use` statements inside the function body so shared import blocks don't
churn. Call sites in shared files (`src/tray.rs`, `src/core_main.rs`,
`src/server/connection.rs`) should be one-line hooks.

## House rules that shape the design

`AGENTS.md` is not style advice here — it constrains which designs are acceptable, so
factor it into the recommendation rather than bolting it on at the end.

- **Smallest valid diff; additive over restructuring.** The ideal fix adds lines and
  modifies none. Do not extract or reshape existing code just to make room for new
  code — look for the mechanism that leaves existing lines untouched. A design that
  requires refactoring a shared function is, in this repo, a more expensive design, and
  should be compared against one that doesn't.
- **No `unwrap()` / `expect()`** in production code (tests and lock acquisition
  excepted). Prefer `Result` + `?`. Never swallow errors silently.
- **Tokio**: a runtime already exists. Never nest runtimes, never `block_on` inside
  async, never hold a lock across `.await`, never `std::thread::sleep` in async code.
  Blocking work goes to `spawn_blocking` or a dedicated thread. Async correctness is
  the most common source of real bugs in review here — check it explicitly whenever an
  idea adds concurrency.
- Avoid gratuitous `.clone()`; prefer borrowing. Don't add dependencies unless needed.
- Don't refactor unrelated code and don't make formatting-only changes.

## Cost signals

Rough calibration when estimating effort, so estimates aren't uniform mush:

- **Hours** — logic inside one existing Rust module; a Flutter-only UI change; filling
  language keys.
- **Days** — a new option end to end; a new FFI function (with the web mirror); a change
  landing in `connection.rs` or `client.rs`, where the size of the file means the risk
  is in the interactions, not the diff.
- **Weeks / release cycle** — anything crossing the `hbb_common` submodule, especially
  the protocol; anything needing a new capture or input backend; anything that must be
  built and verified separately on three desktop platforms.

Building is also non-trivial: `build.py`, vcpkg dependencies, and the Flutter toolchain
mean "just try it" is not free. Prefer verification steps scoped to what changed
(`cargo check`, a targeted `cargo test`, `flutter analyze`) over a suggestion to do a
full build, unless a full build is genuinely what the change requires.
