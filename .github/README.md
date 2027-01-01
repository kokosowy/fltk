# FLTK 1.4 for AROS, MorphOS and AmigaOS 4

An unofficial port of [FLTK](https://www.fltk.org), the Fast Light Tool Kit for C++, to the successors of the Amiga. It was made for the music player
[vUADEk](https://gitlab.com/konrad.kostecki/vuadek), and any other program can use it: write the interface once, and it runs on Linux, macOS, Windows and these three.

![vUADEk, a program made with this FLTK, on MorphOS](https://gitlab.com/konrad.kostecki/vuadek/-/raw/main/docs/screenshots/morphos.jpg)

**[Download for programmers](https://github.com/kokosowy/fltk/releases/latest)** (libraries, headers, FLUID, examples) · [How to use it](../README.Amiga.txt) ·
[What is different from FLTK](https://github.com/fltk/fltk/compare/branch-1.4...kokosowy:fltk:amiga-1.4)

| System | State |
|---|---|
| AROS (x86_64) | tested in AROS One, in an emulator |
| MorphOS (PowerPC) | tested in MorphOS 3, in an emulator |
| AmigaOS 4 (PowerPC) | built, but nobody has run it yet: reports are very welcome |

## What it can do
- FLTK draws everything itself, so a program looks the same everywhere; letters come from FreeType.
- At home in the system: menus in the title bar of the screen, windows that become icons on the Workbench, files dropped on windows, programs started from the
  Workbench, settings in `ENVARC:`.
- Everything from 50 to 500 % for screens with small pixels, round corners, threads.

Missing: OpenGL, printing, pictures in the clipboard, writing from right to left.

## Good to know
- The branch `amiga-1.4` has the port. `master` is a copy of the original FLTK.
- **Please report problems of the port [here in vUADEk's issues](https://gitlab.com/konrad.kostecki/vuadek/-/issues), not to the FLTK project**: its authors do not support this version.
- The port was made by Konrad Kostecki (Kokos) with the help of an AI (Claude). FLTK is the work of Bill Spitzak and others; the licence is FLTK's own, the
  [LGPL with exceptions](../COPYING).
- The README of FLTK itself: [README.md](../README.md).
