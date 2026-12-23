# 03 — Wayland Automation (working name: **Keysmith**)

> AutoHotkey for modern Linux: hotkeys, hotstrings, key remapping, macros and window automation that work on Wayland as well as X11.
> **Language:** Rust

---

## 1. Summary

**Problem.** People coming from Windows rely on AutoHotkey. On Linux, AutoKey and AHK_X11 only work on X11. The Wayland options are separate pieces: `ydotool` (typing), `input-remapper` and `keyd` (remapping), `waykey`, and per-compositor config. Nothing combines hotkeys, a scripting language and window context ("only in Firefox") in one tool.

**Target user.** A power user, gamer, or someone doing repetitive office work, who wants to write small automation scripts and have them run on any desktop.

**Why Rust.** Low-latency input handling (every keystroke passes through it), an embeddable script engine (Luau through `mlua`: fast, with a built-in sandbox mode, and Lua-like syntax many users already know), and good crates for evdev, uinput, Wayland and D-Bus.

---

## 2. Scope

### MVP
- **Global hotkeys** on any compositor (they work at the evdev level).
- **Remapping**: key → key, key → combo, tap/hold dual-role keys (e.g. Caps = Esc on tap, Ctrl on hold).
- **Hotstrings**: `btw` → `by the way`, with Unicode output.
- **Scripts** in Luau: `send("...")`, `sleep(ms)`, `run("cmd")`, `clipboard()`, `on_hotkey("ctrl+alt+t", function() ... end)`.
- **Window context** (where the compositor allows): active window class and title, so rules can apply only in certain apps.
- **Tray app + script manager**: enable or disable scripts, reload, show errors.

### Later
- Window actions: activate, list, move or resize, on compositors that support them.
- Macro recorder (record keys and mouse → script; explicit sessions only, see §6.5).
- Pixel search and screen OCR through the screenshot portal.
- Converter for a subset of AHK v2 scripts (hotkeys, hotstrings, Send, Sleep, WinActive).
- Per-device rules (a macro pad separate from the main keyboard).

### Non-goals
- Full AHK compatibility (DllCall, COM and Win32 APIs have no Linux equivalent).
- Evading game anti-cheat systems.

---

## 3. Architecture

```
┌───────────────────── privileged side ─────────────────────┐
│ keysmith-inputd   (root system service, seat-checked)     │
│  ├─ reads /dev/input/event* (evdev), optional EVIOCGRAB   │
│  ├─ Matcher: hotkeys, remaps, hotstrings (state machine)  │
│  ├─ writes virtual device via /dev/uinput                 │
│  └─ unix socket (SO_PEERCRED-checked) ──────────────┐     │
└─────────────────────────────────────────────────────│─────┘
                                                      │ rules ↓ matches ↑ inject
┌───────────────────── user session ──────────────────▼─────┐
│ keysmith (engine, systemd user service)                   │
│  ├─ Rules: compiles script bindings, pushes them to inputd│
│  ├─ Script runtime: Luau (mlua), one sandbox per script   │
│  ├─ Typist: text → keycodes via xkbcommon (active layout) │
│  ├─ WindowBackend (trait) ──► GNOME | KWin | wlroots |    │
│  │                             Hyprland | Sway | X11      │
│  ├─ Clipboard: data-control protocol / portal / extension │
│  └─ Portals (ashpd): Screenshot, GlobalShortcuts          │
│ keysmith-ui (GTK4 tray + script manager)                  │
└───────────────────────────────────────────────────────────┘
```

**Why split privileges.** Reading every keyboard means keylogger power. Keep that power in a small daemon (`inputd`, about 3–4k lines, since it now holds the matcher). The engine pushes it a rule table (hotkeys, remaps, hotstring triggers), and inputd sends back only match IDs. The raw key stream never leaves inputd, so no script and no unprivileged process can log typing. All script logic still runs unprivileged.

---

## 4. Tech stack

| Crate / tool | Purpose |
|---|---|
| `evdev` | Reading devices, grabbing, creating the uinput virtual device |
| `xkbcommon` | Keysym ↔ keycode for the active layout; hotstring decoding |
| `mlua` (features `luau`, `vendored`, `async`, `send`) | Embedded Luau scripting. One benchmark measured Luau **10–20× faster than Rhai**, which interprets a syntax tree. Rhai is easier to embed but showed up as a bottleneck in real projects. Use Luau's sandbox mode plus a whitelisted standard library |
| `wayland-client`, `wayland-protocols`, `wayland-protocols-wlr` | foreign-toplevel, data-control |
| `zbus` | GNOME extension and KWin D-Bus backends |
| `hyprland` crate / raw socket, `swayipc` | Hyprland and Sway backends |
| `x11rb` | X11 backend |
| `ashpd` | XDG portals (Screenshot, GlobalShortcuts, RemoteDesktop) |
| `tokio` | Async runtime |
| `gtk4`, `libadwaita`, `ksni` | Script manager UI, tray icon |
| `notify` | Reload scripts on file change |

