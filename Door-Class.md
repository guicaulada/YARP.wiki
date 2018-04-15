<a name="yarp.Door"></a>

### yarp.Door <- [<code>GMObject</code>](#yarp.GMObject)
**Kind**: static class of [<code>yarp</code>](#yarp)  
**Extends**: [<code>GMObject</code>](#yarp.GMObject)  

* [.Door](#yarp.Door) <- [<code>GMObject</code>](#yarp.GMObject)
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

<a name="new_yarp.Door_new"></a>

#### new Door(id, model, position, [range], [enter], [leave], [permissions], [items])
Creates a Door.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | Door id. |
| model | <code>string</code> |  | Door model. |
| position | <code>Vector3</code> |  | Door position. |
| [range] | <code>number</code> | <code>0</code> | Door range. |
| [enter] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Door enter function. |
| [leave] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Door leave function. |
| [permissions] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Door permissions. |
| [items] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Door items. |

<a name="yarp.Door+open"></a>

#### door.open()
Broadcast open door event.

**Kind**: instance method of [<code>Door</code>](#yarp.Door)  
<a name="yarp.Door+close"></a>

#### door.close()
Broadcast close door event.

**Kind**: instance method of [<code>Door</code>](#yarp.Door)  
<a name="yarp.GMObject+save"></a>

#### door.save()
Save the object.

**Kind**: instance method of [<code>Door</code>](#yarp.Door)  
<a name="yarp.GMObject+remove"></a>

#### door.remove()
Remove the object.

**Kind**: instance method of [<code>Door</code>](#yarp.Door)  
<a name="yarp.GMObject+data"></a>

#### door.data() => <code>object</code>
Get only persisten data

**Kind**: instance method of [<code>Door</code>](#yarp.Door)  
**Returns**: <code>object</code> - - Persistent data object.  
<a name="yarp.GMObject+call"></a>

#### door.call()
Evals the call parameter.

**Kind**: instance method of [<code>Door</code>](#yarp.Door)  
<a name="yarp.GMObject+enter"></a>

#### door.enter()
Evals the enter parameter.

**Kind**: instance method of [<code>Door</code>](#yarp.Door)  
<a name="yarp.GMObject+leave"></a>

#### door.leave()
Evals the leave parameter.

**Kind**: instance method of [<code>Door</code>](#yarp.Door)  
<a name="yarp.GMObject+makeGetterSetter"></a>

#### door.makeGetterSetter()
Make getter and setter for persistent variables.

**Kind**: instance method of [<code>Door</code>](#yarp.Door)  
<a name="yarp.Door.load"></a>

#### Door.load(object)
Load from object.

**Kind**: static method of [<code>Door</code>](#yarp.Door)  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | Class object. |

<a name="yarp.Door.config"></a>

#### Door.config(file)
Load from config.

**Kind**: static method of [<code>Door</code>](#yarp.Door)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | Config file path. |