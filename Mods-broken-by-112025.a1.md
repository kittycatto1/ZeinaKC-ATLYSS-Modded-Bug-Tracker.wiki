Quick list of mods broken by the November update (112025.a1 and higher), with a "patched?" check.
- 112025.a1: Most of this list
- 112025.a2: Only broke Emote Wheel (again)
- 112025.a3: Kiseff didn't forget, Homebrewery was* bugged, tracking at [Homebrewery Dump](https://github.com/kittycatto1/ZeinaKC-ATLYSS-Modded-Bug-Tracker/wiki/Homebrewery-Dump#homebrewery). OrbColors is also bugged

## Broken
### [OrbColors](https://thunderstore.io/c/atlyss/p/Yavamar/OrbColors/)
- V1.2.3: Broken for the same reasons as Homebrewery. Soft-locking a bunch of stuff relating to shielding and weapons like shielding until interrupted, or being unable to shield at all, doing the same to weapons
- Patched? Nope

### [Atlyss Emote Wheel](https://thunderstore.io/c/atlyss/p/SnivyXXY/Atlyss_Emote_Wheel/)
- V1.3.10: Soft-locks the player upon loading a character
- V1.3.11: Patched. Shit your pants 112025.a2 broke it, back to unpatched
<img width="1365" height="705" alt="Emote_Wheel" src="https://github.com/user-attachments/assets/1e05afb0-b3ed-48bf-8e2f-8a7181eebf98" />

### [ChatX](https://thunderstore.io/c/atlyss/p/BobFromIT/ChatX/)
Reported by Xesy
- V1.9.2: Bricks your ability to open the chat and crashes the game if you do send a message. Its features technically work
- Semi-Patched: Settings -> Game -> "(Hosting Allow Unicode)" patches ChatX to begin functioning again, the setting is server-sided for note

### [AtlyssPluginSettings](https://thunderstore.io/c/atlyss/p/portalsam/AtlyssPluginSettings/)
- V1.0.1: Semi-repeat of EasySettings, resets Settings.json before going dormant
- Patched? Nope

### [ValhATLYSS](https://thunderstore.io/c/atlyss/p/CCONX/ValhATLYSS/)
- V0.4.19: Doesn't seem to uncap levels for multiplayer clients
- Patched? :PoonHausted:

## Patched
### [MoreBankTabsFixed](https://thunderstore.io/c/atlyss/p/SnivyXXY/MoreBankTabsFixed/)
Reported by Sonya (V2.0.1) and Emarcee (V2.1.0)
- V1.0.1: Visual bugs, clicking on either vanilla or modded #4-8 tabs just highlights both, with 9th tab being safe
- V2.0.1: FPS drops with an empty half-opened storage
- V2.1.0: Patched. Seems to be creating a `atl_itemBank_00` file that is messing up tab 1
- V2.1.1: Patched. (Hopefully)
<img width="632" height="376" alt="V1 0 1" src="https://github.com/user-attachments/assets/004d7c81-136e-4ab2-a47b-59fb4557e6fd" />
<img width="295" height="375" alt="V2 0 1" src="https://github.com/user-attachments/assets/33b24c2c-feb7-4004-b768-96cea4bc2fa6" />

### [ServerPrioritizer](https://thunderstore.io/c/atlyss/p/FleeTime/Flees_ServerPrioritizer/)
- V0.0.4: Doesn't work
- V0.0.5: Switched to another [upload](https://thunderstore.io/c/atlyss/p/AtlyssModding/ServerPrioritizer/). We appreciate your efforts, Flee.

### [AllowAnyNames](https://thunderstore.io/c/atlyss/p/Marioalexsan/AllowAnyNames/)
- V2.0.1: Doesn't work
- V2.0.2: Patched

### [HostModeration](https://thunderstore.io/c/atlyss/p/Marioalexsan/HostModeration/)
Reported by Sonya
- V1.0.0: Didn't work and broke chat
- V1.0.1: Patched

### [EasySettings](https://thunderstore.io/c/atlyss/p/Nessie/EasySettings/)
- V1.2.0: Infinite error spam, constantly resetting Settings.json, made the Settings button unresponsive and would break entering multiplayer if "Don't show again" was toggled on until it was toggled off. Most EasySettings mods hard depend on it and weren't usable if it wasn't enabled
- V.1.2.1: Patched

### [ModAudio](https://thunderstore.io/c/atlyss/p/Marioalexsan/ModAudio/)
- V4.1.1: Didn't work, no other harm
- V4.1.2: Patched

### [BetterPrismUI](https://thunderstore.io/c/atlyss/p/Marioalexsan/BetterPrismUI/)
- V1.1.0: HUD and Overworld Prism UI worked but Party Prism UI didn't
- V1.1.1: Patched

### [EasyVanity](https://thunderstore.io/c/atlyss/p/WatchingPotatoes/EasyVanity/)
Reported by Xesy
- V1.2.3: Completely bricks the use of the vanity system
- V1.2.4: Patched but lacks EasySettings support, manually configurable via `ez.vanity.cfg`

### [AutoMapRoom](https://thunderstore.io/c/atlyss/p/s0apy/AutoMapRoom/)
- V1.3.1: Room chat removed
- V1.3.2: Patched

## Confirmed Survivors
Just a quick list of mods that didn't seem to encounter issues or got reports, rather hastily put together, missing some things, and sorted differently. If you want something added here just ask.
- ~~Homebrewery (mostly)~~ 112025.a3
- AtlyssGLTF
- AtlyssCharacterFreedom
- MapLoader (Sonya)
- AtlyssCharacterMenuPlus
- PartyUp
- ButteredLillysBeyondLimits
- AtlyssDiscordRichPresence
- ControlTweaks
- AutoSaver (mostly)
- Clearwater_ToolbarTweaks
- CodeYapper
- ChatColors
- CustomQuests
- ~~OrbColors~~ 102025.a3
- SQLite4BepInEx
- AtlyssLua
- ingame camera height
- AtlyssJint
- UIShortcuts
- ATlyss_DPSUI (Soggy)
- Yukieji UnityExplorer
- Penggrin QoL
- ServX
- BetterSensitivitySlider
- DiceAndColor
- PerfectGuard
- Spotilyss
- RPNames
- CRotater
- Flees_AtlyssDedicatedServer
- Prop Placer
- Multitool
- AutoModeration