# LegacyRim
### Description
LegacyRim is an attempt to expand on the Great Modlist LoreRim. The intent is to keep every visual and difficulty tweak possible from LoreRim and add in the extended gameplay from exploring every nook and cranny of the world to collect and fill the museum.  

### Main features
The Core is LoreRim and Legacy of the Dragonborn  

### Before you start  
This is still Very much a WIP. It is playable, but there is still a lot that needs properly mixed in. For example, LoreRim is heavily built around Requiem 5, which already has most of Immersive Weapons Built in. But because Requiem has different FormIDs Those versions are considered completely different items by the game and are not displayable in the Museum. These will be intermingled so eventually you only find one FormID version that's displayable in the Museum.  
__Requirements__  
>1 Requires a full LoreRim install https://www.nexusmods.com/skyrimspecialedition/mods/112590   
>2 Install LegacyRim in a separate folder from LoreRim  
>3 Copy everything installed in the LegacyRim install directly into to LoreRim folder. It does not overwrite anything in LoreRim. Lets call it a symbiotic parasite to LoreRim, It's a LoreRim Trill  
>4 Play using one of the LegacyRim Profiles which use the same settings as their LoreRim counterparts
>5 Optional An additional optional mod needs to be acquired Separately. ESO Skyshards is a free Creation available through the Creations menu, or it can be downloaded from https://www.afkmods.com/index.php?/files/file/1939-eso-skyshards/.  
>> If you acquire this through the creations menu you need to find it in the \[Steam Skyrim Install Location\]\\Data and copy it to the "\[NoDelete\] \{LegacyRim Optional\} ESO Skyshards" Mod folder in MO2 and enable that mod.
>> If you acquire this from AFKmods you will get the full experience. Install this through the LoreRim MO2 "\[NoDelete\] \{LegacyRim Optional\} ESO Skyshards" Mod folder in MO2 and enable that mod and the Skyshards Expansions ModJust make sure the esp and it's related esps load before Flat Map World Framework.

>N.B. The plugin order should be fine directly after install, but if you did something slightly off you can use the MO2 plugin "plugin ruler" found in the "Tools" menu "Tool Plugins". This will fix a messed up load order often. It is important to note that changing the order of plugins in almost any way can break saves over time. If you add, remove, or move the location of an esp you should start a new save.

It's also possible to use some of the Optional or Miscellaneous Files can be used in a not full LoreRim install with LotD to reduce the number of patches for that. It's not recommended for unexperienced modders  

***These would be Rule 11 mods so no official support from LoreRim groups*** I will help with what I can on the original LoreRim Unofficial Mods thread in LoreRim Discord as long as I'm able, but I don't own that so if it ever gets removed need to stick with the Nexus Repo page

### Shout outs  
Thank you to The LotD team for an amazing Mod; PobablyManuel for the Requiem; BiggieBoss for LoreRim, which peaked my interest from, just playing a game to building it.  
Current Builds label all the folders as [NoDelete], to make it easier for updating LoreRim without erasing all the work (I learned that the hard way early on). There is still a lot not blended together. But it should be fully playable. Any Problems report here or the Nexus LegacyRim Repo Page   https://www.nexusmods.com/skyrimspecialedition/mods/184848

### Installation need to know
There are Multiple types of Patch ESPs. 
LotD Merges are step 1 level  
These combine multiple esps from the many compatibility patch collections into one for the named location revamp. These don't specifically require a full LoreRim setup, but do require USSEP, LegacyoftheDragonborn.esm and whatever of the LotD officially supported Displayable mods that particular patch targets.  
Loreqtificitated are step 2 level  
These at first are built with the named esp run through the Unofficial Reqtificator Lite plus a couple other synthesis plugins. Then they are by hand blended with LoreRim setup to integrate the mod to LoreRim. The ultimate idea is to eventually merge LoreRim LotD, most often objects that are in both will take the stats and placements from LoreRim with an FORMID and appearance that are compatible with LotD official patches. These all require a full LoreRim install and the named mod possibly with a few bug patches for such mods. They don't specifically require anything else from a LotD setup. They will eventually include the step 1 level patches blended in.  
Consistency are step 3 level  
These are the last level patches that will merge together the step 2 level esps. These require a full LoreRim install and most likely a full LotD setup.   

### Changelog
_0.5.0.7_  
-This is mostly merging GAR and SoS, aptly titled Sons of GAR. Now the museum Guards Armor Replacer Displays use a blend of GAR and SoS 2.0. The armors that you put on the displays should match the displays. Both GAR and SoS originally used the same models with only minor differences between the Light and Heavy armor sets. Also each Mod used the same gloves and boots for each set. Now it's designed that the Light sets will have one appearance and the Heavy sets the appearance from the other mod. Also each set has mostly different heavy and light gloves and boots. This is still slight WIP. I've only checked things like 3 or 4 times and usually need to check a dozen to get everything I missed.  
-a patch for MAS and its flooded town.
-added ESO Skyshards. Unfortunately this can not be auto downloaded with Wabbajack so it needs to be downloaded separately at https://www.afkmods.com/index.php?/files/file/1939-eso-skyshards/ a slight nuisance. If for whatever reason someone doesn't want to download it, the DBM_ and TCC esps can be disabled without it causing any issues.
-maybe there was other things, but I keep terrible notes (as in almost none)  
_0.5.0.6_  
-Forgot to note any change log so while this version existed I don't even know what I changed.  
_0.5.0.5_   
-Re-adding  DBM_KA removing AoDC DBM replacement. So many displays that were not covered by the unofficial replacement. Replacing the AoDC _DIST. The dragon priests will be dropping KA formID versions that will have AoDC appearances. The AoDC forms will be used as replicas so that reduces the need for a separate replica esp.  
-Added LoTD Inventory Icons for Dynamic Inventory Icon Injector.  
-Removed more redundant patches.  
_0.5.0.4_ Checking some of the museum armory realized some of the displays were statics and not specifically placed of the original object. This leads to some issues of not having a proper static to match some changes. Then also ran into GAR and requiem have significantly different guard armors. Slowly replacing Requiem guard armors with GAR and some of GAR with SoS that statics are available for and matching up DBM formlists. Removed a few redundant patches. Konahrik's Accoutrements and Armory of the Dragon Cult need more tweaking. An unofficial AoDC DBM replacement available, don't need KA displays, but Want to keep quest and extra dungeon part of KA. For now removed DBM_KA, will mix up the forms as best as possible to make sure both are functioning together.  
_0.5.0.3_ Some More Interiors patches Merges. Added some patches that were available for some of the mods. Rebuilt under LoreRim 5.0.4.8 and Wabbajack 4.2.3.0  
_0.5.0.2_ ASA, ToK, &amp; LOA Mostly blended together. All Aetherium deposits are LOA ones, ignots for all three can be crafted from that ore.  
You 3 stage craft each line of the ASA models with LOA and ASA ignots, only the last is museum displayable. And you need to do related quests to be able to craft. The lower tier line (steel) will have LOA enhancements, the upper ASA enhancements.  
-TOK now uses LOA models and will see increases in base Armor rating. Enchants and Recipes are updated, but still incomplete and very unbalanced. Going cross eyed trying to decide exactly how to distribute the enchants so moving on to something else for a bit. suggestions welcome.  
