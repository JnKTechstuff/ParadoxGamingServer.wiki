### `ExM.IsPlayerLoaded()`
Returns whether the player is loaded yet

### `ExM.GetPlayerData()`
Returns the client side framework data

### `ExM.ShowNotification(msg, flash, saveToBrief, hudColorIndex)`
Shows a message on the feed (not used in 3.0)

### `ExM.ShowAdvancedNotification(sender, subject, msg, textureDict, iconType, flash, saveToBrief, hudColorIndex)`
Shows a message on the feed with image (not used in 3.0)

### `ExM.ShowHelpNotification(msg, thisFrame, beep, duration)
Shows help text in the top left corner of the screen
```
msg = string
thisFrame = run this frame only
beep = frontend sound beep
duration = if NOT thisFrame then this is the duration of the help text
```

### `ExM.TriggerServerCallback(function(callback1, callback2, ...)

end, optionaldatasent)`

Triggers a callback from the server to the client, useful for grabbing serversided only information