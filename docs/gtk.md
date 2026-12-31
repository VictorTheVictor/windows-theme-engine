# GTK applications

`gtk/` draws GTK 2 and GTK 3 applications as win4wine's Wine draws Windows' controls: with the classic look, or with the
shell's theme. It is the GTK side of the Qt style ([qt.md](qt.md)) and follows the same settings, files and icons.

- **Themes** are read at run time from the theme file (`.msstyles`) chosen in the shell: Luna on XP, Aero from Vista to
  Windows 8.1, Windows 10's, and other files of these formats. No theme means the classic look.
- **Settings** come from the prefix's registry (`user.reg`): colors, sizes, fonts, font smoothing, DPI, menu delay,
  double-click time, caret, underlined access keys. A change in the shell reaches running applications once wineserver
  has saved the registry, which takes up to about 30 seconds.
- **Icons** (folders, drives, message boxes, tool bars, file types) come from the disc's `user32.dll`, `shell32.dll`,
  `imageres.dll` and `comctl32.dll`, as an icon theme in `$XDG_RUNTIME_DIR/win4wine-icons-…`. What Windows has no picture
  for comes from the icon theme that was set before.
- **Text** has Windows' line heights and no kerning, so that rows and buttons are as high as in Windows.
- Buttons in dialogs are in Windows' order (OK before Cancel), and message boxes have their icon at the left.

Nothing of Microsoft's is in this repository or in what is built from it.

## GTK 2

`libwin4wine.so` is an ordinary theme engine. `GTK_PATH` and `GTK2_RC_FILES` point to it.

## GTK 3

GTK 3 has only CSS themes since 3.14, which cannot draw what a theme file holds. `gtk/gtk3-engine.patch` adds theme
engines to it: with `GTK3_THEME_ENGINE=FILE.so`, that module supplies the theme's CSS (sizes, colors, fonts) and is
offered each box before GTK draws it. The interface is described in the patch's `gtk/gtkthemeengine.h`; nothing in it is
about win4wine. Without that variable, the library behaves as GTK's own.

In a menu, icons and check marks share the left column, as in a Windows menu; the text starts in the same place whether an
item has one or not.

With an engine under X11, windows keep the window manager's title bar. An application's own title bar (a header bar)
becomes a tool bar below it.

`gtk/build.sh` builds this library once, from GTK's source, into `build/gtk3`; the system's stays as it is. After an update
that brings a newer GTK 3, run `gtk/build.sh` again.

## Building

`gtk/build.sh` needs a C compiler, pkg-config, and:

| System | GTK 2 applications | GTK 3 applications |
| --- | --- | --- |
| Arch Linux | `gtk2` (AUR) | `gtk3 meson ninja wayland-protocols` |
| Debian, Ubuntu | `libgtk2.0-dev` | `libgtk-3-dev meson ninja-build wayland-protocols libxml2-utils gettext` |
| Fedora | `gtk2-devel` | `gtk3-devel meson ninja-build wayland-protocols-devel libxml2 gettext` |

A GTK without headers is skipped.

GTK 4 applications, those that draw themselves (Firefox, Electron) and those with a theme of their own (GIMP 3) keep
their own look.

## Using it

```sh
export GTK_PATH=$PWD/build/gtk2 GTK2_RC_FILES=$PWD/build/gtk2/gtkrc
export LD_LIBRARY_PATH=$PWD/build/gtk3 GTK3_THEME_ENGINE=$PWD/build/gtk3/libwin4wine-gtk3.so
export WINEPREFIX=/path/to/prefix   # the look of this prefix, or:
export WIN4WINE_GTK_THEME='/path/to/luna.msstyles;Metallic'
```

`WIN4WINE_GTK_THEME` is `FILE[;COLOR[;SIZE]]` or `classic`, as `WIN4WINE_QT_THEME` (which counts without it).

## Files

| File | |
| --- | --- |
| `look.c` | the settings, fonts and icons |
| `module.c`, `theme.c` | the resources of Windows' files; the theme files |
| `draw.c` | each control, classic and themed |
| `text.c` | Windows' line heights |
| `gtk2.c`, `gtkrc` | GTK 2's engine |
| `gtk3.c`, `gtk3-engine.patch` | GTK 3's engine, and the patch that lets GTK 3 have one |

`WIN4WINE_GTK_DEBUG=1` prints GTK 3's boxes as they are drawn, `WIN4WINE_GTK_DEBUG=css` the CSS.

## Comparing with the real controls

`tests/gtk-style-gallery.c` shows the controls of `tests/qt-style-items.h`, as the Qt style's gallery and the Win32
reference do ([qt.md](qt.md#comparing-with-the-real-controls)).

```sh
gtk/build.sh --gallery
# With the variables above, on a 640x480 Xvfb:
build/work/gtk/gallery3 gallery.png       # and gallery2; menu, file, message, main, tabs or focus shows other parts
tests/qt_style.py reference.png gallery.png --diff diff.png
```

Differences that remain: Wine's list boxes have lower rows than GTK's lists, check boxes in some themes sit one pixel
lower, and vertical spin buttons, switches and popovers have no model in Windows.
