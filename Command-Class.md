<a name="yarp.Command"></a>

### yarp.Command <- [<code>GMObject</code>](#yarp.GMObject)
**Kind**: static class of [<code>yarp</code>](#yarp)  
**Extends**: [<code>GMObject</code>](#yarp.GMObject)  

* [.Command](#yarp.Command) <- [<code>GMObject</code>](#yarp.GMObject)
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

<a name="new_yarp.Command_new"></a>

#### new Command(id, call, [category], [hint], [position], [range], [permissions], [items])
Creates a Command.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>string</code> |  | Command id. |
| call | <code>function</code> |  | Command call function. |
| [category] | <code>string</code> | <code>&quot;&#x27;None&#x27;&quot;</code> | Command category. |
| [hint] | <code>string</code> | <code>&quot;&#x27;There\\&#x27;s no hint.&#x27;&quot;</code> | Command hint. |
| [position] | <code>Vector3</code> | <code></code> | Command position. |
| [range] | <code>number</code> | <code></code> | Command range. |
| [permissions] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Command permissions. |
| [items] | <code>Array.&lt;string&gt;</code> | <code>[]</code> | Command items. |

<a name="yarp.GMObject+save"></a>

#### command.save()
Save the object.

**Kind**: instance method of [<code>Command</code>](#yarp.Command)  
<a name="yarp.GMObject+remove"></a>

#### command.remove()
Remove the object.

**Kind**: instance method of [<code>Command</code>](#yarp.Command)  
<a name="yarp.GMObject+data"></a>

#### command.data() => <code>object</code>
Get only persisten data

**Kind**: instance method of [<code>Command</code>](#yarp.Command)  
**Returns**: <code>object</code> - - Persistent data object.  
<a name="yarp.GMObject+call"></a>

#### command.call()
Evals the call parameter.

**Kind**: instance method of [<code>Command</code>](#yarp.Command)  
<a name="yarp.GMObject+enter"></a>

#### command.enter()
Evals the enter parameter.

**Kind**: instance method of [<code>Command</code>](#yarp.Command)  
<a name="yarp.GMObject+leave"></a>

#### command.leave()
Evals the leave parameter.

**Kind**: instance method of [<code>Command</code>](#yarp.Command)  
<a name="yarp.GMObject+makeGetterSetter"></a>

#### command.makeGetterSetter()
Make getter and setter for persistent variables.

**Kind**: instance method of [<code>Command</code>](#yarp.Command)  
<a name="yarp.Command.load"></a>

#### Command.load(object)
Load from object.

**Kind**: static method of [<code>Command</code>](#yarp.Command)  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | Class object. |

<a name="yarp.Command.config"></a>

#### Command.config(file)
Load from config.

**Kind**: static method of [<code>Command</code>](#yarp.Command)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | Config file path. |