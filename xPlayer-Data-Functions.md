# All of these functions are triggered on xPlayer data

### `xPlayer.setCoords(coords)`
Teleports and saves player's location

### `xPlayer.updateCoords(coords)`
Updates cached player location

### `xPlayer.kick(reason)`
Drops specified player from server

### `xPlayer.getIdentifier()`
Returns player's main identifier (character id)

### `xPlayer.getAccounts(minimal)`
Returns all player's accounts. If minimal returns table of `[name] = money`.

### `xPlayer.getAccount(account)`
Returns the full account data for account name

### `xPlayer.getInventory()`
Returns full table of player's inventory

### `xPlayer.getJob()`
Returns player's current job (job table)

### `xPlayer.getLevel(jobname)`
Returns specified job's XP level

### `xPlayer.addLevel(jobname, amount)`
Adds specified XP to a job for a player

### `xPlayer.removeLevel(jobname, amount)`
Removes specified XP from a job for a player

### `xPlayer.getLoadout()`
No longer used in 3.0

### `xPlayer.getName()`
Returns steam name of player

### `xPlayer.setName(name)`
Sets a cached steam name for player

### `xPlayer.getCharacterName()`
Returns string of specified player's character name (first last)

### `xPlayer.addAccountMoney(accountName, money)`
Adds specified amount to player's account

### `xPlayer.removeAccountMoney(accountName, money)`
Removes specified amount from player's account

### `xPlayer.getInventoryItemId(id)`
Returns inventory item data for specified id, if not then returns nil.

**Required for degrading/information items!**

### `xPlayer.getInventoryItem(name, quality, information)`
Returns inventory item data for specified name. Quality and information is optional.

### `xPlayer.addInventoryItem(name, count, quality, information)`
Adds specified item to player's inventory. Quality and informatio is optional.

### `xPlayer.removeInventoryItemId(id, count)`
Removes specified item from a player's inventory by ID.

**Required for degrading/information items!**

### `xPlayer.removeInventoryItem(name, count)`
Removes specified item from a player's inventory by name.

### `xPlayer.setItemQuality(id, quality)`
Sets a specified item's quality value.

### `xPlayer.removeItemQuality(id, amount)`
Removes specified amount from an item's quality. Removes if at or below 0.

### `xPlayer.addItemQuality(id, amount)`
Adds specified amount to an item's quality, can not go above 100.

### `xPlayer.setItemInformation(id, information)`
Sets an item's metadata information

### `xPlayer.getWeight()`
Returns a player's weight.

### `xPlayer.getMaxWeight()`
Returns the max weight a player can hold.

### `xPlayer.canCarryItem(name, count)`
Checks via limit and weight if a player can hold the item, returns true or false.

**Limit trumps weight in this function**

### `xPlayer.canCarryItemWeight(name, count)`
Checks via weight if a player can hold the item, returns true or false.

### `xPlayer.setMaxWeight(weight)`
Sets a player's max weight

### `xPlayer.setJob(job)`
Sets a player's job

### `xPlayer.addWeapon(weaponName, ammo, quality, information)`
Adds the weapon item to a player's inventory, quality and information are optional.

### `xPlayer.addWeaponComponent(id, weaponComponent)`
Adds the specified compenent to the metadata of the weapon item.

### `xPlayer.hasWeaponComponent(id, weaponComponent)`
Returns whether or not the weapon item has the weapon component.

### `xPlayer.removeWeaponComponent()`
Not available yet :)

### `xPlayer.removeWeapon(id)`
Just triggers `removeInventoryItem(id, 1)`

### `xPlayer.showHelpNotification(msg, thisFrame, beep, duration)`
Shows help text in the top left corner of the screen of the player
```
msg = string
thisFrame = run this frame only
beep = frontend sound beep
duration = if NOT thisFrame then this is the duration of the help text
```