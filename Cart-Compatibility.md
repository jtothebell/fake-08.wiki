This is not meant to be a comprehensive list of carts. It is a gathering place for listing carts that have reported issues with a brief description and link back to the issue which should describe the problem in more detail. Thanks to thipeto for creating issue [#56](https://github.com/jtothebell/fake-08/issues/56) with a nice breakdown of carts by issue that lead to the creating of this page.

## returns to bios with lua error
| CartTitle | BBS Link | Problem Description | Issue Link |
| --- | --- | --- | --- |
| 3D Racing Game WIP | [BBS](https://www.lexaloffle.com/bbs/?pid=16351#p) | line 39 seems to use `if ... do` instead of `if ... then` |  needs more investigation |
| SlipWays | [BBS](https://www.lexaloffle.com/bbs/?pid=50626#p) | line 320, appears to be problem with `-=` compound operator being used on a new local variable with the same name as a parameter in the function. I'm not familiar enough with the lexer/parser work in z8lua to know how to fix this, other than to do compound operators with a pre-processor the way pico 8 does  | needs more investigation |
| Picross-8 | [BBS](https://www.lexaloffle.com/bbs/?pid=23106#p) | lua error reported. uses `if ... do` instead of `if ... then` | needs more investigation |
| Birds with guns | [BBS](https://www.lexaloffle.com/bbs/?pid=100000#p) | lua error reported. uses a non-standard multiline comment in `init_player` around line 423. Lua shouldn't actually allow nested `[[]]` inside a multiline comment. Unsure of best fix. Probably adding a preprocessor | needs more investigation |
| RType | [BBS](https://www.lexaloffle.com/bbs/?pid=98070#p) | lua error reported. Uses `?` print shortcut not at beginning of line. This was a change in Pico-8 0.2.3. Unsure of best fix. Probably adding a preprocessor | needs more investigation |
| --- | --- | --- | --- |
| Chimera's Garden | [BBS](https://www.lexaloffle.com/bbs/?tid=27877) | no lua- appears to be working as of v0.0.2.5 | fixed as of v0.0.2.5 |


## General Bugs
| CartTitle | BBS Link | Problem Description | Issue Link |
| --- | --- | --- | --- |
| PICO ARCADE | [BBS](https://www.lexaloffle.com/bbs/?pid=72470#p) | Doesn't load other games | [#58](../issues/58) |
| PICOWARE | [BBS](https://www.lexaloffle.com/bbs/?pid=65884#p) | Doesn't load other games | [#58](../issues/58) |
| Peral| [BBS](https://www.lexaloffle.com/bbs/?pid=92885#p)| needs load() call to work | [#58](../issues/58) |
| Pico Night Punkin| [BBS](https://www.lexaloffle.com/bbs/?pid=91361#p)| needs load() call to work | [#58](../issues/58) |
| The Invincible Run-Gun-Bot | [BBS](https://www.lexaloffle.com/bbs/?tid=30814) | Pause menu also doesn't work as expected | [#49](../issues/49) |
| Virtua Racing | [itch.io](https://freds72.itch.io/virtua-racing) | polygons don't have fill pattern applied | track load Fixed as of v0.0.2.10. visuals needs more investigation|
| Poom | [itch.io](https://freds72.itch.io/poom) | not all walls drawn | more investigation needed |
| Pic-o-Beat | [BBS](https://www.lexaloffle.com/bbs/?pid=89423#p) | title screen text not correct | [#79](../issues/79), may need more investigation |
| Scrap Boy | [BBS](https://www.lexaloffle.com/bbs/?pid=77443#p) | Not crashing any more, but still has minor graphical issues | needs more investigation |
| Masters of the Universe | [BBS](https://www.lexaloffle.com/bbs/?pid=81037#p) | crash and main visual issues fixed as of v0.0.2.7. Still has some minor transparency bugs | needs more investigation |
| Star Jump | [BBS](https://www.lexaloffle.com/bbs/?pid=88554#p) | no wobble by default, custom pause menu options don't work (crash) | needs more investigation |
| Terra | [BBS](https://www.lexaloffle.com/bbs/?tid=44606) | crashes calling stat(120) (fix pending)- world not generated correctly | needs more investigation |
| --- | --- | --- | --- |
| Desert Lead 3D | [BBS](https://www.lexaloffle.com/bbs/?pid=43451) | buttons don't work. Needs mouse support | Fixed as of v0.0.2.7 |
| Explorers | [BBS](https://www.lexaloffle.com/bbs/?pid=82024#p) | black screen- appears to be working as of v0.0.2.5 | Fixed as of v0.0.2.5 |
| Hyrda | [BBS](https://www.lexaloffle.com/bbs/?pid=19600#p) | half screen, perf on vita, crash caused by negative len param to memset will be fixed in next release | Fixed as of v0.0.2.8 |
| Jack of Spades | [BBS](https://www.lexaloffle.com/bbs/?pid=65294) | relies on load() to load parts of the game | Fixed as of v0.0.2.10 |
| Katamari Christmassy | [BBS](https://www.lexaloffle.com/bbs/?pid=71186#p) | character doesn't move as expected. spins wildly. caused by no frame rate from stat | fixed as of v0.0.2.6 |
| Pinballvania | [BBS](https://www.lexaloffle.com/bbs/?pid=63353#p) | level doesn't generate, can't continue, screen flicker. caused by missing stat | fixed as of v0.0.2.6 |
| Soulbound | [BBS](https://www.lexaloffle.com/bbs/?pid=63353#p) | difficult to read dialogues- bugs with print color- fixed in next release | fixed as of v0.0.2.6 |
| Storming The Grandmothership | [BBS](https://www.lexaloffle.com/bbs/?pid=89237#p) | visual glitches in intro. no progress after. caused by infinite loop in oval draw | fixed as of v0.0.2.6 |
| Sugar Rush | [BBS](https://www.lexaloffle.com/bbs/?pid=88978#p) | run fails immediately instead of starting outside. caused by no fps from stat | fixed as of v0.0.2.6 |
| Super Contra Hot | [BBS](https://www.lexaloffle.com/bbs/?pid=69629#p) | screen glitches, can't start game. Caused by no fps from stat | fixed as of v0.0.2.6 |
| Super PICO Runner Bros | [BBS](https://www.lexaloffle.com/bbs/?pid=30095#p) | black screen- this doesn't actually work in latest pico 8. calls cartdata with no key, but I have worked around that | fixed as of v0.0.2.6 |
| Tomato Worm | [BBS](https://www.lexaloffle.com/bbs/?pid=55292#p) | should be 64x64 not 128x128. Needs rendering modes | Fixed as of v0.0.2.8 |


## Crashes
| CartTitle | BBS Link | Problem Description | Issue Link |
| --- | --- | --- | --- |
| Impossible Mission RT | [BBS](https://www.lexaloffle.com/bbs/?pid=88937#p) | crashes  (Segfault). may have to do with secret audio api | needs more investigation |
| PicoHot | [BBS](https://www.lexaloffle.com/bbs/?pid=74385) | freezes on Wii U. Seems to work on other platforms | needs more investigation |
| --- | --- | --- | --- |
| Across the River | [BBS](https://www.lexaloffle.com/bbs/?pid=10832#p) | needs `mapdraw` | fixed as of v0.0.2.6 |
| Crowded Dungeon Crawler | [BBS](https://www.lexaloffle.com/bbs/?pid=82720#p) | crashes  (Segfault) - crash in z8lua tonum call | fixed as of v0.0.2.6 |
| Delia Mute in Grave Grotto | [BBS](https://www.lexaloffle.com/bbs/?pid=11873#p) | hangs - infinite loop calling run- should abort because general use memory is poked and that should not be reset | fixed as of v0.0.2.6 |
| Demon Castle | [BBS](https://www.lexaloffle.com/bbs/?pid=66004#p) | crashes  (Segfault) - looks like a bug in decompression. converting to p8 text file in pico 8 allows it to run | fixed as of v0.0.2.7 |
| Gifts On Venus | [BBS](https://www.lexaloffle.com/bbs/?pid=60313#p) | crashes  (Segfault) - crash in z8lua tonum call | fixed as of v0.0.2.6 |
| Grippy | [BBS](https://www.lexaloffle.com/bbs/?pid=86852#p) | crashes on start. ipairs needs to handle nil | fixed as of v0.0.2.6 |
| Lemmtris | [BBS](https://www.lexaloffle.com/bbs/?pid=11644#p) | needs `mapdraw` | fixed as of v0.0.2.6 |
| PicoKart | [BBS](https://www.lexaloffle.com/bbs/?pid=17739#p) | appears to be working, unsure of problem | fixed as of v0.0.2.6 |
| Picopolis | [BBS](https://www.lexaloffle.com/bbs/?pid=42185#p) | won't go past title screen (but not crashing anymore)- caused by changing update loop at runtime | fixed as of v0.0.2.6 |
| Ramps | [BBS](https://www.lexaloffle.com/bbs/?pid=77443#p) | crashes  (Abort- error indexing nil value line 828) | fixed as of v0.0.2.7 |
| The Chamber Scrolls | [BBS](https://www.lexaloffle.com/bbs/?pid=33420#p) | crashes  (Abort- no zlib header found line 336) | fixed as of v0.0.2.7 |
| The Stroll | [BBS](https://www.lexaloffle.com/bbs/?pid=15316#p) | Appears to be working now (used mapdraw) | fixed as of v0.0.2.6 |
| Tower Noire | [BBS](https://www.lexaloffle.com/bbs/?pid=11028#p) | Appears to be working now (used mapdraw) | fixed as of v0.0.2.6 |
| Willo | [BBS](https://www.lexaloffle.com/bbs/?pid=83251#p) | crashes (abort - nil passed to split on line 243) | fixed as of v0.0.2.6 |
