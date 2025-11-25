(WORK IN PROGRESS)

"Because it's faster to put everything 1 place" -Me in my head\
Simple Homebrewery tracker for keeping track of bugs & issues alongside quirks. Some of these will be eventually moved to the user manual instead or get patched.\
Also acts as a diagnosis for Homebrewery packs, keeping track of what mods have issues and listing the solution, before being forwarded to the authors.\
[JSONLint](https://jsonlint.com/) is the primary method used for troubleshooting Homebrewery packs, suggested for creators to use as well!

# [Homebrewery](https://thunderstore.io/c/atlyss/p/Catman232/Homebrewery/)
Contacts
- [Discord thread](https://discord.com/channels/1395549829962137690/1398423309342736414)
- [Github User Manual](https://github.com/Catman-232/Homebrewery/wiki/Homebrewery-User-Manual)
- [Github Scriptables dump](https://github.com/Catman-232/Homebrewery/tree/main/Scriptable)
- [Github Issues page](https://github.com/Catman-232/Homebrewery/issues)
- [Trello page](https://trello.com/b/ScxR7Blt/homebrewery)

Tracker (WIP)

## Homebrewery packs
### [OrcaFinCape](https://thunderstore.io/c/atlyss/p/themossgarden/OrcaFinCape/)
- Issue: Won't load via automatic installs
- Solution: Plugins folder

### [Funtime Foxy Skin for Poons](https://thunderstore.io/c/atlyss/p/Dr_Mango/Funtime_Foxy_Skin_for_Poons/)
- Issue: Won't load via automatic installs
- Solution: Plugins folder

### [ShadowImp Siloh1 Edit NSFW](https://thunderstore.io/c/atlyss/p/Siloh1/ShadowImp_Siloh1_Edit_NSFW/)
- Issue: Won't load via automatic installs
- Solution: Plugins folder

### [Overalls](https://thunderstore.io/c/atlyss/p/Cozzy/Overalls/)
- Issue: Won't load via automatic installs
- Solution: Plugins folder

### [Scugs and Lizors](https://thunderstore.io/c/atlyss/p/BlossomLizard/Scugs_and_Lizors/)
```
[Warning:Homebrewery] Bandit Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Bandit _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound

[Warning:Homebrewery] Fighter Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Fighter _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound

[Warning:Homebrewery] Mystic Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Mystic _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound

[Warning:Homebrewery] Novice Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Novice _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
```
- The HitSound SFX is a text file

### [Shy Armory](https://thunderstore.io/c/atlyss/p/Shy_RP/Shy_Armory/)
```
- Shyarmory_Blackblade => JSON parse error: Missing a name for object member.
- ShyArmory_GabeStaff => JSON parse error: Missing a name for object member.
- ShyArmory_GunBlade1 => JSON parse error: Missing a name for object member.
- ShyArmory_GunBlade2 => JSON parse error: Missing a name for object member.
- ShyArmory_MochaMace => JSON parse error: Missing a name for object member.
- ShyArmory_SkreetchSword => JSON parse error: Missing a name for object member.
```
- Solution: The last stat in `"_statStruct"` shouldn't end with a comma, because `},` will cover it
```
- Lovemaker-Shy_RP-Shy_Armory-Weapon-ShyArmory_BreakfastHammer _enchantCostItem didn't find a match: Focus Crystal
- Brook's Spellblade-Shy_RP-Shy_Armory-Weapon-ShyArmory_BrookKnife _enchantCostItem didn't find a match: Focus Crystal
- Sword of Elius-Shy_RP-Shy_Armory-Weapon-ShyArmory_EliusSword _enchantCostItem didn't find a match: Focus Crystal
- Wild Havoc-Shy_RP-Shy_Armory-Weapon-ShyArmory_WildHavoc _enchantCostItem didn't find a match: Focus Crystal
```
- Solution: Idk what a Focus Crystal is or which pack has it, the JSON is fine
- Note: Contacted author and will be patched eventually

### [WolfKann Skins](https://thunderstore.io/c/atlyss/p/WolfKann/WolfKann_Skins/)
- Issue: `NOT HERE-WolfKann-WolfKann_Skins-Helm-WKFA_OOC_Hat _helmRender name invalid: WolfKann-WolfKann_Skins-ArmorRender-OOChat`
- Note: WolfKann is aware, not bothering

### [Archons Bits And Pieces](https://thunderstore.io/c/atlyss/p/Archons/Archons_Bits_And_Pieces/)
- Issue: `Archons_Bits_And_Pieces-Mesh-Moth - Glb file returned more than one mesh, we only want one!`
- Solution: Unclear. The Mesh folder only accepts 1 Mesh, check if there's more than that by accident

### [The Blossoms Armoury](https://thunderstore.io/c/atlyss/p/The_Blossoms/The_Blossoms_Armoury/)
- Issue #1: `The_Blossoms-The_Blossoms_Armoury-Mesh-Box - Glb file returned more than one mesh, we only want one!`
- Issue #2: `The_Blossoms-The_Blossoms_Armoury-Mesh-Medium_Sword - Glb file returned more than one mesh, we only want one!`
- Issue #3: `The_Blossoms-The_Blossoms_Armoury-Mesh-Small_Aura - Glb file returned more than one mesh, we only want one!`
- Solution: Unclear. The Mesh folder only accepts 1 Mesh, check if there's more than that by accident

### [AbyssalRam Abyssal Imp Skin](https://thunderstore.io/c/atlyss/p/AbyssalRam/AbyssalRam_Abyssal_Imp_Skin/)
- Issue: `AbyssalRam-AbyssalRam_Abyssal_Imp_Skin-Mesh-BladeOfFlesh - Glb file returned more than one mesh, we only want one!`
- Solution: Unclear. The Mesh folder only accepts 1 Mesh, check if there's more than that by accident

### [Renamon Mod](https://thunderstore.io/c/atlyss/p/fuzzbird/Renamon_Mod/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [Clandestine ContentPack Extras](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack_Extras/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [Chewys TrashBag](https://thunderstore.io/c/atlyss/p/Cluster_Of_Rodents/Chewys_TrashBag/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [DMC3 Dante clothes](https://thunderstore.io/c/atlyss/p/Cinna/DMC3_Dante_clothes/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [JJBA Clothes Pack](https://thunderstore.io/c/atlyss/p/Cinna/JJBA_Clothes_Pack/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [Durendal Eyes And Equipment](https://thunderstore.io/c/atlyss/p/katzenjugen/Durendal_Eyes_And_Equipment/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [Bits and Pieces](https://thunderstore.io/c/atlyss/p/Stoingularity/Bits_and_Pieces/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [Fluffeons Pokemon Content Pack](https://thunderstore.io/c/atlyss/p/Fluff/Fluffeons_Pokemon_Content_Pack/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [RuneMellows Thrifts From the Rift](https://thunderstore.io/c/atlyss/p/RuneMellow/RuneMellows_Thrifts_From_the_Rift/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [Clandestine ContentPack](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack/)
- Issue #1: `TZH-Clandestine_ContentPack-Mesh-Descen_Ankh - Glb file returned more than one mesh, we only want one!`
- Solution #1: Unclear. The Mesh folder only accepts 1 Mesh, check if there's more than that by accident
- Issue #2: Invalid meshes
- Solution #2: Unavailable, awaiting HB to re-add the meshes

### [Horny Variety Grab Bag](https://thunderstore.io/c/atlyss/p/fuzzbird/Horny_Variety_Grab_Bag/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [Stoneslabs Outfits](https://thunderstore.io/c/atlyss/p/Stoneslab/Stoneslabs_Outfits/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [Mens Fashion](https://thunderstore.io/c/atlyss/p/Stoingularity/Mens_Fashion/)
- Issue: Invalid meshes
- Solution: Unavailable, awaiting HB to re-add the meshes

### [Male Yordle Pack](https://thunderstore.io/c/atlyss/p/JayHog1992/Male_Yordle_Pack/)
- Issue: Lacks boob texturing
- Solution: Just texture the boob UVs