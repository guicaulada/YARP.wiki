<a name="colshape"></a>

## colshape : <code>colshape</code>
Colshape events

**Kind**: global namespace  

* [colshape](#colshape) : <code>colshape</code>
    * ["playerEnterColshape" (player, shape)](#colshape.event_playerEnterColshape)
    * ["playerExitColshape" (player, shape)](#colshape.event_playerExitColshape)

<a name="colshape.event_playerEnterColshape"></a>

### "playerEnterColshape" (player, shape)
Player enter coolshape.

**Kind**: event emitted by [<code>colshape</code>](#colshape)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| shape | <code>object</code> | The colshape that was entered. |

<a name="colshape.event_playerExitColshape"></a>

### "playerExitColshape" (player, shape)
Player exit coolshape.

**Kind**: event emitted by [<code>colshape</code>](#colshape)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| shape | <code>object</code> | The colshape that was left. |