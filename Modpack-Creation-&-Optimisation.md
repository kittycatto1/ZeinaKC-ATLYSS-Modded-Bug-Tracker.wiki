# WIP
In this guide we will learn how to create, upload, manage, and maintain modpacks on Thunderstore, then apply that knowledge to ATLYSS so you could make your own. For this guide I'll be focusing on server modpacks, but anyone is free to make their own and do whatever with it, just take responsibility for your actions like we all do.
# Resources
- [**Thunderstore Wiki**](https://wiki.thunderstore.io/)
- [**Thunderstore Discord**](https://discord.gg/tAFBAsvURm)
- [**Homebrewery User Manual**](https://github.com/Catman-232/Homebrewery/wiki/Homebrewery-User-Manual)
- [**Marioalexsan's Attic that I spent the last 5 months living in**](https://discord.gg/hQceRJ7pEW)
# Sections
- [**How to Create**](https://github.com/kittycatto1/ZeinaKC-ATLYSS-Modded-Bug-Tracker/wiki/Modpack-Creation-&-Optimisation#what-is-a-modpack--how-to-make-one)
- [**Kitchen Sink modpacks**](https://github.com/kittycatto1/ZeinaKC-ATLYSS-Modded-Bug-Tracker/wiki/Modpack-Creation-&-Optimisation#kitchen-sink-modpacks)
- [**Community modpacks**](https://github.com/kittycatto1/ZeinaKC-ATLYSS-Modded-Bug-Tracker/wiki/Modpack-Creation-&-Optimisation#kitchen-sink-modpacks)
#
## What is a modpack & how to make one?
In general terms, modpacks are a collection of modifications (mods) optionally containing configuration files and sometimes entire mods, all bundled up in 1 place for ease of access to install via mod managers, I suggest and will be using [**r2modman**](https://thunderstore.io/c/atlyss/p/ebkr/r2modman/) (R2MM).

(This mega-section is based off of Thunderstore's [Creating a Package](https://wiki.thunderstore.io/mods/creating-a-package) and some templates from Mario's [AtlyssTemplateMod](https://github.com/Marioalexsan/AtlyssTemplateMod))\
Let's start with figuring out how to create a package. You will need these three files which are case-sensitive, I've made a [Example Package.zip](https://github.com/user-attachments/files/24176913/ATLYSS_Modpack_Example.zip) you can use.
<img width="1366" height="270" alt="Zipped" src="https://github.com/user-attachments/assets/c6d98ea9-58e6-48e3-a63f-77fe881b5034" />\
<sup>Contents of the example package using [**7-Zip**](https://www.7-zip.org/)</sup>
| Name          | Description                                               |
| ------------- | --------------------------------------------------------- |
| Manifest.json | JSON file with all the upload metadata.                   |
| icon.png      | Icon for the mod, has to be 256X256.                      |
| README.md     | Description of the pack using Markdown Syntax.            |
| CHANGELOG.md  | Optional markdown file to log changes across versions.    |

These are the minimum you need to upload on Thunderstore, we can add more files later on, like I did with the example modpack. But let's focus on these files one by one, starting from the simplest to the most complex.
### icon.png
Icons are the resizable logos that represent every mod, second to the package name. The requirements are simply a 256X256 PNG file named `icon`, though it is worth making sure your icon looks good and accurately represents your work.

### README.md & CHANGELOG.md
For these two, Thunderstore uses a Markdown Syntax pretty similar but not 100% like Github's, coming with a little more limitations. You may already be familiar with the markdown format if you use Discord because they use a simpler variant of it, allowing you to use **bold**, *italics*, ~~strikethroughs~~, etc.

README is your package's description file that will be used on Thunderstore pages or inside of mod managers. In here you can fill out all the relevant information that you feel is necessary, such as describing the modpack, advertising your Discord server or ATLYSS lobby, giving credits, any disclaimers about the mods, etc.\
CHANGELOG is similar to the README but occupies a different tab on the page, both of these utilitise Thunderstore's version of Markdown to allow for fancy formatting and human-readable descriptions. Generally modpacks don't need crazy changelogs (they can have none and it wouldn't be a problem) so the most you need to do is write down the version number and and the major changes made to the modpack.

For formatting with Markdown, refer to [**Github**](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) and [**CommonMark**](https://commonmark.org/help/)'s Markdown documentation\
Preview your descriptions using Thunderstore's [**Markdown Preview**](https://thunderstore.io/tools/markdown-preview/)\
And [**Keep a Changelog**](https://keepachangelog.com/en/1.1.0/).

### manifest.json
The manifest is the most important and complex file out of these, but still fairly simple to use and learn, we will be using [**Standard JSON**](https://en.wikipedia.org/wiki/JSON) (UTF-8 Encoded) as our format. I didn't mention it earlier but the MD files must be UTF-8 Encoded as well, which the example modpack already covers, you can check the encoding using Notepad or [**Notepad++**](https://notepad-plus-plus.org/), or change it as you're saving the file in File Explorer.\
<img width="668" height="172" alt="Encoding" src="https://github.com/user-attachments/assets/159247b7-9d4d-4a4c-97de-9f6c893be4ab" />\
<sup>Changing the Encoding using "Save As..." on Notepad</sup>
The file stores Metadata (Data About Data) that will be used to provide the details of our package to Thunderstore when we eventually upload it:
| Name              | Description                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------- |
| "name":           | Name of the package, doesn't allow spaces. Accepted characters: `a-z A-Z 0-9 _`                                       |
| "description":    | Brief description of the package shown on modlists. Maximum of 250 characters.                                        |
| "version_number": | Version number of the package. Uses the [**Semantic Versioning Format**](https://semver.org/) of `Major.Minor.Patch`. |
| "website_url":    | Optional URL link for a website of your choice, suggest linking a Discord server here.                                |
| "dependencies":   | The list of packages that will get downloaded when someone installs your modpacks through a mod manager.              |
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
<img width="889" height="767" alt="Homebrewery" src="https://github.com/user-attachments/assets/0bbb5a5a-b676-4273-8319-7824816de649" />
Using Homebrewery as an example, you could see where all of the info you can add goes. I'll be using a different mod for the examples but it is worth noting that by including Homebrewery as a dependency, your modpack will also install Homebrewery's dependants, which are `BepInExPack`, `AtlyssGLTF` and `CodeYapper` as of writing, Thunderstore won't display these on your dependency listings unless it is part of the manifest, but R2MM will.

Here is our small example of dependencies, it includes [BepInExPack](https://thunderstore.io/c/atlyss/p/BepInEx/BepInExPack/), [ServerPrioritizer](https://thunderstore.io/c/atlyss/p/AtlyssModding/ServerPrioritizer/) and [EasySettings](https://thunderstore.io/c/atlyss/p/Nessie/EasySettings/).
```json
    "dependencies": [
        "BepInEx-BepInExPack-5.4.2304",
        "AtlyssModding-ServerPrioritizer-0.0.6",
        "Nessie-EasySettings-1.2.1"
    ]
```
JSON's format is pretty flexible so you don't need to follow it to a T, I just used JSONLint to format it for this example, for example, this is fine:
```json
"dependencies":["BepInEx-BepInExPack-5.4.2304","AtlyssModding-ServerPrioritizer-0.0.6","Nessie-EasySettings-1.2.1"]
```
When adding packages to the list, you'll need to contain them inside of 2 quotations (`""`) and then add a comma (`,`) for each string except the last one, called End of File (EoF), this is JSON in general but you likely won't need to do more than this.

#### Example Manifest
Now that we went through all of the acceptable Manifest properties, we can now combine them to make a valid package.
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
As stated previously, the format is flexible as long as you keep it functional:
```json
{"name":"ATLYSS_Modpack_Example","description":"This is an example modpacks description!","version_number":"0.0.1","website_url":"https://discord.gg/hQceRJ7pEW","dependencies":["BepInEx-BepInExPack-5.4.2304","AtlyssModding-ServerPrioritizer-0.0.6","Nessie-EasySettings-1.2.1"]}
```
Like regular compression, nobody said it is pretty.
#
#### Zipping Your Package
We'll be using [**7-Zip**](https://www.7-zip.org/) as it's compatible across different operating systems.\
Once you have your files ready like `manifest.json`, `icon.png` and `README.md`, select all of the files (not the folder containing them) and right click to open the context menu, then either:
- 7-Zip -> Add to archive... -> OK (If you selected multiple files, it will name the zip after the folder they're inside of)
- Send to -> Compressed (zipped) folder (The zip will be named after one of the files)
<img width="681" height="416" alt="7-Zip" src="https://github.com/user-attachments/assets/0a181128-cd34-4a3b-8cf0-f724792ed52d" />
<img width="598" height="414" alt="Send to" src="https://github.com/user-attachments/assets/888cb85f-a46c-442f-b950-4853244e0194" />

Now we've officially made a package compatible with Thunderstore's upload requirements, if you've been following the creation guide up to this point, you should have been Thunderstore's [**Manifest Validator**](https://thunderstore.io/tools/manifest-v1-validator/) & [**Markdown Preview**](https://thunderstore.io/tools/markdown-preview/) to make sure your package works, but we need to do one more test to be sure.

#### Testing Your Package
Open r2modman (or any mod manager you have supported by Thunderstore), select a profile then go into settings, and search for "Import local mod".\
<img width="1366" height="410" alt="Import local mod" src="https://github.com/user-attachments/assets/8f7aba42-f1e8-44e5-b99d-af643dd89745" />
Once you find the option, click on it and "select file" when prompted, then find the ZIP package we created earlier and select it. If you correctly did everything up to this point, you'll see all of the metadata we filled out earlier here, click "Import local mod" and let's see it in our installed tab.\
<img width="640" height="590" alt="Import mod" src="https://github.com/user-attachments/assets/043caa51-c233-4bf8-bae1-85f02512936c" />
<img width="1128" height="246" alt="Mod imported" src="https://github.com/user-attachments/assets/3b355534-0967-466e-a75e-e6fa1d42b1e6" />\
And congrats! Our package is now officially compatible for upload and for the mod managers. Right now our modpack does nothing as mod managers do not offer modpack support for imports, but it should work when installed through the online tab when we upload it.

If you're paying attention, you may have noticed R2MM named the team "ATLYSS", this is due to the ```{team name}-{package name}-{version number}``` structure that Thunderstore uses. When we upload our modpack, Thunderstore will automatically name the package for us using that structure and assign us a team prefix anyways, though if you really want, you can name the zip something like ```CoolAuthor-ATLYSS_Example_Modpack``` and R2MM will assign CoolAuthor as the team. I guess it is worth noting that you don't need to stress about the name of the ZIP if you decide to rename it, as Thunderstore will take care of it.
#
### Packaging Your Modpacks
(This section is based off of Thunderstore's [Packaging Your Mods](https://wiki.thunderstore.io/mods/packaging-your-mods))

While we know how the structure of our packages looks like, if we wanted to include more files then we will need to understand how mod managers handle the structure.\
This structure will apply to uploading packages on Thunderstore that use BepInEx as the modloader in general, it is worth keeping in mind when you decide to do more. Below is the list of all the valid folders we can use, I highlighted the ones we'll be and our community uses, crossing out the rest:
- `BepInEx\config`
- `BepInEx\plugins`
- ~~BepInEx\core~~
- ~~BepInEx\patchers~~
- ~~BepInEx\monomod~~

You don't need to add the BepInEx main folder as the `configs` & `plugins` folders work by themselves but no harm in either methods in my opinion.\
First we need to make sure our package is valid for upload before we can make sure its compatible with mod manager structures, we can easily check this by opening our ZIP file and seeing what shows up first
- A folder shows up *CONTAINING* our files -> Invalid structure (zipped the folder containing the files)
- The files we included in the package -> Valid structure (zipped the contents of the folder)

Now let's see how our mod manager extracts our files when we install the package. I must warn that I can't guarantee consistency if you or another player are using a different manager than [**r2modman**](https://thunderstore.io/c/atlyss/p/ebkr/r2modman/) like [Thunderstore Mod Manager](https://www.overwolf.com/app/thunderstore-thunderstore_mod_manager) or [Gale Mod Manager](https://thunderstore.io/c/atlyss/p/Kesomannen/GaleModManager/), as they're different apps that may use different extraction methods.

For every package we install with our mod manager, a folder is created inside of `BepInEx\plugins\` using the `{team name}-{package name}` structure. The mod manager will extract from our ZIP package and empty out all the files before dumping everything into that folder, potentially destroying entire folders in the process due to invalid structures or file replacement conflicts.\
That is where we'll need to use the `plugins` override folder, if you have any additional files that need to be  preserved in their original structure then all you have to do is put them inside of a folder named "plugins", the mod manager will destroy the plugins folder before dumping the contents but will preserve any subfolders, unlike without.\
Just to be clear, the mod manager will put *everything* into this `BepInEx\plugins\` folder unless instructed otherwise, we are simply telling it to preserve our folders in this specific way.

The other thing we can add to our modpack is configuration files, while I personally don't suggest this and advise against it, I've already included ServerPrioritizer as an example for it, just be wary that by including these files you risk overwriting people's configurations.\
For this the `config` redirect folder is required, no there isn't a plugins boogeyman like earlier. Simply make a folder named "config" and add a valid CFG file used by one of the mods you included as part of your modpack, I've included this in the example modpack:
```BepInEx\config\com.fleetime.serverprioritizer.cfg```
I left it on default configurations but what you're expected to do here is insert the name of your ATLYSS lobby, do note it has to be exactly the same: `Eu 24/7 SFW` ≠ `eu 24/7 sfw`

I think that's all... Is it? Oh, yeah, that's all, we can move on now.
#
### Kitchen Sink modpacks
- [Zeinas Essentials](https://thunderstore.io/c/atlyss/p/ZeinaKC/Zeinas_Essentials/)
- [Zeinas Essentials Multiplayer](https://thunderstore.io/c/atlyss/p/ZeinaKC/Zeinas_Essentials_Multiplayer/)
- [Zeinas Essentials Hosting](https://thunderstore.io/c/atlyss/p/ZeinaKC/Zeinas_Essentials_Hosting/)
- [EverythingBrewery](https://thunderstore.io/c/atlyss/p/ZeinaKC/EverythingBrewery/)
- [EverythingMaps](https://thunderstore.io/c/atlyss/p/MaploaderSociety/EverythingMaps/)
- [EverythingBrewery](https://thunderstore.io/c/atlyss/p/ZeinaKC/EverythingBrewery_NSFW/)
- [EverythingMaps](https://thunderstore.io/c/atlyss/p/MaploaderSociety/EverythingMapsNSFW/)
### Community modpacks
You can request yours to be added or removed here. Listing them here as they're representative of ATLYSS modpacks.
- [HotSprings Accomodations](https://thunderstore.io/c/atlyss/p/Sonya/HotSprings_Accomodations/)
- [Xesy Concert Essentials](https://thunderstore.io/c/atlyss/p/Xesy/Xesy_Concert_Essentials/)
- [Shy RP ModPack](https://thunderstore.io/c/atlyss/p/Shy_RP/Shy_RP_ModPack/)
  - [Shy RP Curated Brewery](https://thunderstore.io/c/atlyss/p/Shy_RP/Shy_RP_Curated_Brewery/)
- [TymonAbyss Modpack](https://thunderstore.io/c/atlyss/p/TymonAbyss/TymonAbyss_Modpack/) (<-- Kitchen sink level modpack)
#
Hey man get outta this section isn't complete.\
<img width="200" height="200" alt="01Avatar_DummyChang_construct" src="https://github.com/user-attachments/assets/5898dfa3-ed2d-4fb0-ab49-b35d522f38a3" />\
![Slug](https://github.com/user-attachments/assets/c385775a-e04b-4ee6-995b-4bddacd8d6d6)