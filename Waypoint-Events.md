<a name="waypoint"></a>

## waypoint : <code>object</code>
Waypoint events

**Kind**: global namespace  

* [waypoint](#waypoint) : <code>object</code>
    * ["playerCreateWaypoint" (player, position)](#waypoint.event_playerCreateWaypoint)
    * ["playerReachWaypoint" (player)](#waypoint.event_playerReachWaypoint)

<a name="waypoint.event_playerCreateWaypoint"></a>

### "playerCreateWaypoint" (player, position)
Waypoint created.

**Kind**: event emitted by [<code>waypoint</code>](#waypoint)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| position | <code>Vector3</code> | Waypoiny position. |

<a name="waypoint.event_playerReachWaypoint"></a>

### "playerReachWaypoint" (player)
Waypoint reached.

**Kind**: event emitted by [<code>waypoint</code>](#waypoint)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |