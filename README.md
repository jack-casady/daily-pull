# Daily Pull

A habit game for moving and eating well. Check in each day, keep a streak, and earn card packs to rip open.

## How it works

- **Move 10+ minutes** and the day counts. That earns a Trail Pack and keeps the streak alive.
- **A full workout** adds a Silver Pack. Three in a week (Monday to Sunday) beats the weekly boss for a Gold Pack.
- **Protein first** and **your one rule** each pay 5 shards, and doing all three in a day pays 5 more. 60 shards buys a pack. Duplicate cards also turn into shards.
- **Shields** cover a single missed day automatically. Two missed days in a row reset the streak. Five days moved in a week earns a shield (you can hold two).
- **Streak milestones** (7, 14, 21, 30 days and up) pay Gold and Summit Packs.
- **72 cards** in five rarities. Every card comes in six art styles: Standard, Holo, Pixel, Field Sketch, Nightfall and Gilded.
- **Reasons to come back:** one rare-or-better card is featured each day and boosted in that day's packs, special styles get more likely as the streak grows (7, 14, 30 days), every 10th pack guarantees a special style, and finishing a set (Forest, Meadow, Freshwater, Coast, Sky, High Country) pays a Gold Pack.

You can fill in yesterday if you forgot, but nothing older.

## Files

- `index.html` is the whole app. There is nothing to install or build.
- `manifest.webmanifest`, `sw.js` and the icon files let a phone add it to the home screen and run it full screen, including offline.
- `netlify.toml` holds the hosting settings.

## Where progress is saved

Progress is saved in the browser on the device you play on. Use **Progress > Back up my progress** now and then, and **Restore from backup** to move to another device.

## Tuning the game

The numbers live near the top of the script in `index.html`: the card list (`CARDS`), art styles (`STY`), pack contents (`PACKS`), odds (`ODDS`), shard payouts (`PAY`, `DUPE`), pack price (`SHARD_PACK`) and streak milestones (`MILES`).
