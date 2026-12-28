## DCS Strike Package

A simple mission creator for DCS World. Pick an era, a map, your aircraft and a mission type, press a button, and get a ready-to-fly `.miz` file with a full briefing that shows up on your kneeboard.

## What it does

- Creates a scripted `.miz` and saves it to your `Saved Games\DCS\Missions` folder (or wherever you choose).
- Mission types: strike, CAS, SEAD, DEAD, CAP, intercept, naval strike and ferry.
- Pick era, map and aircraft (WW2, early Cold War through modern, blue or red). Only valid combinations are offered, and only aircraft and maps you own.
- Mission length: short (15-20 min), medium (20-30 min) or long (35-45 min).
- Package of 1-3 flights (for example CAP + SEAD + strike) on one timeline, with AI wingmen and escorts. Multiplayer slots supported (1-4 humans in your flight).
- Real weapon loadouts per role and year, set automatically.
- Briefing in your kneeboard: an overview page, a page for each flight with waypoints and timings, plus target and SAM photos. Also exported as a PDF.
- Active-war or pre-emptive posture, with enemy defences from light to heavy.
- Helicopter mode (beta test).
- Easy to run: double-click `INSTALL.bat` once, then start the program from the shortcut it creates. No typing commands.

## Screenshots - Flight briefing pages
<img width="1600" height="640" alt="image" src="https://github.com/user-attachments/assets/f715bea9-7060-49bc-abed-d472701b525d" />


<img width="768" height="1024" alt="image" src="https://github.com/user-attachments/assets/9561525d-bfaf-4837-a4bc-edfdd14d9e22" />



## Install

1. Download the latest zip from **Releases**. Right-click the zip, choose **Extract All...**, and extract it anywhere. Don't run anything from inside the zip.
2. Open the extracted folder and double-click **`INSTALL.bat`**. It installs Python if you don't have it, then the libraries the program needs, downloads the runway data, and puts a **DCS Strike Package** shortcut on your desktop. It needs an internet connection and takes a few minutes. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.
3. Open **DCS Strike Package** from the desktop shortcut. If the shortcut does nothing, double-click `DCS Strike Package.bat` in the program folder instead. It shows error messages.
4. Choose your options, click **Generate .miz...**, and load the mission in DCS.

**Folders not found?** If the program can't find your DCS World or Saved Games folder, it asks you to browse to them when it starts, and remembers your choice.

**Updating:** download the new zip, extract it, and run `INSTALL.bat` again. The **Check for updates** button tells you when a new version is out.

##What’s new in v1.0.3

- **Coordinated departures.** Cold-start estimates account for startup, alignment, taxi distance and the final route. If support needs a head start, your briefing recommends how long to wait on the ramp. Waiting AI flights can launch when you taxi or when their timer expires, whichever comes first.
- **AI strike and SEAD.** Updated target assignments, bombing orders and F-4E Shrike settings for SA-3 missions. Generated Phantom CAP flights no longer inherit bombs from a strike preset.
- **Airborne support.** AWACS can hold farther from the action before moving forward. Package flights use distinct radio callsigns.
- **Active frontlines.** Ground groups enter combat in waves. Infantry squads can receive up to two replacements per side in each engagement. If both squads remain intact and silent, the generator’s mission script can move one squad, then try a new location for the pair.
- **Terrain and placement.** The generator checks opposing groups together and checks shoreline clearance around airfield defences on narrow islands.
- **Offline mission checks.** A new validation tool can catch missing opponents, timing discrepancies and questionable unit placement before you fly.

## Credits and licence

Built on [pydcs](https://github.com/pydcs/dcs) (LGPL-3.0). Not affiliated with or endorsed by Eagle Dynamics. DCS World is a trademark of Eagle Dynamics SA.

Licence: MIT (see the `LICENSE` file).

## Known issues

Caucasus, Persian Gulf, Marianas, Germany Cold War, Syria, Nevada and Afganastan fully scanned for more accurate unit placement I need help from users that have the other maps 
- The small MapScan program scans it in a few minutes and sends me the result. [(link)](https://github.com/captain-dazz/MapScan/releases/tag/v1)


This is an early release. Some features have had limited testing in DCS. Helicopter mode is a beta and hasn't been flown in DCS yet.
