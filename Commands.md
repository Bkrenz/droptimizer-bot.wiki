# Commands
A list of Commands supported by the Mist Bot, grouped by category.

All commands are of the form `/droptimizer <subgroup> <command> <parameter list>`.

---

## Admin Subgroup

### Command: Register

Usage: `/droptimizer admin register`

Registers a channel to listen for Droptimizer Reports to be submitted in this Discord.

### Command: Reports

Usage: `/droptimizer admin reports <Optional: days>`

Creates a list of the latest reports for each Player. 

`<days>` - Optional parameter. Default to 14 Days. Specifies how many days back the report list should look.


---

## Search Subgroup

### Command: Player Search

Usage: `/droptimizer search player <player name> <difficulty>`

Retrieves a list of item upgrades for the specified player on the specified difficulty. 

### Command: Item Search

Usage: `/droptimizer search item <item name> <difficulty>`

Retrieves a list of players that would utilize this item as an upgrade, and lists the value of the upgrade for each.

### Command: Items Search

Usage: `/droptimizer search items <name>`

Retrieves a list of items that match the input name. Useful for finding specific item names when dealing with name collisions.