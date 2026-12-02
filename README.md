# Center Titlebar Text (DWM) — Windhawk mod

A [Windhawk](https://windhawk.net/) mod that centers the window title text in
DWM-drawn title bars, like [WinCenterTitle](https://github.com/valinet/WinCenterTitle)
and Windows 8 did.

一个 Windhawk 模组：让 DWM 绘制的窗口标题栏文字居中显示（WinCenterTitle 的新版 Windows 11 移植）。

## Why another one?

Recent Windows 11 builds (e.g. 26H1, build 28000) render the caption text in
`uDWM.dll` with DirectWrite (`CDWriteText`) instead of GDI (`CText` /
`DrawTextW`). WinCenterTitle and the existing *Center Titlebar* Windhawk mod
hook the GDI path, so they no longer have any effect there. This mod hooks the
DirectWrite path instead.

## Features

- **Whole window** mode (default): center relative to the full window width,
  falling back to centering between icon and caption buttons when the text
  would overlap them.
- **Title area** mode: center between the icon and the caption buttons.
- Titles that don't fit stay left aligned with the usual ellipsis; RTL titles
  are left untouched.

## Install

1. Install [Windhawk](https://windhawk.net/) (the installed version, not portable).
2. Windhawk → Settings → Advanced settings: add `dwm.exe` to the process
   inclusion list. Without this the mod silently does nothing.
3. Create a new mod, paste [`dwm-center-titlebar-text.wh.cpp`](dwm-center-titlebar-text.wh.cpp),
   compile and enable.

Windows that are already open update the next time their title bar is
re-laid out (resize, title change, focus change).

## How it works

- `CDWriteText::CreateTextLayout` (uDWM, resolved via symbols): after DWM
  builds the title's `IDWriteTextLayout`, the mod measures the text and
  shrinks the layout box to end where the centered text should end, with
  trailing alignment.
- `IDWriteTextLayout::GetOverhangMetrics`: DWM crops the rendered text surface
  to its ink bounds and places it at x = 0, which would discard the leading
  space. For the layout just shifted, the left overhang is reported as if the
  text still started at the box's left edge.

Tested on Windows 11 26H1 build 28000.3620 (`uDWM.dll` 10.0.28000.3614).

## License

GPL-3.0. Based on the approach of
[WinCenterTitle](https://github.com/valinet/WinCenterTitle) by Valentin Radu.
