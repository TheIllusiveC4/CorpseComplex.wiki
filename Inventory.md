# Table of Contents
* [Overview](#overview)
* [Configuration Options](#config)
   * [Selective Keep Inventory](#keepinv)
   * [Durability and Energy Loss](#loss)
   * [Random Drop and Destroy Chances](#random)
   * [Essential and Cursed Items](#list)
   * [Soulbound](#soulbound)
        * WIP

# Overview <a id="overview"></a>
With the inventory module, you can control almost all aspects of what happens to the items in your inventory upon death. The vanilla Minecraft behavior has all items simply drop upon death. With Corpse Complex, you can implement features such as keeping only armor upon death and dropping everything else, or keeping everything but introducing a 50% durability loss to all items, and much much more. 

The inventory module has an optional sub-module called Soulbound, giving you access to an enchantment of the same name that lets you save certain items regardless of the mod's other settings. This enchantment can be completely customized to determine how powerful it is and its ease of access to players.

# Configuration Options <a id="config"></a>
## Selective Keep Inventory <a id="keepinv"></a>
### Keep Armor
Set to true to keep armor on death. Armor means helmet, chestplate, leggings, and boots.
### Keep Hotbar
Set to true to keep hotbar items on death. These are all of the items placed in a player's hotbar upon death. Note that this does **NOT** include the mainhand item. The mainhand item obeys its own configuration value.
### Keep Mainhand
Set to true to keep the mainhand item on death. This is the item the player has selected in his hotbar upon death.
### Keep Offhand
Set to true to keep the offhand item on death. This is the item in the player's offhand slot upon death.
### Keep Main Inventory
Set to true to keep the main inventory on death. These are all of the items that are part of the vanilla 27 slots that make up the primary inventory, which do not include the hotbar, armor, or offhand items.

## Durability and Energy Loss <a id="loss"></a>
### Durability Loss on Kept Items
The durability loss, expressed as a percent value between 0.0 and 1.0, that will apply to any kept items upon death.
### Durability Loss on Drops
The same as above, except for dropped items.
### Energy Drain on Kept Items
The energy drained, expressed as a percent value between 0.0 and 1.0, from any kept items upon death.
### Energy Drain on Drops
The same as above, except for dropped items.

## Random Drop and Destroy Chances <a id="random"></a>
### Random Drop Chance
The random chance, expressed as a percent value between 0.0 and 1.0, that any kept items are instead dropped as usual.
### Random Destroy Chance
The random chance, expressed as a percent value between 0.0 and 1.0, that any dropped items will instead be destroyed. This effect applies after determining the above random drop chance.

## Essential and Cursed Items <a id="list"></a>
### Essential Items
A list of items, with each item expressed as their registry name (i.e. "minecraft:stone"), that will always be kept regardless of the other settings.
### Cursed Items
The same as above, except these items will always be dropped instead. Note that if an item happens to be marked as both cursed and essential, essential will take precedence and the item will be kept.
### Destroy Cursed
Set to true to destroy cursed items upon death rather than simply dropping them.

## Soulbound <a id="soulbound"></a>
WIP