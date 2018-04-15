<a name="checkpoint"></a>

## checkpoint : <code>object</code>
Checkpoint events

**Kind**: global namespace  

* [checkpoint](#checkpoint) : <code>object</code>
    * ["playerEnterCheckpoint" (player, checkpoint)](#checkpoint.event_playerEnterCheckpoint)
    * ["playerExitCheckpoint" (player, checkpoint)](#checkpoint.event_playerExitCheckpoint)

<a name="checkpoint.event_playerEnterCheckpoint"></a>

### "playerEnterCheckpoint" (player, checkpoint)
Player exit checkpoint.

**Kind**: event emitted by [<code>checkpoint</code>](#checkpoint)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| checkpoint | <code>object</code> | The checkpoint that was left. |

<a name="checkpoint.event_playerExitCheckpoint"></a>

### "playerExitCheckpoint" (player, checkpoint)
Player exit checkpoint.

**Kind**: event emitted by [<code>checkpoint</code>](#checkpoint)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| checkpoint | <code>object</code> | The checkpoint that was left. |