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

`api.dockAt(stationId) : bool`--> dock your ship to the station, returns false if you can't dock.

### Trading

`api.proposeDeal(objectId, recipientId, quantity) : bool`--> Propose a deal to a station or another agent.

`api.requestDeal(objectId, recipientId, quantity) : bool`--> Request a deal to a station or another agent.

`api.buy(objectId, recipientId, quantity) : bool`--> Buy an object to a station or another agent.

`api.sell(objectId, recipientId, quantity) : bool`--> Sell an object to a station or another agent.

`api.canAffort(objectId, quantity) : bool` --> Returns true if you have enougth money to buy the object.


### transportation

`api.canCarry(objectId, quantity) : bool`--> Sell an object to a station or another agent.


### banking

`api.accountValue() : float` --> Return the current value of you account.

`api.requestLoan(amount, duration) : int`--> Ask a loan to the bank, returns the interests rate. The loan is refused if response is -1.

`api.makeLoan(amount, duration)`--> Make a loan, you account is instantly credited by the amount. The loan charges are applied every hour.


## Example

See [this script](https://github.com/BlitzBanana/space-traders-2/blob/master/data/aiscripts/base.js) for an expamle.