# Wayland overlays on Hyprland: layer shell, not coerced windows

Anything that floats over the desktop belongs on a `zwlr_layer_shell_v1` surface. Examples are a ring, a HUD, an OSD, a notice and a floating orb. An `xdg_toplevel` that Hyprland rules and `hyprctl` dispatches push into shape keeps fighting the compositor. It gets tiled, focused, bordered, animated and moved across workspaces. This note records the OpenLogi fix of 2026-12-11 and how it applies to Ouros.

## Incident: OpenLogi Actions Ring on ouros-station

The setup was Hyprland 0.57.2 on eDP-1 at scale 2, running `openlogi 0.9.0-1`, a GPUI app built on `gpui-pre-linux 0.3.4`.

What happened: the first ring press crashed the overlay. Every ring after the restart opened as an ordinary window, and Hyprland tiled and decorated it.

Journal (`journalctl --user -u openlogi-agent`):

```
ERROR wayland_backend: wp_viewport#53: error 1: Size was <= 0
thread 'main' panicked at khronos-egl-6.0.0/src/lib.rs:1173:27   (exit 101)
WARN  openlogi_overlay::platform::placement: no displays reported; falling back to a positioned Actions Ring window
```

### Root causes

1. **Zero-size viewport.** The ring is a layer surface anchored to all four edges with size 0×0, so the compositor chooses its size. Hyprland sends the preferred fractional scale before the first `configure`. That happens at integer scale 2 too. GPUI's `set_size_and_scale` then calls `wp_viewport.set_destination(0, 0)`. That is a protocol error, and it ends the whole Wayland connection. Upstream references: OpenLogi #1989, open PR #2070, and zed-industries/zed#61368.
2. **No displays at startup.** GPUI's Wayland client adds an output to `cx.displays()` only after it has dispatched that output's `wl_output.done`. The restarted overlay handled the pending invocation before that point. It saw an empty display list and fell back to a positioned `WindowKind::PopUp`, which is an `xdg_toplevel`, so Hyprland tiled it. On Wayland, `primary_display()` is always `None`.

### Fix

The fix is on ouros-server in `01_Code/OpenSource/OpenLogi`, branch `station/hyprland-floater`, which is v0.9.0 plus two commits:

- `1f7629e2`: vendor `gpui-pre-linux 0.3.4` into `vendor/gpui-pre-linux` without changes. In the workspace `Cargo.toml`, add `exclude = ["vendor"]` and `[patch.crates-io] gpui-pre-linux = { path = "vendor/gpui-pre-linux" }`.
- `36cc1af3`:
  - **Guard:** in `vendor/gpui-pre-linux/src/linux/wayland/window.rs` `set_size_and_scale`, call `set_destination` only when width > 0 and height > 0. The `configure` that delivers the real size calls back into this function and sets the destination then.
  - **Placement:** in `crates/openlogi-overlay/src/platform/placement.rs`, when Wayland reports no displays, first try a layer surface with `display_id: None`. The compositor then puts it on its current output. The positioned toplevel remains the fallback for compositors without layer shell, such as GNOME.
- Hyprland: `~/.config/hypr/looknfeel.lua` on the station contains
  `hl.layer_rule({ match = { namespace = "^(openlogi-action-ring|openlogi-notice)$" }, no_anim = true, animation = "none" })`.
  Without it, Hyprland's fade delays the ring and keeps it on screen after it closes.

Build and delivery:

- `cargo build --locked --release -p openlogi-overlay` on ouros-m4 in `~/Build/OpenLogi`. `cargo test --locked --release -p openlogi-overlay` passed 68 tests.
- `~/Build/openlogi-pkg/PKGBUILD` repacks the upstream `openlogi-v0.9.0-linux-arm64.pkg.tar.zst` with only `usr/bin/openlogi-overlay` replaced. The result is `openlogi 0.9.0-1.1`, installed on the station with `sudo pacman -U`. The agent binary is byte-identical to upstream.
- Rollback: `sudo pacman -U` the upstream package. Any upstream `0.9.1` supersedes `0.9.0-1.1`.

## Rules for GPUI overlays on Wayland

