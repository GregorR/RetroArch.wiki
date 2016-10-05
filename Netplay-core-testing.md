Find here some info on the cores I've tested. In every case I've used delay frames: My new Netplay does not break with any delay frames value unless the core's savestates are broken. I've tested for nondeterminism in only limited cases. For cores marked working that only have one input (e.g. handhelds), naturally the second player can't DO anything, but the ability to flip players makes this still a useful test. This should all be integrated into the RetroArch wiki when a RetroArch release with my new Netplay implementation has been made public.

## Working

* bnes⁴
* bsnes_accuracy
* bsnes_balanced
* bsnes_mercury_accuracy
* bsnes_mercury_balanced
* bsnes_mercury_performance
* bsnes_performance
* fceumm²
* gambatte
* genesis_plus_gx²
* gpsp
* mame¹: The mame cores work but have truly bizarre behavior regarding startup. If you start the client while the server is still on the mame warning screen, it seems to work.
* mame2003¹
* mame2010¹
* mame2014¹
* mednafen_gba: Core barely functions as a GBA emulator, but does keep in sync.
* mednafen_ngp
* mednafen_pce_fast²
* mednafen_snes
* mednafen_vb²
* meteor
* mgba
* nestopia³
* picodrive²
* quicknes
* snes9x³
* snes9x2002²³
* snes9x2005²³
* snes9x2010²³
* stella¹
* tgbdual²
* vbam²
* vba_next²
* vecx
* virtualjaguar¹

¹ Does not support savestates, and thus forces delay_frames=0, which will only work well on very fast networks.

² Savestates are architecture-specific, so will not work in some inter-architecture circumstances.

³ Core is nondeterministic when frequently loading states, thus check_frames is mandatory and it would be wise for the host to use delay_frames=0.

⁴ Core is nondeterministic but also incompatible with check_frames. Will probably work on a reliable network, but not otherwise.

## Nonworking

* 4do: Savestates are session-specific. Awaiting quirks API to fix.
* fbalpha2012: Savestates are session-specific. Awaiting quirks API to fix. [Reported](https://github.com/libretro/fbalpha/issues/76) but the response seems to be "we don't know how to fix this".
* gw: Core is very nondeterministic. One "frame" of behavior seems to really be one unknowable period of time worth of behavior.
* ppsspp: Appears to have a memory leak in its savestate function. Connect netplay to watch your memory get chewed to shreds. [Reported](https://github.com/libretro/libretro-ppsspp/issues/86).
* prosystem: Core is heavily nondeterministic.
* handy: Savestates are session-specific. Awaiting quirks API to fix.
* mednafen_psx: Savestate size changes. Works if I force the savestate size to something big enough for all plausible savestates. [Reported](https://github.com/libretro/beetle-psx-libretro/issues/94).
* mupen64plus: Core requires initialization time before savestates work. Awaiting quirks API to fix.
* yabause: Savestates are session-specific. Awaiting quirks API to fix.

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

## Untested

* 2048
* 3dengine
* dinothawr
* lutro
* mednafen_pcfx
* mednafen_supergrafx
* mednafen_wswan
* nxengine
* o2em
* prboom
* stonesoup
* tyrquake