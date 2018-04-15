<a name="stream"></a>

## stream : <code>object</code>
Stream events

**Kind**: global namespace  

* [stream](#stream) : <code>object</code>
    * ["playerStreamIn" (player, forPlayer)](#stream.event_playerStreamIn)
    * ["playerStreamOut" (player, forPlayer)](#stream.event_playerStreamOut)

<a name="stream.event_playerStreamIn"></a>

### "playerStreamIn" (player, forPlayer)
Player stream in.

**Kind**: event emitted by [<code>stream</code>](#stream)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| forPlayer | <code>object</code> | For which player he was just streamed in. |

<a name="stream.event_playerStreamOut"></a>

### "playerStreamOut" (player, forPlayer)
Player stream out.

**Kind**: event emitted by [<code>stream</code>](#stream)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| forPlayer | <code>object</code> | For which player he was just streamed out. |