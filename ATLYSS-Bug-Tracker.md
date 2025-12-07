Note: Most of the page is done, but I'm not fully satisfied yet.

## SFW
### [AtlyssItemStackMod](https://thunderstore.io/c/atlyss/p/Severnarch/AtlyssItemStackMod/)
[Github page](https://github.com/Severnarch/AtlyssItemStackMod) is available
- As one would expect, not having the mod enabled while one of your items is over the stack limit will cap it to the original amount and erase the rest, either don't use the mod (we have 8 bank tabs and a mod for 100), use backups with caution, or make sure you never get rid of the mod before cleansing

### [ValhATLYSS](https://thunderstore.io/c/atlyss/p/CCONX/ValhATLYSS/)
Very WIP mod so do expect bugs
- Currently affected by game updates. [Issue](https://thunderstore.io/c/atlyss/p/CCONX/ValhATLYSS/)

### [Localyssation](https://thunderstore.io/c/atlyss/p/Sallys_Workshop/Localyssation/)
[Github page](https://github.com/sallys-workshop/Localyssation) is available
- Throws out errors. Unproperly diagnosed currently

### [UIShortcuts](https://thunderstore.io/c/atlyss/p/crpz1/UIShortcuts/)
[Github page](https://github.com/crpz1/AtlyssUIShortcuts) is available
- Pressing space bar on a world portal point that's greyed out lets you use it anyway (likely unintended but we take it as feature, just noted here)

### [AtlyssPluginSettings](https://thunderstore.io/c/atlyss/p/portalsam/AtlyssPluginSettings/)
[Github page](https://github.com/portalsam1/AtlyssPluginSettings) is available
- Incompatible with EasySettings, appearing on top of it and not letting it be used
- Currently broken due to updates. [Issue](https://github.com/portalsam1/AtlyssPluginSettings)

### [Prop_Placer](https://thunderstore.io/c/atlyss/p/FireNoobsta/Prop_Placer/)
Noted by the author
- Joining a lobby with Prop Placer while not having the mod installed will throw out a bunch of errors upon loading (ignore it)

### [Clearwater_ToolbarTweaks](https://thunderstore.io/c/atlyss/p/Clearwater/Clearwater_ToolbarTweaks/)
[Github page](https://github.com/ClearwaterUK/atlyss-uitweaks) is available
- Throws out a harmless error every time you load up a character with "Show XP to level up on toolbar" active, disable it for versions past July 2025
- Auto-collector has the tendency to duplicate items, alongside allowing itself to pick up 25/24 items in your inventory

### [No Safe Zone Cooldowns](https://thunderstore.io/c/atlyss/p/Vultumast/No_Safe_Zone_Cooldowns/)
- Casting a skill twice in multiplayer causes infinite casting. TESTING CONDITIONS

### [CustomQuests](https://thunderstore.io/c/atlyss/p/Yavamar/CustomQuests/)
[Github page](https://github.com/Yavamar/CustomQuests) is available
- Causes issues with XP and leveling up in multiplayer. Refer to [Issue #4](https://github.com/Yavamar/CustomQuests/issues/4)

### [ButteredLillysBeyondLimits](https://thunderstore.io/c/atlyss/p/ButteredLilly/ButteredLillysBeyondLimits/)
[Github page](https://github.com/Buttered-Lilly/Lilly-s-Beyond-Limits) and a [Patcher](https://thunderstore.io/c/atlyss/p/Marioalexsan/BeyondLimitsPatcher/) are available, `(Patcher)` is for issues patched by the Patcher.
- Throws out a warning log about MelonLoader (Only time I'll mention it, if you see this in other mods from Lilly, ignore them)
- Applies a green color tag for *other* users with the mod. The host having the mod can lead to people's names being reset to fallback names (Patcher)
- "Removes" the fog with no way to turn it off (Patcher)
- Enabling the camera settings while Homebrewery's Camera Deluxe is enabled will brick your ability to zoom. Just `/camera` (BL) or `/hb camera` to fix it
- Includes "One size fits all" slider configurations which can't be turned off, indirectly messing with local sliders but nothing major
- Overwrites [ButteredLillysAsciicharprotector](https://thunderstore.io/c/atlyss/p/ButteredLilly/ButteredLillysAsciicharprotector/) due to sharing GUID

### [Penggrirn QOL](https://thunderstore.io/c/atlyss/p/penggrin12/Penggrin_QOL/)
[Github contact](https://github.com/penggrin12) is available. No known bugs but known issue
- Affects all interaction radiuses instead of item pickup radiuses (includes NPCs, switches, Fishing and Mining nodes)
  - While NPCs and Switches are interacted with, Fishing and Mining nodes just give a error about being too far

### [AtlyssCharacterFreedom](https://thunderstore.io/c/atlyss/p/portalsam/AtlyssCharacterFreedom/)
[Github page](https://github.com/portalsam1/AtlyssCharacterFreedom) is available
- Fucks up the hue sprites for Skin and Hair
- Uncaps the zoom-in but not zoom-out
<img width="207" height="527" alt="Image" src="https://github.com/user-attachments/assets/f2925c95-3bdb-4af4-8444-481b2529c978" />

## NSFW
### [Scrumptious nudity pack](https://thunderstore.io/c/atlyss/p/noropic/Scrumptious_nudity_pack/)
The texture swapper wasn't designed for mod managers... 
- The character textures are MozesFeminity which have been ported to [Thunderstore](https://thunderstore.io/c/atlyss/p/Noelle/MozesFeminity/) as well
- Texture replacer fork was made also using Homebrewery, [Discord thread](https://discord.com/channels/1395549829962137690/1411817828553720030)

### [VORE](https://thunderstore.io/c/atlyss/p/Koogle/VORE/)
[Discord server](https://discord.gg/pa6tETMgw8) is available
- Overwrites ButteredLillysBeyondLimits due to sharing GUID
- Due to being a fork built off of BL, it shares the same exact bugs as stated previously, the Patcher currently doesn't handle this mod

## Deprecated
Deprecateds are a funny story. I'll add them as I see needed based on reports.
### [AppearancePlus](https://thunderstore.io/c/atlyss/p/Nuilescent/AppearancePlus/)
Mod is broken for versions past July 2025
- Breaks your ability to send messages
- Faulty file structure for automatic installs

### [Clearwater AdditionalFastTravel](https://thunderstore.io/c/atlyss/p/Clearwater/Clearwater_AdditionalFastTravel/)
[Github page](https://github.com/ClearwaterUK/atlyss-additionalfasttravel) is available. Mod is broken for versions past October 2025
- /Warp soft-locks the player into infinite loading
- /Goto simply doesn't work anymore

### [BepInEx Fixer](https://thunderstore.io/c/atlyss/p/StuntedRaccoon/BepInEx_Fixer/)
[Github page](https://github.com/Skizerzz/BepInExFixer) is available. Mod is redundant for versions past July 2025
- Throws out a giant error log and that's it, no harm

### [ClassCombos](https://thunderstore.io/c/atlyss/p/Yavamar/ClassCombos/)
Mod is broken for versions past July 2025
- Soft-locks and crashes the game when loading a character

### [ExtraSaveSlots](https://thunderstore.io/c/atlyss/p/Marioalexsan/ExtraSaveSlots/)
Mod is redundant for versions past July 2025
- Just throws out a harmless warning log once whenever the character selector is available

### [SpikeQuestItems](https://thunderstore.io/c/atlyss/p/ScottyFoxArt/SpikeQuestItems/)
[Github page](https://github.com/ScottyFox/AtlyssModTesting/tree/main/MimicQuestItems) is available. Mod is broken for versions past July 2025
- Throws out giant errors when anything Quest related happens
- Soft-locks item quests from being completable
- Crashes the game when sigil or kill quest progress is gained

### [MoreBankTabs](https://thunderstore.io/c/atlyss/p/16MB/MoreBankTabs/)
[Github page](https://github.com/Jowdan3006/AtlyssMods) is available. Broken for versions past July 2025
- Breaks Spike's storage, not allowing any parts of it to load or be interactable
<img width="295" height="375" alt="MBT" src="https://github.com/user-attachments/assets/33b24c2c-feb7-4004-b768-96cea4bc2fa6" />

### [quiet conditions](https://thunderstore.io/c/atlyss/p/reshiramu/quiet_conditions/)
[Github page](https://github.com/reshiramuu/quiet-conditions) is available
- Least breaking: Throws out giant errors when casting a skill it affected
- Breaking: Drains you of your resources and fails to actually cast the skill
- Soft-lock: Freezes you in a constant state of casting

### [DyeCommands](https://thunderstore.io/c/atlyss/p/16MB/DyeCommands/)
[Github page](https://github.com/Jowdan3006/AtlyssMods) is available. Broken for versions past July 2025
- Breaks your ability to send messages

### [GeistTool Tweaks](https://thunderstore.io/c/atlyss/p/Alyren/GeistTools_Tweaks/)
- Messes up UI scaling
<img width="1365" height="704" alt="GeistTool" src="https://github.com/user-attachments/assets/ddd07bc6-2040-49c4-ba2a-5adc7bad9c02" />