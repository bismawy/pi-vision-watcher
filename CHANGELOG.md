# Changelog

## [Unreleased]

## [1.8.0] - 2026-12-07

### Changed
- Consolidate all extension state into one data directory `~/.pi/agent/pi-vision-watcher/` (respecting `$PI_CODING_AGENT_DIR`): config moves from `extensions/pi-vision-watcher.json` to `pi-vision-watcher/pi-vision-watcher.json`, the probe capability cache moves from `cache/pi-vision-watcher/capabilities.json` to `pi-vision-watcher/capabilities.json`, and error logs move from `logs/pi-vision-watcher/` to `pi-vision-watcher/logs/`. Legacy files are migrated automatically on first access; a fresh canonical file always wins over a legacy copy.

## [1.7.0] - 2026-11-29

### Added
- Live vision probe in the `/vision-model` picker: selecting a primary (`Space`) or fallback (`Tab`) first sends the tiny 2-band PNG probe. A passing model is accepted with its latency shown (`✓ primary · 420ms`, `✓ fallback 1 · 810ms`); a failing model is rejected in place with the upstream error and latency (`✗ error (180ms)`) so dead endpoints never enter the failover chain. In-flight probes abort on Esc/Enter.

### Changed
- Keybind legend style: dim brackets framing accent-soft key glyphs (`[Space] Primary`), labels and separators dim.

## [1.6.0] - 2026-11-28

### Removed
- Remove the false-vision name heuristics (`isKnownTextOnlyFalselyVision`) entirely. Vendors keep shipping multimodal variants inside families once labeled text-only (SWE-2.1, DeepSeek-V4.1-Flash, GLM-5.3-Flash), so static regexes were perpetually wrong. Vision capability now comes from: explicit `modelOverrides` → router `/models` per-endpoint modalities → the cached runtime 2-band PNG probe → registry `input`, with the HTTP-400 auto-heal self-correcting any model that still lies about image input.

## [1.5.0] - 2026-11-27

### Added
- Probe unknown and proxy-routed models lazily on first image with a tiny 2-band color PNG (`src/probe.ts`) and cache confirmed results on disk (`~/.pi/agent/cache/pi-vision-watcher/capabilities.json`, 14-day TTL). The probe detects both HTTP 400 rejections and silent image-stripping proxies across providers without hardcoded model lists.
- Add `/vision-watcher probe [provider/id|clear]` to re-test model vision capability on demand or clear the capability cache, and display the capability detection source in `/vision-watcher status`.

### Fixed
- Stop writing `modelOverrides.<id>.input = ["text"]` into `models.json` proactively from model-name heuristics on `session_start` and `model_select`. Write to `models.json` only after a real runtime image-unsupported error.
- Keep `routerCap.vision === false` ahead of runtime probes (so proxy-side vision bridges do not mask text-only models), let confirmed probe results override name heuristics, and narrow the fallback SWE regex so multimodal `SWE-2.1` (`swe-2-1`, `swe-2.1`) is no longer treated as text-only.
- Clear the in-memory description cache and warning deduplication set in `updateConfig()` so retries after changing `/vision-watcher` settings re-describe images with the new configuration.

## [1.4.1] - 2026-11-16

### Fixed
- Detect text-only models behind routing proxies (such as Magpie, 9router, and omnirouter) using router capabilities and expanded model-family heuristics, so `/vision-watcher` filters them out and `autoHandoff` routes images through the vision model on first send.
- Skip vision handoff when the active chat model is vision-capable, and only warn about an inactive handoff when the active chat model is text-only without a configured `visionModel`.
- Treat short HTTP 200 provider quota, billing, auth, and JSON error messages (`isSoftProviderErrorText`) as failures in `callVision` so `fallbackModels` failover triggers automatically.

## [1.4.0] - 2026-11-13

### Changed
- The `/vision-watcher` picker reads like the arnative providers dashboard. A header names the whole
  configuration in model names (`Primary`, `Fallback` chain, `Thinking` level) so the picked models stay
  visible even when their rows scroll out of view, instead of the old four-row status panel.
  The per-row checkbox is gone: the choice is single, so a box promised multi-select. Each row hugs its ref
  with a role marker instead: `✓ primary` in accent, `✓ fallback 1` in the primary tone, then the fact in
  parentheses (`(thinking off)`, `(no thinking)`) in dim. The primary row keeps the accent colour when it is
  not highlighted.
