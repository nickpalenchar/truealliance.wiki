

### `"updatePlayers"`

**When is it used?**

Whenever a player enters the room and the server responds with the updated data.

**What should be sent?**

The updated array of players.

**What should update?**

All other agents should update their `room.players` state with the new data.

### `"removePlayer"`

**When is it used?**

Whenever a player leaves the room.

**What should be sent?**

The _id of the player as a string.

**What should update?**

All other agents should filter out the element in `room.players' that match the received _id.


