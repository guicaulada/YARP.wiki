<a name="character"></a>

## character : <code>object</code>
Character events

**Kind**: global namespace  

* [character](#character) : <code>object</code>
    * ["createCharacter" (player, id, age, model, faceJson)](#character.event_createCharacter)
    * ["changeCharacterModel" (player, model)](#character.event_changeCharacterModel)
    * ["setCharacterIntoCreator" (player)](#character.event_setCharacterIntoCreator)
    * ["loadCharacter" (player, id)](#character.event_loadCharacter)

<a name="character.event_createCharacter"></a>

### "createCharacter" (player, id, age, model, faceJson)
Create character event.

**Kind**: event emitted by [<code>character</code>](#character)  
**Emits**: <code>event:characterCreatedSuccessfully</code>, <code>event:showPlayerCharacters</code>, <code>event:characterNameDuplicated</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| id | <code>string</code> | Character id. |
| age | <code>number</code> | Character age. |
| model | <code>string</code> | Character model. |
| faceJson | <code>string</code> | Character face JSON. |

<a name="character.event_changeCharacterModel"></a>

### "changeCharacterModel" (player, model)
Change character model event.

**Kind**: event emitted by [<code>character</code>](#character)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| model | <code>string</code> | Character model. |

<a name="character.event_setCharacterIntoCreator"></a>

### "setCharacterIntoCreator" (player)
Set character into creator event.

**Kind**: event emitted by [<code>character</code>](#character)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |

<a name="character.event_loadCharacter"></a>

### "loadCharacter" (player, id)
Load character event.

**Kind**: event emitted by [<code>character</code>](#character)  
**Emits**: <code>event:equipWeapon</code>, <code>event:updatePlayerCustomSkin</code>  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| id | <code>string</code> | Character id. |