SaturnOpenBios v0.1.0
A free, clean-room replacement BIOS for the Sega Saturn (MiSTer and emulators).
GPL-2.0-or-later, see COPYING. Source: the v0.1.0 tag of the project repository.

boot.rom       the BIOS (512 KB)
boot-diag.rom  the same with diagnostics pages (for bug reports)

MiSTer: copy boot.rom to games/Saturn/boot.rom (keep a copy of yours), then
load the Saturn core again (a reset is not enough) and load a game.
Use CHD images, or cue sheets without a PREGAP line, for CD music.
For saves to survive power-off, turn Autosave on in the Saturn core's OSD.
Tap Start during the boot screen for the backup RAM manager and settings.
