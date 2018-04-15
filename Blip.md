<a name="yarp.Blip"></a>

### yarp.Blip <- [<code>GMObject</code>](#yarp.GMObject)
**Kind**: static class of [<code>yarp</code>](#yarp)  
**Extends**: [<code>GMObject</code>](#yarp.GMObject)  

* [.Blip](#yarp.Blip) <- [<code>GMObject</code>](#yarp.GMObject)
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

<a name="new_yarp.Blip_new"></a>

#### new Blip(id, position, [name], [sprite], [scale], [color], [alpha], [drawDistance], [fade], [rotation], [dimension])
Creates a Blip.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | Blip id. |
| position | <code>Vector3</code> |  | Blip position. |
| [name] | <code>string</code> | <code>&quot;&#x27;Blip&#x27;&quot;</code> | Blip name. |
| [sprite] | <code>number</code> | <code>1</code> | Blip sprite. |
| [scale] | <code>Float</code> | <code>1</code> | Blip scale. |
| [color] | <code>number</code> | <code>4</code> | Blip color. |
| [alpha] | <code>number</code> | <code>255</code> | Blip alpha. |
| [drawDistance] | <code>Float</code> | <code>100</code> | Blip draw distance. |
| [fade] | <code>boolean</code> | <code>true</code> | Blip fade. |
| [rotation] | <code>Vector3</code> | <code>new mp.Vector3(0,0,0)</code> | Blip rotation. |
| [dimension] | <code>number</code> | <code>0</code> | Blip dimension. |

<a name="yarp.GMObject+save"></a>

#### blip.save()
Save the object.

**Kind**: instance method of [<code>Blip</code>](#yarp.Blip)  
<a name="yarp.GMObject+remove"></a>

#### blip.remove()
Remove the object.

**Kind**: instance method of [<code>Blip</code>](#yarp.Blip)  
<a name="yarp.GMObject+data"></a>

#### blip.data() => <code>object</code>
Get only persisten data

**Kind**: instance method of [<code>Blip</code>](#yarp.Blip)  
**Returns**: <code>object</code> - - Persistent data object.  
<a name="yarp.GMObject+call"></a>

#### blip.call()
Evals the call parameter.

**Kind**: instance method of [<code>Blip</code>](#yarp.Blip)  
<a name="yarp.GMObject+enter"></a>

#### blip.enter()
Evals the enter parameter.

**Kind**: instance method of [<code>Blip</code>](#yarp.Blip)  
<a name="yarp.GMObject+leave"></a>

#### blip.leave()
Evals the leave parameter.

**Kind**: instance method of [<code>Blip</code>](#yarp.Blip)  
<a name="yarp.GMObject+makeGetterSetter"></a>

#### blip.makeGetterSetter()
Make getter and setter for persistent variables.

**Kind**: instance method of [<code>Blip</code>](#yarp.Blip)  
<a name="yarp.Blip.load"></a>

#### Blip.load(object)
Load from object.

**Kind**: static method of [<code>Blip</code>](#yarp.Blip)  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | Class object. |

<a name="yarp.Blip.config"></a>

#### Blip.config(file)
Load from config.

**Kind**: static method of [<code>Blip</code>](#yarp.Blip)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | Config file path. |