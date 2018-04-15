<a name="vehicle"></a>

## vehicle : <code>object</code>
Vehicle events

**Kind**: global namespace  

* [vehicle](#vehicle) : <code>object</code>
    * ["playerStartEnterVehicle" (player, vehicle, seat)](#vehicle.event_playerStartEnterVehicle)
    * ["playerEnterVehicle" (player, vehicle, seat)](#vehicle.event_playerEnterVehicle)
    * ["playerStartExitVehicle" (player)](#vehicle.event_playerStartExitVehicle)
    * ["playerExitVehicle" (player, vehicle)](#vehicle.event_playerExitVehicle)
    * ["trailerAttached" (vehicle, trailer)](#vehicle.event_trailerAttached)
    * ["vehicleDamage" (vehicle, bodyHealthLoss, engineHealthLoss)](#vehicle.event_vehicleDamage)
    * ["vehicleDeath" (vehicle)](#vehicle.event_vehicleDeath)
    * ["vehicleHornToggle" (vehicle, toggle)](#vehicle.event_vehicleHornToggle)
    * ["vehicleSirenToggle" (vehicle, toggle)](#vehicle.event_vehicleSirenToggle)

<a name="vehicle.event_playerStartEnterVehicle"></a>

### "playerStartEnterVehicle" (player, vehicle, seat)
Entering vehicle.

**Kind**: event emitted by [<code>vehicle</code>](#vehicle)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| vehicle | <code>object</code> | The vehicle of the event. |
| seat | <code>number</code> | The seat he is sitting on. |

<a name="vehicle.event_playerEnterVehicle"></a>

### "playerEnterVehicle" (player, vehicle, seat)
Entered vehicle.

**Kind**: event emitted by [<code>vehicle</code>](#vehicle)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| vehicle | <code>object</code> | The vehicle of the event. |
| seat | <code>number</code> | The seat he is sitting on. |

<a name="vehicle.event_playerStartExitVehicle"></a>

### "playerStartExitVehicle" (player)
Exiting vehicle.

**Kind**: event emitted by [<code>vehicle</code>](#vehicle)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |

<a name="vehicle.event_playerExitVehicle"></a>

### "playerExitVehicle" (player, vehicle)
Exited vehicle.

**Kind**: event emitted by [<code>vehicle</code>](#vehicle)  

| Param | Type | Description |
| --- | --- | --- |
| player | <code>object</code> | The player that called the event. |
| vehicle | <code>object</code> | The vehicle of the event. |

<a name="vehicle.event_trailerAttached"></a>

### "trailerAttached" (vehicle, trailer)
Attached trailer.

**Kind**: event emitted by [<code>vehicle</code>](#vehicle)  

| Param | Type | Description |
| --- | --- | --- |
| vehicle | <code>object</code> | The vehicle that called the event. |
| trailer | <code>object</code> | The trailer of the event. |

<a name="vehicle.event_vehicleDamage"></a>

### "vehicleDamage" (vehicle, bodyHealthLoss, engineHealthLoss)
Vehicle damaged.

**Kind**: event emitted by [<code>vehicle</code>](#vehicle)  

| Param | Type | Description |
| --- | --- | --- |
| vehicle | <code>object</code> | The vehicle that called the event. |
| bodyHealthLoss | <code>number</code> | Body health loss. |
| engineHealthLoss | <code>number</code> | Engine health loss. |

<a name="vehicle.event_vehicleDeath"></a>

### "vehicleDeath" (vehicle)
Vehicle death.

**Kind**: event emitted by [<code>vehicle</code>](#vehicle)  

| Param | Type | Description |
| --- | --- | --- |
| vehicle | <code>object</code> | The vehicle that called the event. |

<a name="vehicle.event_vehicleHornToggle"></a>

### "vehicleHornToggle" (vehicle, toggle)
Vehicle death.

**Kind**: event emitted by [<code>vehicle</code>](#vehicle)  

| Param | Type | Description |
| --- | --- | --- |
| vehicle | <code>object</code> | The vehicle that called the event. |
| toggle | <code>boolean</code> | Horn on or off. |

<a name="vehicle.event_vehicleSirenToggle"></a>

### "vehicleSirenToggle" (vehicle, toggle)
Vehicle death.

**Kind**: event emitted by [<code>vehicle</code>](#vehicle)  

| Param | Type | Description |
| --- | --- | --- |
| vehicle | <code>object</code> | The vehicle that called the event. |
| toggle | <code>boolean</code> | Siren on or off. |