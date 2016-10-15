**Contents**
* [Event API](#event-api)
  * [Server Events](#server-events)
    * [monster_added](#monster_added)
    * [player_moved](#player_moved)
  * [Client Events](#client-events)
    * [player_movement](#player_movement)
* [Neteria API](#neteria-api)
  * [Autodiscover](#autodiscover)
  * [Register](#register)
  * [Event](#event)
  * [Server Notify](#server-notify)

# Event API

This section lists all of the possible Tuxemon events that can be sent with their parameters.

## Server Events

Server events are events that are sent from the server to the client to notify the client of something that happened in the game. This section contains a list of all the possible Tuxemon server events.

### player_moved
Notifies the client that a player has moved to a tile.

#### **Parameters:**

| Parameter | Type     | Description |
| -------- | -------- | -------- |
| player   | str   | Name of the player who moved. |
| map    | str   | Name of the map the player is on. |
| tile_position | list | A list of [x, y] tile position that the player moved to. |
| direction | str | Direction that the player moved from their original position. |

#### **Example**

    {
        "euuid": "7f1d43b0-67ea-11e4-9803-0800200c9a66", 
        "method": "NOTIFY", 
        "event_data": {
            "player": "someguy", 
            "event_type": "player_moved", 
            "map": "map1.tmx",
            "tile_position": [4, 8],
            "direction": "up"
        }
    }


### monster_added
Adds a monster to a player's party.

#### **Parameters:**

| Parameter | Type     | Description |
| -------- | -------- | -------- |
| monster   | str   | Name of the monster being added. |
| player    | str   | Name of the player who received the monster. |

#### **Example**

    {
        "euuid": "7f1d43b0-67ea-11e4-9803-0800200c9a66", 
        "method": "NOTIFY", 
        "event_data": {
            "player": "someguy", 
            "event_type": "monster_added", 
            "monster": "Fruitera"
        }
    }


## Client Events

Client events are events that are sent from the client to the server to try and do something in the game. This section contains a list of all the possible Tuxemon client events.

### player_movement
Notifies the server that a player has moved.

#### **Parameters:**

| Parameter | Type     | Description |
| -------- | -------- | -------- |
| direction | str | Direction that the player moved from their original position. |

#### **Example**

    {
        "euuid": "7f1d43b0-67ea-11e4-9803-0800200c9a66", 
        "method": "CLIENT_EVENT", 
        "event_data": {
            "event_type": "player_movement", 
            "direction": "up"
        }
        "auth": ...
    }


