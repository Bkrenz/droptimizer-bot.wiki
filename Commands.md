# Commands
A list of Commands supported by the Mist Bot, grouped by category.

All commands are of the form `!mb <command> <parameter list>`.

---

## General

### `help`

Usage: `!mb help`

Displays a list of commands supported.

---

## Droptimizer

### `dropsearch <difficulty> <item/boss> <search string>`

Usage: `!mb dropsearch mythic item "Whispering Incarnate Icon"
Usage: `!mb dropsearch mythic boss Eranog

Filters Droptimizer Data to display only the searched for Item or Boss. Multiword parameters must be enclosed in parentheses.

Parameters:
* `difficulty` - The Raid Difficulty to Filter by (Normal, Heroic, Mythic)
* `item/boss` - Filter by Item or Boss
* `search string` - The Item or Boss name to filter for

---

## Recruitment

### `app <id>`

Usage: `!mb app 123`

Creates a channel for the Recruitment Application, based on the numerical application ID. 

Parameters:
* `id` - The Application ID

### `archive`

Usage: `!mb archive`

Archives an application, saving comments and discussion. 