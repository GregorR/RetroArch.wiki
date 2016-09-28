Find here some info on the cores I've tested. In every case I've used delay frames: My new Netplay does not break with any delay frames value unless the core's savestates are broken. For cores marked working that only have one input (e.g. handhelds), naturally the second player can't DO anything, but the ability to flip players makes this still a useful test. This should all be integrated into the RetroArch wiki when a RetroArch release with my new Netplay implementation has been made public.

I have _not_ tested which cores are broken in inter-architecture play. All tests are x86_64-to-x86_64.

## Working

* bnes
* bsnes_accuracy
* bsnes_balanced
* bsnes_mercury_accuracy
* bsnes_mercury_balanced
* bsnes_mercury_performance
* bsnes_performance
* fceumm
* gambatte
* mame¹: The mame cores work but have truly bizarre behavior regarding startup. If you start the client while the server is still on the mame warning screen, it seems to work.
* mame2003¹
* mame2010¹
* mame2014¹
* mednafen_gba: Core barely functions as a GBA emulator, but does keep in sync.
* mednafen_ngp
* mednafen_pce_fast
* mednafen_vb
* meteor
* mupen64plus
* nestopia
* quicknes
* snes9x
* snes9x2002
* snes9x2005
* snes9x2010
* stella¹
* tgbdual
* vbam
* vba_next
* vecx
* virtualjaguar¹

¹ Does not support savestates, and thus forces delay_frames=0, which will only work well on very fast networks.

## Nonworking

* 4do: Savestating inconsistent. Occasionally segfaults, often leaves the core in a useuless state.
* fbalpha2012: Client segfaults upon trying to load state. [Reported](https://github.com/libretro/fbalpha/issues/92).
* genesis_plus_gx: “Content SRAM sizes do not correspond.”, in spite of having the same content. Very odd. [Reported](https://github.com/libretro/picodrive/issues/36) by way of a shared report with picodrive.
* gw: Core is very nondeterministic. One "frame" of behavior seems to really be one unknowable period of time worth of behavior.
* picodrive: Same as genesis_plus_gx. Perhaps SRAM size is only determined a few frames in or similar? [Reported](https://github.com/libretro/picodrive/issues/36).
* ppsspp: Appears to have a memory leak in its savestate function. Connect netplay to watch your memory get chewed to shreds.
* prosystem: Core reports that savestates work, but they don't. If the core reported nonworking savestsates, netplay would probably work (with delay_frames=0). [Reported](https://github.com/libretro/prosystem-libretro/issues/12).
* gpsp: The second player just seems to have no interest in actually transmitting the server's input. Maybe it bypasses the frontend's input somehow?
* handy: Savestates don't work reliably. If they were disabled outright, ironically, it would work (in delay_frames=0 mode)
* mednafen_psx: Gets close to working but is fussy about how it handles savestates and rendering. The peers do stay in sync, but as long as they're on netplay they can't SEE anything. [Reported](https://github.com/libretro/beetle-psx-libretro/issues/92).
* yabause: Somehow savestates seem to work fine unless they're sent over the network. Yes, I know that that makes no sense.

Nonworking because of non-retropad input:
* 81
* bluemsx
* desmume
* dosbox
* fmsx
* fuse
* hatari
* scummvm

## Untestable

These are cores that didn't work for me regardless of netplay.

* bsnes_cplusplus98
* mednafen_lynx
* pcsx1
* pcsx_rearmed

## Workarounds

A workaround was recently added to netplay to avoid saving states in the first 60 frames. This shouldn't be necessary, but fixed some cores (and half-fixed others). The following cores were affected by this change, and should be fixed not to require it.

* mednafen_psx
* mupen64plus
* ppsspp
* quicknes

## Untested

* 2048
* 3dengine
* dinothawr
* lutro
* mednafen_pcfx
* mednafen_snes
* mednafen_supergrafx
* mednafen_wswan
* mgba
* nxengine
* o2em
* prboom
* stonesoup
* tyrquake