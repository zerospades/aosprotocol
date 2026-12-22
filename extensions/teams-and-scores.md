# Teams and Scores

How many teams a map is played with, their colours and names, player and team
scores set by the server, and the score that wins.

| ------------: | ------------- |
| Extension ID: | `0x37`        |
| Packet ID:    | `0x77`        |
| Version:      | 1             |
| Type:         | `HAS_PACKETS` |

### Sub Packets:

| Sub ID | Name   | Direction        | Size        |
|--------|--------|------------------|-------------|
| 0      | Teams  | Server -> Client | variable    |
| 1      | Scores | Server -> Client | `8+5n`      |

`n` is the team entries plus the player entries.

## Sequence

Once per map, when the extension is negotiated before the server sends
[State Data](../protocol075.md#state-data) or any
[Existing Player](../protocol075.md#existing-player):

1. After [Map Start](../protocol075.md#map-start-075), before State Data and
   any Existing Player: the [Teams packet](#sub-id-0-teams).
2. After State Data: a [Scores packet](#sub-id-1-scores) with the target and
   every score not at `0`.

During the game, the server sends a Scores packet each time a score or the
target changes.

A packet that would carry only defaults is not sent. The server does not hold
back State Data or Existing Player to wait for negotiation.

On negotiating the extension, a client sets every score and the target to `0`.

### Late negotiation

When the extension is negotiated later in the map, the server sends the Teams
packet on negotiation, and the Scores packet after it and after State Data.
Teams still do not change until the next Map Start; a client applies the Teams
packet at whatever point of the map it arrives.

Right after the Teams packet, the server sends an Existing Player for every
player the client has on a team other than that player's. The client replaces
the player and shows no join message.

## Sub ID 0: Teams

Every team of the map, with its colour and name. Without this packet the map
has two listed teams, with State Data's colours and names.

| Field Name     | Field Type | Example | Notes                                 |
|----------------|------------|---------|---------------------------------------|
| Packet ID      | UByte      | `0x77`  | Always `0x77`.                        |
| Sub Packet ID  | UByte      | `0`     | Always `0` for this sub-packet.       |
| Teams          | UByte      | `2`     | Teams on the scoreboard. `0`: `SOLO`. |
| Unlisted Teams | UByte      | `1`     | Teams off the scoreboard.             |
| Team entries   | Team[]     |         | Listed teams first, from team `0`.    |

Each team entry:

| Field Name | Field Type | Example | Notes           |
|------------|------------|---------|-----------------|
| Blue       | UByte      | `0`     |                 |
| Green      | UByte      | `0`     |                 |
| Red        | UByte      | `255`   |                 |
| Name       | String     | `"Red"` | NUL-terminated. |

| Teams     | Game                                                        | Listed entries |
|-----------|-------------------------------------------------------------|----------------|
| `0`       | `SOLO`: every player for themselves; one scoreboard list.   | One, team `0`. |
| `1`–`254` | Teams `0` to `Teams` − 1, each with its players and score.  | `Teams`.       |

- The unlisted teams follow the listed ones, with the next ids.
- There are at most 254 entries, teams `0`–`253`. `255` is the spectators.
- The server puts players only on a team with an entry, or on `255`. A client
  treats any other id as an unlisted team, with a colour of its choosing.
- The entries replace State Data's colours and names, whichever arrives first.
- A client ignores a Teams packet with more than 254 entries. How its
  scoreboard lays out many teams is its choice.

A name is encoded as a [Chat Message](../protocol075.md#chat-message): Code
Page 437, or UTF-8 behind the `0xff` prefix of UTF-8 Chat. Names may be empty
or shared, as may colours. A name has no length limit; where a client cuts it
is its choice. Only `Teams` says who is a teammate.

### Joining a team

A client offers every listed team and the spectators, team `0` alone in
`SOLO`, and asks with [Existing Player](../protocol075.md#existing-player) or
[Change Team](../protocol075.md#change-team). The server refuses a team that is
unlisted or has no entry. As in the base protocol, it may refuse any other
request, such as one for a full team. Where a refused player goes is the
server's choice.

### Unlisted teams

A player on an unlisted team is drawn, heard, hit and in the kill feed like
any other. The scoreboard leaves them out, and a client shows no join or leave
message for them. A move to a listed team, and the client's own player, are
announced as usual.

### Clients without the extension

The server either:

- shows the map as two teams, sending one of teams `0` and `1` for every
  player; or
- keeps the client on the spectators, sends it no World Update and no other
  player, refuses its team requests and tells it in chat to update.

In `SOLO` such a client would see every player as a teammate; the server may
hold it the same way.

### `SOLO`

The players of team `0` take its colour only: every other player is their
enemy, with no teammate name tag or map marker. Players of an unlisted team
are still teammates. Who can hurt whom is the server's choice.

## Sub ID 1: Scores

The target and changed scores.

| Field Name     | Field Type | Example | Notes                           |
|----------------|------------|---------|---------------------------------|
| Packet ID      | UByte      | `0x77`  | Always `0x77`.                  |
| Sub Packet ID  | UByte      | `1`     | Always `1` for this sub-packet. |
| Target         | LE UInt    | `10`    | `0`: no target.                 |
| Team Scores    | UByte      | `1`     | How many team entries follow.   |
| Player Scores  | UByte      | `2`     | How many player entries follow. |
| Team entries   | Entry[]    |         | `Team Scores` of them.          |
| Player entries | Entry[]    |         | `Player Scores` of them.        |

Each entry:

| Field Name | Field Type | Example | Notes                 |
|------------|------------|---------|-----------------------|
| ID         | UByte      | `0`     | Team ID or Player ID. |
| Score      | LE Int     | `7`     | Signed, absolute.     |

- A score not listed keeps its value.
- A client ignores an entry for id `255`.
- A player score belongs to the id, even one the client has not seen yet.
- The target is the score that wins, a team's or in `SOLO` a player's. A
  client shows it and never ends the game on it; the server decides and
  announces the win. A packet with no entry changes only the target.
- A client never changes a score itself. It ignores the scores in Existing
  Player and [CTF State](../protocol075.md#ctf-state), and the capture limit.
- The score in Player Properties, extension `0x00`, is the same player score,
  read as signed. The last one received wins.

## Reset

- [Player Left](../protocol075.md#player-left) clears that player's score.
- [Map Start](../protocol075.md#map-start-075) clears every score and the
  target, and drops the Teams packet. The [Sequence](#sequence) restores them.
- [Create Player](../protocol075.md#create-player) changes none of it.

See [Extensions](extension.md) for how the extension is negotiated.
