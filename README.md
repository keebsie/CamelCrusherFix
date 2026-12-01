# CamelCrusherFix
Fixes Camel Crusher on M Series Macintosh's

CamelCrusher 1.01 for macOS Tahoe 26+
=====================================

**INSTALL**
  1. Unzip this folder.
  2. Open Terminal, type  bash   then a space, drag install.sh into the window,
     press Return, and enter your Mac password when asked.
  3. Quit your DAW, reopen it, and rescan plug-ins.

**OPTIONS**   (bash install.sh --help for the full list)
  --au-only / --vst-only   install just one format
  --original-ui            use the unmodified 2011 code (see below)
  --uninstall              remove the plug-ins (presets are kept)

**WHAT YOU GET**
  Audio Unit and VST2, presets, skin and manual. Same 2011 plug-in, with:
  - PowerPC and 32-bit code removed (no current Mac can run it)
  - RTAS / Pro Tools dropped (32-bit only)
  - a blank-window fix: the plug-in's drawing code called lockFocus/unlockFocus
    inside drawRect:, which can draw nothing on modern macOS. Those two calls
    are now no-ops (12 bytes changed per plug-in). This is based on reading the
    code, not on testing on a real Mac. If it doesn't help or looks worse, run
    "bash install.sh --original-ui" and tell me which format (AU or VST2), which
    DAW, and whether your Mac is Apple Silicon or Intel.
  - your own .fxb banks are never moved or overwritten

**APPLE SILICON**
  The plug-in is Intel-only, so it needs Rosetta 2. The AU usually loads in
  current DAWs; the VST2 needs the DAW itself run under Rosetta. Apple says
  macOS 27 is the last release to run Intel-only apps, so bounce anything
  important that uses CamelCrusher.
