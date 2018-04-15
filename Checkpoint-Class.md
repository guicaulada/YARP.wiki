<a name="yarp.Checkpoint"></a>

### yarp.Checkpoint <- [<code>GMObject</code>](#yarp.GMObject)
**Kind**: static class of [<code>yarp</code>](#yarp)  
**Extends**: [<code>GMObject</code>](#yarp.GMObject)  

* [.Checkpoint](#yarp.Checkpoint) <- [<code>GMObject</code>](#yarp.GMObject)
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

<a name="new_yarp.Checkpoint_new"></a>

#### new Checkpoint(id, position, [type], [radius], [color], [direction], [dimension], [visible], [range], [enter], [leave], [permissions], [items])
Creates a Checkpoint.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | Checkpoint id. |
| position | <code>Vector3</code> |  | Checkpoint position. |
| [type] | <code>number</code> | <code>0</code> | Checkpoint type. |
| [radius] | <code>number</code> | <code>1</code> | Checkpoint radius. |
| [color] | <code>Array.&lt;number&gt;</code> | <code>[255,255,0,255]</code> | Checkpoint color. |
| [direction] | <code>Vector3</code> | <code>new mp.Vector3(0,0,0)</code> | Checkpoint direction. |
| [dimension] | <code>number</code> | <code>0</code> | Checkpoint dimension. |
| [visible] | <code>boolean</code> | <code>true</code> | Checkpoint visible. |
| [range] | <code>number</code> | <code>3</code> | Checkpoint range. |
| [enter] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Checkpoint enter function. |
| [leave] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Checkpoint leave function. |
| [permissions] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Checkpoint permissions. |
| [items] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Checkpoint items. |

<a name="yarp.GMObject+save"></a>

#### checkpoint.save()
Save the object.

**Kind**: instance method of [<code>Checkpoint</code>](#yarp.Checkpoint)  
<a name="yarp.GMObject+remove"></a>

#### checkpoint.remove()
Remove the object.

**Kind**: instance method of [<code>Checkpoint</code>](#yarp.Checkpoint)  
<a name="yarp.GMObject+data"></a>

#### checkpoint.data() => <code>object</code>
Get only persisten data

**Kind**: instance method of [<code>Checkpoint</code>](#yarp.Checkpoint)  
**Returns**: <code>object</code> - - Persistent data object.  
<a name="yarp.GMObject+call"></a>

#### checkpoint.call()
Evals the call parameter.

**Kind**: instance method of [<code>Checkpoint</code>](#yarp.Checkpoint)  
<a name="yarp.GMObject+enter"></a>

#### checkpoint.enter()
Evals the enter parameter.

**Kind**: instance method of [<code>Checkpoint</code>](#yarp.Checkpoint)  
<a name="yarp.GMObject+leave"></a>

#### checkpoint.leave()
Evals the leave parameter.

**Kind**: instance method of [<code>Checkpoint</code>](#yarp.Checkpoint)  
<a name="yarp.GMObject+makeGetterSetter"></a>

#### checkpoint.makeGetterSetter()
Make getter and setter for persistent variables.

**Kind**: instance method of [<code>Checkpoint</code>](#yarp.Checkpoint)  
<a name="yarp.Checkpoint.load"></a>

#### Checkpoint.load(object)
Load from object.

**Kind**: static method of [<code>Checkpoint</code>](#yarp.Checkpoint)  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | Class object. |

<a name="yarp.Checkpoint.config"></a>

#### Checkpoint.config(file)
Load from config.

**Kind**: static method of [<code>Checkpoint</code>](#yarp.Checkpoint)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | Config file path. |