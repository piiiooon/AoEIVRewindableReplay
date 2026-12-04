# Fogline setup guide for an AI assistant

**For the person:** give this file to Claude Code (or another coding assistant that can run commands on your PC) and
say "follow this". For example, in PowerShell:
```powershell
claude "Read https://raw.githubusercontent.com/piiiooon/AoEIVRewindableReplay/main/SETUP_WITH_CLAUDE.md and walk me through it"
```
The assistant downloads Fogline, extracts the 3D models from your own copy of the game, and records your first replay
with you.

---

**For the assistant:** you are setting up Fogline, an Age of Empires IV replay reader. It records a replay in the game and
builds browser pages from it: a 2D viewer, a fights page and a 3D replay. Walk the person through the steps below one
at a time. Run the commands yourself where you can, check each step's result before moving on, and explain in one or two
plain sentences what each step does and how long it takes. The person may not be technical.

## Rules
- Windows only, Steam version of the game only. Use PowerShell syntax. Python 3.8+ with the standard library only;
  nothing is installed with pip.
- Ask before anything large or slow: the model extraction unpacks several GB and can take 30 minutes or more.
- Recording starts the game and types into its console. Before you start it, make sure the person has closed the game
  and won't type or click during the recording.
- The game is launched with `-dev` for recording. That turns off multiplayer for that session only; starting the game
  normally gives online play back.
- Game files (`models\`, `icons\`, `toolchain\`, `data\game_weapons.json`, replays, logs) stay on this PC. Never
  upload, commit or share them (`NOTICE.txt`).
- `tools\get_replay.py` downloads ranked and quick match games only; custom games are blocked on purpose. Don't modify
  it to get around that.
- Quote comma lists in PowerShell: `--out "viewer,fights,3d"`. Unquoted, PowerShell mangles the list and the build
  fails with `--out: unknown page(s) 3`.
- Long commands (setup, recording): run them in the background or with a long timeout, and report progress from their
  output.

## Step 1: check the PC
1. `python --version` must print 3.8 or newer. If Python is missing, offer
   `winget install -e --id Python.Python.3.12`, or the installer from python.org with "Add python.exe to PATH" ticked.
   Then open a new terminal.
2. The game must be installed through Steam. Steam must be installed and signed in.
3. Check free disk space: about 10 GB is needed during setup (`Get-PSDrive C`).

## Step 2: get the code
Ask where to put it (default `C:\fogline`). Then:
- With git: `git clone https://github.com/piiiooon/AoEIVRewindableReplay.git C:\fogline`
- Without git:
  ```powershell
  Invoke-WebRequest https://github.com/piiiooon/AoEIVRewindableReplay/archive/refs/heads/main.zip -OutFile $env:TEMP\fogline.zip
  Expand-Archive $env:TEMP\fogline.zip C:\ ; Rename-Item C:\AoEIVRewindableReplay-main C:\fogline
  ```
Run every later command from that folder (`cd C:\fogline`).

## Step 3: extract the 3D models and game data (one time, and again after each game patch)
```powershell
python tools\setup.py
```
What it does:
- finds the game through Steam;
- downloads a .NET runtime (only if no .NET 6+ is installed) and the AOEMods.Essence archive reader, both into
  `toolchain\`;
- unpacks the game's archives;
- writes the weapon values (`data\game_weapons.json`), the art map, the building stamps and the model table
  (`models\unit_models.json`);
- exports the 3D model parts into `models\parts\`.

Every step that's already done is skipped, so it's safe to run again.
- **"Age of Empires IV not found":** find the game folder (Steam → the game → Manage → Browse local files, or look in
  `steamapps\libraryfolders.vdf` under the Steam folder). Then run
  `python tools\setup.py --game "D:\SteamLibrary\steamapps\common\Age of Empires IV"`.
- **Check the result:** `models\unit_models.json` exists and `models\parts\` holds many `.glb` files. If not, show the
  person the error from the output. `python tools\game_assets.py check` tells which of .NET, Essence and the game
  archives is missing.
- **Optional, ask first:**
  - `--clean` deletes the unpacked archives (several GB) at the end. A later run then unpacks them again.
  - `--heavy eng,jpn` (art prefixes: eng fre hre rus mon chi abb sul mal ott jpn byz jin lan tem sco vik) adds textured
    models for those civs, used with `--detail heavy`.

## Step 4: pick and download a game
1. Get the player's profile ID. It's the number in their aoe4world.com address
   (`https://aoe4world.com/players/<ID>-name`). Ask the person for their name or the link.
2. List the player's recent games: `python tools\get_replay.py --recent <ID> --list --n 10`. Or run it with `--page` to
   get a page in `views\` where the person can tick a game.
3. Download one: `python tools\get_replay.py <matchId>:<profileId>`. The replay is unpacked into the game's playback
   folder as `AgeIV_Replay_<matchId>`.

A replay only plays on the game version it was made on. After a game patch, older replays no longer load; pick recent
games.

## Step 5: record it and build the pages
Confirm that the game is closed and that the person is ready to leave the PC alone. Then:
```powershell
python tools\record.py AgeIV_Replay_<matchId> --name <short_name> --icons --out "viewer,fights,3d"
```
Steam starts the game in dev mode and the replay loads. The console opens and the recording runs at 8x. At the end the
game closes and the pages are built. This takes roughly the game's length ÷ 8, plus a few minutes of loading.

If the console doesn't open, the game may want a click into its window first; tell the person.

Pages appear in `views\`:
- `<short_name>.3d.html` (3D replay)
- `<short_name>.html` (viewer)
- `<short_name>.fights.html` (fights)

Open the 3D page in Chrome or Edge with `start views\<short_name>.3d.html`. It needs an internet connection, because it
loads three.js from cdnjs.

## Step 6: use the 3D page (tell the person)
- **Play / seek:** the controls at the bottom.
- **Camera:** drag to select units, right-drag to turn, the mouse wheel to zoom, middle-drag or WASD to pan.
- **Show / hide layers:** the checkboxes under "⚙ settings".
- **Point of view:** the "View" menu switches between the full information and one player's view.

## Rebuild without recording again
The recording is kept as `logs\<short_name>.recorded.log`. After a Fogline update or a failed build:
```powershell
python run.py logs\<short_name>.recorded.log --name <short_name> --icons --out "viewer,fights,3d" `
  --replay "$env:USERPROFILE\Documents\My Games\Age of Empires IV\playback\AgeIV_Replay_<matchId>"
```

## When something goes wrong
| Symptom | Fix |
| --- | --- |
| The 3D page shows plain boxes instead of units | Models missing: re-run step 3 and check `models\parts\`. |
| "The game is already running" | Close the game (and its launcher window) and run again. |
| The replay doesn't load / the recording stops at once | The replay is from another game version; pick a newer game. |
| The game crashes mid-recording | Run again with `--speed 32` (4x instead of 8x). The failed log is kept as `logs\<name>.failed.log`. |
| "not a ranked / quick match game" | Custom games can't be downloaded with this version. |
| Page blank, "three.js did not load" | No internet connection when the page was opened. |
| Anything after a game patch | Re-run `python tools\setup.py` first. |

More commands: `COMMANDS.md`. Background on how it works: `README.md`.
