"Because it's faster to put everything 1 place" -Me in my head\
Simple Homebrewery tracker for keeping track of bugs & issues alongside quirks. Some of these will be eventually moved to the user manual instead or get patched.

Also acts as a diagnosis for Homebrewery packs, keeping track of what mods have issues and listing the solution, before being forwarded to the authors.\
[JSONLint](https://jsonlint.com/) is the primary method used for troubleshooting Homebrewery packs, suggested for creators to use as well!

# [Homebrewery](https://thunderstore.io/c/atlyss/p/Catman232/Homebrewery/)
Contacts
- [**Discord thread**](https://discord.com/channels/1395549829962137690/1398423309342736414)
- [**Github User Manual**](https://github.com/Catman-232/Homebrewery/wiki/Homebrewery-User-Manual)
- [**Github Scriptables dump**](https://github.com/Catman-232/Homebrewery/tree/main/Scriptable)
- [**Github Issues page**](https://github.com/Catman-232/Homebrewery/issues)
- [**Trello page**](https://trello.com/b/ScxR7Blt/homebrewery)

Tracker (tracking from V4.7.2)
- Major (V4.6.70): Weapon conditions are currently unavailable in vanilla and Homebrewery has them commented out
- Major (V4.6.40): Currently suffering a major incompatibility with [Localyssation](https://thunderstore.io/c/atlyss/p/Sallys_Workshop/Localyssation/) that's being looked into, has to be patched on Localyssation's side unfortunately
- Mid (V4.6.40): Unfortunately there isn't controller compatibility, messing up some aspects like the the extended UI for Dyes or the HB phone
- Minor (V4.6.32): HB Phone isn't auto-selecting Sanctum, but A-D hotkeys still choose the correct waypoints as if it was

## Homebrewery packs
[WolfKann Skins](https://thunderstore.io/c/atlyss/p/WolfKann/WolfKann_Skins/)\
```Bomb Throw-WolfKann-WolfKann_Skins-Weapon-WFKA_Bomb_Thrower _enchantCostItem found multiple matches: Stone. Consider making it more specific. Using the first match.```\
Did you mean "Rock"? There's 5 matches for Stone, "Stone Greatblade", "Illusion Stone", "Might Stone", "Agility Stone", and "Flux Stone"

[Mystic Poon Lore Pack](https://thunderstore.io/c/atlyss/p/PoonCult/Mystic_Poon_Lore_Pack/)\
```Order_Rank_Badge_ - Invalid escape character in string.```\
Looks like this is a template file, it breaks because the description has newlines to be readable. Ideally don't include this in the final package.

[Funtime Foxy Skin for Poons](https://thunderstore.io/c/atlyss/p/Dr_Mango/Funtime_Foxy_Skin_for_Poons/)\
[OrcaFinCape](https://thunderstore.io/c/atlyss/p/themossgarden/OrcaFinCape/)\
[Overalls](https://thunderstore.io/c/atlyss/p/Cozzy/Overalls/)\
[ShadowImp Siloh1 Edit NSFW](https://thunderstore.io/c/atlyss/p/Siloh1/ShadowImp_Siloh1_Edit_NSFW/)
- Missing a plugins override folder. The HomebreweryFiles folder must be put in a plugins folder like this: `plugins\HomebreweryFiles`

[Late Rocker Pack](https://thunderstore.io/c/atlyss/p/late/Late_Rocker_Pack/)\
Just missing Song SFXs for the assignments, won't bother to list them

[Scugs and Lizors](https://thunderstore.io/c/atlyss/p/BlossomLizard/Scugs_and_Lizors/)
```
[Warning:Homebrewery] Bandit Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Bandit _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
[Warning:Homebrewery] Fighter Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Fighter _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
[Warning:Homebrewery] Mystic Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Mystic _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
[Warning:Homebrewery] Novice Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Novice _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
```
- The HitSound SFX is a text file, idk why the author didn't just not fill the `_hitSound` field if they knew its not working and instead just made up 4 error logs

[AbyssalRam Abyssal Imp Skin](https://thunderstore.io/c/atlyss/p/AbyssalRam/AbyssalRam_Abyssal_Imp_Skin/)\
```
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
```
Likely something to do with the exports of the Meshes. Re-export with some options off?

[AbyssalRam Abyssal Imp Skin](https://thunderstore.io/c/atlyss/p/AbyssalRam/AbyssalRam_Abyssal_Imp_Skin/)\
[Archons Bits And Pieces](https://thunderstore.io/c/atlyss/p/Archons/Archons_Bits_And_Pieces/)\
[Clandestine ContentPack](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack/)\
[The Blossoms Armoury](https://thunderstore.io/c/atlyss/p/The_Blossoms/The_Blossoms_Armoury/)
```
[Warning:Homebrewery] Archons_Bits_And_Pieces-Mesh-Moth - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] The_Blossoms-The_Blossoms_Armoury-Mesh-Box - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] The_Blossoms-The_Blossoms_Armoury-Mesh-Medium_Sword - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] The_Blossoms-The_Blossoms_Armoury-Mesh-Small_Aura - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] AbyssalRam-AbyssalRam_Abyssal_Imp_Skin-Mesh-BladeOfFlesh - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] TZH-Clandestine_ContentPack-Mesh-Descen_Ankh - Glb file returned more than one mesh, we only want one!
```
- Solution: Unclear. The Mesh folder only accepts 1 Mesh, check if there's more than that by accident

[Bits and Pieces](https://thunderstore.io/c/atlyss/p/Stoingularity/Bits_and_Pieces/)\
[Chewys TrashBag](https://thunderstore.io/c/atlyss/p/Cluster_Of_Rodents/Chewys_TrashBag/)\
[Clandestine ContentPack Extras](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack_Extras/)\
[Clandestine ContentPack](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack/)\
[DMC3 Dante clothes](https://thunderstore.io/c/atlyss/p/Cinna/DMC3_Dante_clothes/)\
[Durendal Eyes And Equipment](https://thunderstore.io/c/atlyss/p/katzenjugen/Durendal_Eyes_And_Equipment/)\
[Fluffeons Pokemon Content Pack](https://thunderstore.io/c/atlyss/p/Fluff/Fluffeons_Pokemon_Content_Pack/)\
[Horny Variety Grab Bag](https://thunderstore.io/c/atlyss/p/fuzzbird/Horny_Variety_Grab_Bag/)\
[JJBA Clothes Pack](https://thunderstore.io/c/atlyss/p/Cinna/JJBA_Clothes_Pack/)\
[Mens Fashion](https://thunderstore.io/c/atlyss/p/Stoingularity/Mens_Fashion/)\
[Renamon Mod](https://thunderstore.io/c/atlyss/p/fuzzbird/Renamon_Mod/)\
[RuneMellows Thrifts From the Rift](https://thunderstore.io/c/atlyss/p/RuneMellow/RuneMellows_Thrifts_From_the_Rift/)\
[Stoneslabs Outfits](https://thunderstore.io/c/atlyss/p/Stoneslab/Stoneslabs_Outfits/)
- Issue: Invalid meshes, nothing to do but wait for HB to re-add the meshes

[Male Yordle Pack](https://thunderstore.io/c/atlyss/p/JayHog1992/Male_Yordle_Pack/)\
Lacks boob texturing, author went inactive after so you're not getting this fixed