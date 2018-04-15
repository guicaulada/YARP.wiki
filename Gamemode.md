<a name="gamemode"></a>

## gamemode : <code>object</code>
Gamemode events

**Kind**: global namespace  

* [gamemode](#gamemode) : <code>object</code>
    * [.tick()](#gamemode.tick)
    * ["runServerCode" (player, code)](#gamemode.event_runServerCode)
    * ["playerBoundKeyPressed" (player, id)](#gamemode.event_playerBoundKeyPressed)

<a name="gamemode.tick"></a>

### gamemode.tick()
Scans players and objects to act on proximity.

**Kind**: static method of [<code>gamemode</code>](#gamemode)  
<a name="gamemode.event_runServerCode"></a>

### "runServerCode" (player, code)
Evaluates code on server-side.

**Kind**: event emitted by [<code>gamemode</code>](#gamemode)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| code | <code>string</code> | Code. |

<a name="gamemode.event_playerBoundKeyPressed"></a>

### "playerBoundKeyPressed" (player, id)
Evaluates code on server-side.

**Kind**: event emitted by [<code>gamemode</code>](#gamemode)  
**Emits**: <code>event:displayHelpText</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| id | <code>string</code> | Hotkey id. |