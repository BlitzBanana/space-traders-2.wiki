# (Not implemented yet)

When you create you AI script, you have to return a function wich will handle the entity update:

    module.exports = function(me, context, api, delta) {
      api.moveTo(100, 100);
    }

## Arguments

### `me`
This is a read-only object wich represent the entity.
You can acces to the components directly from the object, as a key.

Example: 
`me.position.x`

### `context`
This object represents the world as the entity can see it.

### `api`
This object give you all function that you need to interact with the world.
All functions are listed below.

### `delta`
This is the ellapsed time bewteen the last execution and now.

## API functions

### Movement

`api.moveTo(x, y) : bool`--> Move to the given position, returns false if we can't go there.

`api.dockAt(stationId) : bool`--> Dock your ship to the station, returns false if you can't dock.

`api.stop() : bool`--> Stop all current actions, returns false if can't stop.


### Trading

`api.getSellList(stationId) : Array`--> Get the list of items wich are salable to the station.

`api.getBuyList(stationId) : Array`--> Get the list of items wich are sold by the station.

`api.buy(objectId, stationId, quantity) : bool`--> Buy an object to a station.

`api.sell(objectId, stationId, quantity) : bool`--> Sell an object to a station.

`api.canAffort(objectId, stationId, quantity) : bool` --> Returns true if you have enougth money to buy the object.


### Transportation

`api.canCarry(objectId, quantity) : bool`--> Return true if your cargohold is large enough to carry the object.

`api.give(objectId, quantity, recipientId) : bool` --> Transfert some wares to another agent or a station without asking money in return.


### Banking

`api.accountValue() : float` --> Return the current value of you account.

`api.requestLoan(amount, duration) : int`--> Ask a loan to the bank, returns the interests rate. The loan is refused if response is -1.

`api.makeLoan(amount, duration) : bool`--> Make a loan, you account is instantly credited by the amount. The loan charges are applied every hour.


## Example

See [this script](https://github.com/BlitzBanana/space-traders-2/blob/master/data/aiscripts/base.js) for an expamle.