# Table of Contents
* [Overview](#overview)
* [Configuration Options](#config)

<a id="overview"></a>
# Overview
With the respawning module, you can control whether players can set their bed spawns or grant them the ability to return to their death location.

<a id="config"></a>
# Configuration Options
### Enable Respawning Module
Set to true to enable the respawning module and all of its features. This needs to be activated for the features in this module to work, regardless of their config settings.
### Disable Bed Spawn Points
Set to true to disable players setting their spawn points with their beds. In effect, all players will always respawn at the world spawn. Note that, technically, players can still set their spawn points with their beds. What happens is that, upon death, players have their spawn points deleted prior to respawning.
### Return Scroll
Set to true to enable a craftable return scroll. This scroll, if held down for 1 second, will return a player to their location of death. The scroll is used up in this action. Players can only use one scroll per life. Players can have multiple scrolls. The recipe for the scroll is paper, rotten flesh, and an ender pearl in any pattern.
### Give Scroll on Respawn
Set to true to automatically give players a return scroll upon respawn. "Return Scroll" must also be true for this configuration option to work.