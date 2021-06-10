### `ESX.Trace(msg)`
Prints a message to console

### `ExM.RegisterServerCallback('script:name', function(source, cb, datasent) 'do stuff' end)`
Registers a server callback. Callback via cb(data).

### `ESX.GetPlayers()`
Returns a list of all cached xPlayer data

### `ESX.GetPlayerFromId(id)`
Returns xPlayer data from a server id

### `ESX.GetPlayerFromIdentifier(identifier)`
Returns xPlayer data from specified character id

### `ExM.RegisterUsableItem('name', function(source, id) 'do stuff' end)`
Runs this function when an item is used. Item id is passed for degrading items.

### `ESX.GetItemLabel(item)`
Returns the label for the specified item

### `ESX.DoesJobExist(job)`
Checks if a job exists

### `ExM.GetJobs()`
Returns list of all registered jobs

### `ExM.tableprint(table)`
Prints specified table to console
