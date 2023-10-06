Since a behaviour tree system can largely be said to be only as useful as the extent of its available leaf nodes, this page attempts to categorise and detail all the various actions that enlightened mobs can undertake.
# Index
* [Actions pertaining to the local whiteboard](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Leaf-Nodes/_edit#whiteboard-actions)
* [Actions that deal with manipulating inventories](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Leaf-Nodes/_edit#inventory-actions)
* [Actions that retrieve values](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Leaf-Nodes/_edit#getter-actions)
* [Actions that involve interacting with blocks or entities](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Leaf-Nodes/_edit#interaction-actions)
* [Actions involved with combat](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Leaf-Nodes/_edit#combat-actions)
* [Miscellaneous actions](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Leaf-Nodes/_edit#miscellaneous-actions)

***

# Whiteboard Actions
Whiteboard actions predominantly deal with manipulating the contents of the local whiteboard.
* ## Copy Value
> **Inputs**: One non-system local whiteboard reference and one whiteboard reference

Copies the current value of the latter reference over the first. Fails if the references are of different types.
* ## Cycle Value
> **Inputs**: A local whiteboard reference

Cycles the value of the given reference, placing the first entry in the list at the bottom and shuffling all others accordingly. Returns failure if the given value is not a list.
* ## Sort Nearest
> **Inputs**: A local value that can be treated as a block position and a position (or the mob if not provided)

Sorts a list of positions based on their distance to the given position. Returns failure if the given value is not a list.

***

# Inventory Actions
These actions deal with manipulating inventories, both in the context of the mob's equipment and held items and inside of inventories like furnaces and chests.
* ## Drop Held Item
> **Inputs**: An optional amount of items to drop

Causes the mob to drop the item held in its mainhand (either the entire stack or up to N units of it, depending on the input number).
* ## Equip Item
> **Inputs**: An optional item filter

Makes the mob attempt to equip the armour item in its mainhand, returning failure if it can't for whatever reason or the item doesn't match the filter.
* ## Extract Item
> **Inputs**: The block position of the inventory to extract from, the side of the inventory to extract from (default: down), and an optional item filter

Makes the mob extract one (1) item matching the filter from whatever slot(s) are available from the given side of the given inventory. Returns failure if the inventory is too far away, if there's nothing to extract or that matches the filter, or if the mob's mainhand cannot hold the item that would be extracted.
* ## Insert Item
> **Inputs**: The block position of the inventory to insert into, the side of the inventory to insert into (default: up), an optional amount of items to insert, and an optional item filter

Makes the mob attempt to insert the contents of its mainhand into the given face of the given inventory, provided it matches the filter. Returns failure if the inventory is too far away, if it has nothing to insert or not enough to meet the amount set, or if the item just won't fit in the inventory.
* ## Pick Up
> **Inputs**: A target item entity

The mob attempts to pick up the specified item, either entirely or as much as it can based on what it is currently holding in its main hand. Returns failure if the entity isn't an item, if the entity is too far away, or if the mob can't pick up the item at all because of its current held item.
* ## Swap Held Items
Simply put, this causes the mob to swap the item in its mainhand with the item in its offhand.
* ## Unequip Item
> **Inputs**: The optional index of the armour slot to unequip

Causes the equipped armour item in the given slot, or the first occupied item (helmet -> boots) if no slot is provided, to be dropped as an item entity. Returns failure if the item cannot be unequipped or the slot is empty.
* 0 = Boots
* 1 = Pants
* 2 = Chestplate
* 3 = Helmet

Values above 3 or below 0 are clamped to be 3 or 0 respectively.

***

# Getter Actions
"Getter" actions are so called because they "get" a value from somewhere else, such as by scanning the vicinity of the mob or retrieving a specific detail about someone else. Each of these variants requires an appropriate non-system local whiteboard entry to store their result in.
* ## Get Assailant
> **Inputs**: An entity (or the mob)

Retrieves the most recent entity that attacked the given entity.
* ## Nearest Item
> **Inputs**: A position around which to search (or the mob's position), a range to search (or 4 blocks), and an optional item filter

Identifies the closest matching item entity (or just the closest if no filter is provided) within range (max 16 blocks) around the given position.
* ## Nearest Monster
> **Inputs**: A position around which to search (or the mob's position), a range to search (or 4 blocks)

Identifies the closest mob within range (max 16 blocks) around the given position.

***

# Interaction Actions
These actions typically concentrate on interacting with blocks and other mobs, most commonly as though they were a player right-clicking on them.
* ## Activate Block
> **Inputs**: The block position to activate

Activates the given block as though it were right-clicked by a player, provided it is within range. Returns failure if it is too far away or the right-click didn't do anything.
* ## Use Item On
> **Inputs**: A block position or entity

Interacts with the given position or entity using the mainhand item, such as to bonemeal crops, place blocks, or shear sheep. Affects the held item accordingly and returns failure if the interaction failed or the specified entity was invalid.

***

# Combat Actions
These variants all relate to committing adorable violence. Enlightenment is rarely safeguarded solely through pacifism after all.
* ## Melee Attack
> **Inputs**: An entity

Makes the mob attack the given entity with whatever is held in its main hand. Returns failure if the entity is too far away or the attack was otherwise unsuccessful, as well as if the target entity is the mob itself.
* ## Set Target
> **Inputs**: An entity

Sets or clears the mob's attack target. This has no effect by itself but serves as a means of altering the corresponding system variable. Returns failure if the given entity is a non-viable target (such as an item entity).

***

# Miscellaneous Actions
* ## Go To
> **Inputs**: A block position

Causes the mob to move towards the given position, if possible. Only returns failure if no path to the position exists.
* ## Set Home
> **Inputs**: A block position

Sets or clears the mob's home position. This has no effect by itself but serves as a means of altering the corresponding system variable.
* ## Sleep
Puts the mob to sleep. Whilst in this state undisturbed, they regain health at a rate of half a heart per second. This variant fails if the mob takes damage or is no longer on solid ground, but otherwise will continue endlessly. It's therefore best to tie it together with a condition inside of a Reactive control node.
* ## Wait
> **Inputs**: A duration integer (1 by default)

Makes the mob take no action for a number of seconds. This can be useful when an external process needs time to complete before the mob does something else, like waiting for a furnace to smelt.