<p align="center">
  <img src="docs/logo_circulo.png" width="160" alt="Town Stories">
</p>

<h1 align="center">Town Stories</h1>

<p align="center">
  <b>A living diary of your town in The Sims 3.</b><br>
  Follow the Sims you choose and see everything that happened to them, even while you are playing someone else.
</p>

<p align="center">
  🇺🇸 <b>English</b> · 🇧🇷 <a href="README.pt-BR.md">Português</a>
</p>

> **Download:** [latest release](https://github.com/Jindevils/TownStories/releases/latest) (two files: `TownStories.package` and `TownStories.asi`).
> Already have the mod? The game tells you when a new version is out and opens the page for you to download it. **Before updating, make sure there are no two copies of Town in your `Mods` folder.**

## What it is

Your town lives on its own: Sims date, marry, move, change jobs, have kids and pass away while you are busy with another family. **Town Stories** writes it all down with the in-game date and time and tells you about it in its own panel, styled after The Sims 3.

It also stirs the town up: there is an elected mayor, an overdue power bill, buses with drivers, neighbors with opinions, rumors on the loose and an egg truck nobody can ignore. Whatever you don't like, you can turn off.

![The town](docs/en/cidade.png)

## Features

### News and people

**News:** choose who to follow, from any household, and get a card for every romance, wedding, breakup, baby, promotion, firing, move or farewell. Your tracked Sims on one side, the whole town on the other.

![News](docs/en/noticias.png)

**Town newspaper:** the same news, with a headline, highlights and obituaries. It only prints what really happened. The classifieds, with job openings, are one tab away.

![Town newspaper](docs/en/jornal.png)

**Residents and My family:** every Sim's profile, the family tree, traits that only show up once you discover them, love life, missions, achievements, a diary and an album with a lifetime of memories.

![Residents](docs/en/moradores.png)

**Gossip:** spread a rumor, true or not, and see whether it sticks or comes back to you. You can pay to bury it, confront people and even end up in court.

![Gossip](docs/en/fofocas.png)

**Sinder** ❤️: a dating app with the town's singles. Profiles may lie.

![Sinder](docs/en/sinder.png)

### Home and money

**Bills:** power, water, trash, internet, TV and phone, each on its own bill. Skip one and it gets cut off.

![Bills](docs/en/contas.png)

**Bank:** an account for each Sim, street ATMs, savings, a card and loans (from the bank, a relative or a loan shark).

![ATM](docs/en/atm.png)

**Market and fridge:** shop at the stand or have it delivered, put it all in the fridge and cook with what you have. Food goes bad.

![Market](docs/en/mercado.png)
![Fridge](docs/en/geladeira.png)

**Renting and property:** rent your home, share a building with an elected manager, buy houses and businesses, and find out what having tenants is like.

![Business](docs/en/negocios.png)

**Guests:** relatives come to stay for a few days. Some of them know when to leave.

![Guest room](docs/en/hospedes.png)

### The town

**City Hall** 🏛️: elections with campaigns, debates and votes; decrees and laws with real effects in game; a treasury, crises and petitions. Someone in your family can become mayor and find out the hard part comes after.

![City Hall](docs/en/prefeitura.png)

**Neighborhoods:** every street has its class, rules the residents vote on and neighbors to win over.

![Our street](docs/en/bairro.png)

**On the street:** buses with lines, stops and passengers; traffic that gives way; planes in the sky; a garbage truck; crime and police; ambulances; busier nights; encounters on the sidewalk; the egg truck; and neighbors who wake up with a plan.

**Minimap:** streets, bus stops, places and people you know. Click a place and choose how to get there.

**Classes:** every course in town on one board. Enroll, and your Sim walks to the building by themselves.

![Classes](docs/en/escola.png)

### New jobs

**Hop Sim:** the town's ride app. Call a ride, or take the wheel and make a living out of it.

<p align="center">
  <img src="docs/en/simbora.png" width="280" alt="Hop Sim">
</p>

**House cleaner:** take your clients' keys, go to their homes and clean, while yours waits.

![House cleaner](docs/en/diarista.png)

### Sim life and pastimes

- Wants and fears, life phases, trauma, health, conscience, nicknames and new moodlets.
- Challenges, photo mode, lottery, party meter and floor plan references for building.
- **Sticker album**, with famous faces from the series to stick and trade.

![Sticker album](docs/en/figurinhas.png)

### A new bar for the game

**The street** replaces the game's bottom bar with an actual street: your house, City Hall, the bank and the shops. Prefer the usual one? Switch back in **Settings › Appearance**.

![The street](docs/en/rua.png)

### New version notice

When a new version is out, the game tells you. In **Manual › Deliveries** you see what changed and open the page to download it. Then just swap the two files with the game closed.

### And more

- **Town Manual**, inside the panel, with a leaflet for every feature.
- Your Sim's phone, with apps and a quick version of every screen.
- Adjustable size, configurable shortcuts, light and dark looks.
- Almost every feature can be turned off on its own.
- English and Portuguese, with language files anyone can translate.

The mod is in development, and some features are still being tested.

## How it works

Two parts, installed together:

| File | Where | What it does |
|---|---|---|
| `TownStories.package` | `Documents\Electronic Arts\The Sims 3\Mods\Packages\` | Script mod: reads the game data, records events, runs City Hall, rumors and the rest, and stores everything in your save. |
| `TownStories.asi` | `The Sims 3\Game\Bin\` (needs a 32-bit ASI loader) | Watches the keyboard shortcuts and opens the panel in its own window over the game. |

- Default shortcuts: **Ctrl+Shift+T** opens the panel and **Ctrl+Shift+N** opens the phone (both can be changed in Settings).
- Tracked Sims, history, notes, groups, diary and City Hall live **in your save** and survive saving, quitting, traveling and moving to another town.
- Works with the base game; expansion content only shows up if you own that expansion.
- Plays well with the NRaas suite (StoryProgression, MasterController, ErrorTrap and others).

## Requirements

- The Sims 3, **Steam version 1.67** or **EA App version 1.69**. The same two files work on both.
- A **32-bit** ASI loader for `TownStories.asi` (see below).
- Story progression, either one:
  - **EA's own story progression** (turn on "Story Progression" in the game options): enough for the town to date, marry, have kids, change jobs and move on its own.
  - **NRaas StoryProgression** (optional mod): the town moves more and in more ways, so there is more to tell.
  - With story progression off, the mod still records what happens to your household and to the Sims you interact with.

## Installing the ASI loader

`.asi` files are not read by the game itself: they need a small helper DLL in the game folder, the **ASI loader**. Use **Ultimate ASI Loader** by ThirteenAG.

1. Download it from the official page: https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases. Take the **32-bit (Win32)** file, `Ultimate-ASI-Loader.zip`, **not** the one marked x64. The game is 32-bit, and a 64-bit loader is ignored without any warning.
2. Unzip it. Inside there is a `dinput8.dll`. Rename it to **`wininet.dll`** (this is the name tested with this mod, on Steam and on EA App).
3. Put `wininet.dll` and `TownStories.asi` in the game's `Game\Bin` folder:
   - Steam: `...\steamapps\common\The Sims 3\Game\Bin`
   - EA App: `<your install folder>\The Sims 3\Game\Bin`
4. Start the game.

- **Already use other `.asi` mods** (Sims 3 Performance, ts3native, Apex Radiance, BadgeTracker...)? Then you already have a loader: just drop the `.asi` next to it. Use only **one** loader.
- To check a loader you already have: right-click the DLL → Properties → Details. The product name should say `Ultimate-ASI-Loader-Win32`.
- If `Game\Bin` already has a `d3d9.dll` from another program (for example NVIDIA RTX Remix), don't name the loader `d3d9.dll`; `wininet.dll` avoids that clash.

## Installing the mod

Download `TownStories.package` and `TownStories.asi` from the [latest release](https://github.com/Jindevils/TownStories/releases/latest).

1. Close the game.
2. Make sure your Mods folder is set up for script mods (`Resource.cfg` in `Documents\Electronic Arts\The Sims 3\Mods`).
3. Put `TownStories.package` in `Documents\Electronic Arts\The Sims 3\Mods\Packages` (any subfolder works). Keep only **one** copy: search your whole `Mods` folder, subfolders included, for `TownStories`. A forgotten old copy shows the wrong interface and gets in the way of updates. The `TownStories_Quadros` folder can stay. Delete old `TownChronicles.package` / `SimTracker.package` files.
4. Put `TownStories.asi` in `Game\Bin`, next to the ASI loader, and delete an old `TownChronicles.asi` or `SimTracker.asi` there. If you have the game on Steam and on the EA App, put it in both `Game\Bin` folders.
5. **Always install the two files together.** On the EA App version, the `.package` without its `.asi` can close the game when a save loads.
6. Load a save and press **Ctrl+Shift+T**.

To uninstall: close the game and delete the `.package` and the `.asi`. Your save keeps working.

## Also by the same author

[TS3Notifications](https://github.com/Jindevils/TS3Notifications): a notification drawer that keeps every notification of your game in one list. Independent from Town Stories; use one, the other or both.

---

<sub>Screenshots use sample residents, so some names are in Portuguese. The Sims 3 is a trademark of Electronic Arts; this is an unofficial fan-made mod.</sub>
