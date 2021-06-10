### `ExM.IsPlayerLoaded()`
Returns whether the player is loaded yet

### `ExM.GetPlayerData()`
Returns the client side framework data

### `ExM.ShowNotification()`
Shows a message on the feed (not used in 3.0)

### `ExM.ShowAdvancedNotification()`
Shows a message on the feed with image (not used in 3.0)

### `ExM.ShowHelpNotification(msg, thisFrame, beep, duration)`
Shows help text in the top left corner of the screen
```
msg = string
thisFrame = run this frame only
beep = frontend sound beep
duration = if NOT thisFrame then this is the duration of the help text
```

### ```ExM.TriggerServerCallback(function(callback1, callback2, ...)  end, datatosend)```
Triggers a callback from the server to the client, useful for grabbing serversided only information

### `ExM.Game.CreatePed(pedModel, pedCoords, isNetworked, pedType, key)`
Creates a networked ped, isNetworked is ignored. Created via serverside
```
pedModel = string model name
pedCoords = vector4 coords, if not vector4 then ped is set to 0.0 heading
isNetworked = ignored for 3.0, still required
pedType = usually 4
key = string (ParadoxPed4518)
```

### `ExM.Game.CreateLocalPed(pedModel, pedCoords, isNetworked, pedType)`
Creates a non-networked ped, isNetworked is ignored
```
pedModel = string model name
pedCoords = vector4 coords, if not vector4 then ped is set to 0.0 heading
isNetworked = ignored for 3.0, still required
pedType = usually 4
```

### `ExM.Game.PlayAnim(animDict, animName, upperbodyOnly, duration)`
Automatically loads and plays animation

### `ExM.Game.GetPedMugshot(ped, transparent)`
Creates and returns a ped mugshot txd. Must be in scope to be returned.
```
ped = ped id 
transparent = bool if returns transparent image with headshot
```

### `ExM.Game.Teleport(entity, coords, cb)`
Teleports any entity to specified location, upon completion calls back
```
enity = entity id
coords = vector4 coords, if not vector4 then entity is set to 0.0 heading
```

### `ExM.Game.SpawnObject(model, coords, networked, key, cb)`
Creates a networked object, networked is ignored. Created via serverside
```
model = string model name
coords = vector4 coords, if not vector4 then obj is set to 0.0 heading
networked = ignored for 3.0, still required
key = string (ParadoxObj4518)
cb = object id callback
```

### `ExM.Game.SpawnLocalObject(model, coords, cb)`
Creates a non-networked object.
```
model = string model name
coords = vector4 coords, if not vector4 then obj is set to 0.0 heading
cb = object id callback
```

### `ExM.Game.DeleteVehicle(vehicle)`
Deletes specified vehicle via serverside

### `ExM.Game.DeleteObject(object)`
Deletes specified object via serverside

### `ExM.Game.SpawnVehicle(model, coords, heading, key, cb, networked)`
Creates a networked vehicle from serverside
```
model = string model name
coords = vector3 coords
heading = int heading once spawned
key = string (ParadoxObj4518)
cb = vehicle id callback
networked = ignored for 3.0, still required
```

### `ExM.Game.SpawnLocalVehicle(model, coords, heading, cb)`
Creates a non-networked vehicle
```
model = string model name
coords = vector3 coords
heading = int heading once spawned
cb = vehicle id callback
```

### `ExM.Game.IsVehicleEmpty(vehicle)`
Returns whether or not the vehicle has any peds in it

### `ExM.Game.GetClosestObject(filter, coords)`
Gets the closest object to the coords
```
filter = table or id of objects to ignore
coords = vector3 cords
```

### `ExM.Game.GetPlayers()`
Returns a list of all players **in scope**

### `ExM.Game.GetClosestPlayer(coords)`
Returns the closest player **in scope** and distance

### `ExM.Game.GetClosestVehicle(coords)`
Returns the closest vehicle to the coords

### `ExM.Game.GetVehicleInDirection()`
Ray casted get vehicle in direction ped is facing (cam raycast). Returns vehicle.

### `ExM.Game.IsSpawnPointClear(coords, radius)`
Checks if any vehicles are in the specified radius and coords. **In scope only!**

### `ExM.Game.GetClosestPed(coords, ignorelist)`
Gets the closest ped to the coords
```
coords = vector3 cords
ignorelist = table or id of ped to ignore
```

### `ExM.Game.GetClosestWalkingPed(coords, ignoreList)`
Gets closest ped and makes sure they are not in a car or dead
```
coords = vector3 cords
ignorelist = table or id of ped to ignore
```

### `ExM.Game.GetVehicleProperties(vehicle)`
Returns a table of all the vehicle's mods, ready for saving to the database

### `ExM.Game.SetVehicleProperties(vehicle, properties)`
Requires a list of properties to be generated from `ExM.Game.GetVehicleProperties`.

### `ExM.tableprint(table)`
Prints a specified table to console, for debugging

### `RegisterKey('keyboard', 'KEY', 'TEXT TO DISPLAY', function() 'do stuff' end)`
Registers a key in a function to be used
