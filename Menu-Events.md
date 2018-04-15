<a name="menu"></a>

## menu : <code>object</code>
Menu events

**Kind**: global namespace  

* [menu](#menu) : <code>object</code>
    * ["callInventoryOption" (player, item_id, option)](#menu.event_callInventoryOption)
    * ["loadBankBalance" (player, item_id, option)](#menu.event_loadBankBalance)
    * ["unbindToggleChat" (player)](#menu.event_unbindToggleChat)
    * ["purchaseSaleItem" (player, locationid, itemid, amount)](#menu.event_purchaseSaleItem)
    * ["purchaseAmmuWeapon" (player, id, amount)](#menu.event_purchaseAmmuWeapon)
    * ["executeBankOperation" (player, operation, amount, [target])](#menu.event_executeBankOperation)
    * ["verifyLogin" (player, password)](#menu.event_verifyLogin)

<a name="menu.event_callInventoryOption"></a>

### "callInventoryOption" (player, item_id, option)
Call inventory option.

**Kind**: event emitted by [<code>menu</code>](#menu)  
**Emits**: <code>event:browserExecute</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| item_id | <code>string</code> | Item id. |
| option | <code>string</code> | Option id. |

<a name="menu.event_loadBankBalance"></a>

### "loadBankBalance" (player, item_id, option)
Loads bank balance.

**Kind**: event emitted by [<code>menu</code>](#menu)  
**Emits**: <code>event:browserExecute</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| item_id | <code>string</code> | Item id. |
| option | <code>string</code> | Option id. |

<a name="menu.event_unbindToggleChat"></a>

### "unbindToggleChat" (player)
Unbind toggle chat hotkey.

**Kind**: event emitted by [<code>menu</code>](#menu)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |

<a name="menu.event_purchaseSaleItem"></a>

### "purchaseSaleItem" (player, locationid, itemid, amount)
Purchase item for sale.

**Kind**: event emitted by [<code>menu</code>](#menu)  
**Emits**: <code>event:browserExecute</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| locationid | <code>string</code> | Location id. |
| itemid | <code>string</code> | Item id. |
| amount | <code>string</code> | Amount to purchase. |

<a name="menu.event_purchaseAmmuWeapon"></a>

### "purchaseAmmuWeapon" (player, id, amount)
Purchase weapon for sale.

**Kind**: event emitted by [<code>menu</code>](#menu)  
**Emits**: <code>event:browserExecute</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| id | <code>string</code> | Weapon id. |
| amount | <code>string</code> | Amount to purchase. |

<a name="menu.event_executeBankOperation"></a>

### "executeBankOperation" (player, operation, amount, [target])
Execute bank operation.

**Kind**: event emitted by [<code>menu</code>](#menu)  
**Emits**: <code>event:browserExecute</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| operation | <code>number</code> | Operation id. |
| amount | <code>string</code> | Amount of money. |
| [target] | <code>string</code> | Target of transfer. |

<a name="menu.event_verifyLogin"></a>

### "verifyLogin" (player, password)
Verify user login.

**Kind**: event emitted by [<code>menu</code>](#menu)  
**Emits**: <code>event:showCharacterCreationMenu</code>, <code>event:showPlayerCharacters</code>, <code>event:createBrowser</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| password | <code>string</code> | User password. |