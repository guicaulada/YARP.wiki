<a name="yarp.Colshape"></a>

### yarp.Colshape <- [<code>GMObject</code>](#yarp.GMObject)
**Kind**: static class of [<code>yarp</code>](#yarp)  
**Extends**: [<code>GMObject</code>](#yarp.GMObject)  

* [.Colshape](#yarp.Colshape) <- [<code>GMObject</code>](#yarp.GMObject)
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

<a name="new_yarp.Colshape_new"></a>

#### new Colshape(id, position, [type], [width], [height], [depth], [enter], [leave], [permissions], [items])
Creates a Colshape.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | Colshape id. |
| position | <code>Vector3</code> |  | Colshape position. |
| [type] | <code>number</code> | <code>0</code> | Colshape type. |
| [width] | <code>number</code> | <code>10</code> | Colshape width. |
| [height] | <code>number</code> | <code>10</code> | Colshape height. |
| [depth] | <code>number</code> | <code>10</code> | Colshape depth. |
| [enter] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Colshape enter function. |
| [leave] | <code>function</code> | <code>() &#x3D;&gt; {}</code> | Colshape leave function. |
| [permissions] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Colshape permissions. |
| [items] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Colshape items. |

<a name="yarp.GMObject+save"></a>

#### colshape.save()
Save the object.

**Kind**: instance method of [<code>Colshape</code>](#yarp.Colshape)  
<a name="yarp.GMObject+remove"></a>

#### colshape.remove()
Remove the object.

**Kind**: instance method of [<code>Colshape</code>](#yarp.Colshape)  
<a name="yarp.GMObject+data"></a>

#### colshape.data() => <code>object</code>
Get only persisten data

**Kind**: instance method of [<code>Colshape</code>](#yarp.Colshape)  
**Returns**: <code>object</code> - - Persistent data object.  
<a name="yarp.GMObject+call"></a>

#### colshape.call()
Evals the call parameter.

**Kind**: instance method of [<code>Colshape</code>](#yarp.Colshape)  
<a name="yarp.GMObject+enter"></a>

#### colshape.enter()
Evals the enter parameter.

**Kind**: instance method of [<code>Colshape</code>](#yarp.Colshape)  
<a name="yarp.GMObject+leave"></a>

#### colshape.leave()
Evals the leave parameter.

**Kind**: instance method of [<code>Colshape</code>](#yarp.Colshape)  
<a name="yarp.GMObject+makeGetterSetter"></a>

#### colshape.makeGetterSetter()
Make getter and setter for persistent variables.

**Kind**: instance method of [<code>Colshape</code>](#yarp.Colshape)  
<a name="yarp.Colshape.load"></a>

#### Colshape.load(object)
Load from object.

**Kind**: static method of [<code>Colshape</code>](#yarp.Colshape)  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | Class object. |

<a name="yarp.Colshape.config"></a>

#### Colshape.config(file)
Load from config.

**Kind**: static method of [<code>Colshape</code>](#yarp.Colshape)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | Config file path. |