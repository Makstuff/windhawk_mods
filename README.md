# My Windhawk Mods

A collection of standalone [Windhawk](https://windhawk.net/) mods for Windows 11:

1. **[`vertical-taskbar-launcher-grid.wh.cpp`](vertical-taskbar-launcher-grid.wh.cpp)** — *Vertical Taskbar Multi-Column App Grid*
2. **[`edge-volume-scroll.wh.cpp`](edge-volume-scroll.wh.cpp)** — *Screen Edge & Taskbar Volume Scroll*
3. **[`taskbar-clock-clear-notifications.wh.cpp`](taskbar-clock-clear-notifications.wh.cpp)** — *Clear notifications on middle click*

---

## 1. Vertical Taskbar Multi-Column App Grid

> Thanks to AI I finally put together my dream taskbar configuration. It has multiple columns for app buttons at the top and one window stack below. Code is a vibecoded mess of course, but at least everything looks perfect to me from the outside, drag and drop is fully working and it is customizable by a set of options.

![Vertical Taskbar Multi-Column App Grid](screenshot.png)

### Highly Recommended Pairing

- **[Taskbar tray icon spacing and grid](https://windhawk.net/mods/taskbar-notification-icon-spacing)** — **Highly recommended** alongside this mod for the compressed system tray shown in the screenshot (suggested: **5–6 icons per row**, e.g. `Tray icon rows: 6`, `Tray icon width: 26`).
- **[Disable grouping on the taskbar](https://windhawk.net/mods/taskbar-grouping)** — Set to **Pinned items remain in place** (`keepInPlace`).

### Features

- **Multi-Column Launcher Grid (Top)**: Places **Start** in the top-left cell `(row 0, col 0)`, followed by pinned app launchers flowing across 4 columns by default (configurable `1–8`). Outer top/left/right gaps move icons visually inward while keeping click hitboxes flush to the screen edges and top-left corner.
- **1-Column Stacked Windows (Below)**: Open/running window buttons stay in a single full-width column directly below the launcher grid with full window titles and icons, cleanly hiding the side running/progress indicator bars (`hideWindowIndicators`).
- **Full Drag-and-Drop & Hover Tooltips**: Supports 2D reordering of pinned grid icons (with Start locked in the corner), 1-column reordering of running windows, jump-list alignment, and per-cell hover tooltips.

### Default Settings

| Setting | Default | Description |
| --- | --- | --- |
| `launcherColumns` | `4` | Columns for Start + app launcher buttons (`1–8`). |
| `launcherRowHeight` | `38` | Row height in px (`24–80`, or `0` for `42 px` fallback). |
| `gridTopGap` | `0` | Visual outer gap in px at the top edge (`0–32`); hitboxes stay flush to the top edge. |
| `gridBottomGap` | `6` | Vertical gap in px below the launcher grid (`0–32`). |
| `gridLeftGap` | `3` | Visual outer gap in px at the left edge (`0–32`); hitboxes stay flush to the left edge. |
| `gridRightGap` | `6` | Visual outer gap in px at the right edge (`0–32`); hitboxes stay flush to the right edge. |
| `includeSystemButtonsInGrid` | `true` | Include compact Task View / icon-only Search buttons after Start. |
| `hideWindowIndicators` | `true` | Hide side running-state handle bars and app progress bars. |

---

## 2. Screen Edge & Taskbar Volume Scroll

> An alternative mouse wheel volume changer that triggers on all screen edges and not only the task bar.

### Features

- Adjust master volume with the mouse scroll wheel over the **taskbar** and/or along any enabled **Top**, **Bottom**, **Left**, or **Right** screen edge (multi-monitor aware).
- Configurable edge trigger thickness (`1–64 px`), volume step (`1–20%`), middle-click mute toggle, Windows volume OSD display, and fullscreen suppression.
- Uses a dedicated low-level mouse hook thread (`WH_MOUSE_LL`) and an asynchronous Core Audio worker thread with high-res wheel accumulation and message coalescing.

---

## 3. Clear notifications on middle click

Middle-click the clock or notification bell in the Windows 11 taskbar to clear all notifications immediately (cannot be undone). Runs as a zero-injection Windhawk tool mod with options to keep the Notification Center closed when closed (default) or close it when open (default).
