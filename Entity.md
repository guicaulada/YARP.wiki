<a name="entity"></a>

## entity : <code>object</code>
Entity events

**Kind**: global namespace  

* [entity](#entity) : <code>object</code>
    * ["entityCreated" (entity)](#entity.event_entityCreated)
    * ["entityDestroyed" (entity)](#entity.event_entityDestroyed)
    * ["entityModelChange" (entity, oldModel)](#entity.event_entityModelChange)

<a name="entity.event_entityCreated"></a>

### "entityCreated" (entity)
Entity created.

**Kind**: event emitted by [<code>entity</code>](#entity)  

| Param | Type | Description |
| --- | --- | --- |
| entity | <code>object</code> | The entity that called the event. |

<a name="entity.event_entityDestroyed"></a>

### "entityDestroyed" (entity)
Entity destroyed.

**Kind**: event emitted by [<code>entity</code>](#entity)  

| Param | Type | Description |
| --- | --- | --- |
| entity | <code>object</code> | The entity that called the event. |

<a name="entity.event_entityModelChange"></a>

### "entityModelChange" (entity, oldModel)
Entity model change.

**Kind**: event emitted by [<code>entity</code>](#entity)  

| Param | Type | Description |
| --- | --- | --- |
| entity | <code>object</code> | The entity that called the event. |
| oldModel | <code>number</code> | Hash of the old model. |