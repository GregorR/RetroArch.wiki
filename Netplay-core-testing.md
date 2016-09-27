Find here some info on the cores I've tested. In every case I've used delay frames: My new Netplay does not break with any delay frames value unless the core's savestates are broken. For cores marked working that only have one input (e.g. handhelds), naturally the second player can't DO anything, but the ability to flip players makes this still a useful test. This should all be integrated into the RetroArch wiki when a RetroArch release with my new Netplay implementation has been made public.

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
* mednafen_gba: Core barely functions as a GBA emulator, but does keep in sync.
* mednafen_ngp
* mednafen_pce_fast
* mednafen_vb
* meteor
* nestopia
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
* quicknes: Well, semi-working. Savestating seems inconsistent and sometimes fails (!). I haven't managed to cause desync, but check_frames is a disaster and almost invariably one side or the other will switch to delay_frames=0 due to a savestate failure at some point.
* genesis_plus_gx: “Content SRAM sizes do not correspond.”, in spite of having the same content. Very odd.
* gw: Core is very nondeterministic. One "frame" of behavior seems to really be one unknowable period of time worth of behavior.
* picodrive: Same as genesis_plus_gx. Perhaps SRAM size is only determined a few frames in or similar?
* ppsspp: Savestates segfault early in execution.
* prosystem: Core reports that savestates work, but they don't. If the core reported nonworking savestsates, netplay would probably work (with delay_frames=0)
* gpsp: The second player just seems to have no interest in actually transmitting the server's input. Maybe it bypasses the frontend's input somehow?
* handy: Savestates don't work reliably. If they were disabled outright, ironically, it would work (in delay_frames=0 mode)
* mednafen_psx_hw: Savestates are very fussy. Starting in host mode causes the emulator to immediately quit (call exit) when it savestates at frame 1.
* mupen64plus: I have sometimes had this working, but usually loading the initial state causes segfaults.
* yabause: Loading states either does nothing or segfaults. Yay?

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

* fbalpha2012
* lutro
* mame
* mame2003
* mame2014
* mednafen_pcfx
* mednafen_supergrafx
* mednafen_wswan
* nxengine
* o2em
* prboom
* stonesoup
* tyrquake