# Heart of the Realm: Seven Memories

A first-person dark-fantasy puzzle mystery built with Godot and GDScript. Explore seven memory chambers, gather evidence, question their inhabitants, and uncover a kingdom's fractured history.

> “The end is a door. The beginning is the key.”

## About the game

You are an heir whose identity appears in records from impossible times. The Heart preserves moments the kingdom tried to erase. Each chamber reveals another piece of the mystery through four memory artifacts, dialogue, and a mechanism that opens the way onward.

The game focuses on exploration, reading, and puzzles. Its environments, memory objects, and characters are assembled from Godot geometry in code; ambient sounds and effects are synthesized at runtime. No external model or audio downloads are needed.

## Implemented features

- Seven themed chapters with 28 memory artifacts in total.
- Rune sequences, a written riddle, clockwork gears, a prayer lock, relic pedestals, and timeline switches.
- First-person movement, mouse look, sprinting, jumping, and ray-based interaction.
- Branching dialogue and evidence/trust checks, including Mira, the Scholar, the Guardian, and the Masked Stranger in the first chamber.
- Chapter keepers and optional witnesses in later chambers.
- An objective HUD and a journal for evidence, memories, and trust information.
- A main menu, session-based Continue Journey, and progressively unlocked level selection.
- Pause, restart chapter, volume and look-sensitivity settings, and control help.
- Touch movement and look, on-screen action buttons, and mobile password entry.

## Run from source

1. Clone this repository or download and extract its source ZIP.
2. Use the Godot **standard editor**; this project uses GDScript and needs no .NET SDK or third-party add-ons.
3. Import the `project.godot` file at the repository root.
4. Allow Godot to import resources, then press **F5** to run the project from its main menu.
5. Choose **New Game** to start the campaign.

**Engine target:** `project.godot` declares Godot **4.7** and **GL Compatibility**; the original project README specifies 4.7.x. Start with that engine series. This is the project's declared target, not a verified minimum version or a claim that other versions work. Record the exact editor version after testing.

The configured viewport is 1280 × 720 with an expanding layout, landscape mobile orientation, and a 60 FPS cap. These settings do not guarantee device performance.

## Controls

| Action | Desktop |
| --- | --- |
| Move | W / A / S / D |
| Look | Mouse |
| Sprint | Shift |
| Jump | Space |
| Talk, examine, activate | E |
| Open or close journal | Tab |
| Pause or resume | P / Esc |
| Toggle touch overlay preview | F1 |
| Enter a console password | Type letters, Enter to submit, Backspace to erase |
| Cancel desktop password entry | Esc |

On touch devices, use the left joystick to move and drag on the right side to look. Buttons provide **JUMP**, **USE**, **RUN**, **LOG**, and **Ⅱ** pause. Password consoles open a text field with the virtual keyboard. Android Back toggles the gameplay pause menu; backgrounding the app requests a pause.

## Chapters

| Chapter | Memory | Main mechanism |
| --- | --- | --- |
| 1 | The Hollow Threshold | Rune switches |
| 2 | The Drowned Archive | Echo riddle console |
| 3 | The Clockwork Observatory | Ordered gears |
| 4 | The Ashen Cathedral | Prayer seal |
| 5 | The Mirrored Garden | Relic pedestals |
| 6 | The Fractured Timeline | Timeline switches |
| 7 | The First Moment | Truth console |

To open a normal Memory Gate, read all four chapter memories, speak to the required keeper, and solve the mechanism. The first chapter specifically requires speaking to the **Scholar**. Other conversations provide context and evidence. Several puzzles remain locked until their clue has been read.

<details>
<summary>Puzzle solutions and campaign finale — spoilers</summary>

1. Find the **Ledger of Runes**, then activate **Moon → Sun → Star**.
2. Read **The Diver's Bell**, then enter **ECHO**.
3. Read **The Stopped Pendulum**, then activate **XI → V → IX**.
4. Read **A Prayer in Reverse**, then enter **RETURN**.
5. Read **The Broken Pane**, then set **left = Mirror**, **centre = Seed**, **right = Mask**. Interacting cycles each pedestal's object.
6. Read **The Loop Diagram**, then activate **FUTURE → ECHO → OBSERVER**.
7. Read **The Last Instruction**, then enter **TRUTH**.

Use each chapter's Memory Gate after completing its other requirements. The seventh gate returns you to the first chamber. Use the separate **Origin Console**, enter **TRUTH** again, and interact with the Memory Gate to reach the campaign finale.

</details>

## Project structure

```text
project.godot                 Project settings, inputs, and autoloads
icon.svg                     Project icon
scenes/
  Menu.tscn                  Configured entry point
  Level1.tscn … Level7.tscn   Chapter scenes using scripts/Level.gd
  Player.tscn                First-person player scene
  Finale.tscn                Campaign finale
  Main.tscn                  Separate older dungeon scene
scripts/
  Level.gd                   Chapter data, world assembly, and puzzle logic
  Player.gd                  Movement, look, and interaction
  WorldBuilder.gd            Geometry, materials, and environment helpers
  LoreStone.gd                Memory artifact visuals and reading
  PuzzleDevice.gd            Interactive puzzle objects
  LevelGate.gd               Progression requirements
  LevelGuide.gd              Chapter keepers
  LevelWitness.gd            Optional witnesses
  GameManager.gd             Scene changes and campaign session state
  Inventory.gd               Evidence collection
  MemorySystem.gd            Flags and event log
  TrustSystem.gd             NPC trust
  StoryManager.gd            Dialogue conditions, effects, and ending data
  AudioManager.gd            Synthesized audio
  npcs/                     First-chamber NPC dialogue
  interactables/            Clues and older dungeon interactions
  ui/                       HUD, dialogue, touch, pause, and ending UI
assets/                     Placeholder audio/model/texture directories
ui/                         Placeholder directory
```

The six autoloads are `Inventory`, `TrustSystem`, `MemorySystem`, `StoryManager`, `AudioManager`, and `GameManager`.

## Current limitations and verification

- Progress and settings are kept in memory only. Closing the game loses them. Continue Journey loads the first incomplete chapter, or chapter 1 after all seven are complete; it does not restore an exact player position. New Game clears campaign progress.
- The menu routes through `Level1.tscn`–`Level7.tscn` to `Finale.tscn`. Five alternate ending definitions and a Heart Altar exist in the older `Main.tscn` content, but that scene is not linked from the normal campaign menu. They are not advertised here as reachable campaign endings.
- The source includes mobile controls and Android lifecycle handling, but includes no export presets, signed mobile package, or standalone desktop/web build.
- This documentation was prepared from file inspection. Engine import, a complete playthrough, platform exports, and physical-device behavior have not been verified as part of that inspection.

## Exporting and publishing

To distribute a playable game, install export templates matching your editor, add a platform preset under **Project → Export**, and use **Export Project**. Export into a `builds/` or `exports/` folder, which this repository ignores. Put tested downloadable builds in GitHub Releases.

A browser version requires a separate Web export and hosting. Android requires its SDK/JDK setup, an export preset, an application ID, and signing configuration. No release build is included in this source repository. See `GITHUB_SETUP.txt` for upload steps and platform guidance.

References: [Godot exporting projects](https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html), [Godot Web export](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html), [Godot Android export](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html), and [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).

## License

No license file was included in the supplied project. A license has not been selected by this repository preparation.
