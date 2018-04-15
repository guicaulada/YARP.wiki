<a name="yarp"></a>

## yarp : <code>object</code>
Loads the gamemode on server-side.

**Kind**: global namespace  
**Author**: Guilherme Caulada (Sighmir)  
**Copyright**: Copyright (C) 2018  Sighmir  

* [yarp](#yarp) : <code>object</code>
    * [.Blip](#yarp.Blip) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Blip(id, position, [name], [sprite], [scale], [color], [alpha], [drawDistance], [fade], [rotation], [dimension])](#new_yarp.Blip_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Blip.load)
            * [.config(file)](#yarp.Blip.config)
    * [.Character](#yarp.Character) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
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
    * [.Checkpoint](#yarp.Checkpoint) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Checkpoint(id, position, [type], [radius], [color], [direction], [dimension], [visible], [range], [enter], [leave], [permissions], [items])](#new_yarp.Checkpoint_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Checkpoint.load)
            * [.config(file)](#yarp.Checkpoint.config)
    * [.Colshape](#yarp.Colshape) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Colshape(id, position, [type], [width], [height], [depth], [enter], [leave], [permissions], [items])](#new_yarp.Colshape_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Colshape.load)
            * [.config(file)](#yarp.Colshape.config)
    * [.Command](#yarp.Command) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Command(id, call, [category], [hint], [position], [range], [permissions], [items])](#new_yarp.Command_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Command.load)
            * [.config(file)](#yarp.Command.config)
    * [.Door](#yarp.Door) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Door(id, model, position, [range], [enter], [leave], [permissions], [items])](#new_yarp.Door_new)
        * _instance_
            * [.open()](#yarp.Door+open)
            * [.close()](#yarp.Door+close)
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Door.load)
            * [.config(file)](#yarp.Door.config)
    * [.Event](#yarp.Event) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Event(id, call, [permissions], [items])](#new_yarp.Event_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Event.load)
            * [.config(file)](#yarp.Event.config)
    * *[.GMObject](#yarp.GMObject)*
        * *[new GMObject()](#new_yarp.GMObject_new)*
        * *[.save()](#yarp.GMObject+save)*
        * *[.remove()](#yarp.GMObject+remove)*
        * *[.data()](#yarp.GMObject+data) => <code>object</code>*
        * *[.call()](#yarp.GMObject+call)*
        * *[.enter()](#yarp.GMObject+enter)*
        * *[.leave()](#yarp.GMObject+leave)*
        * *[.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)*
    * [.Group](#yarp.Group) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Group(id, [type], [enter], [leave], [permissions], [items])](#new_yarp.Group_new)
        * _instance_
            * [.users()](#yarp.Group+users) => <code>object</code>
            * [.characters()](#yarp.Group+characters) => <code>object</code>
            * [.addPermission(permission)](#yarp.Group+addPermission)
            * [.removePermission(permission)](#yarp.Group+removePermission)
            * [.hasPermission(permission)](#yarp.Group+hasPermission) => <code>boolean</code>
            * [.hasPermission(permissions)](#yarp.Group+hasPermission) => <code>boolean</code>
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Group.load)
            * [.config(file)](#yarp.Group.config)
    * [.Hotkey](#yarp.Hotkey) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Hotkey(id, key, call, [category], [hint], [position], [range], [permissions], [items])](#new_yarp.Hotkey_new)
        * _instance_
            * [.bind(player, args)](#yarp.Hotkey+bind)
            * [.unbind(player)](#yarp.Hotkey+unbind)
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Hotkey.load)
            * [.config(file)](#yarp.Hotkey.config)
    * [.Item](#yarp.Item) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Item(id, name, [category], [weight], [spoil], [model], [options])](#new_yarp.Item_new)
        * _instance_
            * [.options()](#yarp.Item+options) => <code>object</code>
            * [.isAmmo()](#yarp.Item+isAmmo) => <code>boolean</code>
            * [.isAmmo()](#yarp.Item+isAmmo) => <code>boolean</code>
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Item.load)
            * [.config(file)](#yarp.Item.config)
    * [.Label](#yarp.Label) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Label(id, position, [text], [range], [color], [drawDistance], [font], [los], [dimension], [visible], [enter], [leave], [permissions], [items])](#new_yarp.Label_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Label.load)
            * [.config(file)](#yarp.Label.config)
    * [.Location](#yarp.Location) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Location(id, [inventory], [owner], [money], [price])](#new_yarp.Location_new)
        * _instance_
            * [.sale(categories)](#yarp.Location+sale)
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Location.load)
            * [.config(file)](#yarp.Location.config)
    * [.Marker](#yarp.Marker) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Marker(id, position, [type], [radius], [color], [direction], [rotation], [dimension], [visible], [range], [enter], [leave], [permissions], [items])](#new_yarp.Marker_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Marker.load)
            * [.config(file)](#yarp.Marker.config)
    * [.Npc](#yarp.Npc) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Npc(id, model, position, [heading], [drawDistance], [dimension], [call])](#new_yarp.Npc_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Npc.load)
            * [.config(file)](#yarp.Npc.config)
    * [.Pool](#yarp.Pool)
        * [new Pool(Class)](#new_yarp.Pool_new)
        * [.load(object)](#yarp.Pool+load)
        * [.config(file)](#yarp.Pool+config)
        * [.categories()](#yarp.Pool+categories) => <code>Array.&lt;string&gt;</code>
        * [.length()](#yarp.Pool+length) => <code>number</code>
        * [.size()](#yarp.Pool+size) => <code>number</code>
        * [.exists(id)](#yarp.Pool+exists) => <code>boolean</code>
        * [.at(id)](#yarp.Pool+at) => <code>object</code>
        * [.toArray()](#yarp.Pool+toArray) => <code>Array.&lt;object&gt;</code>
        * [.forEach(call)](#yarp.Pool+forEach)
        * [.forEachInRange(position, range, call)](#yarp.Pool+forEachInRange)
        * [.forEachInDimension(dimension, call)](#yarp.Pool+forEachInDimension)
    * [.Prop](#yarp.Prop) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Prop(id, model, position, [owner], [alpha], [rotation], [dimension], [visible], [range], [enter], [leave], [permissions], [items])](#new_yarp.Prop_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Prop.load)
            * [.config(file)](#yarp.Prop.config)
    * [.Transaction](#yarp.Transaction) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Transaction(type, value, source, [target], [date])](#new_yarp.Transaction_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Transaction.load)
    * [.User](#yarp.User) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new User(id, password, [lastLogin], [whitelisted], [banned], [groups], [enter], [leave])](#new_yarp.User_new)
        * _instance_
            * [.player()](#yarp.User+player) => <code>object</code>
            * [.characters()](#yarp.User+characters) => <code>object</code>
            * [.character()](#yarp.User+character) => <code>object</code>
            * [.enter()](#yarp.User+enter) => <code>function</code>
            * [.leave()](#yarp.User+leave) => <code>function</code>
            * [.updateLastLogin(ip)](#yarp.User+updateLastLogin)
            * [.verifyPassword(password)](#yarp.User+verifyPassword)
            * [.giveGroup(group)](#yarp.User+giveGroup) => <code>boolean</code>
            * [.takeGroup(group)](#yarp.User+takeGroup) => <code>boolean</code>
            * [.getGroupByType(type)](#yarp.User+getGroupByType) => <code>string</code>
            * [.getGroupByTypes(type)](#yarp.User+getGroupByTypes) => <code>Array.&lt;string&gt;</code>
            * [.hasGroup(id)](#yarp.User+hasGroup) => <code>boolean</code>
            * [.hasGroup(id)](#yarp.User+hasGroup) => <code>boolean</code>
            * [.hasPermission(permission)](#yarp.User+hasPermission) => <code>boolean</code>
            * [.hasPermission(permissions)](#yarp.User+hasPermission) => <code>boolean</code>
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.User.load)
            * [.config(file)](#yarp.User.config)
    * [.Variable](#yarp.Variable) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Variable(id, value)](#new_yarp.Variable_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Variable.load)
            * [.config(file)](#yarp.Variable.config)
    * [.Vehicle](#yarp.Vehicle) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Vehicle(id, model, position, [heading], [owner], [plate], [color], [alpha], [locked], [engine], [dimension], [visible], [permissions], [items], [enter], [leave])](#new_yarp.Vehicle_new)
        * _instance_
            * [.position(value)](#yarp.Vehicle+position)
            * [.heading(value)](#yarp.Vehicle+heading)
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Vehicle.load)
            * [.config(file)](#yarp.Vehicle.config)
    * [.Weapon](#yarp.Weapon) ΓçÉ [<code>GMObject</code>](#yarp.GMObject)
        * [new Weapon(id, name, [category], [weight], [ammo], [model], [bone], [position], [rotation], [visible])](#new_yarp.Weapon_new)
        * _instance_
            * [.save()](#yarp.GMObject+save)
            * [.remove()](#yarp.GMObject+remove)
            * [.data()](#yarp.GMObject+data) => <code>object</code>
            * [.call()](#yarp.GMObject+call)
            * [.enter()](#yarp.GMObject+enter)
            * [.leave()](#yarp.GMObject+leave)
            * [.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)
        * _static_
            * [.load(object)](#yarp.Weapon.load)
            * [.config(file)](#yarp.Weapon.config)
    * [.blips](#yarp.blips) : <code>object</code>
    * [.characters](#yarp.characters) : <code>object</code>
    * [.checkpoints](#yarp.checkpoints) : <code>object</code>
    * [.colshapes](#yarp.colshapes) : <code>object</code>
    * [.commands](#yarp.commands) : <code>object</code>
    * [.doors](#yarp.doors) : <code>object</code>
    * [.events](#yarp.events) : <code>object</code>
    * [.groups](#yarp.groups) : <code>object</code>
    * [.hotkeys](#yarp.hotkeys) : <code>object</code>
    * [.items](#yarp.items) : <code>object</code>
    * [.labels](#yarp.labels) : <code>object</code>
    * [.locations](#yarp.locations) : <code>object</code>
    * [.markers](#yarp.markers) : <code>object</code>
    * [.npcs](#yarp.npcs) : <code>object</code>
    * [.props](#yarp.props) : <code>object</code>
    * [.transactions](#yarp.transactions) : <code>object</code>
    * [.users](#yarp.users) : <code>object</code>
    * [.variables](#yarp.variables) : <code>object</code>
    * [.vehicles](#yarp.vehicles) : <code>object</code>
    * [.weapons](#yarp.weapons) : <code>object</code>
    * [.mng](#yarp.mng) : <code>object</code>
        * [.register(object)](#yarp.mng.register)
        * [.save(object)](#yarp.mng.save)
        * [.remove(object)](#yarp.mng.remove)
        * [.load(Class)](#yarp.mng.load)
    * [.db](#yarp.db) : <code>object</code>
        * [.connect([url])](#yarp.db.connect) => <code>Promise.&lt;object&gt;</code>
        * [.insert(collection, docs, [options])](#yarp.db.insert) => <code>Promise.&lt;object&gt;</code>
        * [.remove(collection, selector, [options])](#yarp.db.remove) => <code>Promise.&lt;object&gt;</code>
        * [.save(collection, doc, [options])](#yarp.db.save) => <code>Promise.&lt;object&gt;</code>
        * [.update(collection, selector, doc, [options])](#yarp.db.update) => <code>Promise.&lt;object&gt;</code>
        * [.destinct(collection, key, [query], [options])](#yarp.db.destinct) => <code>Promise.&lt;object&gt;</code>
        * [.count(collection, [query], [options])](#yarp.db.count) => <code>Promise.&lt;object&gt;</code>
        * [.find(collection, query, [options])](#yarp.db.find) => <code>Promise.&lt;Array&gt;</code>
        * [.indexes(collection)](#yarp.db.indexes) => <code>Promise.&lt;object&gt;</code>
        * [.aggregate(collection, query, [options])](#yarp.db.aggregate) => <code>Promise.&lt;object&gt;</code>
        * [.stats([options])](#yarp.db.stats) => <code>Promise.&lt;object&gt;</code>
        * [.close()](#yarp.db.close)
    * [.utils](#yarp.utils) : <code>object</code>
        * [.getTimestamp(date)](#yarp.utils.getTimestamp) => <code>string</code>
        * [.round(value, decimals)](#yarp.utils.round) => <code>number</code>
        * [.Vector3Offset(vector, offset)](#yarp.utils.Vector3Offset) => <code>Vector3</code>
        * [.Vector3Distance(vector1, vector2)](#yarp.utils.Vector3Distance) => <code>number</code>
        * [.randomString(digits, possible)](#yarp.utils.randomString) => <code>string</code>
        * [.getSubstrings(string)](#yarp.utils.getSubstrings) => <code>Array</code>
        * [.getParamNames(func)](#yarp.utils.getParamNames) => <code>Array</code>
        * [.paramsToString(obj)](#yarp.utils.paramsToString) => <code>string</code>
        * [.getTimezoneDate(timezone)](#yarp.utils.getTimezoneDate) => <code>Date</code>