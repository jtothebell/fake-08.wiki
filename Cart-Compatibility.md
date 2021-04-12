This is not meant to be a comprehensive list of carts. It is a gathering place for listing carts that have reported issues with a brief description and link back to the issue which should describe the problem in more detail. Thanks to thipeto for creating issue [#56](https://github.com/jtothebell/fake-08/issues/56) with a nice breakdown of carts by issue that lead to the creating of this page.

## returns to bios with lua error
| CartTitle | BBS Link | Problem Description | Issue Link |
| --- | --- | --- | --- |
| 3D Racing Game WIP | [BBS](https://www.lexaloffle.com/bbs/?pid=16351#p) | line 39 seems to use `if ... do` instead of `if ... then` |  not created |
| SlipWays | [BBS](https://www.lexaloffle.com/bbs/?pid=50626#p) | line 320, appears to be problem with `-=` compound operator. Probably need fix in z8lua. also needs mouse support ([#27](../issues/27)) | not created also [#27](../issues/27) |
| Chimera's Garden | [BBS](https://www.lexaloffle.com/bbs/?tid=27877) | no lua- appears to be working as of v0.0.2.5 | N/A |

## General Bugs
| CartTitle | BBS Link | Problem Description | Issue Link |
| --- | --- | --- | --- |
| Desert Lead 3D | [BBS](https://www.lexaloffle.com/bbs/?pid=43451) | buttons don't work. Needs mouse support | [#27](../issues/27) |
| Explorers | [BBS](https://www.lexaloffle.com/bbs/?pid=82024#p) | black screen- appears to be working as of v0.0.2.5 | N/A |
| Hyrda | [BBS](https://www.lexaloffle.com/bbs/?pid=19600#p) | half screen, perf on vita, crash caused by negative len param to memset will be fixed in next release | [#60](../issues/60) |
| Jack of Spades | [BBS](https://www.lexaloffle.com/bbs/?pid=65294) | no input. Needs mouse support | [#27](../issues/27) |
| Katamari Christmassy | [BBS](https://www.lexaloffle.com/bbs/?pid=71186#p) | character doesn't move as expected. spins wildly. caused by no frame rate from stat | will be fixed in next release |
| PICO ARCADE | [BBS](https://www.lexaloffle.com/bbs/?pid=72470#p) | Doesn't load other games | [#58](../issues/58) |
| PICOWARE | [BBS](https://www.lexaloffle.com/bbs/?pid=65884#p) | Doesn't load other games | [#58](../issues/58) |
| Pinballvania | [BBS](https://www.lexaloffle.com/bbs/?pid=63353#p) | level doesn't generate, can't continue, screen flicker. caused by missing stat | will be fixed in next release |
| Soulbound | [BBS](https://www.lexaloffle.com/bbs/?pid=63353#p) | difficult to read dialogues- bugs with print color- fixed in next release | [#59](../issues/59) |
| Storming The Grandmothership | [BBS](https://www.lexaloffle.com/bbs/?pid=89237#p) | visual glitches in intro. no progress after. caused by infinite loop in oval draw | fixed in next release |
| Sugar Rush | [BBS](https://www.lexaloffle.com/bbs/?pid=88978#p) | run fails immediately instead of starting outside. caused by no fps from stat | fixed in next release |
| Super Contra Hot | [BBS](https://www.lexaloffle.com/bbs/?pid=69629#p) | screen glitches, can't start game. Caused by no fps from stat | fixed in next release |
| Super PICO Runner Bros | [BBS](https://www.lexaloffle.com/bbs/?pid=30095#p) | black screen- this doesn't actually work in latest pico 8. calls cartdata with no key, but I have worked around that | fixed in next release |
| The Invincible Run-Gun-Bot | [BBS](https://www.lexaloffle.com/bbs/?tid=30814) | should be 64x64 not 128x128. Needs rendering modes. Pause menu also doesn't work as expected | [#60](../issues/60) [#49](../issues/49) |
| Tomato Worm | [BBS](https://www.lexaloffle.com/bbs/?pid=55292#p) | should be 64x64 not 128x128. Needs rendering modes | [#60](../issues/60) |


## Crashes
| CartTitle | BBS Link | Problem Description | Issue Link |
| --- | --- | --- | --- |
| Across the River | [BBS](https://www.lexaloffle.com/bbs/?pid=10832#p) | needs `mapdraw` | will be fixed in next release |
| Crowded Dungeon Crawler | [BBS](https://www.lexaloffle.com/bbs/?pid=82720#p) | crashes  (Segfault) - crash in z8lua tonum call | fixed in next release |
| Delia Mute in Grave Grotto | [BBS](https://www.lexaloffle.com/bbs/?pid=11873#p) | hangs - infinite loop calling run- should abort because general use memory is poked and that should not be reset | fixed in next release |
| Demon Castle | [BBS](https://www.lexaloffle.com/bbs/?pid=66004#p) | crashes  (Segfault) - looks like a bug in decompression. converting to p8 text file in pico 8 allows it to run | needs more investigation |
| Gifts On Venus | [BBS](https://www.lexaloffle.com/bbs/?pid=60313#p) | crashes  (Segfault) - crash in z8lua tonum call | fixed in next release |
| Grippy | [BBS](https://www.lexaloffle.com/bbs/?pid=86852#p) | crashes on start. ipairs needs to handle nil | will be fixed in next release |
| Impossible Mission RT | [BBS](https://www.lexaloffle.com/bbs/?pid=88937#p) | crashes  (Segfault). may have to do with secret audio api | needs more investigation |
| Lemmtris | [BBS](https://www.lexaloffle.com/bbs/?pid=11644#p) | needs `mapdraw` | will be fixed in next release |
| Masters of the Universe | [BBS](https://www.lexaloffle.com/bbs/?pid=81037#p) | crashes  (Segfault) - compression problem, but then other crash after title screen | needs more investigation |
| PicoKart | [BBS](https://www.lexaloffle.com/bbs/?pid=17739#p) | appears to be working, unsure of problem | N/A |
| Picopolis | [BBS](https://www.lexaloffle.com/bbs/?pid=42185#p) | won't go past title screen (but not crashing anymore)- caused by changing update loop at runtime | will be fixed in next release |
| Ramps | [BBS](https://www.lexaloffle.com/bbs/?pid=77443#p) | crashes  (Abort- error indexing nil value line 828) | needs more investigation |
| Scrap Boy | [BBS](https://www.lexaloffle.com/bbs/?pid=77443#p) | Not crashing any more, but still has minor graphical issues | needs more investigation |
| The Chamber Scrolls | [BBS](https://www.lexaloffle.com/bbs/?pid=33420#p) | crashes  (Abort- no zlib header found line 336) | needs more investigation |
| The Stroll | [BBS](https://www.lexaloffle.com/bbs/?pid=15316#p) | Appears to be working now (used mapdraw) | will be fixed in next release |
| Tower Noire | [BBS](https://www.lexaloffle.com/bbs/?pid=11028#p) | Appears to be working now (used mapdraw) | will be fixed in next release |
| Willo | [BBS](https://www.lexaloffle.com/bbs/?pid=83251#p) | crashes (abort - nil passed to split on line 243) | will be fixed in next release |
| PicoHot | [BBS](https://www.lexaloffle.com/bbs/?pid=74385) | freezes on Wii U. Seems to work on other platforms | needs more investigation |
