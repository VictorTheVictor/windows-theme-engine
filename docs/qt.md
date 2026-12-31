# Qt applications

`qt/` is a Qt Widgets style, `win4wine`, that draws Qt 5 and Qt 6 applications as win4wine's Wine draws Windows'
controls: with the classic look, or with the shell's theme. It is a plugin built once for each Qt.

- **Themes** are read at run time from the theme file (`.msstyles`) chosen in Display Properties: Luna in its three
  colors on XP, Windows 7's Aero (its controls as in Windows 7 Basic, since Wine does not draw glass), Wine's Light, and
  other files of the XP and Windows 7 formats. No theme means the classic look. Nothing of Microsoft's is in the plugin.

- **Settings** come from the prefix's registry (`user.reg`): colors, sizes, fonts, font smoothing, DPI, menu delay, wheel
  lines, double-click time, underlined access keys. A change in Display Properties reaches running applications once
  wineserver has saved the registry, which takes up to about 30 seconds.
- **Icons** of message boxes, folders and drives are read at run time from the DLLs of the prefix's Windows
  (`qt/icons.cpp`); without them Qt's are used. The application's own icons stay as they are.
- **KDE applications** get the same colors through a generated color scheme file (`$XDG_RUNTIME_DIR/win4wine-qt.colors`),
  unless a color scheme was chosen in the application (its Settings menu).
- Only Qt's public API is used, so Qt updates within a major version do not need a rebuild.

## Building

`qt/build.sh` builds it into `build/qt5` and `build/qt6`. It needs cmake, a C++ compiler and the headers of Qt; a Qt
without headers is skipped.

Applications that draw themselves (style sheets, Qt Quick) keep their own look in those parts.

## Using it

```sh
export QT_STYLE_OVERRIDE=win4wine QT_PLUGIN_PATH=$PWD/build/qt6:$PWD/build/qt5
export WINEPREFIX=/path/to/prefix   # the look of this prefix, or:
export WIN4WINE_QT_THEME='/path/to/luna.msstyles;Metallic'
```

`WIN4WINE_QT_THEME` is `FILE[;COLOR[;SIZE]]` with the names in the theme file (Luna's are `NormalColor`, `Homestead` and
`Metallic`), or `classic`. It goes before the prefix's theme and brings its own colors and fonts. Window frames are the
desktop's.

## Comparing with the real controls

`tests/qt-style-reference.c` (Win32) and `tests/qt-style-gallery.cpp` (Qt) show the same controls at the same places
(`tests/qt-style-items.h`).

```sh
i686-w64-mingw32-gcc -std=c11 -O2 -municode -mwindows tests/qt-style-reference.c -o reference.exe -lcomctl32 -lgdi32 -luser32
# With a theme, comctl32 6 is needed: add the object of
# i686-w64-mingw32-windres -I tests tests/qt-style-reference.rc reference-manifest.o
qt/build.sh --gallery
# On a 640x480 Xvfb, with the prefix's environment: wine reference.exe, then: import -window root reference.png
QT_QPA_PLATFORM=offscreen QT_STYLE_OVERRIDE=win4wine QT_PLUGIN_PATH=build/qt6 \
    build/work/qt6/qt-style-gallery gallery.png
tests/qt_style.py reference.png gallery.png --diff diff.png
```

Differences that remain: Wine's edit control spaces some letters differently from its other controls, the up-down control
narrows its edit control, and check boxes and radio buttons taller than their text sit one pixel higher in Win32.
