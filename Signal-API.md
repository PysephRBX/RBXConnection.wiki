A [Signal](https://github.com/PysephRBX/RBXConnection) is a custom implementation of Roblox's [RBXScriptSignals](https://developer.roblox.com/en-us/api-reference/datatype/RBXScriptSignal).
[Signal](https://github.com/PysephRBX/RBXConnection) is more efficient and optimized in comparison to Roblox's [RBXScriptSignals](https://developer.roblox.com/en-us/api-reference/datatype/RBXScriptSignal), but I implemented [Signal](https://github.com/PysephRBX/RBXConnection) mainly because I prefer ``Connection.Invoked`` over ``Connection.Event``, or ``Connection:Invoke`` over ``Connection:Fire``. [Signal](https://github.com/PysephRBX/RBXConnection) is cleaned up efficiently using [Maids](https://github.com/Quenty/NevermoreEngine/blob/version2/Modules/Shared/Events/Maid.lua).

# Functions

### _[Variant]()_ Invoked:Connect(_[Function](https://developer.roblox.com/en-us/articles/Function)_ Callback)
Establishes a callback function to be called whenever the event is invoked. The Callback's parameters is whatever was invoked to the connection. Returns a [Connection](https://github.com/PysephRBX/RBXConnection/wiki/Connection-API).

### _[Variant]()_ Invoked:Wait()
Yields the current thread until this connection is invoked. Returns what was invoked to the connection.