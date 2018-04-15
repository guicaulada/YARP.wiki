<a name="player"></a>

## player : <code>object</code>
Player events

**Kind**: global namespace  

* [player](#player) : <code>object</code>
    * ["playerChat" (player, message)](#player.event_playerChat)
    * ["playerCommand" (player, command)](#player.event_playerCommand)
    * ["playerDeath" (player)](#player.event_playerDeath)
    * ["playerJoin" (player)](#player.event_playerJoin)
    * ["playerQuit" (player, exitType, reason)](#player.event_playerQuit)
    * ["playerReady" (player)](#player.event_playerReady)
    * ["playerSpawn" (player)](#player.event_playerSpawn)
    * ["playerWeaponChange" (player, oldWeapon, newWeapon)](#player.event_playerWeaponChange)
    * ["playerWeaponShot" (player, targetPositionJson, targetEntityJson, weaponHash)](#player.event_playerWeaponShot)

<a name="player.event_playerChat"></a>

### "playerChat" (player, message)
Chat event.

**Kind**: event emitted by [<code>player</code>](#player)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| message | <code>string</code> | Message sent. |

<a name="player.event_playerCommand"></a>

### "playerCommand" (player, command)
Command event.

**Kind**: event emitted by [<code>player</code>](#player)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| command | <code>string</code> | Message sent. |

<a name="player.event_playerDeath"></a>

### "playerDeath" (player)
Death event.

**Kind**: event emitted by [<code>player</code>](#player)  
**Emits**: <code>event:unequipAllWeapons</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |

<a name="player.event_playerJoin"></a>

### "playerJoin" (player)
Join event.

**Kind**: event emitted by [<code>player</code>](#player)  
**Emits**: <code>event:createBrowser</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |

<a name="player.event_playerQuit"></a>

### "playerQuit" (player, exitType, reason)
Quit event.

**Kind**: event emitted by [<code>player</code>](#player)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| exitType | <code>string</code> | Exit type. |
| reason | <code>string</code> | Exit reason. |

<a name="player.event_playerReady"></a>

### "playerReady" (player)
Player ready.

**Kind**: event emitted by [<code>player</code>](#player)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |

<a name="player.event_playerSpawn"></a>

### "playerSpawn" (player)
Player spawned.

**Kind**: event emitted by [<code>player</code>](#player)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |

<a name="player.event_playerWeaponChange"></a>

### "playerWeaponChange" (player, oldWeapon, newWeapon)
Weapon change event.

**Kind**: event emitted by [<code>player</code>](#player)  
**Emits**: <code>event:unequipWeapon</code>, <code>event:equipWeapon</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| oldWeapon | <code>number</code> | Old weapon hash. |
| newWeapon | <code>number</code> | New weapon hash. |

<a name="player.event_playerWeaponShot"></a>

### "playerWeaponShot" (player, targetPositionJson, targetEntityJson, weaponHash)
Weapon shot event.

**Kind**: event emitted by [<code>player</code>](#player)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| targetPositionJson | <code>string</code> | Target position JSON. |
| targetEntityJson | <code>string</code> | Target entity JSON. |
| weaponHash | <code>number</code> | Weapon hash. |