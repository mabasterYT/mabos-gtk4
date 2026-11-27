# mabos-gtk4

MabOS's patch for GTK 4: open GTK 4 windows read `~/.config/gtk-4.0/gtk.css` again when it changes,
so switching a theme recolors the apps that are already open instead of only the ones started
afterwards. Plain GTK 4 reads that file once, when an app starts. Part of
[MabOS](https://github.com/mabasterYT).

## The change

`mabos-user-css-live-reload.patch` (in `gtk/gtksettings.c`) watches the `~/.config/gtk-4.0` folder with a
`GFileMonitor`, so a `gtk.css` written in place, replaced by a rename (how theme tools write it) or
removed is seen. 150 ms after the last change it loads the file again into the same style provider
(an empty style when it is gone), and GTK restyles every open window. It applies to GTK 4.22 and 4.24.

The idea comes from [saneaspect/gtk4-live-css](https://github.com/saneaspect/gtk4-live-css); the patch
here is MabOS's own.

## How MabOS uses it

MabOS runs on NixOS. [mabos-packages](https://github.com/mabasterYT/mabos-packages) builds
`gtk4-mabos`, nixpkgs' GTK 4 with this patch, into MabOS's binary cache, and MabOS puts it in place of
the system's GTK 4 in the programs already built (`system.replaceDependencies`), so nothing is
compiled on the machine. GTK 3 needs no patch: MabOS puts its colors into a GTK theme and switches
the theme's name, which GTK 3 follows in open windows.

This repository used to hold an Arch Linux package of the patched `gtk4`, built every day; that
packaging is in the Git history, and the last package is still in the `package` release.

## License

The patch is a change to GTK and under GTK's license, LGPL-2.1-or-later.
