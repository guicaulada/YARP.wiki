<a name="yarp.Event"></a>

### yarp.Event <- [<code>GMObject</code>](#yarp.GMObject)
**Kind**: static class of [<code>yarp</code>](#yarp)  
**Extends**: [<code>GMObject</code>](#yarp.GMObject)  

* [.Event](#yarp.Event) <- [<code>GMObject</code>](#yarp.GMObject)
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

<a name="new_yarp.Event_new"></a>

#### new Event(id, call, [permissions], [items])
Creates a Event.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | Event id. |
| call | <code>function</code> |  | Event call function. |
| [permissions] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Event permissions. |
| [items] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Event items. |

<a name="yarp.GMObject+save"></a>

#### event.save()
Save the object.

**Kind**: instance method of [<code>Event</code>](#yarp.Event)  
<a name="yarp.GMObject+remove"></a>

#### event.remove()
Remove the object.

**Kind**: instance method of [<code>Event</code>](#yarp.Event)  
<a name="yarp.GMObject+data"></a>

#### event.data() => <code>object</code>
Get only persisten data

**Kind**: instance method of [<code>Event</code>](#yarp.Event)  
**Returns**: <code>object</code> - - Persistent data object.  
<a name="yarp.GMObject+call"></a>

#### event.call()
Evals the call parameter.

**Kind**: instance method of [<code>Event</code>](#yarp.Event)  
<a name="yarp.GMObject+enter"></a>

#### event.enter()
Evals the enter parameter.

**Kind**: instance method of [<code>Event</code>](#yarp.Event)  
<a name="yarp.GMObject+leave"></a>

#### event.leave()
Evals the leave parameter.

**Kind**: instance method of [<code>Event</code>](#yarp.Event)  
<a name="yarp.GMObject+makeGetterSetter"></a>

#### event.makeGetterSetter()
Make getter and setter for persistent variables.

**Kind**: instance method of [<code>Event</code>](#yarp.Event)  
<a name="yarp.Event.load"></a>

#### Event.load(object)
Load from object.

**Kind**: static method of [<code>Event</code>](#yarp.Event)  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | Class object. |

<a name="yarp.Event.config"></a>

#### Event.config(file)
Load from config.

**Kind**: static method of [<code>Event</code>](#yarp.Event)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | Config file path. |