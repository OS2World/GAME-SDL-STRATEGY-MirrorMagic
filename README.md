# GAME-SDL-STRATEGY-MirrorMagic

## 3.3.0-os2-sdl3r2 (SDL3)

* **Ctrl+X** quits the game.
* **Alt+Enter** switches between full screen and window.

## 3.3.0-sdl3 (SDL3)

* This version uses SDL 3 instead of SDL 2. The DLLs it needs are in the release zip; the
  kLIBC runtime (`libcn0`, `libgcc1`) must be installed. Where this file still says SDL2
  below, it describes the earlier release.
* SDL3 for OS/2 is still an alpha port. Building needs the SDL3 tree in `LIBs/LIB-SDL3`
  next to this repository (see the makefile, `SDL3DIR`).
* Tried only in an ArcaOS virtual machine.

Open source arcade style game in the tradition of Deflektor (C64) or Mindbender (Amiga).

![MirrorMagic ScreenShot](/wiki/MirrorMagic_001.png)

## LICENSE
* GNU GPL V2

## COMPILE TOOLS
* yum install git gcc make libc-devel binutils watcom-wrc watcom-wlink-hll watcom-wipfc
* yum install SDL2-devel SDL2_image-devel SDL2_mixer-devel SDL2_net-devel SDL2_ttf-devel perl zlib-devel pthread-devel libcx-devel
  
## AUTHORS
* Port: Martin Iturbide (2023)
* ArtSoft

## LINKS
* https://www.artsoft.org/
