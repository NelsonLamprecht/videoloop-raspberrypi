# What Video Loop must do

A Raspberry Pi 4 plays one video in a smooth loop, full screen with sound, from power-on, with no network and nobody attending it.

Each line below can be checked on a real Pi. Tests and emulators don't count. Before making a batch, every line should be confirmed with the image you are about to use.

| # | It must | Check on a real Pi | Confirmed with |
| --- | --- | --- | --- |
| 1 | Play within 60 seconds of power-on, after the first boot (proposed) | Time it | Not yet |
| 2 | Loop with no visible jump and almost no dropped frames | Watch the loop point. After the first minute, `dropped` in `events.log` stays at or near `(+0)` for an hour. | rc11, 1080p60 HEVC, in an RX420 case |
| 3 | Run for 2 days without a problem | Leave it on for 2 days. It still plays, and `events.log` has no `player-stopped` lines. | Not yet |
| 4 | Work again after it is switched off and on, except for the problems [listed below](#what-a-restart-does-not-fix) | After any other problem, switch it off and on: the video plays | Not yet |
| 5 | Survive a power cut at any moment | Pull the power 10 times (proposed), during setup and during play | Not yet |
| 6 | Show the video whichever is switched on first, the TV or the Pi (proposed) | Try both orders | Not yet |
| 7 | Play at 1080p60 on HD and 4K TVs | The TV's own info display says 1080p at 60 Hz | HD only, rc11 |
| 8 | Need no network, ever | Set up and play with no network | Not yet |
| 9 | Keep playing if the fan, button, sound or log fails | Start it without a fan, and with a clip without sound | Not yet |
| 10 | Say why, on the card, when it doesn't play | Use a broken video, then read `events.log` | Not yet |
| 11 | Be traceable to its exact image, video and settings | Open `provenance.json` on the card | Not yet |

"Proposed" marks a value that is still a guess.

**Supported:** Raspberry Pi 4, SD cards from 16 GB (proposed), HEVC at 1080p up to 60 fps, cards written on Windows.

**Not included:** other Pi models, remote updates, schedules, more than one video per card.

## What a restart does not fix

A restart starts the player fresh, and the read-only mode discards anything that changed on the main partition. If Linux can't open the boot partition, the video still plays, but without a log. These need more than a restart:

- **Damage to the files the Pi starts from.** They are on the boot partition too, and without them the Pi can't start at all. Write the card again.
- **A damaged video on a new card.** First-boot setup checks the video and shows `FAILED` instead of playing it. If it fails again after a restart, write the card again.
- **A failing SD card.** Use a new card.
