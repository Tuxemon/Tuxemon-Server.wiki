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


# Neteria API

Neteria networking uses a simple UDP JSON API to communicate between client and server. If you wish to develop your own Neteria client that can communicate with a Neteria server, you can use the following API to do so.

## Client

### Autodiscover

To discover Neteria servers on the local network, you can send an autodiscover request to the broadcast address and listen for responses. The response will let you know the IP and port to contact the Neteria server on.

![asteria-autodiscover](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/98671d9403/asteria-autodiscover.png)

#### **Request**

| Property | Type     | Description |
| -------- | -------- | -------- |
| method   | string   | The method of the request. Should be set to **"OHAI"**. |
| cuuid    | string   | The client's [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier). |
| version  | string   | A string of the client version number. This can be used on the server side to process requests differently for different client versions.

*Example*

    {"method": "OHAI", "cuuid": "adca9750-67e3-11e4-9803-0800200c9a66", "version": "1.0"}

#### **Response**

The server will respond with its version. You can then use the request's originating address to determine the server's address to send a subsequent register request.

*Example*

    {"method": "OHAI Client", "version": "1.0"}


### Register

All Neteria clients must be registered to a server before they can start sending events. To register with an Neteria server, send the following JSON request:

![asteria-register](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/e0d9bc9f71/asteria-register.png)

#### **Request**

| Property | Type     | Description |
| -------- | -------- | -------- |
| method   | string   | The method of the request. Should be set to **"REGISTER"**. |
| cuuid    | string   | The client's [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier). |
| version  | string   | A string of the client version number. This can be used on the server side to process requests differently for different client versions.

*Example*

    {"method": "REGISTER", "cuuid": "adca9750-67e3-11e4-9803-0800200c9a66", "version": "1.0"}

#### **Response**

Success:

    {"method": "OK REGISTER"}

Failure:

    {"method": "BYE REGISTER"}


### Event

After the client has successfully registered with the Neteria server, you can send events to it. Since the client is inherently not trusted by the server, *all* event requests are sent to the Neteria server's judiciary "middleware" to determine if the event is LEGAL or not.

![asteria-event](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/d93b6a825e/asteria-event.png)

#### **Request**

| Property | Type     | Description |
| -------- | -------- | -------- |
| method   | string   | The method of the request. Should be set to **"EVENT"**. |
| cuuid    | string   | The client's [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier). |
| euuid    | string   | The event's [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier). Each event should have an event ID associated with it so it can be kept track of locally. |
| event_data | any    | The arbitrary event data that you wish to send to the server. This data will be passed through the server's judicial middleware to determine if the event was legal or not. |
| timestamp | string | A string of the [datetime.datetime.now()](https://docs.python.org/2/library/datetime.html#datetime.datetime.now). |
| retry | integer | The current retry attempt.
| priority | string | Whether or not the client should wait for a legality response from the server before executing its event locally. A "normal" priority event should wait for a response, whereas a "high" priority event should not wait for the server, but rollback or correct its action if the event was declared "ILLEGAL" by the server. |

*Example*

    {"method": "EVENT", 
    "cuuid": "adca9750-67e3-11e4-9803-0800200c9a66", 
    "euuid": "2377d640-67e7-11e4-9803-0800200c9a66", 
    "event_data": {"KDOWN": "UP"},
    "timestamp": "2014-11-09 00:06:37.011000",
    "retry": 0,
    "priority": "normal"}

#### **Response**

Legal:

    {"method": "LEGAL", "euuid": "2377d640-67e7-11e4-9803-0800200c9a66", "priority": "normal"}

Illegal:

    {"method": "ILLEGAL", "euuid": "2377d640-67e7-11e4-9803-0800200c9a66", "priority": "normal"}

Not registered:

    {"method": "BYE EVENT", "data": "Not registered"}

#### **Confirmation**

After receiving a "LEGAL" or "ILLEGAL" response from the server, you **must** send back a **"OK EVENT"** confirmation message indicating that the client received the response.

*Example*

    {"cuuid": "adca9750-67e3-11e4-9803-0800200c9a66", "method": "OK EVENT", "euuid": "2377d640-67e7-11e4-9803-0800200c9a66"}


### Server Notify

When a client is registered, it may receive a message with the "NOTIFY" method from the server. A "NOTIFY" method is identical to the "EVENT" method, except it is only used to send data from the **server** to the **client**. Since all messages that come from the server are LAW, there is no need to pass "NOTIFY" messages through a judiciary middleware.

![asteria-notify](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/beacab8e4e/asteria-notify.png)

#### **Response**

    {"method": "NOTIFY", "event_data": {"YOU ARE DEAD": True}, "euuid": "7f1d43b0-67ea-11e4-9803-0800200c9a66"}

#### **Confirmation**

After receiving a "NOTIFY" message from the server, you **must** send back a **"OK NOTIFY"** confirmation message indicating that the client received the response.

*Example*

    {"method": "OK NOTIFY", "euuid": "7f1d43b0-67ea-11e4-9803-0800200c9a66", "cuuid": "adca9750-67e3-11e4-9803-0800200c9a66"}


# Architecture
![packages_neteria](https://git.tuxemon.org:3000/uploads/neteria/neteria/6300bbf7f6/packages_neteria.png)
![classes_neteria](https://git.tuxemon.org:3000/uploads/neteria/neteria/179192cd9b/classes_neteria.png)
