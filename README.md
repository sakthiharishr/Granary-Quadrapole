# Granary Quadrupole (G1222): Anime Story Edition

A 2D physics puzzle in an anime/manga style. It's a single file: open `index.html` in any browser, with no build step or server.

## Story: "Harvest Line"
Kibigaoka Terrace Granary has a brand-new Ion-Sort Line: a glowing ion beam that winds down the terraces and charge-tags kernels so seed grain and feed grain can be sorted. With the Harvest Moon festival three days away and a lightning storm coming, apprentice beam tech **Hina Kurata**, retired elevator chief **Gramps Mugino**, city accelerator auditor **Kaito Sumida** and the sparrow drone **Mochi** keep the line running. Five chapters plus an ending, told as manga pages (tilted panels, speech bubbles, screentone, focus lines and katakana sound effects).

## The one rule
Each magnet station (a quadrupole) squeezes the beam one way: **pink ↔ sideways** or **cyan ↕ up-down**. One squeeze makes the other direction bulge, so **alternate the colours**. That's real alternating-gradient ("strong") focusing.

The glowing ribbons are a live, exact preview: pink = sideways width, cyan = up-down width. Keep both inside the tube, then press **Start beam**.

## Chapters
| # | Tier | Chapter | New idea | Quota | Time | Lose at |
|---|---|---|---|---|---|---|
| 1 | Easy | First Light | Alternate the magnets | 10 | 60 s | 8 lost |
| 2 | Mid | The Long Way Down | Winding tube | 14 | 75 s | 8 |
| 3 | High | Hammer Rash | Clogged auger hoppers squeeze the tube **sideways**: keep the pink glow thin there | 16 | 80 s | 8 |
| 4 | Extreme | Two Bins, One Beam | The distributor splits the beam into two lanes: rice and wheat bins | 10 + 10 | 100 s | 10 |
| 5 | God | Storm Over Kibigaoka | Lightning EMP every 10 s **flips and locks the last switch you touched** for 4 s, plus a faster beam | 12 + 12 | 90 s | 8 |

**Stars:** ★ clear, ★ few ions lost, ★ time left. Clearing a chapter unlocks the next, and best scores are saved in the browser.

**Tools:** `H` Hint (a solver finds the nearest working pattern), `Q` Ionizer (tube 30% wider for 5 s, Ch 3+), `E` Surge Shield (blocks one EMP, Ch 5), `T` TEST relay (Ch 5: tap it after your fix so the lightning latches a harmless switch).

## Controls
- Click a station to flip it, or use `←` `→` to select and `F` / `↑` to flip, or `1`–`9` to flip directly.
- `Space` start beam, `Enter` continue, `S` skip the cutscene, `R` restart, `L` chapters.
- Mouse/trackpad clicks only: nothing needs holding, and everything works from the keyboard.

## Physics (thin-lens model)
- Kick at a station: `x' -= p·x/F`, `y' += p·y/F` (p = +1 pink, −1 cyan), then drift `x += x'·ds`.
- Station spacing `D = 220 px`, focal length `F = 220 px` (about 60° phase advance per cell), tube radius 34 px.
- A correctly alternating beam fills about 73% of the tube, and one wrong station overflows it.
- The preview traces two probe rays per plane, so its width is the exact worst case of the spawned ions.
- Bends are cosmetic (real beamlines bend with dipole magnets).

## Tested
- Every chapter was checked by enumerating all station patterns: each has solutions, and the starting pattern always fails.
- The automated runs clear every chapter with ★★★ using a solved pattern.
- In Chapter 5, ignoring the EMP costs ions or the level, while the TEST-relay trick gives zero losses.

## Fonts
Dela Gothic One, Bangers, Kosugi Maru and RocknRoll One (SIL OFL / Apache 2.0) from Google Fonts. Offline, they fall back to system fonts.

All characters and designs are original.