- `a` toggles async paste handoff and `r` resets the failover chain; `alt+a` / `ctrl+alt+a` and
  `ctrl+shift+r` stay as aliases. Letters are commands, so a bare key is free: only `/` hands the keyboard
  to the filter. The legend shows the new hints.
- `/` opens the filter; `enter` or `esc` closes it and keeps the query, so letters are commands again and a
  multi-word query such as `gemini 3.8` stays typeable. Typing already owns the key, so `space` toggles the
  primary whether or not a query is kept.
- The legend packs into rows that fit the frame and states each toggle next to its key (`[A] Async on`).
  A narrow row truncates the ref first, then the parenthetical, and only then the role marker.

## [1.3.1] - 2026-11-13

### Fixed
- An image batch no longer leaves as one oversized request body. Aggregator proxies cap the whole
  body (Remote Magpie answers HTTP 413 near 1 MB), and that failure cost every description in the
  batch. An image above the budget is re-encoded down first, and the rest are grouped into
  sequential calls that each fit `maxRequestBytes` (default `700000`; `0` disables splitting).
- A provider that rejects an image for a text-only model with a "can't see images" error now triggers
  the existing text-only recovery. The model is marked text-only and its images hand off on the next
  turn, rather than the rejection being logged as an unrelated failure.

## [1.3.0] - 2026-10-24

### Changed
- The `/vision-watcher` picker adopts the pi-arnative providers model-list style: rows render a checkbox
  (`[x]` accent when the row is the primary, `[ ]` dim otherwise) instead of a trailing `✓`, labels are the
  bare `provider/id` ref (no `[provider]`/`✦` badges; unselected rows sit in muted), and a scrolled list
  announces hidden rows with `↑ N more` / `↓ N more` lines instead of `(cursor/total)`. The search field and
  the footer sit flush in the frame's one-space pad with no prefix of their own, like the providers screen.
  Fallback members keep the `⇆` mark.

## [1.2.0] - 2026-10-21

### Changed
- **Breaking:** the thinking ladder moves from `ctrl+shift+t` to `shift+tab`. `ctrl+shift+t` opens a new tab in Windows
  Terminal and GNOME Terminal and is Pi's `app.session.tree`; `shift+tab` is one sequence (`ESC [ Z`) on every terminal and
  is Pi's own thinking-cycle key.
- **Breaking:** the failover chain toggle moves from `ctrl+enter` to `tab`. Some terminals maximise the window on `ctrl+enter`, and
  without the kitty keyboard protocol it cannot be told from `enter`. `tab` is one byte on every terminal and OS.
  `ctrl+enter` no longer does anything in the picker.
- The reasoning warning in the picker reads `Warning:` instead of `⚠`, which some terminals draw as a
  two-cell emoji that pushes the frame wall out of line.
- The `/vision-watcher` picker draws the arnative rounded frame (`╭ ╮ ╰ ╯ │`) instead of full-width `─` rules. Rows
  are truncated to `width - 4`, and narrow widths degrade without drawing past the screen.
- The frame border uses the arnative soft tier: a declared `accentSoft` when the theme carries one, otherwise
  a colour derived from `borderAccent` (OKLCH L 0.82, chroma x0.18, hue kept), and `accent` when the theme
  exposes no resolvable colour. `theme.fg("accentSoft")` is never called, so pi 1.2+ themes cannot throw.
- The selected row keeps its `→` marker in `accent`; the model id takes the soft tier in bold instead of
  full `accent`.
- The frame border follows the session thinking level via `theme.getThinkingBorderColor(level)`, the same colour Pi gives its editor border. The derived soft tier and `accent` stay as fallbacks when no level is available.
- The picker detail pane is an arnative status table: `Label · STATUS | detail`, the label column padded so every
  `·` divider sits in one column, one status word per row (`ON`/`OFF`, green when on, grey when off), and long details
  wrap under their own column. The fallback chain shows its order with `→` and its cap as `(max 3)`.
- The picker legend leads with `[↑↓] Move` so the navigation keys are the first hint on the strip.

