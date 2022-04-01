The item filter works by 'alerts', so each alert has it's own set of rules and configuration options.    
Each alert will have it's own color, whether or not to use text to speech, a unique sound effect etc.  
One alert might be just for runes, another just for base items etc.  
A bunch of alerts come preconfigured which should cover most cases, but adding a new one is easy.  

To define a new alert you need to do two things:  
- Define a new alert under `Alert:` conforming to valid YAML file structure and spacing  
- Add your new alert to the list of active alerts at the top of the file  

If you open your `itemfilter.yml` file that comes with your MH, you can see comments inside guiding you.  

## Understanding YAML

The item filter is defined as YAML, which is a standard and common file type mostly used for configuration.  
If you want to understand the basic concepts of YAML you'll find all sorts of content on Google.  

But the best way to describe it is a tree like syntax, using spaces/tabs to define which level each line is on.  
So in the below example, `AlertName1` is a child of `Alerts`, and `quality` is a child of `AlertName1`.  
```
Alerts:
    AlertName1:
       quality:
          - Normal
          - Rare
    AlertName2:
       ...
```
A hyphen means it's an entry in a list, like a bullet point.  
In the above example, `quality` has a child list of 2 items - `Normal` and `Rare`.  
A list can be 1 or more in length, each item being on their own list.  


## File structure
When defining the filter filter, everything is grouped into 'alerts', each 'alert' is looking for a different item or group of items.  
An alert can have it's own color and sound effect. So you would have 1 alert for runes, 1 alert for charms and so on but you can set a different sound effect for each alert.

`itemfilter.yaml` is broken up into 2 sections, the `enabledAlerts` and the defined alerts.

In the defined alerts section under `Alerts:` you can name and configure any item alert you please.
Each alert can have it's own color in how it shows on the map, plus a unique sound effect (optional).


## Adding a new alert

The default `itemfilter.yaml` comes with 8 or so alerts already configured. You can easily add additional alerts to this list.
You just need to add a new child under `Alerts:` with any free text alert name.

For example, you could add this text at the bottom of the yaml file, which would define a new alert called 'RareStuff'
```
    RareStuff:
	quality:
		- Rare
	items:
		- Ring
		- Amulet
		- Diadem
		- Tiara
		- Coronet
		- Circlet
	color: FFFF00
	soundeffect: rare.wav
	speak: false
```
You can then add 'RareStuff' to the list of 'enabledAlerts' at the top of the file.

## Alert structure

1. `<AlertName>:`  This can be whatever you want to label your alert, cannot contain spaces and must not be a duplicate.  

2. `quality:` will let you specify which qualities to include. If you leave this section out then all qualities will be matched. Valid qualities include:  
```
- Inferior  
- Normal  
- Magic  
- Rare  
- Unique  
- Set  
```

3. `items`: here you can list which items to match. (refer to the list below)  
Each item needs to be on it's own line starting with a `-`  
If you want an item with a certain number of sockets, simply add a comma and the number of sockets  
e.g. `- Mage Plate, 3`  
If you want to match multiple socket amounts for a single item simply define the item for each number of sockets
e.g.  
`- Monarch, 0`  
`- Monarch, 3`  
`- Monarch, 4`  
The above example will match on 0, 3, and 4 socketed Monarchs

4. `ignoreidentified`: true/false - will ignore any item that has been identified
5. `ignoreunidentified`: true/false - will ignore any item that hasn't been identified
6. `ignoreethereal`: true/false - will ignore any ethereal items
7. `onlyethereal`: true/false - will ignore any non-ethereal items
8. `color`: the color of the alert as it appears on the map
9. `soundeffect`: the filename of a sound effect that you may want to include (optional)
10. `speak`: true/false, if you leave this out then true is assumed. But you can set to false if you want to suppress text to speech for that alert.10



## Full list of items
<details>
  <summary>Click here to show full list of items</summary>
