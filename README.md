# Windows theme engine for GTK 2, GTK 3, Qt 5 and Qt 6

Draws Linux applications with Windows' controls: the classic look, or a visual style (`.msstyles`) of Windows XP to
Windows 10, read at run time. Made for [win4wine](https://github.com/mikuta0407/win4wine), where applications follow the
shell's settings; it also works on any other desktop.

Nothing of Microsoft's is in this repository or in what is built from it. You need a theme file of your own; without one
there is the classic look.

```sh
gtk/build.sh          # GTK 2 and 3, into build/
qt/build.sh           # Qt 5 and 6, into build/
./try classic PROGRAM
./try '/path/to/luna.msstyles;Metallic' PROGRAM
./try /path/to/wine/prefix PROGRAM
```

Nothing is installed, and the scripts ask no package manager and no init system for anything. What to have for building,
the settings, and what is left: [docs/gtk.md](docs/gtk.md) and [docs/qt.md](docs/qt.md).

GTK 3 has no theme engines of its own. `gtk/gtk3-engine.patch` adds them, and `gtk/build.sh` builds a GTK 3 with it for
these programs only.

## Where the knowledge comes from

- **Theme files and drawing rules:** Wine's `uxtheme` (LGPL), and win4wine's patch 0114 for the files since Windows Vista.
  Part, state and property numbers are those of the public headers (`vssym32.h`).
- **Sizes, places and colors of the controls:** measured on screenshots of Win32 controls drawn by win4wine's Wine, with
  the programs in `tests/`. (It was the fork's Wine, which has patches of its own.) Pop-up menus since Vista follow win4wine's menu patches, whose rules were measured with
  probe programs on Windows.
- **Fonts and icons:** the public OpenType, PE and icon formats.
- **Settings:** a Wine prefix's registry.

**No disassembly is used.** An earlier version, in a fork of win4wine, had one rule that came from disassembling Windows:
which picture is drawn for a state beyond a part's last one. That rule was removed. In its place is the one in Wine's own
source (`UXTHEME_LoadImage`), which takes the nearest picture. The rest of the code was checked against the record of how
it was written, and no other part was found to come from such a source.

The two rules only differ for states that a theme has no picture for, and these styles never ask for one where that shows.
In 12 themes, or colors of one, at 4 scales, every part and state that is drawn has the same pixels with both.

## License

LGPL-2.1-or-later, as win4wine and Wine; see [LICENSE](LICENSE). `gtk/gtk3-engine.patch` is a change to GTK, which is
LGPL-2.0-or-later.
