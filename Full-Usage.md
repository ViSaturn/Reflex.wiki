## Table of Contents
This page contains the entire explanation for Using Reflex for
* Server - Client Communication
* Server - Server Communication
* Communication between two scripts of the same type (LocalScript or Script)
* How auto detection works

## Server - Client Communication
Setting up a function that wont return anything when called
```lua
Reflex.SharedEvents.MyNewFunction = function(Client, ...)
  -- Run your code here
end
```
Setting up a function that CAN return something when called
```lua
Reflex.SharedFunctions.MyNewFunction = function(Client, ...)
  -- Run your code
  return "something"
end
```
In the future auto-detection of whether your function should return values or not may be introduced but is not guaranteed.
Calling a function you made
```lua
Reflex.SharedEvents.MyNewFunction("yay!")
```
**OR**
```lua
Reflex.SharedFunctions.MyNewFunction("yay!")
```
depending on where you made your function
That's really it for Server - Client Communication, it's that easy

## Server - Server Communication
This is not much different from Server - Client Communication
Just isntead of using `Reflex.SharedEvents` or `Reflex.SharedFunctions`, you use `Reflex.Server`
**First Server-Side Script: (Listening)**
```lua
Reflex.Server.MyAwesomeFunction = function()
  -- Run your code here
end
```
**Second Server-Side Script: (Calling)**
```lua
Reflex.Server.MyAwesomeFunction("hi!")
```
## Communication between two scripts of the same type
**First Script or LocalScript: (Listening)**
```lua
Reflex.Self.MyAwesomeFunction = function()
  -- Run your code here
end
```
**Second Script or LocalScript: (Calling)**
```lua
Reflex.Self.MyAwesomeFunction("hi!")
```
Reflex.Self.M
## Notes
* During Server - Client Communication, Reflex will automatically detect whether you're trying to fire to a Client or to all Clients depending on if the 1st value is a `Player` object when calling functions, this may be an issue if you're trying to fire to all clients but with a `Player` object as the 1st item, if it is an issue to you, then you're free to start a GitHub Issue about it.