---

## 5. Project layout

```
keysmith/
├─ crates/
│  ├─ ks-inputd/        # privileged evdev/uinput broker
│  ├─ ks-proto/         # socket protocol (bincode frames)
│  ├─ ks-engine/        # matcher, typist, script host
│  │  └─ src/{matcher.rs, hotstring.rs, typist.rs, script/*.rs}
│  ├─ ks-window/        # WindowBackend trait + impls
│  │  └─ src/{gnome.rs, kwin.rs, wlr.rs, hyprland.rs, sway.rs, x11.rs}
│  └─ ks-ui/            # GTK4 manager + tray
├─ gnome-extension/     # small Shell extension exposing a window D-Bus API
├─ kwin-script/         # JS loaded via org.kde.kwin.Scripting
├─ data/systemd/*.service
└─ examples/*.luau
```

---

## 6. Key technical problems

### 6.1 Window information on Wayland
Wayland deliberately hides other clients' windows, so each backend implements the `WindowBackend` trait (`active() -> WindowInfo`, `list()`, `activate(id)`, `move_resize(id, rect)`, with optional capability flags):

| Compositor | Mechanism | Active window | Activate | Move/resize |
|---|---|---|---|---|
| GNOME | Bundled Shell extension exposing D-Bus | yes | yes | yes |
| KDE Plasma 6 | KWin script loaded via D-Bus `org.kde.KWin /Scripting loadScript(path, name)` → returns id → `/Scripting/Script<id>` `org.kde.kwin.Script.run`. The script calls back into our D-Bus service with `callDBus` on `workspace.windowActivated` | yes | yes | yes |
| wlroots family (river, labwc, Wayfire, niri; Sway/Hyprland also) | `zwlr_foreign_toplevel_management_v1` (v3) | yes (`activated` state) | request only, not guaranteed | no |
| COSMIC | own `cosmic-toplevel-management` protocol | later | later | later |
| Hyprland | IPC socket (`activewindow`, `dispatch`) | yes | yes | yes |
| Sway | i3 IPC (`swayipc`) | yes | yes | yes |
| X11 | EWMH via `x11rb` | yes | yes | yes |

Notes from validation:
- **KWin:** there's no direct return value from a script. Use the `callDBus` callback (cleaner than reading the script's `js:` lines from the journal). The object paths and the JS API (`workspace.activeWindow`, `windowActivated`) differ in Plasma 5, so support Plasma 6 only. Unload by name before re-loading. PIDs arrive as D-Bus int32. Debug with `plasma-interactiveconsole --kwin` and `journalctl --user-unit=plasma-kwin_wayland`. Prior art: `kdotool`.
- **wlr protocol:** supported by Hyprland, Sway, niri, labwc, river, Wayfire and phoc; **not** by Mutter, KWin, COSMIC, Weston or GameScope. It has no move or resize request (only maximize, minimize, fullscreen, activate, close). niri treats it as privileged and refuses sandboxed clients. `ext-foreign-toplevel-list-v1` can only list windows (no focus state, no activate). For move and resize, use the compositor IPC (`swayipc`, Hyprland socket).
- Prefer the IPC backends on Sway and Hyprland (full features); use the wlr backend for the rest.

Detect the backend from `XDG_CURRENT_DESKTOP` and the available globals. Scripts can check `window.supports("move")` and degrade gracefully.

### 6.2 Typing text correctly on any keyboard layout
- uinput sends **keycodes**, not characters. Use xkbcommon with the user's active layout to find the keycode and modifiers for each character.
- For characters the layout can't produce (emoji, CJK): put the text on the clipboard, send Ctrl+V (or Ctrl+Shift+V in terminals), then restore the old clipboard.
- Layout changes: re-read the layout via the compositor (KDE/GNOME D-Bus, or the `wl_keyboard` keymap event) when it changes.

