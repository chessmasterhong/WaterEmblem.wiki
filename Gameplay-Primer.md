Welcome to the gameplay primer section! Whether you are a returning veteran or a newcomer, be sure to read this section.

#### Controls

* **Left-click**: Moves a player to a selected tile, confirms choices on menus and for initiating battle.
* **Right-click**: Clicking an **empty** tile will bring up the Suspend, End Turn menus. 
* **Shift while cursor is over a unit**: Will bring up the unit summary screen. Pressing up/down will also cycle through all the units on the map.
* **Enter**: Will bring up the battle summary screen, showing total gold, main character, and **battle objective**. 
* **Escape**: Will clear any and all menus, and undo actions taken (resetting selected movement tile, for example). 

#### Gameplay Changes

While WaterEmblem features similar animations and play style to the original Fire Emblem series, there are a few notable changes/features that have (**and have not**) been implemented. 

### Features not implemented

Over the course of development, there are a few features from the original Fire Emblem series that have **not** been implemented. These features are:

1. Ability to select which player to move at any given time. Currently, players will cycle as follows: **Jaffar** -> **Nino** -> **Karel** -> **Heath**. 

2. Not all highlighted tiles are actually reachable. This is due to some tiles not being passable (such as water, mountains, cliffs). **If you select a tile which cannot be moved to, press the ESCAPE key to reset and pick a new tile**. 

3. There is no ranged combat at the moment. All spells and weapons can only attack adjacent units. 

#### New Features

### Randomization of items, stats, and enemy classes

1. Enemy classes are **randomized**, with the exception of bosses. Each time you play through the game, you can expect to see a different set of enemy units.
2. Enemy stats are **randomized**, within a certain degree as to not overwhelm the player.
3. Player stats are **randomized**, also within a certain degree to give the player a chance at beating the game.
4. Enemy/Player items are **randomized**, within a certain degree. Bosses have unique weapons, as well.
5. Defeating enemies will cause a **random item** to be dropped each time. Save those special items :)

#### Unit Stats

Each unit is defined by various stats. 

1. **Hit Points (HP)**: The number of hit points a unit has. Once this reaches 0, that unit will die and disappear from the battlefield forever. 
2. **Defense (DEF)**: Decreases damage done to this unit. Damage taken is calculated as **ATTACKING UNIT's ATTACK POWER - DEFENDING UNIT's DEF**.
3. **Hit**: The chances of hitting during battle. This is calculate by the unit's skill stat plus their equipped weapon, minus the **AVOID** of the defending unit. 
4. **Speed (AGL)**: Determines **Attack Speed** and **Avoid**. 
5. **Critical (CRIT)**: Chance of performing a **critical hit**, dealing **three times the normal amount of damage**. 
6. **Attack (ATK)**: Total attack power. Calculated by **MAG/STR + Equipped Weapon**. 
7. **Luck (Dodge)**: Decreases chance of being hit by a critical hit. 


#### Gameplay Flow

Gameplay progresses exactly the same way it does in Fire Emblem. 

1. Opening chapter cutscene.
2. Begin the map, in which the player must complete an objective in order to progress to the next chapter.
3. Use your units to defeat the enemy army. You can only move each unit once per turn. **If the main character (Jaffar) dies, you will get a Game Over**. 
4. Player units that die will be gone forever, so move them wisely!
5. After **attacking**, a unit's turn will be used up. 

#### Gameplay Mechanics

During battle, there are a handful of things that the player can do to aid them in battle. These include:

1. Using the terrain to their advantage. Certain terrains provide bonuses to **DEF** and **AVOID**. 
2. Player units can trade between each other.
3. A player which can equip a staff can heal an adjacent unit. 
4. A player can equip weapons / use consumable items.
5. A player can move by clicking a tile on the map.
6. A player can move towards an enemy, and initiate combat. 
7. A player can enter a shop and purchase/sell items. 
8. **Jaffar, the main character** can move onto the boss tile and **Seize** it, based on the battle objective.  

### Terrain

Throughout the game, there are various terrain tiles which the player can step on. By staying on these tiles, the player can get various additions to their **DEF** and **AVOID**. The terrain modal shown below will display the bonuses awarded for the tile that the cursor is hovering over. Use these terrains to your advantage in battle! 

![Terrain](imgs/terrain.gif)

### Trading

In order to trade, move a friendly unit next to another friendly unit, then select **Trade**. Both units inventories will be displayed. In order to trade:

* Click one item on both units' inventory, and the items will be swapped. 
* You may trade repeatedly in a single turn, or with other units. Trading does **not** end your turn. 

![Trade](imgs/trade.gif)

### Healing

Currently, the only playable unit that can heal is **Nino**. You may equip a **Heal** staff, then move next to an adjacent player unit that has taken damage, and replenish some HP. 

**NOTE:** You may **not** fight with a staff equipped, it will leave you defenseless. Equip staffs wisely. 

![Healing](imgs/healing.gif)

### Using items

Items such as **Energy Drop**, **Angelic Robe**, **Vulnerary** and **Elixir** are consumable items which have the following effects:

1. **Energy Drop**: Permanently increases unit's strength by **2**.
2. **Angelic Robe**: Permanently increases unit's max health by **7**. 
3. **Vulnerary**: Recovers 10 HP.
4. **Elixir**: Recovers 20 HP.

![Item Use](imgs/item_use.gif)

Equipping items works the same way. 

### Movement

Left-click a highlighted tile to move onto. The following tiles are **not** suitable targets*

1. You cannot move onto a tile occupied by a unit (both enemy/player).
2. You cannot move onto certain tiles (water, cliffs, mountains).
3. You cannot move onto any tile on the edge of the map.

If at any time you select a tile you do not wish to move to, **press ESCAPE** to undo and re-select a tile.

![Movement](imgs/movement.gif)

### Combat

A player can enter combat by moving adjacent to an enemy unit and selecting **ATTACK** from the menu. Once this selection has occurred, the player unit initiating the attack must then **left-click** an enemy to enter combat against them (in the case that there are multiple targets surrounding the player unit).

![Attack](imgs/attack.gif)

Before entering combat, you can see the summary of the battle. This includes:

1. How much HP both units have.
2. Equipped weapons of both units.
3. How much damage each unit can do to each other.
4. Hit rate of both units.

During battle, if the **enemy** or **player** has a **significantly** higher **attack speed (AS)** than the other unit, then they will **attack twice** during combat. 

### Shopping

Stepping onto a shop tile (shown below) will allow the player to enter the shop, in which they can purchase or sell items. 

![Shopping](imgs/shopping.gif)

#### Tips

There are numerous ways to take turn the tides of battle in your favor. These include:

1. Being careful of rushing too far ahead. Some enemies move once you get into close proximity, while others will move on certain turns. Try to find a right balance of pushing forward, while being reserved.
2. Use terrain to your advantage and reap the bonuses.
3. Pay attention to the weapons wielded by your opponent. **Swords beat Axes**, **Axes beat Lances**, and **Lances beat Swords**. Units at an advantage will gain increased **ATTACK** and **HIT RATE**, and units at a disadvantage will lose **ATTACK** and **HIT RATE**. 