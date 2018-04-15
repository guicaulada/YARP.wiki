<a name="item"></a>

## item : <code>object</code>
Item events

**Kind**: global namespace  

* [item](#item) : <code>object</code>
    * ["restoreHunger" (player, value)](#item.event_restoreHunger)
    * ["restoreThirst" (player, value)](#item.event_restoreThirst)

<a name="item.event_restoreHunger"></a>

### "restoreHunger" (player, value)
Restore hunger event.

**Kind**: event emitted by [<code>item</code>](#item)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| value | <code>number</code> | Amount to restore. |

<a name="item.event_restoreThirst"></a>

### "restoreThirst" (player, value)
Restore thirst event.

**Kind**: event emitted by [<code>item</code>](#item)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| value | <code>number</code> | Amount to restore. |