1. **Overlay means layer surface.** Use `WindowKind::LayerShell` with `Layer::Overlay` (or `Top`) and an explicit `namespace`. Use `KeyboardInteractivity::None` unless the surface takes typing. Pointer-placed full-screen surfaces anchor to all four edges with `exclusive_zone: -1` and position content from the pointer-enter coordinates. Corner HUDs anchor to two edges and use a margin.
2. **Don't place overlays by display.** `primary_display()` is `None` on Wayland, and `displays()` can be empty right after startup or during an output hotplug. Pass `display_id: None` and let the compositor choose. Don't use a global cursor position from `XQueryPointer` either: under Wayland it is stale (OpenLogi #1210).
3. **Guard the viewport.** Any GPUI fork that creates layer surfaces must never send `set_destination` with a size ≤ 0.
4. **Hyprland side.** Add one `hl.layer_rule` per overlay namespace with `no_anim = true, animation = "none"`. Never fake an overlay with window rules plus `move`, `resize` or `focus` dispatches.
5. **Keep the toplevel only as a fallback.** Use it when `LayerShellNotSupportedError` comes back. That refusal is permanent for the process.

## Ouros: where the same fix applies

Checked against `/home/algorithm/01_Code/projects/Ouros` at `ed59aa4d1`. These are findings from reading the code; none has been tested at runtime.

- **`vendor/gpui` (gpui 0.2.2) has no layer-shell support.** There is no `layer_shell` in `src/platform/linux/wayland/`. Port it from `gpui-pre-linux 0.3.4`, which is in `~/.cargo/registry/src/*/gpui-pre-linux-0.3.4`. The pieces to port:
  - `src/linux/wayland/layer_shell.rs` and the `gpui::layer_shell` option types
  - the `layer_shell` global in `client.rs`
  - `WaylandSurfaceState::LayerShell` in `window.rs`, which creates the layer surface, handles its configure and closes it
  - the guard from rule 3. Ouros sets the viewport destination in `draw()` from `state.bounds`, and a fully anchored layer surface's bounds are 0×0 until its first `configure`.
- **The floating voice orb can't open on Wayland.** `crates/ouros-ui/src/nebula.rs` `open_floating` starts with `cx.primary_display()?`, which is always `None` on Wayland, so it returns before opening anything. If it got further it would open a `WindowKind::PopUp` toplevel. The target is a layer surface anchored `BOTTOM | RIGHT`, with `FLOAT_MARGIN` as its margin, `Layer::Overlay`, no keyboard, and `display_id: None`.
- **Launcher display lookup.** `crates/ouros-ui/src/lib.rs` `active_launcher_display` falls back to `primary_display()`, which yields nothing on Wayland whenever `launcher_window::active_display_id()` doesn't match.
- **Launcher window (`com.ouros.gpui.dev`).** It is an `xdg_toplevel` placed by about 550 lines of Hyprland Lua: `script/ouros-gpui-hyprland.lua`, installed as `~/.config/hypr/ouros-gpui.lua`. That Lua resizes and moves it, focuses it, toggles a special workspace and adds float rules. This is the same fight with the compositor. Whether it should become a layer surface is a design decision under `docs/ONE_WINDOW.md`, because it is the one retained window and takes the keyboard. Making it one would need `KeyboardInteractivity::Exclusive` or `OnDemand`. The floating orb and any HUD or OSD are clear cases for a layer surface.
- **Hyprland rule.** `~/.config/hypr/bindings.lua` already has `no_anim` for the `ouros` layer namespace. New overlay namespaces need to be added to that rule.

## Checks for each iteration

- `rg -n 'primary_display\(\)|WindowKind::PopUp' crates`: every hit on a Linux path needs a layer-shell route or a fallback that doesn't depend on displays.
- With the overlay showing, the namespace is listed in `hyprctl layers -j` and is absent from `hyprctl clients -j`.
- `journalctl --user` has no `wp_viewport` or `Protocol error` lines.
- Test at scale 2 and at a fractional scale such as 1.25. Also open the overlay within a second of process start, which is the case with no displays yet.