## [1.1.0] - 2026-10-05

### Changed
- **Breaking:** rebind four picker chords that collided with OS, terminal, readline and Pi
  shortcuts. VTE (GNOME Terminal) closes the window on `ctrl+shift+q`, and POSIX tty flow
  control swallows `ctrl+q`, so the previous bindings were unusable or destructive on Linux:
  - `ctrl+q` → `ctrl+enter` (failover chain toggle)
  - `ctrl+shift+q` → `ctrl+shift+r` (reset failover chain)
  - `ctrl+a` → `alt+a` · `ctrl+alt+a` (async paste handoff)
  - `ctrl+t` → `ctrl+shift+t` (thinking ladder)
- Vision and failover markers now use single-cell glyphs (`✦`, `⇆`) instead of emoji, which
  are double-width and broke column alignment. The symbols in the detail pane carry the same
  colour as the badges they explain.
- Detail pane labels read `Vision-capable ✦ :` / `Fallback ⇆ :` and the async row prints its
  own chord beside the state.
- `package.json` `description` now leads with the README tagline, per the `/arnative-pi`
  manifest standard — `pi.dev/packages` renders this field verbatim as the package card
  description. (Previously staged as `[Unreleased]` in PR #1.)

### Added
- `alt+↑` / `alt+↓` reorder the highlighted model; the failover chain follows list order and
  the `None` row stays pinned first.

### Fixed
- Pressing `enter` while a filter was active silently saved the previously selected primary,
  which the user could not see in the filtered list. `enter` now adopts the highlighted match.
- Removed the `f2` binding from the README; it was documented but never implemented.

### Notes
- The three `ctrl+` chords are no-ops on legacy terminals that do not speak the Kitty Keyboard
  Protocol (no wrong action fires). They work on Windows Terminal/conhost, X11, macOS, tmux
  and SSH.
- `ctrl+alt+a` is the international-layout-safe half of the async chord, where AltGr occupies
  `alt+a`.

---

## [1.0.15] - 2026-09-28

### Added
- Standard `CHANGELOG.md` tracking repository release history according to Keep a Changelog.
- Added `dev` script (`pi --extension ./vision-watcher.ts`) to `package.json` for live local testing without installation.

### Changed
- Refreshed README presentation layout, badge aesthetics, and structure to match the standard `pi-arnative` specification.
- Streamlined README commands and shortcuts tables, tightened bullet copywriting, and repaired link icon character.
- Standardized README tagline (`Intelligent vision watcher. Connected models. Zero workflow interruption.`) and `package.json` description to use vision watcher identity.
- Refreshed package keywords and repository topics to focus on vision-watcher, image-describer, and failover capabilities (purged legacy handoff tags).
- Standardized README banner image to full-width responsive `<img width="100%">` matching `pi-jev-eye`.
- Updated `pi.image` manifest URL to `assets/banner.webp`.
- Registered `CHANGELOG.md` and `LICENSE` in `package.json` `"files"` packaging list.

### Fixed
- Fixed model picker detail pane hanging wrapped values and aligned filter input field with the list gutter.

---

## [1.0.14] - 2026-09-22

### Changed
- Tightened picker header by removing empty spacing between top border and dialog title.
- Updated picker footer legend to use clean `[Key] Action` layout with colored accent highlighting for model counter.

---

## [1.0.13] - 2026-09-22

### Added
- Added `ctrl+shift+q` shortcut to reset the entire fallback model chain in one keystroke.

### Changed
- Polished picker footer spacing and legend descriptions.

---

## [1.0.12] - 2026-09-22

### Added
- Footer key legend in the interactive picker with clear separator formatting.

---

## [1.0.11] - 2026-09-12

### Added
- In-picker failover chain configuration (`ctrl+q` / `f2`) with real-time preview in the detail pane.
- Auto-healing and detection for GLM 4/5 false-vision and provider HTTP 400 errors.

### Changed
- Major model picker architecture overhaul with connected-only provider credentials filtering.

---

## [1.0.0] - 2026-08-21

### Added
- Initial standalone release of `pi-vision-watcher` providing intelligent vision handoff to text-only coding models in Pi.
## [Unreleased]

## [1.8.0] - 2026-12-07

