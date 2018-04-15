<a name="yarp.Character"></a>

### yarp.Character <- [<code>GMObject</code>](#yarp.GMObject)
**Kind**: static class of [<code>yarp</code>](#yarp)  
**Extends**: [<code>GMObject</code>](#yarp.GMObject)  

* [.Character](#yarp.Character) <- [<code>GMObject</code>](#yarp.GMObject)
    * [new Character(id, socialClub, [age], [face], [lastLogin], [wallet], [bank], [health], [armour], [hunger], [thirst], [position], [heading], [groups], [weapons], [skills], [weight], [inventory], [customization], [decoration], [clothes], [enter], [leave])](#new_yarp.Character_new)
    * _instance_
        * [.player()](#yarp.Character+player) => <code>object</code>
        * [.user()](#yarp.Character+user) => <code>object</code>
        * [.balance()](#yarp.Character+balance) => <code>Array.&lt;object&gt;</code>
        * [.enter()](#yarp.Character+enter) => <code>function</code>
        * [.leave()](#yarp.Character+leave) => <code>function</code>
        * [.updateLastLogin(ip)](#yarp.Character+updateLastLogin)
        * [.giveMoney(value)](#yarp.Character+giveMoney)
        * [.tryWalletPayment(value)](#yarp.Character+tryWalletPayment) => <code>boolean</code>
        * [.tryBankPayment(value)](#yarp.Character+tryBankPayment) => <code>boolean</code>
        * [.tryFullPayment(value)](#yarp.Character+tryFullPayment) => <code>boolean</code>
        * [.tryDeposit(value)](#yarp.Character+tryDeposit) => <code>boolean</code>
        * [.tryWithdraw(value)](#yarp.Character+tryWithdraw) => <code>boolean</code>
        * [.tryTransfer(target, value)](#yarp.Character+tryTransfer) => <code>boolean</code>
        * [.giveItem(item, value)](#yarp.Character+giveItem) => <code>boolean</code>
        * [.takeItem(item, value)](#yarp.Character+takeItem) => <code>boolean</code>
        * [.takeItem(id)](#yarp.Character+takeItem) => <code>boolean</code>
        * [.hasItems(items)](#yarp.Character+hasItems) => <code>boolean</code>
        * [.giveWeapon(weapon, amount)](#yarp.Character+giveWeapon)
        * [.takeWeapon(weapon)](#yarp.Character+takeWeapon)
        * [.takeWeaponAmmo(id, amount)](#yarp.Character+takeWeaponAmmo)
        * [.giveWeaponAmmo(id, amount)](#yarp.Character+giveWeaponAmmo)
        * [.takeAmmo(id, amount)](#yarp.Character+takeAmmo)
        * [.giveAmmo(id, amount)](#yarp.Character+giveAmmo)
        * [.hasWeapon(id)](#yarp.Character+hasWeapon) => <code>boolean</code>
        * [.hasWeapons(weapons)](#yarp.Character+hasWeapons) => <code>boolean</code>
        * [.giveGroup(group)](#yarp.Character+giveGroup) => <code>boolean</code>
        * [.takeGroup(group)](#yarp.Character+takeGroup) => <code>boolean</code>
        * [.getGroupByType(type)](#yarp.Character+getGroupByType) => <code>string</code>
        * [.getGroupByTypes(type)](#yarp.Character+getGroupByTypes) => <code>Array.&lt;string&gt;</code>
        * [.hasGroup(id)](#yarp.Character+hasGroup) => <code>boolean</code>
        * [.hasGroup(id)](#yarp.Character+hasGroup) => <code>boolean</code>
        * [.hasPermission(permission)](#yarp.Character+hasPermission) => <code>boolean</code>
        * [.hasPermission(permissions)](#yarp.Character+hasPermission) => <code>boolean</code>
        * [.increaseHunger(value)](#yarp.Character+increaseHunger)
        * [.increaseThirst(value)](#yarp.Character+increaseThirst)
        * [.decreaseHunger(value)](#yarp.Character+decreaseHunger)
        * [.decreaseThirst(value)](#yarp.Character+decreaseThirst)
        * [.save()](#yarp.GMObject+save)
        * [.remove()](#yarp.GMObject+remove)
        * [.data()](#yarp.GMObject+data) => <code>object</code>
        * [.call()](#yarp.GMObject+call)
        * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
    * _static_
        * [.load(object)](#yarp.Character.load)
        * [.config(file)](#yarp.Character.config)

<a name="new_yarp.Character_new"></a>

#### new Character(id, socialClub, [age], [face], [lastLogin], [wallet], [bank], [health], [armour], [hunger], [thirst], [position], [heading], [groups], [weapons], [skills], [weight], [inventory], [customization], [decoration], [clothes], [enter], [leave])
Creates a Character.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | Character name. |
| socialClub | <code>Vector3</code> |  | User social club. |
| [age] | <code>number</code> | <code>18</code> | Character age. |
| [face] | <code>object</code> | <code>{}</code> | Character face. |
| [lastLogin] | <code>string</code> | <code>&quot;&#x27;&#x27;&quot;</code> | Character last login. |
| [wallet] | <code>Float</code> | <code>yarp.variables[&#x27;Starting Wallet&#x27;].value</code> | Character wallet. |
| [bank] | <code>Float</code> | <code>yarp.variables[&#x27;Starting Bank&#x27;].value</code> | Character bank. |
| [health] | <code>Float</code> | <code>100</code> | Character health. |
| [armour] | <code>Float</code> | <code>0</code> | Character armour. |
| [hunger] | <code>Float</code> | <code>0</code> | Character hunger. |
| [thirst] | <code>Float</code> | <code>0</code> | Character thirst. |
| [position] | <code>Vector3</code> | <code>yarp.variables[&#x27;First Spawn&#x27;].value</code> | Character position. |
| [heading] | <code>number</code> | <code>yarp.variables[&#x27;First Heading&#x27;].value</code> | Character heading. |
| [groups] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Character groups. |
| [weapons] | <code>object</code> | <code>{}</code> | Character weapons. |
| [skills] | <code>object</code> | <code>{}</code> | Character skills. |
| [weight] | <code>Float</code> | <code>0</code> | Character weight. |
| [inventory] | <code>object</code> | <code>{}</code> | Character inventory. |
| [customization] | <code>object</code> | <code>{}</code> | Character customization. |
| [decoration] | <code>object</code> | <code>{}</code> | Character decoration. |
| [clothes] | <code>object</code> | <code>{}</code> | Character clothes. |
| [enter] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Character enter function. |
| [leave] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Character leave function. |

<a name="yarp.Character+player"></a>

#### character.player() => <code>object</code>
Get character player.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>object</code> - - Player.  
<a name="yarp.Character+user"></a>

#### character.user() => <code>object</code>
Get character user.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>object</code> - - User.  
<a name="yarp.Character+balance"></a>

#### character.balance() => <code>Array.&lt;object&gt;</code>
Get character balance.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>Array.&lt;object&gt;</code> - - Balance.  
<a name="yarp.Character+enter"></a>

#### character.enter() => <code>function</code>
Call enter fuction for character and it's groups.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Overrides**: [<code>enter</code>](#yarp.GMObject+enter)  
**Returns**: <code>function</code> - - Enter functions.  
**Emits**: <code>event:characterJoinedGroup</code>  
<a name="yarp.Character+leave"></a>

#### character.leave() => <code>function</code>
Call leave fuction for character and it's groups.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Overrides**: [<code>leave</code>](#yarp.GMObject+leave)  
**Returns**: <code>function</code> - - Leave functions.  
**Emits**: <code>event:characterLeftGroup</code>  
<a name="yarp.Character+updateLastLogin"></a>

#### character.updateLastLogin(ip)
Update character last login.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| ip | <code>string</code> | Character ip. |

<a name="yarp.Character+giveMoney"></a>

#### character.giveMoney(value)
Give money.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Amount to give. |

<a name="yarp.Character+tryWalletPayment"></a>

#### character.tryWalletPayment(value) => <code>boolean</code>
Try wallet payment.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Amount to pay. |

<a name="yarp.Character+tryBankPayment"></a>

#### character.tryBankPayment(value) => <code>boolean</code>
Try bank payment.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Amount to pay. |

<a name="yarp.Character+tryFullPayment"></a>

#### character.tryFullPayment(value) => <code>boolean</code>
Try full payment.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Amount to pay. |

<a name="yarp.Character+tryDeposit"></a>

#### character.tryDeposit(value) => <code>boolean</code>
Try deposit.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Amount to deposit. |

<a name="yarp.Character+tryWithdraw"></a>

#### character.tryWithdraw(value) => <code>boolean</code>
Try withdraw.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Amount to withdraw. |

<a name="yarp.Character+tryTransfer"></a>

#### character.tryTransfer(target, value) => <code>boolean</code>
Try transfer.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>string</code> | Target character name. |
| value | <code>number</code> | Amount to transfer. |

<a name="yarp.Character+giveItem"></a>

#### character.giveItem(item, value) => <code>boolean</code>
Give an item.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  

| Param | Type | Description |
| --- | --- | --- |
| item | <code>object</code> | Item to give. |
| value | <code>number</code> | Amount to give. |

<a name="yarp.Character+takeItem"></a>

#### character.takeItem(item, value) => <code>boolean</code>
Take an item.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  

| Param | Type | Description |
| --- | --- | --- |
| item | <code>object</code> | Item to take. |
| value | <code>number</code> | Amount to take. |

<a name="yarp.Character+takeItem"></a>

#### character.takeItem(id) => <code>boolean</code>
Check if has an item.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - If has or not the item.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | Item id. |

<a name="yarp.Character+hasItems"></a>

#### character.hasItems(items) => <code>boolean</code>
Check if has all items.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - If has or not all items.  

| Param | Type | Description |
| --- | --- | --- |
| items | <code>Array.&lt;string&gt;</code> | Items id. |

<a name="yarp.Character+giveWeapon"></a>

#### character.giveWeapon(weapon, amount)
Give a weapon.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Emits**: <code>event:equipWeapon</code>  

| Param | Type | Description |
| --- | --- | --- |
| weapon | <code>object</code> | Weapon object or id. |
| amount | <code>number</code> | Amount of bullets. |

<a name="yarp.Character+takeWeapon"></a>

#### character.takeWeapon(weapon)
Take a weapon.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Emits**: <code>event:unequipWeapon</code>  

| Param | Type | Description |
| --- | --- | --- |
| weapon | <code>object</code> | Weapon object or id. |

<a name="yarp.Character+takeWeaponAmmo"></a>

#### character.takeWeaponAmmo(id, amount)
Take weapon ammo.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | Weapon id. |
| amount | <code>number</code> | Amount of bullets. |

<a name="yarp.Character+giveWeaponAmmo"></a>

#### character.giveWeaponAmmo(id, amount)
Give weapon ammo.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | Weapon id. |
| amount | <code>number</code> | Amount of bullets. |

<a name="yarp.Character+takeAmmo"></a>

#### character.takeAmmo(id, amount)
Take ammo.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | Ammo id. |
| amount | <code>number</code> | Amount of bullets. |

<a name="yarp.Character+giveAmmo"></a>

#### character.giveAmmo(id, amount)
Give ammo.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | Ammo id. |
| amount | <code>number</code> | Amount of bullets. |

<a name="yarp.Character+hasWeapon"></a>

#### character.hasWeapon(id) => <code>boolean</code>
Check if has a weapon.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - If has or not the weapon.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | Weapon id. |

<a name="yarp.Character+hasWeapons"></a>

#### character.hasWeapons(weapons) => <code>boolean</code>
Check if has all weapons.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - If has or not all the weapons.  

| Param | Type | Description |
| --- | --- | --- |
| weapons | <code>Array.&lt;string&gt;</code> | Weapons id. |

<a name="yarp.Character+giveGroup"></a>

#### character.giveGroup(group) => <code>boolean</code>
Give a group.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  
**Emits**: <code>event:characterJoinedGroup</code>  

| Param | Type | Description |
| --- | --- | --- |
| group | <code>string</code> | Group id. |

<a name="yarp.Character+takeGroup"></a>

#### character.takeGroup(group) => <code>boolean</code>
Take a group.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - Operation success/fail.  
**Emits**: <code>event:characterLeftGroup</code>  

| Param | Type | Description |
| --- | --- | --- |
| group | <code>string</code> | Group id. |

<a name="yarp.Character+getGroupByType"></a>

#### character.getGroupByType(type) => <code>string</code>
Get group by type.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>string</code> - - Group id.  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | Group type. |

<a name="yarp.Character+getGroupByTypes"></a>

#### character.getGroupByTypes(type) => <code>Array.&lt;string&gt;</code>
Get groups by types.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>Array.&lt;string&gt;</code> - - Group ids.  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>Array.&lt;string&gt;</code> | Group types. |

<a name="yarp.Character+hasGroup"></a>

#### character.hasGroup(id) => <code>boolean</code>
Check if has group.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - If has or not the group.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | Group id. |

<a name="yarp.Character+hasGroup"></a>

#### character.hasGroup(id) => <code>boolean</code>
Check if has all groups.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - If has or not all the groups.  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>Array.&lt;string&gt;</code> | Group ids. |

<a name="yarp.Character+hasPermission"></a>

#### character.hasPermission(permission) => <code>boolean</code>
Check if has permission.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - If has or not the permission.  

| Param | Type | Description |
| --- | --- | --- |
| permission | <code>string</code> | Permission. |

<a name="yarp.Character+hasPermission"></a>

#### character.hasPermission(permissions) => <code>boolean</code>
Check if has all permissions.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>boolean</code> - - If has or not all permissions.  

| Param | Type | Description |
| --- | --- | --- |
| permissions | <code>Array.&lt;string&gt;</code> | Permissions. |

<a name="yarp.Character+increaseHunger"></a>

#### character.increaseHunger(value)
Increase hunger.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Value to increase. |

<a name="yarp.Character+increaseThirst"></a>

#### character.increaseThirst(value)
Increase thirst.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Value to increase. |

<a name="yarp.Character+decreaseHunger"></a>

#### character.decreaseHunger(value)
Decrease hunger.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Value to decrease. |

<a name="yarp.Character+decreaseThirst"></a>

#### character.decreaseThirst(value)
Decrease thirst.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | Value to decrease. |

<a name="yarp.GMObject+save"></a>

#### character.save()
Save the object.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
<a name="yarp.GMObject+remove"></a>

#### character.remove()
Remove the object.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
<a name="yarp.GMObject+data"></a>

#### character.data() => <code>object</code>
Get only persisten data

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
**Returns**: <code>object</code> - - Persistent data object.  
<a name="yarp.GMObject+call"></a>

#### character.call()
Evals the call parameter.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
<a name="yarp.GMObject+makeGetterSetter"></a>

#### character.makeGetterSetter()
Make getter and setter for persistent variables.

**Kind**: instance method of [<code>Character</code>](#yarp.Character)  
<a name="yarp.Character.load"></a>

#### Character.load(object)
Load from object.

**Kind**: static method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | Class object. |

<a name="yarp.Character.config"></a>

#### Character.config(file)
Load from config.

**Kind**: static method of [<code>Character</code>](#yarp.Character)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | Config file path. |