- Hand Axe<br/>
- Axe<br/>
- Double Axe<br/>
- Military Pick<br/>
- War Axe<br/>
- Large Axe<br/>
- Broad Axe<br/>
- Battle Axe<br/>
- Great Axe<br/>
- Giant Axe<br/>
- Wand<br/>
- Yew Wand<br/>
- Bone Wand<br/>
- Grim Wand<br/>
- Club<br/>
- Scepter<br/>
- Grand Scepter<br/>
- War Scepter<br/>
- Spiked Club<br/>
- Mace<br/>
- Morning Star<br/>
- Flail<br/>
- War Hammer<br/>
- Maul<br/>
- Great Maul<br/>
- Short Sword<br/>
- Scimitar<br/>
- Saber<br/>
- Falchion<br/>
- Crystal Sword<br/>
- Broad Sword<br/>
- Long Sword<br/>
- War Sword<br/>
- Two-Handed Sword<br/>
- Claymore<br/>
- Giant Sword<br/>
- Bastard Sword<br/>
- Flamberge<br/>
- Great Sword<br/>
- Dagger<br/>
- Dirk<br/>
- Kriss<br/>
- Blade<br/>
- Throwing Knife<br/>
- Throwing Axe<br/>
- Balanced Knife<br/>
- Balanced Axe<br/>
- Javelin<br/>
- Pilum<br/>
- Short Spear<br/>
- Glaive<br/>
- Throwing Spear<br/>
- Spear<br/>
- Trident<br/>
- Brandistock<br/>
- Spetum<br/>
- Pike<br/>
- Bardiche<br/>
- Voulge<br/>
- Scythe<br/>
- Poleaxe<br/>
- Halberd<br/>
- War Scythe<br/>
- Short Staff<br/>
- Long Staff<br/>
- Gnarled Staff<br/>
- Battle Staff<br/>
- War Staff<br/>
- Short Bow<br/>
- Hunter's Bow<br/>
- Long Bow<br/>
- Composite Bow<br/>
- Short Battle Bow<br/>
- Long Battle Bow<br/>
- Short War Bow<br/>
- Long War Bow<br/>
- Light Crossbow<br/>
- Crossbow<br/>
- Heavy Crossbow<br/>
- Repeating Crossbow<br/>
- Rancid Gas Potion<br/>
- Oil Potion<br/>
- Choking Gas Potion<br/>
- Exploding Potion<br/>
- Strangling Gas Potion<br/>
- Fulminating Potion<br/>
- Decoy Gidbinn<br/>
- The Gidbinn<br/>
- Wirt's Leg<br/>
- Horadric Malus<br/>
- Hellforge Hammer<br/>
- Horadric Staff<br/>
- Staff of Kings<br/>
- Hatchet<br/>
- Cleaver<br/>
- Twin Axe<br/>
- Crowbill<br/>
- Naga<br/>
- Military Axe<br/>
- Bearded Axe<br/>
- Tabar<br/>
- Gothic Axe<br/>
- Ancient Axe<br/>
- Burnt Wand<br/>
- Petrified Wand<br/>
- Tomb Wand<br/>
- Grave Wand<br/>
- Cudgel<br/>
- Rune Scepter<br/>
- Holy Water Sprinkler<br/>
- Divine Scepter<br/>
- Barbed Club<br/>
- Flanged Mace<br/>
- Jagged Star<br/>
- Knout<br/>
- Battle Hammer<br/>
- War Club<br/>
- Martel de Fer<br/>
- Gladius<br/>
- Cutlass<br/>
- Shamshir<br/>
- Tulwar<br/>
- Dimensional Blade<br/>
- Battle Sword<br/>
- Rune Sword<br/>
- Ancient Sword<br/>
- Espandon<br/>
- Dacian Falx<br/>
- Tusk Sword<br/>
- Gothic Sword<br/>
- Zweihander<br/>
- Executioner Sword<br/>
- Poignard<br/>
- Rondel<br/>
- Cinquedeas<br/>
- Stilleto<br/>
- Battle Dart<br/>
- Francisca<br/>
- War Dart<br/>
- Hurlbat<br/>
- War Javelin<br/>
- Great Pilum<br/>
- Simbilan<br/>
- Spiculum<br/>
- Harpoon<br/>
- War Spear<br/>
- Fuscina<br/>
- War Fork<br/>
- Yari<br/>
- Lance<br/>
- Lochaber Axe<br/>
- Bill<br/>
- Battle Scythe<br/>
- Partizan<br/>
- Bec-de-Corbin<br/>
- Grim Scythe<br/>
- Jo Staff<br/>
- Quarterstaff<br/>
- Cedar Staff<br/>
- Gothic Staff<br/>
- Rune Staff<br/>
- Edge Bow<br/>
- Razor Bow<br/>
- Cedar Bow<br/>
- Double Bow<br/>
- Short Siege Bow<br/>
- Long Siege Bow<br/>
- Rune Bow<br/>
- Gothic Bow<br/>
- Arbalest<br/>
- Siege Crossbow<br/>
- Ballista<br/>
- Chu-Ko-Nu<br/>
- Khalim's Flail<br/>
- Khalim's Will<br/>
- Katar<br/>
- Wrist Blade<br/>
- Hatchet Hands<br/>
- Cestus<br/>
- Claws<br/>
- Blade Talons<br/>
- Scissors Katar<br/>
- Quhab<br/>
- Wrist Spike<br/>
- Fascia<br/>
- Hand Scythe<br/>
- Greater Claws<br/>
- Greater Talons<br/>
- Scissors Quhab<br/>
- Suwayyah<br/>
- Wrist Sword<br/>
- War Fist<br/>
- Battle Cestus<br/>
- Feral Claws<br/>
- Runic Talons<br/>
- Scissors Suwayyah<br/>
- Tomahawk<br/>
- Small Crescent<br/>
- Ettin Axe<br/>
- War Spike<br/>
- Berserker Axe<br/>
- Feral Axe<br/>
- Silver-edged Axe<br/>
- Decapitator<br/>
- Champion Axe<br/>
- Glorious Axe<br/>
- Polished Wand<br/>
- Ghost Wand<br/>
- Lich Wand<br/>
- Unearthed Wand<br/>
- Truncheon<br/>
- Mighty Scepter<br/>
- Seraph Rod<br/>
- Caduceus<br/>
- Tyrant Club<br/>
- Reinforced Mace<br/>
- Devil Star<br/>
- Scourge<br/>
- Legendary Mallet<br/>
- Ogre Maul<br/>
- Thunder Maul<br/>
- Falcata<br/>
- Ataghan<br/>
- Elegant Blade<br/>
- Hydra Edge<br/>
- Phase Blade<br/>
- Conquest Sword<br/>
- Cryptic Sword<br/>
- Mythical Sword<br/>
- Legend Sword<br/>
- Highland Blade<br/>
- Balrog Blade<br/>
- Champion Sword<br/>
- Colossal Sword<br/>
- Colossus Blade<br/>
- Bone Knife<br/>
- Mithral Point<br/>
- Fanged Knife<br/>
- Legend Spike<br/>
- Flying Knife<br/>
- Flying Axe<br/>
- Winged Knife<br/>
- Winged Axe<br/>
- Hyperion Javelin<br/>
- Stygian Pilum<br/>
- Balrog Spear<br/>
- Ghost Glaive<br/>
- Winged Harpoon<br/>
- Hyperion Spear<br/>
- Stygian Pike<br/>
- Mancatcher<br/>
- Ghost Spear<br/>
- War Pike<br/>
- Ogre Axe<br/>
- Colossus Voulge<br/>
- Thresher<br/>
- Cryptic Axe<br/>
- Great Poleaxe<br/>
- Giant Thresher<br/>
- Walking Stick<br/>
- Stalagmite<br/>
- Elder Staff<br/>
- Shillelagh<br/>
- Archon Staff<br/>
- Spider Bow<br/>
- Blade Bow<br/>
- Shadow Bow<br/>
- Great Bow<br/>
- Diamond Bow<br/>
- Crusader Bow<br/>
- Ward Bow<br/>
- Hydra Bow<br/>
- Pellet Bow<br/>
- Gorgon Crossbow<br/>
- Colossus Crossbow<br/>
- Demon Crossbow<br/>
- Eagle Orb<br/>
- Sacred Globe<br/>
- Smoked Sphere<br/>
- Clasped Orb<br/>
- Jared's Stone<br/>
- Stag Bow<br/>
- Reflex Bow<br/>
- Maiden Spear<br/>
- Maiden Pike<br/>
- Maiden Javelin<br/>
- Glowing Orb<br/>
- Crystalline Globe<br/>
- Cloudy Sphere<br/>
- Sparkling Ball<br/>
- Swirling Crystal<br/>
- Ashwood Bow<br/>
- Ceremonial Bow<br/>
- Ceremonial Spear<br/>
- Ceremonial Pike<br/>
- Ceremonial Javelin<br/>
- Heavenly Stone<br/>
- Eldritch Orb<br/>
- Demon Heart<br/>
- Vortex Orb<br/>
- Dimensional Shard<br/>
- Matriarchal Bow<br/>
- Grand Matron Bow<br/>
- Matriarchal Spear<br/>
- Matriarchal Pike<br/>
- Matriarchal Javelin<br/>
- Cap<br/>
- Skull Cap<br/>
- Helm<br/>
- Full Helm<br/>
- Great Helm<br/>
- Crown<br/>
- Mask<br/>
- Quilted Armor<br/>
- Leather Armor<br/>
- Hard Leather Armor<br/>
- Studded Leather<br/>
- Ring Mail<br/>
- Scale Mail<br/>
- Chain Mail<br/>
- Breast Plate<br/>
- Splint Mail<br/>
- Plate Mail<br/>
- Field Plate<br/>
- Gothic Plate<br/>
- Full Plate Mail<br/>
- Ancient Armor<br/>
- Light Plate<br/>
- Buckler<br/>
- Small Shield<br/>
- Large Shield<br/>
- Kite Shield<br/>
- Tower Shield<br/>
- Gothic Shield<br/>
- Leather Gloves<br/>
- Heavy Gloves<br/>
- Chain Gloves<br/>
- Light Gauntlets<br/>
- Gauntlets<br/>
- Boots<br/>
- Heavy Boots<br/>
- Chain Boots<br/>
- Light Plated Boots<br/>
- Greaves<br/>
- Sash<br/>
- Light Belt<br/>
- Belt<br/>
- Heavy Belt<br/>
- Plated Belt<br/>
- Bone Helm<br/>
- Bone Shield<br/>
- Spiked Shield<br/>
- War Hat<br/>
- Sallet<br/>
- Casque<br/>
- Basinet<br/>
- Winged Helm<br/>
- Grand Crown<br/>
- Death Mask<br/>
- Ghost Armor<br/>
- Serpentskin Armor<br/>
- Demonhide Armor<br/>
- Trellised Armor<br/>
- Linked Mail<br/>
- Tigulated Mail<br/>
- Mesh Armor<br/>
- Cuirass<br/>
- Russet Armor<br/>
- Templar Coat<br/>
- Sharktooth Armor<br/>
- Embossed Plate<br/>
- Chaos Armor<br/>
- Ornate Armor<br/>
- Mage Plate<br/>
- Defender<br/>
- Round Shield<br/>
- Scutum<br/>
- Dragon Shield<br/>
- Pavise<br/>
- Ancient Shield<br/>
- Demonhide Gloves<br/>
- Sharkskin Gloves<br/>
- Heavy Bracers<br/>
- Battle Gauntlets<br/>
- War Gauntlets<br/>
- Demonhide Boots<br/>
- Sharkskin Boots<br/>
- Mesh Boots<br/>
- Battle Boots<br/>
- War Boots<br/>
- Demonhide Sash<br/>
- Sharkskin Belt<br/>
- Mesh Belt<br/>
- Battle Belt<br/>
- War Belt<br/>
- Grim Helm<br/>
- Grim Shield<br/>
- Barbed Shield<br/>
- Wolf Head<br/>
- Hawk Helm<br/>
- Antlers<br/>
- Falcon Mask<br/>
- Spirit Mask<br/>
- Jawbone Cap<br/>
- Fanged Helm<br/>
- Horned Helm<br/>
- Assault Helmet<br/>
- Avenger Guard<br/>
- Targe<br/>
- Rondache<br/>
- Heraldic Shield<br/>
- Aerin Shield<br/>
- Crown Shield<br/>
- Preserved Head<br/>
- Zombie Head<br/>
- Unraveller Head<br/>
- Gargoyle Head<br/>
- Demon Head<br/>
- Circlet<br/>
- Coronet<br/>
- Tiara<br/>
- Diadem<br/>
- Shako<br/>
- Hydraskull<br/>
- Armet<br/>
- Giant Conch<br/>
- Spired Helm<br/>
- Corona<br/>
- Demonhead<br/>
- Dusk Shroud<br/>
- Wyrmhide<br/>
- Scarab Husk<br/>
- Wire Fleece<br/>
- Diamond Mail<br/>
- Loricated Mail<br/>
- Boneweave<br/>
- Great Hauberk<br/>
- Balrog Skin<br/>
- Hellforge Plate<br/>
- Kraken Shell<br/>
- Lacquered Plate<br/>
- Shadow Plate<br/>
- Sacred Armor<br/>
- Archon Plate<br/>
- Heater<br/>
- Luna<br/>
- Hyperion<br/>
- Monarch<br/>
- Aegis<br/>
- Ward<br/>
- Bramble Mitts<br/>
- Vampirebone Gloves<br/>
- Vambraces<br/>
- Crusader Gauntlets<br/>
- Ogre Gauntlets<br/>
- Wyrmhide Boots<br/>
- Scarabshell Boots<br/>
- Boneweave Boots<br/>
- Mirrored Boots<br/>
- Myrmidon Greaves<br/>
- Spiderweb Sash<br/>
- Vampirefang Belt<br/>
- Mithril Coil<br/>
- Troll Belt<br/>
- Colossus Girdle<br/>
- Bone Visage<br/>
- Troll Nest<br/>
- Blade Barrier<br/>
- Alpha Helm<br/>
- Griffon Headress<br/>
- Hunter's Guise<br/>
- Sacred Feathers<br/>
- Totemic Mask<br/>
- Jawbone Visor<br/>
- Lion Helm<br/>
- Rage Mask<br/>
- Savage Helmet<br/>
- Slayer Guard<br/>
- Akaran Targe<br/>
- Akaran Rondache<br/>
- Protector Shield<br/>
- Gilded Shield<br/>
- Royal Shield<br/>
- Mummified Trophy<br/>
- Fetish Trophy<br/>
- Sexton Trophy<br/>
- Cantor Trophy<br/>
- Heirophant Trophy<br/>
- Blood Spirit<br/>
- Sun Spirit<br/>
- Earth Spirit<br/>
- Sky Spirit<br/>
- Dream Spirit<br/>
- Carnage Helm<br/>
- Fury Visor<br/>
- Destroyer Helm<br/>
- Conqueror Crown<br/>
- Guardian Crown<br/>
- Sacred Targe<br/>
- Sacred Rondache<br/>
- Ancient Shield<br/>
- Zakarum Shield<br/>
- Vortex Shield<br/>
- Minion Skull<br/>
- Hellspawn Skull<br/>
- Overseer Skull<br/>
- Succubus Skull<br/>
- Bloodlord Skull<br/>
- Elixir<br/>
- Healing Potion<br/>
- Mana Potion<br/>
- Full Healing Potion<br/>
- Full Mana Potion<br/>
- Stamina Potion<br/>
- Antidote Potion<br/>
- Rejuvenation Potion<br/>
- Full Rejuvenation Potion<br/>
- Thawing Potion<br/>
- Tome of Town Portal<br/>
- Tome of Identify<br/>
- Amulet<br/>
- Amulet of the Viper<br/>
- Ring<br/>
- Gold<br/>
- Scroll of Inifuss<br/>
- Key to the Cairn Stones<br/>
- Arrows<br/>
- Torch<br/>
- Bolts<br/>
- Scroll of Town Portal<br/>
- Scroll of Identify<br/>
- Heart<br/>
- Brain<br/>
- Jawbone<br/>
- Eye<br/>
- Horn<br/>
- Tail<br/>
- Flag<br/>
- Fang<br/>
- Quill<br/>
- Soul<br/>
- Scalp<br/>
- Spleen<br/>
- Key<br/>
- The Black Tower Key<br/>
- Potion of Life<br/>
- A Jade Figurine<br/>
- The Golden Bird<br/>
- Lam Esen's Tome<br/>
- Horadric Cube<br/>
- Horadric Scroll<br/>
- Mephisto's Soulstone<br/>
- Book of Skill<br/>
- Khalim's Eye<br/>
- Khalim's Heart<br/>
- Khalim's Brain<br/>
- Ear<br/>
- Chipped Amethyst<br/>
- Flawed Amethyst<br/>
- Amethyst<br/>
- Flawless Amethyst<br/>
- Perfect Amethyst<br/>
- Chipped Topaz<br/>
- Flawed Topaz<br/>
- Topaz<br/>
- Flawless Topaz<br/>
- Perfect Topaz<br/>
- Chipped Sapphire<br/>
- Flawed Sapphire<br/>
- Sapphire<br/>
- Flawless Sapphire<br/>
- Perfect Sapphire<br/>
- Chipped Emerald<br/>
- Flawed Emerald<br/>
- Emerald<br/>
- Flawless Emerald<br/>
- Perfect Emerald<br/>
- Chipped Ruby<br/>
- Flawed Ruby<br/>
- Ruby<br/>
- Flawless Ruby<br/>
- Perfect Ruby<br/>
- Chipped Diamond<br/>
- Flawed Diamond<br/>
- Diamond<br/>
- Flawless Diamond<br/>
- Perfect Diamond<br/>
- Minor Healing Potion<br/>
- Light Healing Potion<br/>
- Healing Potion<br/>
- Greater Healing Potion<br/>
- Super Healing Potion<br/>
- Minor Mana Potion<br/>
- Light Mana Potion<br/>
- Mana Potion<br/>
- Greater Mana Potion<br/>
- Super Mana Potion<br/>
- Chipped Skull<br/>
- Flawed Skull<br/>
- Skull<br/>
- Flawless Skull<br/>
- Perfect Skull<br/>
- Herb<br/>
- Small Charm<br/>
- Large Charm<br/>
- Grand Charm<br/>
- Small Red Potion<br/>
- Large Red Potion<br/>
- Small Blue Potion<br/>
- Large Blue Potion<br/>
- El Rune<br/>
- Eld Rune<br/>
- Tir Rune<br/>
- Nef Rune<br/>
- Eth Rune<br/>
- Ith Rune<br/>
- Tal Rune<br/>
- Ral Rune<br/>
- Ort Rune<br/>
- Thul Rune<br/>
- Amn Rune<br/>
- Sol Rune<br/>
- Shael Rune<br/>
- Dol Rune<br/>
- Hel Rune<br/>
- Io Rune<br/>
- Lum Rune<br/>
- Ko Rune<br/>
- Fal Rune<br/>
- Lem Rune<br/>
- Pul Rune<br/>
- Um Rune<br/>
- Mal Rune<br/>
- Ist Rune<br/>
- Gul Rune<br/>
- Vex Rune<br/>
- Ohm Rune<br/>
- Lo Rune<br/>
- Sur Rune<br/>
- Ber Rune<br/>
- Jah Rune<br/>
- Cham Rune<br/>
- Zod Rune<br/>
- Jewel<br/>
- Malah's Potion<br/>
- Scroll of Knowledge<br/>
- Scroll of Resistance<br/>
- Key of Terror<br/>
- Key of Hate<br/>
- Key of Destruction<br/>
- Diablo's Horn<br/>
- Baal's Eye<br/>
- Mephisto's Brain<br/>
- Token of Absolution<br/>
- Twisted Essence of Suffering<br/>
- Charged Essense of Hatred<br/>
- Burning Essence of Terror<br/>
- Festering Essence of Destruction<br/>
- Standard of Heroes<br/>
</details>