A simple Jackbox ripoff... but better... kinda.

Jackbox games are great fun for small to large groups. It is frequently the go-to party game. These games all follow one simple pattern: the game is shown on the computer screen, and everyone uses their phones as controllers. However, the existing system has some issues. Playing while social distancing can be difficult. Everyone needs to see the computer screen to play, which means the screen needs to be shared in order for others to join in. Additionally, when starting a new game, everyone has to join a new room, which can become irritating.

Jillcube (name subject to change) is a simple implementation of this same pattern (using phones to play the game), but is a free website where anyone can create or join a room. Once in a room, users can choose if their device is a screen or controller. This way, when social distancing, anyone can bring up the game screen on their own instead of having to join a screen share. Plus, when switching between games, the room will remain open, and users will not be required to rejoin, making for a much more pleasant experience.

# Games

* [Werewolf Rules](https://playwerewolf.co/pages/rules) - The classic game, except every gets clues about people so they can actually narrow it down.
* Clue - Basically the board game without the board.
* If..Then - Everyone writes a "What if?" questions, then it is randomly given to someone else to answer. Then the question and answer pairs are shuffled and everyone reads one. The results can be hilarious.
* Taskmaster - Based on the hilarious UK TV series [Taskmaster](https://www.youtube.com/channel/UCT5C7yaO3RVuOgwP8JVAujQ), every round someone is assigned as the Taskmaster and chooses a random task for everyone else to complete. The Taskmaster then gives everyone points based on their performance.
* Fibbage - Shameless ripoff of the Jackbox game. People are given a word and they have to define it or are given a question and have to answer it. Then everyone’s responses are shown along with the actual answer and they all guess which one is correct. If your response is chosen, you get points. If you guess the right answer, you get points. Otherwise you get nothing.
* Sudoku - Everyone is solving the same sudoku puzzle. The first person to get a number correct gets a point, and everyone is shown the number. If someone gets a number wrong, they lose a point and the wrong try is also shown to everyone.
* Simon Says - Coop: everyone has their own button, everyone works as a team to enter the pattern correctly and see how long they can go. Competitive: everyone has the same buttons and they see who can last the longest.
* Fluxx - Some sort of adaptation of the card game Fluxx. People play New Rules, Goals, Keepers, or Actions. As New Rules are added, everyone must abide by them. You win by meeting a Goal, which typically require you obtaining the right Keepers.
* Drawful / Pictionary - Need I say more?
* Catchphrase - The classic game of trying to get your teammates to say a word or phrase, but you can't say what it is.
* Enigma - Something based on cryptography.

# Team Members
* Trevin Avery
* Teran Peterson
* Taylor Nielson
* Sam Johnson
* Dave Nuttall

# Deliverables
1. [Jillcube Wiki](https://github.com/cs428TAs/w2021/wiki/Jillcube)<br>
2. [Org Chart](https://drive.google.com/file/d/17XBQDGPoZ8UMaGfG_9jTbg8kxYfNNQjL/view?usp=sharing)<br>
2.1 [Org Chart Duties](https://docs.google.com/document/d/1h-CaMeBKDUBUzbQEA4ZxB3wsnv6m3AoVcAwodeCpLMo/edit?usp=sharing)
3. [Requirements](https://docs.google.com/document/d/1uakfUdD5GRM6iuMaZ8KLme-WYmtODe508yJfScfl9ZQ/edit?usp=sharing)
4. [Gantt Chart](https://drive.google.com/file/d/1Shz9cTH1K3imRLcAkT6Ifnm2EzXXd0sX/view?usp=sharing)<br>
4.1 [Pert Chart](https://drive.google.com/file/d/1HKFzbd3ZtC3aWMcb5SLcDdBfRHidRoPd/view?usp=sharing)
5. [Architecture](#architecture)<br>
6. [Test Plan](https://docs.google.com/document/d/1JFjYt0xhB113wrZrZet2XzPgTHWCBALYy5CCoGxLO5k/edit)


# Status Reports
Feb 05 [Status Report](https://docs.google.com/spreadsheets/d/1TARoWFVEMIBz6pp4qIR0ikz_GBFQ0f8hQrQuYRAPSnU/edit?usp=sharing)<br>
Feb 12 [Status Report](https://docs.google.com/spreadsheets/d/1tIeF10GJnv5Dw8oBv-mYcbF54PUb0PivWM8ykl6MiP4/edit?usp=sharing)<br>
Feb 19 [Status Report](https://docs.google.com/spreadsheets/d/1JvijdbKOhd5n2VqOmeq7FGD4dk5-XyuiupZ_kEYJmIM/edit#gid=689945356)<br>
Feb 26 [Status Report](https://docs.google.com/spreadsheets/d/1ibyd_FVfl8e2xs9Xfr-cayoGduJs8xZ3AvCAoqjfq10/edit?usp=sharing)<br>
Mar 5 [Status Report](https://docs.google.com/spreadsheets/d/1VZC4FltfxDQN40F6am66oRlsCGiZ-E3FxtXZ5zG5OqE/edit?usp=sharing)<br>
Mar 12 [Status Report](https://docs.google.com/spreadsheets/d/1CbRz-N5u-FzKzklJ1k8xNTXMqZOxR6A_23fcRLBEMkc/edit?usp=sharing)<br>
Mar 19 [Status Report](https://docs.google.com/spreadsheets/d/1Do42OvvmWMYp2Yvaetd6DQyD_EiVdKmib-7YcQJVG2I/edit?usp=sharing)<br>
Mar 26 [Status Report](https://docs.google.com/spreadsheets/d/1cMmPcCsFKtNwyJa2XnJDdO_vVOocWrOZhStFJmJiZuM/edit?usp=sharing)<br>
April 2 [Status Report](https://docs.google.com/spreadsheets/d/1O-ICb4oNjAcovx4KXcBM4AJ1JwYSfY0u-uRhAoG3Cp0/edit?usp=sharing)<br>
April 9 [Status Report](https://docs.google.com/spreadsheets/d/1C-_42Yu6kYnQSjjqwvHSqgEu03VZIduKve-WiYTSjwA/edit?usp=sharing)

# Architecture

The site is running in a Node.js server hosted on Heroku. This server provides all frontend and backend services. Currently, there is only one server that runs as needed, but the system can be scaled to run on multiple servers behind a load balancer.

The frontend is built using the Vue.js framework.

# File structure

This is the file structure for each game (here showing an example for `Werewolf`). Other files exist in the root and src directories, but they are omitted for brevity. This structure allows consistency across all games and easily maintainable scoping of components and assets.

```
src/
  room-api.js
  action-api.js
  main.js
  games/
    werewolf/
      config.json
      action-api.js
      assets/
        banner.png
      components/
        custom-component.vue
      views/
        presenter.vue
        controller.vue
```

# config.json

The `config.json` file provides a location to store important meta information about a game. By placing this information here, it can easily be maintained with the game, and each game can be customized as needed.

```javascript
{
  "name": "Werewolf", /* the actual name to use in the game list */
  "description": "This is a basic description of the game for the game list.",
  "banner": "./assets/banner.png", /* the image used as the banner in the game list */
  "presenter": "./views/presenter.vue", /* the entry point for the presenter */
  "controller": "./views/controller.vue", /* the entry point for the controller */
  "min-players": 3,
  "max-players": 12,
}
```

# Room API (AJAX)

This is the REST style API for creating, joining, and leaving rooms. It will primarily be accessed via AJAX.

```
jillcube.com/api/
  create, POST, {session-id}            /* creates a new room with a random room code */
  join,   POST, {session-id, room-code} /* adds user to existing room if it exists */
  leave,  POST, {session-id}            /* removes user from room, notifies server so it doesn't wait for timeout before kicking user */
```

# Action API (WebSockets)

This is the JSON structure that will be used to communicate via websockets to manage all events that may occur after a player has entered a room.

## JSON Messaging Format

This is the general format for a JSON object to be passed via this API. In the following sections, the possible values for `action` and `options` will be enumerated.

```javascript
{
  "user-type": "presenter | controller | both",
  "action-type": "general | game",
  "action": "something-to-do",
  "options": {
    "param-1": "value-1",
  }
}
```

## General Actions

General actions are those actions that take place outside of any game. This includes actions that update the player list or a player's details, or actions that vote for or start a game.

### Player

`add-player`: Adds a player to the player list.

```javascript
{
  ...
  "action": "add-player",
  "options": {
    "source": "player-id", /* required for server->client */
    "display-name": "display-name",
  }
}
```

`remove-player`: Removes a player to the player list.

```javascript
{
  ...
  "action": "remove-player",
  "options": {
    "source": "player-id", /* required for server->client */
  }
}
```

`update-player-name`: Updates a player's name in the player list.

```javascript
{
  ...
  "action": "update-player-name",
  "options": {
    "source": "player-id", /* required for server->client */
    "display-name": "display-name",
  }
}
```

### Role

`update-role`: Updates a player's role as either `presenter`, `controller`, or `both`.

```javascript
{
  ...
  "action": "update-role",
  "options": {
    "source": "player-id", /* required for server->client */
    "role": "presenter | controller | both",
  }
}
```

### Vote

`vote`: Sets the current player's vote for a game, or updates another player's vote in the game list.

```javascript
{
  ...
  "action": "vote",
  "options": {
    "source": "player-id", /* required for server->client */
    "game": "game-id",
  }
}
```

### Game

`update-game`: Only the host can update the selected game. If updated to a `game-id`, all players (including host) receive response from server with the `game-id`. If it is `none`, then return to the game list, ending the current game if it has started.

```javascript
{
  ...
  "action": "update-game",
  "options": {
    "game": "game-id | none",
  }
}
```

### Controllers

`update-controller`: Updates whether a controller is active or not. The player list will indicate which players are currently active. When a player's status changes, it should update a total number of active controllers to show whether or not there are the right number of players for a given game.

```javascript
{
  ...
  "action": "update-controller",
  "options": {
    "source": "player-id", /* required for server->client */
    "active": "true | false",
  }
}
```

### Host

`update-host`: Updates who the current host is. If the sender is the current host, the new host is switched immediately. If the sender is not the host, this event is forwarded to the host as a request asking for control. If accepted, the host will then send this action again.

Note: If the host times out or leaves the room, a new host should be chosen and the update should be send with this action.

```javascript
{
  ...
  "action": "update-host",
  "options": {
    "target": "player-id",
  }
}
```

## Werewolf Actions

`update-state`: Updates the current play state of the game.

```javascript
{
  ...
  "action": "update-state",
  "options": {
    "state": "initial | day | night | over",
  }
}
```

`player-death`: Indicates which player has died after the game state changed between day and night. If the target is `none`, that means there was no death (likely due to a died vote).

```javascript
{
  ...
  "action": "player-death",
  "options": {
    "target": "player-id | none",
    "cause": "werewolf | villagers",
  }
}
```

### Roles

All role based actions begin with the role name (i.e. `villager-` or `werewolf-`) followed by the unique action for that role's abilities.


`update-role`: Updates a player's role (i.e. villager, werewolf, seer, etc.).

```javascript
{
  ...
  "action": "update-role",
  "options": {
    "target": "player-id",
    "role": "role",
  }
}
```

### Role: Villager

`villager-vote`: Sets the player's vote for who the villagers should kill. If `target` is `none`, they chose not to vote for anyone.

```javascript
{
  ...
  "action": "villager-vote",
  "options": {
    "source": "player-id", /* the player that is voting */
    "target": "player-id | none", /* the player they voted for */
  }
}
```

### Role: Werewolf

`werewolf-vote`: Sets the player's vote for who the werewolves should kill. If `target` is `none`, they chose not to vote for anyone.

```javascript
{
  ...
  "action": "werewolf-vote",
  "options": {
    "source": "player-id", /* the player that is voting */
    "target": "player-id | none", /* the player they voted for */
  }
}
```

### Role: Seer

`seer-peek`: Requests to see if `target` is a werewolf. The server responds with the same action indicating the result.

```javascript
{
  ...
  "action": "seer-peek",
  "options": {
    "target": "player-id",
    "werewolf": "true | false", /* required for server->client */
  }
}
```

# Notes

Node will create a session id stored in a cookie when a user first visits any page of the website. This id will be used as the unique identifier for storing and utilizing any associated websocket. Maybe we can use this as player-id, or we should make a room specific unique id for each player so the session ids are not shared with other players.

We cannot trust a player-id received from a player because we don't want them to update other players' info. The server must verify or insert the player-id of the player that sent the request.

Only controllers (including the "both" option) can be hosts. The first controller to join a room will be made the host.