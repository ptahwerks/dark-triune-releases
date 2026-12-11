# Dark Triune by PtahWerks


Dark Triune reimagines Diablo I inside Diablo II: Resurrected. Start in Tristram and descend sixteen floors to Diablo. Version 0.1.0 runs on Windows x64. Setup requires internet access, and gameplay is offline.


## What changes from vanilla Diablo II: Resurrected?

| Vanilla D2R | Dark Triune 0.1.0 |
| --- | --- |
| A new hero starts in the Rogue Encampment and follows the Act I quest line. | A new offline hero starts in **Tristram**. The main route descends sixteen floors through the Cathedral, Catacombs, Caves and Hell to Diablo. |
| Tristram is a destination in the Cain rescue quest. | Tristram is the campaign hub. Its townspeople offer their own services, quest introductions, gossip and follow-up dialogue as the story progresses. |
| D2R's quest log tracks the act campaign. | A custom **Dark Triune journal** tracks the new campaign and side quests. Press **J** on the default keyboard layout. The mod also provides journal and HUD layouts for controller play. |
| D2R companions are hired mercenaries. | Aidan, Moreina and Jazreth are recruitable story companions with distinct combat roles and dialogue. Aidan can join in Tristram, Moreina becomes available after the Butcher, and Jazreth is encountered deeper in the dungeon. |
| Skills come primarily from class trees, equipment and charges. | The campaign adds findable **spellbooks** with ranked spells, including books on dungeon shelves. Diablo I-inspired equipment and quest rewards join the loot pool. You still create a D2R hero and fight using D2R's combat engine. |
| The world is framed by D2R's fixed-angle camera. | Dark Triune adds a **perspective camera** with manual zoom and orbit, and adapts the terrain and presentation for that view. Use mouse and keyboard or one Xbox-compatible controller. |

### The Diablo I campaign

- **Sixteen rebuilt floors.** Descend through alternate layouts and visit side areas such as King Leoric's Tomb, the Poisoned Water Supply, the Chamber of Bone, the Halls of the Blind and the Unholy Altar.
- **Returning quests and encounters.** Face the Butcher and King Leoric, recover Ogden's sign, meet Gharbad and Zhar, and follow quests such as Arkaine's Valor, the Black Mushroom, the Anvil of Fury and the Warlord of Blood. Dark Triune adds its own quest interactions, encounters, layouts and rewards around those stories.
- **Tristram services.** Griswold trades and repairs, Pepin heals and sells supplies, Adria trades and repairs, Cain identifies items, and Wirt offers trade and gambling. Talk to townspeople again after quests for follow-up dialogue.
- **Returning and new dialogue.** Setup imports original recordings from your licensed installation. Dark Triune adds quest scenes, companion conversations, and reactions to campaign progress. Some new lines use AI-generated voices, as disclosed below.

### Dark Triune's changes to the world and combat

- **Interiors and lighting.** Rebuilt rooms use ceilings, solid walls, dungeon furnishings and overhead fixtures designed for the perspective camera. Look for reworked cave water and shorelines, and interiors such as the Unholy Altar's Gothic masonry and bonework.
- **Encounter design.** The mod adds its own monster placements, ambushes, boss rooms and route mechanics. Doors, seals and interactable objects are part of how you progress through the dungeon.
- **Town and dungeon presentation.** The mod adds new scenery, character and item visuals, custom sky and lighting work, and feedback for interactions with quest objects. The campaign uses its own quest progression and a separate mod save location.

<details>
<summary>Late-game details and spoilers</summary>

- The search for Archbishop Lazarus takes you through the Unholy Altar and the Books of Vileness. Hell Level 16 uses four skull levers to open the route to Diablo.
- The release includes the original Lazarus and Diablo ending films, prepared locally by setup from your copy of Diablo. The Diablo I ending is the campaign endpoint. Continuing into D2R's Act I on Nightmare is optional.

</details>

When you first load the mod, create a **new offline hero**, speak to **Aidan by the well** in Tristram, and open the journal to follow the new campaign.

## Download


Open the [latest release](https://github.com/ptahwerks/dark-triune-releases/releases/latest) and go to its **Assets** section and choose **Dark-Triune-Setup-0.1.0.exe**. The installer is unsigned. It contains the same Dark Triune mod package used in the successful second-PC playtest and uses a new setup wizard.


- Size **1,832,538,917 bytes**
- SHA-256 `15CD1CC7147C559BEBCA4C07F938E8067D5DB328EE37CB1B818BBE75D3268533`


## Install


1. Use your own licensed English Diablo installation with `Diablo.exe` and `DIABDAT.MPQ`, and Diablo II: Resurrected build **3.4.95032**. Allow at least **3 GiB** of free space for temporary files and **7 GiB** on the D2R drive, plus space for the installer download.
2. Launch unmodified Diablo II: Resurrected through Battle.net once, confirm Offline opens, and exit. Back up your saves before installing.
3. Run the setup EXE and confirm both game folders. After you approve installation and any required loader update, setup downloads and verifies the pinned FFmpeg archive and fetches D2RLoader when needed. An existing matching loader is reused. Setup backs up any loader files it replaces.
4. After setup succeeds, open **Dark Triune** inside the D2R game folder, run **Dark-Triune.exe**, and choose **Offline**.


Setup downloads about **235 MB** for FFmpeg and another **48 MB** if it needs to install or update D2RLoader. It uses the official upstream GitHub Releases and imports original assets from your local game installations.


The new wizard passed Windows installation tests for a fresh setup, reuse of D2RLoader 1.4.1-beta, and an approved upgrade from 1.3.1-beta. All three tests verified the installed mod files.


Dark Triune includes AI-generated voices for new dialogue, modeled on the original voices. Dark Triune is an independent fan project without endorsement from Blizzard or the original voice actors.


## Credits and third-party components

Dark Triune started from emmericp's [D2R-3D plugins](https://github.com/emmericp/D2R-3D), since largely rewritten.


The versions below are pinned for compatibility. Each component remains the work of its respective rights holders and carries its own terms and notices.


| Component | Version | How setup obtains it | Upstream |
| --- | --- | --- | --- |
| D2RLoader | 1.4.1-beta | Downloads the official ZIP when a matching loader is missing | [Official tagged release](https://github.com/D2RLoader/D2RLoader/releases/tag/v1.4.1-beta) |
| FFmpeg for Windows by Gyan Doshi | 8.0.1 full build | Downloads the official Windows ZIP during setup | [Windows build and source revision](https://github.com/GyanD/codexffmpeg/releases/tag/8.0.1) · [FFmpeg project](https://ffmpeg.org/) |
| StormLib | 9.26.0.3 | Included under the MIT License to read Diablo’s MPQ archive | [StormLib project](https://github.com/ladislav-zezula/StormLib) |
| CascLib | 1.50.0.206 | Included under the MIT License to read D2R’s CASC storage | [CascLib project](https://github.com/ladislav-zezula/CascLib) |

See the installed **Dark Triune/Licenses** folder for notices.
