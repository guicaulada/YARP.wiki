<a name="yarp.GMObject"></a>

### *yarp.GMObject*
**Kind**: static abstract class of [<code>yarp</code>](#yarp)  

* *[.GMObject](#yarp.GMObject)*
    * *[new GMObject()](#new_yarp.GMObject_new)*
    * *[.save()](#yarp.GMObject+save)*
    * *[.remove()](#yarp.GMObject+remove)*
    * *[.data()](#yarp.GMObject+data) => <code>object</code>*
    * *[.call()](#yarp.GMObject+call)*
    * *[.enter()](#yarp.GMObject+enter)*
    * *[.leave()](#yarp.GMObject+leave)*
    * *[.makeGetterSetter()](#yarp.GMObject+makeGetterSetter)*

<a name="new_yarp.GMObject_new"></a>

#### *new GMObject()*
Implements common functionalities across all YARP objects.

**Throws**:

- <code>TypeError</code> - Abstract class GMObject cannot be instantiated directly.

<a name="yarp.GMObject+save"></a>

#### *gmObject.save()*
Save the object.

**Kind**: instance method of [<code>GMObject</code>](#yarp.GMObject)  
<a name="yarp.GMObject+remove"></a>

#### *gmObject.remove()*
Remove the object.

**Kind**: instance method of [<code>GMObject</code>](#yarp.GMObject)  
<a name="yarp.GMObject+data"></a>

#### *gmObject.data() => <code>object</code>*
Get only persisten data

**Kind**: instance method of [<code>GMObject</code>](#yarp.GMObject)  
**Returns**: <code>object</code> - - Persistent data object.  
<a name="yarp.GMObject+call"></a>

#### *gmObject.call()*
Evals the call parameter.

**Kind**: instance method of [<code>GMObject</code>](#yarp.GMObject)  
<a name="yarp.GMObject+enter"></a>

#### *gmObject.enter()*
Evals the enter parameter.

**Kind**: instance method of [<code>GMObject</code>](#yarp.GMObject)  
<a name="yarp.GMObject+leave"></a>

#### *gmObject.leave()*
Evals the leave parameter.

**Kind**: instance method of [<code>GMObject</code>](#yarp.GMObject)  
<a name="yarp.GMObject+makeGetterSetter"></a>

#### *gmObject.makeGetterSetter()*
Make getter and setter for persistent variables.

**Kind**: instance method of [<code>GMObject</code>](#yarp.GMObject)  