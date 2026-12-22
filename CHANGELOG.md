![Banner](https://raw.githubusercontent.com/SkrubbySkrubInAShrub/nordic-souls-PBR/main/.github/NordicSoulsBanner.png)

<p align="center">
  <a href="https://github.com/SkrubbySkrubInAShrub/nordic-souls-PBR/blob/main/README.md">ReadMe</a> |
  <a href="https://www.nexusmods.com/skyrimspecialedition/mods/158119">Nexus</a> |
  <a href="https://discord.com/invite/9cRs3KPyuW">Discord</a> |
  <a href="https://ko-fi.com/geborgen">Ko-fi</a> |
  <a href="https://loadorderlibrary.com/lists/nordic-souls-3-0-1-pbr-edition">Modlist</a> |
  <a href="https://github.com/SkrubbySkrubInAShrub/nordic-souls-PBR/blob/main/GAMEPLAYGUIDE.md">Gameplay Guide</a> |
  <a href="https://github.com/SkrubbySkrubInAShrub/nordic-souls-PBR/blob/main/MODIFICATIONGUIDE.md">Modification Guide</a> |
  <a href="https://github.com/SkrubbySkrubInAShrub/nordic-souls-PBR/blob/main/PERFORMANCEGUIDE.md">Performance Guide</a> |
  <a href="https://github.com/SkrubbySkrubInAShrub/nordic-souls-PBR/blob/main/CHANGELOG.md">Changelog</a> |
  <a href="https://github.com/SkrubbySkrubInAShrub/nordic-souls-PBR/blob/main/FAQ.md">FAQ</a>
</p>

## Contents

- [Version 2.0.0](#version-200)
- [Version 1.6.1](#version-161)
- [Version 1.6.0](#version-160)
- [Version 1.5.0](#version-150)
- [Version 1.3.1](#version-131) a.k.a. 1.4.0
- [Version 1.3.0](#version-130)

## Version 2.0.0

**This update is not save-safe.** Start a new game.

The second major release of PBR Edition: new weather, trees and grass, Community Shaders 2.0, and a lot of new PBR armor, creatures and clutter. Beyond Skyrim: Bruma has been removed.

### Beyond Skyrim: Bruma Removed
- Bruma, its assets, its patches and The Halls of Rielle are gone. We asked the community first: 76% of 501 votes were for removing it

### Community Shaders 2.0
- Updated Community Shaders from 1.8 to 2.0, back on the official releases instead of our custom build
- Rudy ENB is replaced by Community Shaders' own post-processing, with Skrub's Azure Soul preset
- New effects: physical sky with volumetric clouds, height fog, auroras, tree wind and improved skin shading
- The volumetric clouds are the most expensive new effect. If you need more FPS, turn them off first (Physical Sky in the Community Shaders menu). Overcast weather will look much clearer without them

### Weather and Landscape
- Azurite Weathers III replaces Obsidian Weathers
- Nature of the Wild Lands (with Nordic Cut) replaces Enhanced Vanilla Trees, with PBR
- Nahl Frod replaces Freak's Floral Fields as the grass mod, with PBR
- Grass now also grows on top of many rocks and cliffs

### Sentinel PBR Coverage
- Many more of Sentinel's armor and weapon variants now have PBR. Several had been left out because they didn't
- Thalmor (Elven and Glass), Vvardenfell Glass, Gilded Ebony and Orcish Hide sets are now enabled, all with PBR
- The five Skyforge steel weapons now have PBR in third person and no longer look black
- Daedric Armor Redone, Yaldabaoth and Race Armor Expansion are now distributed through Sentinel, also with PBR

### Armor and Weapons
- New armor, all with PBR: Daedric Armor Redone, Naga-Kur, Yaldabaoth, Lastriem, Race Armor Expansion and a redone Companions Wolf Armor
- New weapons: Dawnguard Arsenal, Excalibur, Severance, Clanbringer, Gilded Remnant and Legionary's spears
- Cloth physics for many more outfits, including mage robes, College robes, Sons of Skyrim and Realistic Armor

### Creatures and Characters
- New wolves (Canidae), sabrecats (Felidae) and dragons (Iconic's Dragon Retexture, Majestic Dragons - Beauty), and a PBR vampire lord
- New looks for Aela, Argis, Elisif, Erandur, Frea, Mjoll, Uthgerd, Harkon and Valerica
- Removed Karura's Ordinary People Refined and Children of the Wave
- Reverie replaces BnP as the female skin

### World
- Added Environs and Evolving Locations: abandoned farms, shacks and other places that change over time
- Added Unmarked Locations Pack and Eastern Dwemer Towers of Solstheim
- More clutter and food with PBR: Skyrim Food Expansion, Oui Oui Baguette, Ignoble Beds, TMD Winery and Praedy's Soul Gems

### Gameplay
- Lawless bandits, Madmen Forsworn, Dragon Cult draugr and dragon priests now use the current Adamant and Hand to Hand perks
- Fewer level 1 bandits when you are high level, and fewer enemies far above your level
- Rebalanced the new unique weapons to fit their tier
- Added a swimming overhaul and diving

### Interface
- New main menu, Character Menu and Custom Skills Menu
- Reticle Arcs replaces Casting Bar and Oxygen Meter
- Removed Description Framework and its item descriptions

### Fixes
- Should fix crashes when choosing dialogue options and when leaving Embershade Mine
- Should fix black female faces in character creation
- Fixed mismatched or broken faces on many NPCs
- Fixed the female vampire lord's mismatched body and missing textures
- Masterwork's unique items have their correct enchantments again
- Neloth now sells Lost Arcana's tomes
- Fixed the small floating bar on the ground in first person
- Fixed quiet dialogue, lanterns hanging from nothing, and the repeated aTweaks message

### Summary
- **Added:** 359 mods
- **Removed:** 225 mods
- **Updated:** 310 mods

### Detailed Reports
- [Full changelog](changelog/v2.0.0/changelog.md) — complete added/removed/updated mod lists
- [Diff report](https://skrubbyskrubinashrub.github.io/nordic-souls-PBR/changelog/v2.0.0/diff.html) — full modlist diff
- [Coverage report](https://skrubbyskrubinashrub.github.io/nordic-souls-PBR/changelog/v2.0.0/coverage.html) — coverage details
- [Load order](loadorder/v2.0.0/) — load order, modlist, plugin groups, and plugins files

## Version 1.6.1

**This update is not save-safe** — the fixes required plugin changes.

A bugfix release that pulls in the fixes from the Nordic Souls 3.2 release.

### Fixes
- Added GC Bug Fix (SKSE plugin)
- Replaced the Vampire Headpart fix for High Poly Head with the Apprentice - High Poly Head - USMP patches
- Removed FFF_SlopLOD

### If you crash on load after updating
From Jack (the original Nordic Souls author):
- Press `WIN + R`
- Enter `%LocalAppData%`, press `OK`
- Find and navigate to the `Skyrim Special Edition` folder
- Delete `ContentCatalog.txt`

### Summary
- **Added:** 2 mods
- **Removed:** 2 mods
- **Updated:** 0 mods

### Detailed Reports
- [Full changelog](changelog/v1.6.1/changelog.md) — complete added/removed/updated mod lists
- [Diff report](https://skrubbyskrubinashrub.github.io/nordic-souls-PBR/changelog/v1.6.1/diff.html) — full modlist diff
- [Coverage report](https://skrubbyskrubinashrub.github.io/nordic-souls-PBR/changelog/v1.6.1/coverage.html) — coverage details
- [Load order](loadorder/v1.6.1/) — load order, modlist, plugin groups, and plugins files

## Version 1.6.0

**This update is probably not save-safe.**

This update brings us in line with NS 3.2.0 and fixes major issues from the previous update

### Gameplay Overhauls
- Major Simonrim refresh: Adamant 6, Blade and Blunt 4, Hand to Hand 2, Starfrost 2, plus Mysticism, Thaumaturgy, Pilgrim, Mundus, and Aetherius updates
- Added Apprentice - A Class Overhaul, Lost Arcana (Anniversary Edition spells for Simonrim), and the Adamant Evasion, Spell Speed, and Power Attack Speed addons
- Swapped Blazing's Ascension for Ascension - Adamant 6 Patch
- Removed Biggie Traits and its patches, along with NS - Agility Expansion

### Horses and Followers
- Swapped A Horse's Life for Simplest Horses, and followers now ride horses
- Updated Simple follower framework

### Characters
- Vampire fixes: headpart fix for High Poly Head, Assorted Vampire Fixes and Tweaks, and vampire eye glow removal hotfixes for the Children of... NPC overhauls
- Fixed broken NPCs

### Animations
- Added Vanargand Animations II sword sets (non-combat locomotion, low stance, normal attacks) and updated TK Dodge RE, OAR, and Pandora

### Community Shaders
- New optimized grass: more range, for much less performance cost. 

### PBR Updates
- Updated Tomato's PBR Vanilla Trees, Tomato's Whiterun Remake, Draugrs PBR, Legacy of Ysgramor PBR, Realistic Armor PBR, and Sons of Skyrim PBR

### Cached Recursive Directory Walk
- Cached Recursive Directory Walk now runs passively

### Summary
- **Added:** 41 mods
- **Removed:** 20 mods
- **Updated:** 69 mods

### Detailed Reports
- [Full changelog](changelog/v1.6.0/changelog.md) — complete added/removed/updated mod lists
- [Diff report](https://skrubbyskrubinashrub.github.io/nordic-souls-PBR/changelog/v1.6.0/diff.html) — full modlist diff
- [Coverage report](https://skrubbyskrubinashrub.github.io/nordic-souls-PBR/changelog/v1.6.0/coverage.html) — coverage details

## Version 1.5.0

**This update is not save-safe.**

### Core
- Rebased the list on Nordic Souls 3.1.1

### Community Shaders - NS PBR Edition
- Upgraded Community Shaders to a custom build based on the latest dev version of CS, bringing ENB post-processing support plus some extra goodies: the return of contact shadows and improved terrain parallax
- Now using Rudy ENB for Obsidian — it's not a perfect fit and some stuff is missing, so the preset has been lightly edited to make it work acceptably

### Faster Load Times
- Added Cached Recursive Directory Walk, which caches the game's file loading and significantly improves load speed. It needs to build a cache on first launch — when the game asks, tell it yes
- After that first launch, you can disable the popup: in MO2 go to General Settings → NS - Game settings mod → `SKSE\Plugins\CRDW.ini` and change `ShowPopUp=b:true` to `ShowPopUp=b:false`. As long as your files don't change, the game will now load very fast

### Characters
- Major NPC appearance changeover: Men/Women/True Sons of Skyrim Refined are dropped (the mods are no longer available and had assorted facegen issues) in favor of Karura's Ordinary People Refined, Children of the Wave, Resplendent Royals, and Beef Unending's Civil War replacers
- Salt and Wind hair removed for the Vanilla Hair Remake SMP path

### PBR Updates
- New PBR city overhauls: Tomato's Riften, Solitude Remastered, and Windhelm, plus Imperial Forts Remake PBR
- Big batch of Skyrim 3D clutter with PBR: furniture, misc objects, rocks, carts, sacks, silverworks, and candlehorns

### Quests and Content
- Added The Halls of Rielle (Beyond Skyrim: Bruma), Olenveld, and the Heart's Toll and War's Folly quest mods
- Big VIGILANT and Unslaad polish pass: Xtudo add-ons, Molag Bal voice unification, NPCs Refined updates

### Gameplay
- Camping Plus Plus replaces CC Camping Expansion
- New UI additions: LoreBox and Dynamic Tooltips, Character Suggestor, Norden UI map markers

### Summary
- **Added:** 182 mods
- **Removed:** 58 mods
- **Updated:** 157 mods

### Detailed Reports
- [Full changelog](changelog/v1.5.0/changelog.md) — complete added/removed/updated mod lists
- [Diff report](https://skrubbyskrubinashrub.github.io/nordic-souls-PBR/changelog/v1.5.0/diff.html) — full modlist diff
- [Coverage report](https://skrubbyskrubinashrub.github.io/nordic-souls-PBR/changelog/v1.5.0/coverage.html) — coverage details
- [Load order](loadorder/v1.5.0/) — load order, modlist, plugin groups, and plugins files

## Version 1.3.1

**This update is probably not save safe.**

### Weapons and Armors
- Added some skypatcher/sentinel addons for various armors so they integrate better with the rest of the game.

### PBR Updates
- Added Umbra PBR
- Updated Tomatorim PBR

### Characters
- Updated a bunch of character overhauls to their latest versions

### Removals
- Removed the carriable lanterns as they are causing a crash that we can't solve right now.

### Fixes
- Fixed random freezes: busted facegen was causing broken characters
- Fixed naked followers when looted
- Tweaked CS settings to reduce glossy skin
- Lydia has hands again

<details>
<summary>Details (expand)</summary>

### Summary
- **Added:** 7 mods
- **Removed:** 12 mods
- **Updated:** 35 mods
- **Redundant (MIC-included):** 0 mods

*Note: Mesh Improvement Compilation detected. Individual mesh fix mods included in MIC have been filtered from Added/Removed/Updated sections.*

## Added Mods

### Armors & Clothing
- Umbra PBR

### New Armors
- NS - Illusive Infiltrator Armor - Sentinel Addon

### Followers & NPCs
- NS PBR - Jordis Silver Armor Skypatched
- NS PBR - Lydia Fluted Armor Skypatched

### Community Shaders
- HDR - Community Shaders

### Final Patches
- NS PBR - SerketHetyt Patches

## Removed Mods

- Children of the First - Muril Facegen Hotfix
- Fluted Armor - SE by Xtudo - Lydia Outfit SPID
- Fluted Armor - SE by Xtudo - Shield Broadsword ESL
- Grass Collision - Community Shaders
- Grass Lighting - Community Shaders
- Screen Space Shadows - Community Shaders
- Subsurface Scattering - Community Shaders
- Torches Candlelight and Simple Lanterns - Disable Fuel

## Updated Mods

- CommunityShaders_AIO
- Children of Dawn's Beauty - A Resource for Certain Mods: 2.3 → 2.3.1
- Children of the Ash - A Dunmer NPC Overhaul: 2.0 → 2.01
- Children of the First - An Altmer NPC Overhaul: 2.0 → 2.1.4
- Children of the Green - A Bosmer NPC Overhaul: 2.0 → 2.01
- Cloud Shadows - Community Shaders: 1.2 → 1.4
- Community Shaders: 1.4.11 → 1.5.2
- Crash Logger SSE AE VR - PDB support: 1.21 → 1.22
- First Person FOV and Tween Menu Fix SKSE: 1.0.9 → 1.0.10
- Hair Specular - Community Shaders: 1.0.3 → 1.1
- ISL Helper SKSE: 1.0 → 1.0.2
- KS Hairdos - HDT SMP (Physics): 1.4.4 → 1.5
- Light Placer: 4.2 → 4.2.1
- Mistress - A Astrid and Initiates Visual Replacer: 1.0 → 1.1
- Mistress - Initiates Visual Replacer: 1.0 → 1.1
- Open Animation Replacer: 3.0.2 → 3.1.5
- Screen Space Global Illumination (SSGI) - Community Shaders: 4.0.1 → 4.1
- Sky Sync - Community Shaders: 1.0 → 1.1
- Skylighting - Community Shaders: 1.2.3 → 1.3
- SkyParkour v3 - Procedural Parkour and Climbing Framework (SPPF): 3.5 → 3.5.3
- Spell Perk Item Distributor: 7.2.1 → 7.3
- State Behavior Framework: 1.4 → 1.5.1
- Steel Armor Redone PBR (2K): 1.1 → 1.2
- Terrain Blending - Community Shaders: 1.0.1 → 1.1
- TomatoRim PBR - Landscapes 2K: 1.41.PBR → 1.6.PBR
- Upscaling - Community Shaders: 1.2 → 1.3.1
- Wetness Effects - Community Shaders: 3.0 → 3.1

</details>

## Version 1.3.0

**This update is not save-safe.**

### Changes
- Swapped to Faultier's PBR armour and clothes
- Updated tomato's PBR mods
- Swapped to TomatoRim Landscapes
- Added our own branding
- Swapped to Simple Follower Framework
- Swapped to classic worldmap
- Swapped to EVT(Lush) + Aspens Ablaze


### Fixes
- Fixed a small but big bug where the character replacers were resetting all the balance mods
- Fixed some missing textures and other visual issues

<details>
<summary>Details (expand)</summary>

### Summary
- **Added:** 124 mods
- **Removed:** 110 mods
- **Updated:** 128 mods
- **Redundant (MIC-included):** 0 mods

*Note: Mesh Improvement Compilation detected. Individual mesh fix mods included in MIC have been filtered from Added/Removed/Updated sections.*

## Added Mods

### General Utilities
- Auto Resolution
- Main Menu Video

### SKSE Plugins & Fixes
- Faster Decompression
- ISL Helper SKSE
- Luma Utility
- Particle Wind - SKSE Plugin

### Creation Club Utilities & Fixes
- Camping Expansion 1.3.0

### Additional Fixes
- Critter Master - Script Call Reduction

### Music
- Sovngarde - HQ Main Menu Music Replacer

### Sound Effects
- Skyrim's Submerged Audio Fixed
- Underwater Loop and Swimming Sounds
- Whales Off The Coast
- Whispers of the Daedric Princes

### Animation Core
- A-Pose Bug Fix - Universal Behavior Runtime
- Auto Skeleton Patch - Universal Behaviour Runtime

### Combat Animations
- Bow Animation Fix - no more string on the wrong side

### DynDOLOD Resources
- Better Big Boat LOD
- Better Big Boat LOD - Longboat Addon

### Basic Mesh Alterations
- Project Polygon - Fuzz Cut
- Project Polygon - Vanilla Plus Mesh Improvements
- See Through Portals and Oblivion Gates - Myrwatch - The Cause - Base Object Swapper
- Shadows Of Sunlight - In Small Exterior World Spaces
- Stuff of Shadows - 3D Nightingale Stone - Nightingale and Twilight Sepulcher Improvements and Bug Fixes

### Architecture
- Faultier's PBR Dwemer Pipework Reworked Patch 2k
- Tomato's Whiterun Remake - PBR - Green grass
- Vanaheimr - Mines and Caves - PBR - 2k

### Clutter
- Book Covers Skyrim
- Book Covers Skyrim PBR
- Iconic Statues PBR - PBR Hub
- JS Dragon Claws SE
- Nordic Carving - Wallbaskets SE
- Nordic Carving - Wallbaskets SE - Desaturated Textures
- Thrones Expanded PBR - PBR Hub

### Landscape
- TomatoRim PBR - ECSS Landscapes
- TomatoRim PBR - Landscapes 2K

### Fire FX
- Embers XD PBR - PBR Hub

### FYX Meshes
- FYX - 3D Shack Kit Roofs - Better collisions
- FYX - 3D Shack Kit Walls - BOS
- FYX - 3D Shack Kit Walls - Collision

### Misc Mesh Fixes
- Enhanced Rocks and Mountains - Addon - Ore Mines
- Whiterun Thatched Roof Replacer

### Trees
- Aspens Ablaze - Animated Branches
- Aspens Ablaze - Autumnal Variety
- Aspens Ablaze - PBR - PG config update
- Aspens Ablaze - Variety (Original Colors) - PBR
- Aspens Ablaze Add-On - DynDOLOD 3 - Quality - Autumnal Variety
- Enhanced Vanilla Trees SE - Lush_Revamp
- High Quality Ivy For Stumps and Logs - Vanilla
- Tomato's PBR Vanilla Trees - Custom Wood Addon
- Tomato's PBR Vanilla Trees - Modern snow patch
- Tomato's PBR Vanilla Trees - Ultimate

### Creatures
- Bellyache's Animal and Creature Pack PBR - PBR Hub
- Iconic Dragons PBR - PBR Hub

### Visual Late Loaders
- Animated Forge Water

### Armors & Clothing
- Creation Club - Adjustments Rebalancing and Variants
- Creation Club Alternative Armors - PBR
- Creation Club Open Helmets
- Creation Club Open Helmets 2.0 Patches
- Faultier's PBR Armors and Clothes
- Faultier's PBR Armors and Clothes - USSEP patch
- HDT-SMP Spell Knight Armor Patch
- Improved closefaced helmets
- Improved Closefaced Helmets (ICH) - SkyPatched
- Improved Closefaced Helmets - Fixes (Mesh Only)
- Iron Armor Redone PBR (2K)
- Player-exclusive HDT-SMP Vanilla Armors
- Silver Armor Redone PBR (2K)
- Smooth Arrow Trails and Fixes - LeanWolf's Better-Shaped Weapons Patch
- Spell Knight Armor Redone PBR (2K)
- Steel Armor Redone PBR (2K)

### New Armors
- Gorm Armor - My Patches SE by Xtudo
- Illusive Infiltrator Armor
- Illusive Infiltrator Armor - PBR
- NordwarUA Legions PBR

### New Clothing
- Faultier's PBR Armors - Styles of Skyrim patch 2k
- Styles of Skyrim - Barkeeper Clothing Variations
- Styles of Skyrim - Dunmer Outfit Variations
- Styles of Skyrim - Fine Clothes Variations
- Styles of Skyrim - Merchant Clothes Variations
- Styles of Skyrim - Miner Clothes Variations
- The Southbound Scouts - HDT-SMP
- The Southbound Scouts - Seer Robe Clipping Fix
- The Southbound Scouts PBR - PBR Hub

### New Weapons
- Steel Battleaxe Of Fiery Souls - Truly Unique
- Steel Battleaxe Of Fiery Souls PBR - PBR Hub

### Wearables
- HDT-SMP Creation Backpacks
- Higher Poly Amulets (Vanilla - HIMBO) - Gold Sapphire Necklace Integration
- Higher Poly Amulets (Vanilla - HIMBO) - Optional HDT-SMP

### Sentinel Armors & Clothing
- (Upgrade) HDT-SMP Fluted Armor Patch
- Dwemer - SE by Xtudo - Improved Closedfaced patch
- HDT-SMP Silver Armor Patch
- HDT-SMP Silver Armor PBR Patch
- Legacy of Ysgramor PBR
- Scale Nord Armor PBR - PBR Hub
- Silver Armor - My patches and fixes SE by Xtudo
- Silver Armor SE

### NPC Appearances
- Children of the First - Muril Facegen Hotfix
- Jordis of Solitude - SerketHetyt's Housecarls
- Serana - standalone COTR replacer
- Styles of Skyrim Mashups - Children Clothes Variations

### Immersion
- Smooth Arrow Trails and Fixes

### Worldspace
- Daedric Shrines PBR - PBR Hub
- Lux via - Patch Hub

### Follower & Mount Mechanics
- Followers Don't Draw Weapons
- Settling of Squad - Set Follower Home
- Simple Follower Framework
- SPID NPC Trap Safety

### Quest Changes
- Nilheim QE - USSEP patch

### Balancing Tweaks
- CC Farming - TnE - CC Fishing Patch
- CC Farming - TnE - SLAWF Farming Patch
- CC Myrwatch - CC Fishing Patch
- CC Myrwatch - Sorcerer Patch
- CC Myrwatch - USCCP Merged
- Hendraheim - TnE - CC Fishing Patch
- Hendraheim - TnE - RAE Patch

### Large Quests
- Lux - Via - Wyrmstooth Addon

### Followers & NPCs
- Gore - Sassy Salt and Wind Retexture

### Lighting
- Tomato's PBR Farmhouses - WSU Patch
- Tomato's Whiterun Remake - PBR - WSU Patch


### General Settings
- NS PBR - Main Menu

### Classic Map
- A Quality World Map - Clear Map Skies

## Removed Mods

- Alternative Armors PBR
- Amidianborn PBR
- Ancient Falmer Armors and Weapons Retexture SE
- Ancient Nord Armors and Weapons Retexture SE
- Artificer - Xavbio Textures Addon
- Bellyaches Animal and Creature Pack Revamp
- Bonemold Armors and Weapons Retexture SE
- Busy Follower Framework
- CC's Camping Expansion
- Chitin Armors Retexture SE
- Common Clothing Retexture SE
- CommunityShaders_AIO
- CritterSpawn - Script Call Reduction
- CritterSpawn Call Reduction - CritterFish
- Daedric Armors and Weapons Retexture SE
- Dark Brotherhood Armors Retexture SE
- Dawnguard Armors and Weapons Retexture SE
- Diverse Woodchopping Blocks - Base Object Swapper
- Divine Crusader Retexture SE
- DLC Clothes
- Dragon Armors and Weapons Retexture SE
- Dragons Use Thu'um Patch Collection
- Dramatic Main Menu - Particles - Snow
- Dwemer Armors and Weapons Retexture SE
- Ebony Armors and Weapons Retexture SE
- ElSopa - Quivers Redone SE
- ElSopa - Skeleton Key Redone
- Elven Armors and Weapons Retexture SE
- Embers XD - Patch - Gourmet
- Embers XD PBR
- Falmer Armors and Weapons Retexture SE
- Faultier's PBR conversion of Xavbio's armors - USSEP patch
- Faultier's PBR conversion of Xavbio's armors - vanilla res
- Faultier's PBR Dwemer Pipework Reworked Patch
- Faultier's PBR Roads
- Floating Subtitles
- Forsworn Armors and Weapons Retexture SE
- Frankly HD - PBR Remaster
- Fur Shader Armors
- Fur Shader Armors Patch
- Fur Shaders for Xavbio Retextures Redux Full Resolution
- FYX - 3D Shack Kit Walls
- Ghosts of the Tribunal Retexture SE
- Glass Armors and Weapons Retexture SE
- Handmade PBR Clothes
- Happy Little Logs
- Happy Little Trees
- Happy Little Trees Add-On - DynDOLOD 3
- Happy Little Trees PBR
- Happy Little Trees Pines Reduced Saturation Alt Snow Colour 2
- HDT-SMP FSXRR CBBE 3BA
- HDT-SMP Fur Shaders for Xavbio Retextures Redux
- HDT-SMP Vanilla Armors
- HQ Ivy For Stumps and Logs - Happy Little Logs
- Imperial Armors and Weapons Retexture SE
- Improved Loading Screen Colors
- Iron Armors and Weapons Retexture SE
- Iron Armors and Weapons Retexture SE - BodySlide Patches
- Leather Armors Retexture SE
- Legacy of Ysgramor - Complex Material and PBR
- Nature of the Wild Lands (NOTWL) - Rock Replacer - PBR
- Nature of the Wild Lands - Animations Addon - PBR
- Nature of the Wild Lands - forest and trees improvement mod
- Nature of the Wild Lands - Nordic Cut
- Nature of the Wild Lands - Nordic Cut Patches
- Nature of the Wild Lands - PBR
- Nature of the Wild Lands 3.0 - 3D hybrid LOD
- Nightingale Armor and Weapons Retexture SE
- Nordic Carved Armors and Weapons Retexture SE
- NotW Animation - PLUGINS (FOMOD)
- NS - Main Menu
- NS - Main Menu - Widescreen Patch
- Orcish Armors and Weapons Retexture SE
- Overwrite
- PBR Hub - Bellyache's Animal and Creature Pack PBR
- PBR Hub - Iconic Dragons PBR
- PBR Hub - Iconic Statues PBR
- PBR Hub - Scale Nord Armor PBR
- PBR Hub - Thrones Expanded PBR
- PBR Vanilla Clothes v3 - Full Res
- PBR-Hub - Daedric Shrines PBR
- Prince and The Pauper Refine
- Prince and the Pauper SE
- Realistic PBR Footprints - Texture Patch for Vanaheimr PBR Landscapes
- Remove Hanging Moss From Trees
- Robes Retexture SE
- RUSTIC CLOTHING
- Saints and Seducers Retexture SE
- Sanguine Symphony - PBR - Darker Blood
- SD's Farmhouse Fences SE - Slightly Desaturated Version 1
- Serana - standalone COTR replacer (Vanilla-inspired)
- Silver Armor and Weapons Retexture SE
- SMP-NPC crash fix
- Spell Knight Armor PBR
- Spell Knight Armors Retexture SE
- Stalhrim Armors and Weapons Retexture SE
- Steel Armors and Weapons Retexture SE
- The Gildergreen Grows - Nature of the Wildlands Patch
- Thieves Guild Armors Retexture SE
- Tomato's PBR Vanilla Trees
- Unique Armors and Weapons Retexture SE
- Vampire Armors and Weapons Retexture SE
- Vanaheimr - Mines and Caves - Complex Material - PBR
- Vanaheimr - Ore Veins - Complex Material - PBR
- Vanaheimr Landscapes - AIO - PBR - 2k
- Vigil Enforcer Retexture SE
- Whiterun Roof Repair
- Wolf Armor and Weapons Retexture SE
- Wolf Armor and Weapons Retexture SE - BodySlide Patches
- Xavbio Armors - 3BA patch

## Updated Mods

- 3D Whiterun Trellis: 1.0.1 → 1.1
- A Conversation - Quest Mod: 1.0.3 → 1.0.4
- A Shrine of Azura at The Shrine of Azura: 0.2.1 → 0.2.2
- Actually Useful Butter Churns - Base Object Swapper: 0.1.1 → 0.2
- Additional Dremora Faces: 1.3.7 → 1.3.1
- Alternate Start Reborn: 1.0.2 → 1.0.3
- Ambient Templates for Lighting Mods: 2.6 → 3.1
- Andrealphus' Papyrus Functions: 1.6.1 → 1.7.2
- Armory of the Dragon Cult - Dragon Priest Armor - CBBE - 3BA: 1.1 → 1.2
- Assorted Behavior Fixes: 3.2 → 3.4
- Assorted mesh fixes: 0.138 → 0.139.2
- B612 - my little asteroid of useful UI components: 1.0.20 → 1.0.23
- Better Argonian Horns: 2.2 → 2.4.1
- Better Argonian Horns for High Poly Heads: 2.2.1 → 2.4
- Brewer - Patches: 13/09/2025 → 1.0
- CBBE 3BA Vanilla Outfits Redone: 4.1.8 → 5.1.3
- CC Bittercup - Tweaks and Enhancements: 1.2.1 → 1.5
- CC Farming - Tweaks Enhancements and Quest Expansion: 1.5.3 → 1.5.7
- CC Hendraheim - Tweaks and Enhancements: 2.1 → 2.2.4
- CC Myrwatch - Tweaks and Enhancements: 1.3 → 2.0.1
- Chapter II - Jeremy Soule Inspired Music: 3.6 → 4.0
- Children of Dawn's Beauty - A Resource for Certain Mods: 1.7.2 → 2.3
- Children of the Ash - A Dunmer NPC Overhaul: 1.5.1 → 2.0
- Children of the First - An Altmer NPC Overhaul: 1.6.1 → 2.0
- Children of the Green - A Bosmer NPC Overhaul: 1.10.1 → 2.0
- Children of the Hist - An Argonian NPC Overhaul: 2.02 → 2.03
- CoDB - CBBE Textures - 4k-2k: 1.07 → 2.0
- College of Winterhold - Quest Expansion: 1.15 → 1.16
- Complex Silverware PBR: 1.3 → 1.4
- Comprehensive Attack Rate Patch - SKSE: 1.1.2.14 → 1.1.2.15
- Conjuration Limit Fix: 1.3 → 1.4.1
- Crash Logger SSE AE VR - PDB support: 1.20.1 → 1.21
- CS Light: 1.9.3 → 2.0
- dMenu NG: 1.2.2 → 1.3
- Dragon Races of Skyrim: 2.5 → 3.1
- Dragon War - Next Gen Dragon VFX patch: 1.40 → 1.50
- Dragons Use Thu'um - Dragon AI Enhancements and New Fully Voiced Shouts: 8.3-Update → 8.5.5
- Dynamic Things Alternative - Base Object Swapper: 0.4.1 → 0.5
- DynDOLOD Resources SE: Alpha-58 → Alpha-59
- Embers XD: 3.1.9 → 3.2.2
- EmbersXD Torch Edit: 1.2 → 1.21
- ERM - Enhanced Rocks and Mountains: 1.1.1 → 1.1.2
- Farmhouse Chimneys SE: 4.2.1 → 4.3.1
- Faster HDT-SMP: 2.5.1 → 3.0.4
- Faultier's PBR DLC01 architecture 2k: 2.0 → 3.0
- Faultier's PBR Dwemer Ruins and Markarth 2k: 2.0.3 → 3.0
- Faultier's PBR Windows: 1.0 → 1.0.2
- First Person (FP) Camera Settle - SKSE: 2.0 → 2.1
- First Person FOV and Tween Menu Fix SKSE: 1.0.5 → 1.0.9
- Gore - A Companion Mod: 1.8.18 → 1.8.23
- HD Terrain Noise Texture SE: 1.1 → 1.1.1
- Improved Solitude Windmill: 1.3 → 1.4
- Ivy - Ivarstead Well Addon: 1.0 → 1.0.3
- Ivy - Whiterun - Well Overhaul: 1.3 → 2.0
- Kalilies Brows for High Poly Head: 2.1 → 2.2
- Knotwork: 2.0.1 → 2.1
- KS Hairdos - HDT SMP (Physics): 1.4.3 → 1.4.4
- Kyoe's Bang'n Brows for High Poly Head: 1.1 → 1.2
- Load Time Profiler: 24/02/2026 → 1.2.2
- Lod Model Library for DynDOLOD: 1.6 → 1.7
- Madmen - A Forsworn Overhaul: 2.0.1 → 2.0.2
- Madmen - Patches: 2.0.1 → 2.0.2
- Maevan2's Eye Brows for High Poly Head: 2.0 → 2.1
- Masterwork - An Anniversary Edition Artifact Overhaul: 1.86 → 1.87
- Mesh Glow Removal Project: 1.2 → 1.2.1
- Modex - A Mod Explorer Menu (AddItemMenu): 1.2.3 → 2.2.1
- More Scarves - CBBE 3BA HIMBO BHUNP Vanilla - HDT-SMP Physics: 1.3 → 1.4
- Mountain LOD Helper: 1.4.5 → 2.0.1
- Next Gen Dragon VFX: 1.40 → 1.50
- NGIO - GrassControl.ini: 1.5.3 → 1.5.9
- Nilheim - Misc Quest Expansion: 1.13 → 1.14
- No Grass In Objects: 1.5.11 → 1.6.3
- No More Glowy Effects: 1.2 → 1.3
- Nordic Farmfield Stonewalls: 1.1.3 → 1.1.4
- Nordic Stonewalls: 3.10 → 3.11
- NS PBR - BodySlide Output: 1.2.1 → 1.3
- NS PBR - DynDOLOD Output: 1.2.1 → 1.3
- NS PBR - Grass Cache: 1.2.1 → 1.3
- NS PBR - Occlusion Output: 1.2.1 → 1.3
- NS PBR - Pandora Output: 1.2.1 → 1.3
- NS PBR - PG Patcher Output:  → 1.3
- NS PBR - Synthesis Output: 1.2.1 → 1.3
- NS PBR - TexGen Output: 1.2.1 → 1.3
- NS PBR - xLODGen Output: 1.2.1 → 1.3
- Object Categorization Framework - Some KID Patches - I4 - OCF: 3.3 → 3.5
- Open Animation Replacer: 2.3.6 → 3.0.2
- Ordinary People - NPC Overhaul: 1.041 → 1.043
- Pandora Behaviour Engine Plus: 4.1.2beta- → 4.3.1beta-
- Particle Patch for ENB: 1.4 → 1.4.1
- PhotoMode: 2.0.2 → 2.0.3
- Realistic Armor PBR: 1.1 → 1.2
- Rebalancing Anniversary Edition - Quest Requirements: 2.5 → 2.6
- Roastlawyer's Restored Whiterun Defences: 1.9.2.1 → 1.9.5
- Sabrecats of Skyrim - CS ENB Fur Parallax: 2.1 → 2.2
- Security Overhaul SKSE - Some More Locks: 1.0.10 → 1.0.13
- SeranaCOR-Valerica addon: 2.1 → 2.2
- Sharpen Other Swords II - AnimObject Swapper: 0.2.3 → 0.2.4
- Simplicity of Splatter - High-Res Blood Textures: 0.1 → 0.1.1
- SKSE Menu Framework: 3.7 → 3.8
- SkyParkour v3 - Additional Pandora Patch For CRC32 Cache: 3.3.3 → 3.5
- SkyParkour v3 - Procedural Parkour and Climbing Framework (SPPF): 3.3.3 → 3.5
- SkyPatcher: 6.3.1 → 6.4.1
- Skyrim Extended Cut - Saints and Seducers: 1.0.0.6 → 1.1.1
- SmoothCam: 1.7 → 1.7.1
- Softly Obscuring Snowfall - No Dirty Ruins Snow: 1.3.2 → 1.5
- Sons of Skyrim PBR: 1.1 → 1.2
- Spaghetti's Cities - AIO Optionals: 1.0 → 1.3
- Spell Perk Item Distributor: 7.1.3 → 7.2.1
- State Behavior Framework: 1.2 → 1.4
- Stones of Solitude - Better Blended Rock Piles: 0.2 → 0.3
- Survival Mode Improved - SKSE: 1.6.2 → 1.6.3
- The Heart of Dibella - Quest Expansion: 1.04 → 1.07
- The Innocence Lost - Quest Expansion: 1.11 → 1.12
- The Whispering Door - Quest Expansion: 1.11 → 1.15
- Tomato's PBR Farmhouses: 1.4.PBR → 2.0.PBR
- Tomato's Whiterun Remake - PBR: 1.0 → 1.4
- Udefrykte. Uderfrykte. Udyrfrykte: 1.0 → 1.2
- Ultimate First Person Rotation Grounder 9000: 1.1 → 1.2
- Unlocked 1st Person Combat: 1.2 → 1.3
- Unofficial Skyrim Special Edition Patch - USSEP: 4.3.6c → 4.3.8alpha
- Weapon Styles - DrawSheathe Animations for IED: 2.2 → 3.0.1
- Whiterun 3D stone walls: 1.6.2 → 1.7
- Why I Came to Skyrim - Origin Stories: 1.04 → 2.02
- Wildwood Echoes: 1.3 → 1.4
- Windhelm - Palace of King meshes fix: 18/08/2025 → 1.0
- WIO Wheeler Icons Overhaul: 1.0 → 1.12
- Wounds Overlays For RaceMenu: 1.0 → 1.1
- XEMI Utility: 1.3 → 1.4

</details>
