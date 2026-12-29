# ReAmiga 4000CR rev 1.4c – KiCad version

> ## ⚠️ WARNING: no physical PCB has been ordered from these KiCad files yet
> The Sprint Layout version is tested on real boards; the conversion to KiCad is not.
> It passes the checks in KiCad (one known exception below), but nobody has built one.
> **If you order boards from this version, you do it at your own risk.** This notice goes away when a real board has been made and tested.

![ReAmiga 4000CR](renders/hero.png)

A new Amiga 4000 main board, based on Commodore's A4000 CR rev D. By John "Chucky" Hertell and Róbert Tihanyi.

## Files

| Folder | What it is |
|---|---|
| `kicad/` | the project: open `ReAmiga4000CR.kicad_pro` (KiCad 9 or 10) |
| `ReAmiga4000CR_schematic.pdf` | the schematic |
| `fab/` | Gerbers and drill files (also as zip), `cpl.csv` (placement), `bom.csv`, all from the KiCad board |
| `release/` | texts from the 2024 release: terms, order list with part numbers (`BOM.xls`), GAL code (`Logic/`). It belongs to an older revision of the board: always check against `fab/bom.csv` |
| `source/` | the Sprint Layout file and Gerbers that the KiCad version was made from |
| `differences.csv` | where the board differs from Commodore's drawing |
| `renders/` | 3D pictures |

## Different from the Sprint file

These were missing and are only in the KiCad version:

| What | How |
|---|---|
| CN600 pin 85 to GND | ground plane |
| J351 pin 1 to _RDY (without it the jumper does nothing) | short track on the bottom |
| solder paste on D175, D176, D195, D305–D307, D350, D360–D363, D500–D505, D815–D817 | added |

## Compared with the Sprint Gerbers

The Gerbers that KiCad makes were compared, layer by layer, with the rev 1.4c Gerbers from Sprint Layout (in `source/gerber/`):

- **Drill holes:** all 4471 are the same, same place and same size.
- **Outer copper:** the same, except the added J351 track and hairline differences in the copper text.
- **Solder mask:** the same, except hairline differences at a few vias and the copper text.
- **Solder paste:** the same, except the 20 diodes listed above.
- **Inner layers:** KiCad fills the power and ground planes itself, so their shape differs in detail and loose pieces of copper are gone. The connections were checked against the schematic instead.

The KiCad Gerbers were also read back and checked against the schematic: 4493 pads, 0 short circuits, 0 broken connections.

## Good to know

- Seven parts have two footprints, through-hole and SMD. Both are in `cpl.csv` and `bom.csv`: fit only one of each pair. C185/C185SMD, C400A/C400ASMD, F175/F175SMD, U104/U104SMD, U121/U121SMD, U198/U198SMD, Y176/Y176SMD.
- J100 and J104 have swapped names compared with Commodore's board, and so do the joystick ports CN975 and CN976. The circuit is the same.
- Names that end in a letter have a 0 added in KiCad (R455A is R455A0). KiCad does not accept a letter at the end; the 0 means nothing.
- KiCad 10 reports 4 "annular width" errors on CN350: its shell slots are overlapping round holes, as in the Sprint file.
- Check the part rotations in the board house's preview before ordering assembly.

## Terms

This is an open hobby project with no warranty at all. If you change it, keep it open. Selling on a hobby basis is fine; companies, please ask first. The full text is in [release/AboutThis.txt](release/AboutThis.txt).

Most small 3D models are KiCad's own (CC-BY-SA 4.0 with KiCad's design exception).

/ John "Chucky" Hertell
