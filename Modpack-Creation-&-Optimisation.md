# WIP
In this guide we will learn how to create, upload, manage, and maintain modpacks on Thunderstore, then apply that knowledge to ATLYSS so you could make your own. For this guide I'll be focusing on server modpacks, but anyone is free to make their own and do whatever with it, just take responsibility for your actions like we all do.
# Resources
- [**Thunderstore Wiki**](https://wiki.thunderstore.io/)
- [**Thunderstore Discord**](https://discord.gg/tAFBAsvURm)
- [**Homebrewery User Manual**](https://github.com/Catman-232/Homebrewery/wiki/Homebrewery-User-Manual)
- [**Marioalexsan's Attic that I spent the last 5 months living in**](https://discord.gg/hQceRJ7pEW)

## What is a modpack & how to make one?
In general terms, modpacks are a collection of modifications (mods) optionally containing configuration files and sometimes entire mods, all bundled up in 1 place for ease of access to install via mod managers, I suggest and will be using [R2ModMan](https://thunderstore.io/c/atlyss/p/ebkr/r2modman/) (R2MM).

(This mega-section is based off of Thunderstore's [Creating a Package](https://wiki.thunderstore.io/mods/creating-a-package) and some templates from Mario's [AtlyssTemplateMod](https://github.com/Marioalexsan/AtlyssTemplateMod))\
Let's start with figuring out how to create a package. You will need these three files which are case-sensitive, I've made a [Example Package.zip](https://github.com/user-attachments/files/24176913/ATLYSS_Modpack_Example.zip) you can use.
<img width="1366" height="270" alt="Zipped" src="https://github.com/user-attachments/assets/c6d98ea9-58e6-48e3-a63f-77fe881b5034" />
<sup>Contents of the example package using [**7-Zip**](https://www.7-zip.org/)</sup>
| Name          | Description                                               |
| ------------- | --------------------------------------------------------- |
| Manifest.json | JSON file with all the upload metadata.                   |
| icon.png      | Icon for the mod, has to be 256X256.                      |
| README.md     | Description of the pack using Markdown Syntax.            |
| CHANGELOG.md  | Optional markdown file to log changes across versions.    |

These are the minimum you need to upload on Thunderstore, we can add more files later on like I did with the example modpack, but let's focus on these files one by one, starting from the simplest to the most complex.

### icon.png
Icons are the resizable logos that represent every mod, second to the name of the pack. The requirements are simply a 256X256 resolution PNG file named `icon`, though it is worth making sure your icon looks good and accurately represents your work.

### README.md & CHANGELOG.md
For these two, Thunderstore uses a Markdown Syntax pretty similar but not 100% like Github's, coming with a litle more limitations. You may already be familiar with the markdown format if you use Discord because they use a simpler variant of it, allowing you to use **bold**, *italics*, ~~strikethroughs~~, etc.

README is your package's description file that will be used on Thunderstore pages or inside of mod managers. In here you can fill out all the relevant information that you feel is necessary, such as describing the modpack, advertising your Discord server or ATLYSS lobby, giving credits, any disclaimers about the mods, etc.\
CHANGELOG is similar to the README but occupies a different tab on the page, both of these utilitise Thunderstore's version of Markdown to allow for fancy formatting and human-readable descriptions. Generally modpacks don't need crazy changelogs (they can have none and it wouldn't be a problem) so the most you need to do is write down the version number and all the major changes made to the modpack.

For formatting with Markdown, refer to [**Github**](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) and [**CommonMark**](https://commonmark.org/help/)'s Markdown documentation\
Preview your descriptions using Thunderstore's [**Markdown Preview**](https://thunderstore.io/tools/markdown-preview/)\
And [**Keep a Changelog**](https://keepachangelog.com/en/1.1.0/).

### manifest.json
The manifest is the most important and complex file out of these, but still fairly simple to use and learn, we will be using [**Standard JSON**](https://en.wikipedia.org/wiki/JSON) (UTF-8 Encoded) as our format. I didn't mention it earlier but the MD files must be UTF-8 Encoded as well, which the example modpack already covers, you can check the encoding using [**Notepad++**](https://notepad-plus-plus.org/) or change it as you're saving the file in File Explorer.\
The file stores Metadata (Data About Data) that will be used to provide the details of our package to Thunderstore when we eventually upload it:
| Name              | Description                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------- |
| "name":           | Name of the package, doesn't allow spaces. Accepted characters: `a-z A-Z 0-9 _`                                       |
| "description":    | Brief description of the package shown on modlists. Maximum of 250 characters.                                        |
| "version_number": | Version number of the package. Uses the [**Semantic Versioning Format**](https://semver.org/) of `Major.Minor.Patch`. |
| "website_url":    | Optional URL link for a website of your choice, suggest linking a Discord server here.                                |
| "dependencies":   | The list of packages that will get downloaded when someone installs your modpacks through a mod manager.              |
| "author":         | Read [here](). This field is optional and potentially problematic                                                     |

#

In the case of any issues with the Manifest or JSON in general, use Thunderstore's [**Manifest Validator**](https://thunderstore.io/tools/manifest-v1-validator/) or [**JSONLint**](https://jsonlint.com/)
#### "Name":
Name of the package with a maximum character count of 128. It doesn't accept spaces but you can use `_` instead, mod managers, folders and dependency strings will use _ while Thunderstore's website will display spaces.

Only accepts `a-z A-Z 0-9 _`, or any other characters than `abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_` are invalid. This only really applies to the name of the package, description text can accept most things, but don't name Files or Folders with something like `ç` as it may break.

#### "description":
Brief description of the package with a maximum character count of 250. Displayed when [browsing on Thunderstore](https://thunderstore.io/c/atlyss/), at the top of mod pages, or below "This mod requires the following mods to function" listings.

Use this like you would use the icon of your package, try something like "Modpack for the (Name) lobby on ATLYSS, come join us!" and put the rest of what you wanna write in the README description.

#### "version_number":
Version number of the package using the 3-numbered `Major.Minor.Patch` [**Semantic Versioning Format**](https://semver.org/).

Major takes priority over Minor, Minor takes priority over Patch, etc. For example, `V1.3.2` is newer than `V1.2.23` but older than `V2.1.0`.\
These are not decimals but whole numbers, meaning `V1.0.10` is patch #10 while `V1.0.1` is Patch #1. You should be careful with these so I suggest starting with `0.0.1` and just bumping Patch up every time you upload, unless you plan to follow Semantic Versioning instead.

#### "website_url":
Optional website link you could add, usually you add a website related to your mod like a Github Repository but this is a modpack. I added [Atlyss Modding Central](https://discord.gg/hQceRJ7pEW) inside of the example modpack, you could just put `"",` or remove the line entirely if you don't want to add a website.\
[Discord Invites 101](https://support.discord.com/hc/en-us/articles/208866998-Invites-101) for how to make a permanent Discord invite link.

#### "dependencies":
The core of modpacks. In here you can add the list of packages you want to be included as part of your modpack that will then be automatically installed when using a mod manager.\
Thunderstore uses `{team name}-{package name}-{version number}` as the format for "Dependency strings", for example: `Catman232-Homebrewery-4.6.40`. To easily get the dependency string of a package, you need to go to its [Thunderstore page](https://thunderstore.io/c/atlyss/p/Catman232/Homebrewery/) and copy the contents of the "Dependency string" field\
<img width="835" height="767" alt="Homebrewery" src="https://github.com/user-attachments/assets/eb185814-7caf-4831-ade5-8033639be42a" />\
Using Homebrewery as an example, you could where all of the info you can add goes. I'll be using a different mod for the examples but it is worth noting that by including Homebrewery as a dependency, your modpack will also install Homebrewery's dependants, which are `BepInExPack`, `AtlyssGLTF` and `CodeYapper` as of writing, Thunderstore won't display these on your dependency listings unless it is part of the manifest, but R2MM will.

Since we're here now. Here is our example manifest from the example modpack, it includes [BepInExPack](https://thunderstore.io/c/atlyss/p/BepInEx/BepInExPack/), [ServerPrioritizer](https://thunderstore.io/c/atlyss/p/AtlyssModding/ServerPrioritizer/) and [EasySettings](https://thunderstore.io/c/atlyss/p/Nessie/EasySettings/)
```json
{
    "name": "ATLYSS_Modpack_Example",
    "description": "This is an example modpacks description!",
    "version_number": "0.0.1",
    "website_url": "https://discord.gg/hQceRJ7pEW",
    "dependencies": [
        "BepInEx-BepInExPack-5.4.2304",
        "AtlyssModding-ServerPrioritizer-0.0.6",
        "Nessie-EasySettings-1.2.1"
    ]
}
```
It's pretty flexible how you choose to format these, so don't stress it too much and just keep it functional. For example, you can compress it into 1 big line:
```json
{"name":"ATLYSS_Modpack_Example","description":"This is an example modpacks description!","version_number":"0.0.1","website_url":"https://discord.gg/hQceRJ7pEW","dependencies":["BepInEx-BepInExPack-5.4.2304","AtlyssModding-ServerPrioritizer-0.0.6","Nessie-EasySettings-1.2.1"]}
```
Like regular compression, nobody said it is pretty. Only thing you need to do once you modified the other metadata and start adding packages is to remember to contain them inside of two quotations (`""`) and add a comma (`,`) for each dependency string except the one at the end.

#### "author":
Optional (and frankly unnecessary) property you can add that will automatically fill out the "Author" field when the package is manually imported using a mod manager, overwriting whatever name the manager was gonna give the import based on the zip file it was provided. It's because of that last part that you shouldn't include this in your manifest, modpacks can't be installed manually and Thunderstore/Mod Managers will use the name of your team as the prefix anyways, if you do decide to include it, makae sure it matches the name of your team.

#
Note to self: Consider moving these around before they take up the upper half of the page and look like a sales pitch.
### Kitchen Sink modpacks
- [Zeinas Essentials](https://thunderstore.io/c/atlyss/p/ZeinaKC/Zeinas_Essentials/)
- [Zeinas Essentials Multiplayer](https://thunderstore.io/c/atlyss/p/ZeinaKC/Zeinas_Essentials_Multiplayer/)
- [Zeinas Essentials Hosting](https://thunderstore.io/c/atlyss/p/ZeinaKC/Zeinas_Essentials_Hosting/)
- [EverythingBrewery](https://thunderstore.io/c/atlyss/p/ZeinaKC/EverythingBrewery/)
- [EverythingMaps](https://thunderstore.io/c/atlyss/p/MaploaderSociety/EverythingMaps/)
- [EverythingBrewery](https://thunderstore.io/c/atlyss/p/ZeinaKC/EverythingBrewery_NSFW/)
- [EverythingMaps](https://thunderstore.io/c/atlyss/p/MaploaderSociety/EverythingMapsNSFW/)

### Community modpacks
You can request yours to be added or removed here. Listing them here as they're representation of ATLYSS modpacks.
- [HotSprings Accomodations](https://thunderstore.io/c/atlyss/p/Sonya/HotSprings_Accomodations/)
- [Xesy Concert Essentials](https://thunderstore.io/c/atlyss/p/Xesy/Xesy_Concert_Essentials/)
- [Shy RP ModPack](https://thunderstore.io/c/atlyss/p/Shy_RP/Shy_RP_ModPack/)
  - [Shy RP Curated Brewery](https://thunderstore.io/c/atlyss/p/Shy_RP/Shy_RP_Curated_Brewery/)
- [TymonAbyss Modpack](https://thunderstore.io/c/atlyss/p/TymonAbyss/TymonAbyss_Modpack/) (<-- Kitchen sink level modpack)