### 6.3 Hotkeys without double-firing
- Default **passive mode**: read events without grabbing. Hotkeys fire, and the app also sees the key. Fine for unused combos.
- **Grab mode** for remaps: `EVIOCGRAB` the physical keyboard and re-emit everything through the uinput device, minus the consumed keys. Add a 1-key panic escape (e.g. hold Esc+Backspace for 3 s) that releases all grabs.
- Alternatively, register non-conflicting combos via the `GlobalShortcuts` portal and need no privileges for them. Availability: the portal API has existed since xdg-desktop-portal 1.16; GNOME's backend arrived in **GNOME 48** (missing on GNOME 46/47, e.g. Ubuntu 24.04); KDE supports it. GNOME shows a consent dialog on the first bind.
  - **App ID required:** on xdg-desktop-portal ≥ 1.20 / GNOME 50, unsandboxed apps must resolve to an installed `.desktop` file or register through `org.freedesktop.host.portal.Registry`; otherwise the portal answers "An app id is required". Ship `io.github.keysmith.Keysmith.desktop` and call `Registry.Register` at startup.
  - The `Activated` signal carries no xdg-activation token yet (portal issue #1678), so focusing a window from a portal hotkey may not work.

### 6.4 Hotstrings
Keep a rolling buffer of decoded characters (evdev + xkbcommon) **inside inputd**. It is opt-in: the buffer exists only while at least one hotstring is loaded, and it's wiped on every reset. Reset it on Enter, mouse click, focus change (the engine signals this) or navigation keys. On a match, send N backspaces and then the replacement. Skip password fields by default when the backend can detect them (AT-SPI later).

### 6.5 Security
- `inputd` refuses socket peers whose UID doesn't match the active seat session (via logind).
- No `input` group membership: `inputd` runs as root, and the socket never carries raw key events, only rule matches. The one exception is the recorder (M8): an explicit, user-started session with a tray indicator, which stops on focus loss or after a timeout. **Built as:** only a physical Ctrl+Alt+Shift+R seen by inputd starts it (no socket message can, so a same-UID process can't start a keylogging session). inputd ends it after 60 s or 2000 keys whatever the client does, and the engine also ends it when the app class changes.
- No network access in any component. Scripts are sandboxed: Luau in sandbox mode with no `io`/`os` libraries (only time functions), no file or network access by default, and limits on instructions and memory through mlua's interrupt and memory-limit hooks.
  - **Tested (Nov 2026, mlua 0.11, vendored Luau)** with `StdLib::STRING | TABLE | MATH | OS` + `lua.sandbox(true)`. **Blocked:** `io.open`, `os.execute`, `os.remove`, `os.getenv`, `require`, `load`, `dofile`, `debug.*`, changes to the standard library ("readonly table"), a memory bomb (16 MB `set_memory_limit` → memory error), and an infinite loop (`set_interrupt` with a 100 ms deadline fired at 100.09 ms). **Allowed:** `os.time` and `os.clock` (intended), and `collectgarbage("count")` (harmless; `"collect"` is refused).
  - **Two findings acted on:** (1) `loadstring` is still available: remove it (`globals().raw_set("loadstring", Nil)` **before** `sandbox(true)`), since scripts can't reach anything new with it, but it's a needless door. (2) **Scripts that share one `Lua` state see each other's globals**: a global written by script A (or through `getfenv(0)`) was readable by script B and from a coroutine. So the engine runs **one `Lua` instance per script**: isolated by construction, with each instance's memory cap and interrupt applied separately.
  - **Capabilities** (`run`, `fs`, `http`) are declared in the script header and confirmed once by the user.
- The README states plainly that this tool can see all keystrokes.

---

## 7. Milestones

| # | Milestone | Exit criteria |
|---|---|---|
| M1 | inputd + passive hotkeys | `ctrl+alt+t → run("kgx")` works on GNOME, KDE and Sway; the socket carries only match IDs |
| M2 | Remaps + grab mode | Caps tap/hold works with no stuck keys over a 1-hour typing test |
| M3 | Typist + hotstrings | Correct output on US, DE, FR and IT layouts; Unicode fallback |
| M4 | Luau scripting API | 20 example scripts run; errors shown in the UI |
| M5 | Window backends (GNOME, KWin, Hyprland, Sway, wlr, X11) | `if window.class == "firefox"` works on each |
| M6 | GTK manager + tray | Enable, disable and reload scripts; logs view |
| M7 | Packaging | .deb, .rpm, AUR, with the inputd system service and user services |
| M8 | Recorder + AHK subset converter | Converts the top-20 AHK snippet patterns (done: `examples/ahk/top20.ahk`; recorder started only by a physical Ctrl+Alt+Shift+R, capped at 60 s / 2000 keys) |

---

## 8. Testing strategy
- **Unit:** matcher state machine (chords, tap/hold timing, sequences), hotstring buffer, character → keycode mapping per layout (fixture keymaps).
- **Integration (headless):** create a uinput "physical" test keyboard, run `inputd` + the engine, and read the virtual output device with evdev. Assert the event sequences. Runs in CI (needs `/dev/uinput`; use a VM runner).
- **Compositor matrix:** nested sessions for wlroots (`sway --headless`, labwc, niri) and Hyprland, plus GNOME 48+ and KDE Plasma 6 VMs, for the window backends. Also a GNOME 46 VM (Ubuntu 24.04 LTS) to check the fallback when the GlobalShortcuts portal is missing.
- **Script sandbox:** tests that escape attempts fail (`io`, `os.execute`, `require`, `loadstring`) and that an infinite loop in a hotkey callback is interrupted within 100 ms.
- **Soak test:** a 24 h synthetic typing run, watching for stuck modifiers and leaked grabs.

---

## 9. Packaging and distribution
- Native packages only (needs a root system service and `/dev/uinput`): `.deb`, `.rpm`, AUR, Nix.
- `inputd` ships as a hardened systemd system service (`ProtectSystem=strict`, `PrivateNetwork=yes`, `DeviceAllow=/dev/input/* /dev/uinput`). Users are never added to the `input` group.
- The GNOME extension is also published on extensions.gnome.org.
- **License:** GPL-3.0-or-later (engine); the extension and KWin script are GPL-2.0-or-later, to match the platforms.

---

## 10. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Per-compositor backends break with updates | Thin backends, capability flags, CI matrix, community maintainers per backend |
| Stuck keys or lost input in grab mode | Panic escape, watchdog that releases grabs if the engine stops responding |
| Seen as a keylogger | Privilege split, no network, open source, clear docs |
| Users expect AHK compatibility | Market as "AHK-like"; converter for common patterns only |
| Anti-cheat bans | Warning in docs; per-app disable list |
| KWin script API changes between Plasma versions | Plasma 6 only; version check at startup; JS kept in its own versioned file |
| Portal app-ID rules tighten further (GNOME 50+) | Ship a `.desktop` file, call `Registry.Register`; keep evdev hotkeys as a fallback |

---

## 11. Open questions
- ~~Rhai or Lua?~~ Decided: Luau through mlua, for speed and familiarity. Sandbox and interrupt hooks verified (§6.5).
- ~~`inputd` as root or via the `input` group?~~ Decided: root with seat checks, and no `input` group. inputd matches hotkeys and remaps itself and sends the engine only matched events, so the raw key stream never leaves inputd. Hotstrings are opt-in: their buffer lives in inputd and is wiped on Enter or a focus change.
- ~~RemoteDesktop portal as unprivileged mode?~~ Decided: not in v1.
- ~~COSMIC toplevel protocol in v1?~~ Decided: later, not v1.

---

## 12. Validation status (Nov 2026)

| Detail | Status | Source |
|---|---|---|
| GlobalShortcuts portal: GNOME 48+, KDE; app-ID requirement on GNOME 50 | ✅ Verified | [x-d-p-gnome NEWS](https://github.com/GNOME/xdg-desktop-portal-gnome/blob/main/NEWS), [GNOME Discourse](https://discourse.gnome.org/t/how-do-you-enable-disable-global-shortcuts-in-gnome-48/29119), [portal notes](https://github.com/aaddrick/claude-desktop-debian/blob/main/docs/learnings/wayland-global-shortcuts-portal.md), [portal #1678](https://github.com/flatpak/xdg-desktop-portal/issues/1678) |
| KWin script over D-Bus + `callDBus` callback (Plasma 6 paths) | ✅ Verified | [OpenMouse #59](https://github.com/OpenMouse-Project/OpenMouse-Bridge/issues/59), [KDE Discuss](https://discuss.kde.org/t/is-it-possible-to-get-a-return-value-from-a-kwin-script/12674), [clawd-on-desk #1246](https://github.com/rullerzhou-afk/clawd-on-desk/pull/1246) |
| wlr foreign-toplevel: no move or resize; compositor support list | ✅ Verified | [wayland.app](https://wayland.app/protocols/wlr-foreign-toplevel-management-unstable-v1), [protocol XML](https://github.com/swaywm/wlr-protocols/blob/master/unstable/wlr-foreign-toplevel-management-unstable-v1.xml), [wlr-utils](https://github.com/sjourdois/wlr-utils/blob/main/COMPATIBILITY.md) |
| Script engine: Luau via mlua over Rhai (speed) | ✅ Decided from benchmark | [Rhue benchmarks](https://github.com/Rhuelang/rhue), [HN](https://news.ycombinator.com/item?id=42768533) |
| AutoKey / AHK_X11 are X11-only; Wayland tools fragmented | ✅ Verified | [Garuda forum](https://forum.garudalinux.org/t/autohotkey-like-program-that-works-with-wayland/46987), [AlternativeTo](https://alternativeto.net/software/autohotkey/?p=2&platform=linux) |
| Luau sandbox in mlua blocks io/os/require/load/debug, memory and loop limits work | ✅ Tested locally. Fixes: remove `loadstring`; one `Lua` per script (shared state leaks globals) | Local test, mlua 0.11 + vendored Luau |
