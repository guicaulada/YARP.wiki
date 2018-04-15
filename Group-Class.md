<a name="yarp.Group"></a>

### yarp.Group <- [<code>GMObject</code>](#yarp.GMObject)
**Kind**: static class of [<code>yarp</code>](#yarp)  
**Extends**: [<code>GMObject</code>](#yarp.GMObject)  

* [.Group](#yarp.Group) <- [<code>GMObject</code>](#yarp.GMObject)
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

<a name="new_yarp.Group_new"></a>

#### new Group(id, [type], [enter], [leave], [permissions], [items])
Creates a Group.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | Group id. |
| [type] | <code>string</code> | <code>null</code> | Group type. |
| [enter] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Group enter function. |
| [leave] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Group leave function. |
| [permissions] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Door permissions. |
| [items] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Group items. |

<a name="yarp.Group+users"></a>

#### group.users() => <code>object</code>
Get users on group.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
**Returns**: <code>object</code> - - Users.  
<a name="yarp.Group+characters"></a>

#### group.characters() => <code>object</code>
Get characters on group.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
**Returns**: <code>object</code> - - Characters.  
<a name="yarp.Group+addPermission"></a>

#### group.addPermission(permission)
Add permission to group.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  

| Param | Type | Description |
| --- | --- | --- |
| permission | <code>string</code> | Permission. |

<a name="yarp.Group+removePermission"></a>

#### group.removePermission(permission)
Remove permission from group.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  

| Param | Type | Description |
| --- | --- | --- |
| permission | <code>string</code> | Permission. |

<a name="yarp.Group+hasPermission"></a>

#### group.hasPermission(permission) => <code>boolean</code>
Check if has permission.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
**Returns**: <code>boolean</code> - - If has or not the permission.  

| Param | Type | Description |
| --- | --- | --- |
| permission | <code>string</code> | Permission. |

<a name="yarp.Group+hasPermission"></a>

#### group.hasPermission(permissions) => <code>boolean</code>
Check if has all permissions.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
**Returns**: <code>boolean</code> - - If has or not all permissions.  

| Param | Type | Description |
| --- | --- | --- |
| permissions | <code>Array.&lt;string&gt;</code> | Permissions. |

<a name="yarp.GMObject+save"></a>

#### group.save()
Save the object.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
<a name="yarp.GMObject+remove"></a>

#### group.remove()
Remove the object.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
<a name="yarp.GMObject+data"></a>

#### group.data() => <code>object</code>
Get only persisten data

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
**Returns**: <code>object</code> - - Persistent data object.  
<a name="yarp.GMObject+call"></a>

#### group.call()
Evals the call parameter.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
<a name="yarp.GMObject+enter"></a>

#### group.enter()
Evals the enter parameter.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
<a name="yarp.GMObject+leave"></a>

#### group.leave()
Evals the leave parameter.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
<a name="yarp.GMObject+makeGetterSetter"></a>

#### group.makeGetterSetter()
Make getter and setter for persistent variables.

**Kind**: instance method of [<code>Group</code>](#yarp.Group)  
<a name="yarp.Group.load"></a>

#### Group.load(object)
Load from object.

**Kind**: static method of [<code>Group</code>](#yarp.Group)  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | Class object. |

<a name="yarp.Group.config"></a>

#### Group.config(file)
Load from config.

**Kind**: static method of [<code>Group</code>](#yarp.Group)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | Config file path. |