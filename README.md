# NeoTurfMastersPlus+9H[TREX]

Neo Turf Masters (Neo Geo MVS/AES) with **Scotland added as a 5th course**, all four original courses kept, plus a **9-cheat trainer**.

**Download:** [version 3 release](https://github.com/theenemy-thd/NeoTurfMastersPlus/releases/tag/v3.0) (latest). Patches only, no ROMs. Older versions are still on the [v2.0](https://github.com/theenemy-thd/NeoTurfMastersPlus/releases/tag/v2.0) and [v1.0](https://github.com/theenemy-thd/NeoTurfMastersPlus/releases/tag/v1.0) releases.

- `NeoTurfMastersPlus+9H.TREX._v3_neo_patch.zip`: BPS patches for the .neo file (NeoSD, MiSTer, Geolith). One patch is for a `turfmast.neo` made with NeoBuilderUI 1.06 (CRC32 F00C2138), the other for the base .neo in the README (CRC32 D57A1F75). Check your file's CRC32 and pick the matching one.
- `NeoTurfMastersPlus+9H.TREX._v3_MAME_patch.zip`: BPS patches for the MAME `turfmast` ROM set (makes the `turfsco` set), plus a MAME software list entry.

Each zip has a README with the base hashes and steps.

![Course select with Scotland](screenshots/05_course_select_scotland_in.png)

## Features

- **Scotland (Edinburgh Old Links)** from the Neo Geo CD version as a 5th course, with its graphics, hole maps and announcer voice. Germany, Japan, USA and Australia are all kept. Press D on course select to switch Scotland in or out.
- **Title voice per region:** Japan says "Big Tournament Golf", USA and Europe say "Neo Turf Masters".
- **High scores:** MVS saves to backup RAM as normal. AES now saves high scores and course records to the memory card and loads them at power-on.
- **Double Yardage** game option from the CD version. It isn't a cheat, so scores still save, in their own tables.
- **Trainer menu** with 9 cheats: play all 18 holes, no wind, perfect power, easy putting (no green break), always perfect putt power, auto aim putts, no penalty strokes (OB and water), free play, start hole (A = next, B = previous; skipped holes count as par). High scores are not saved while any cheat is on.
- **PLUS title screen (version 2):** an animated green "PLUS" logo (a "+" on the Japanese title), a spoken "plus" after the title voice, and with Double Yardage on, a bouncing "DOUBLE YARDAGE!" badge and a "Double Yardage" voice.
- **Version 3:** small MVS fix. The "DOUBLE YARDAGE!" badge now sits a little lower, so the NAZCA copyright text no longer writes over it.

**Compatible and tested on NeoSD** (version 1). Also runs on MiSTer, Geolith and MAME. Versions 2 and 3 only change the title screen and have been tested in MAME.

## Screenshots

![Scotland Open intro](screenshots/06_scotland_open_intro.png)
![Scotland hole 1](screenshots/07_scotland_hole1_tee.png)
![Trainer menu](screenshots/02_trainer_menu_credits.png)
![Perfect putt](screenshots/10_perfect_putt_holed.png)

## Credits

Hacked by TheEnemy. Many thanks to centaur2 for all his time and effort for NeoSD support.

Tested by ThePaw and centaur2.
