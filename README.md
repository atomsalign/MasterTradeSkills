# MasterTradeSkills

MasterTradeSkills shows in the tooltip of a trade skill ingredient which recipes use it. Built for the 1.12.1 client.

![Tooltip example 1](screenshot1.png)
![Tooltip example 2](screenshot2.png)
![Tooltip example 3](screenshot3.png)

## Changes in this fork

- Fixes the error `AceConfigDialog-3.0.lua:1968: attempt to index field 'frame'` with newer aux versions.
- Builds the list of alts once per tooltip instead of once per recipe. Common reagents cause less hover lag.

## What it does

Hover an ingredient in your bags, your bank or at a vendor. For each recipe, you see:

- The skill level you need, your current level and the skill color.
- Where to get the recipe, such as a vendor or a quest.
- Which of your alts on the same realm know it.
- A + or - in front when the recipe is an ingredient of another recipe.

The addon also knows custom recipes from some 1.12.1 servers.

## Commands

| Command | What it does |
|---|---|
| `/mts options` | Open the options |

## Good to know

- Open each trade skill window once per character. The addon scans your recipes and remembers them.
- Do you play on a client in another language than English? [SuperWoW](https://github.com/balakethelock/SuperWoW) helps with trade skill translations.

## Credits

- Original addon by DaDaemon
- [Resurrection and reupload](https://www.curseforge.com/wow/addons/project-2618): [Triadian](https://github.com/Triadian)
- [Ace3v](https://github.com/laytya/Ace3v/) and [LibCrafts](https://github.com/refaim/LibCrafts-1.0) rewrite: [Refaim](https://github.com/refaim)
- Jewelcrafting: [KasVital](https://github.com/KasVital)
- German: Farook. French: Tigaa. Russian: [KasVital](https://github.com/KasVital) and [Refaim](https://github.com/refaim)
- Development uses [Vanilla-WoW-Lua-Definitions](https://github.com/refaim/Vanilla-WoW-Lua-Definitions) and [Ace3v-Lua-Definitions](https://github.com/refaim/Ace3v-Lua-Definitions)
