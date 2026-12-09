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

Once per map, after [Map Start](../protocol075.md#map-start-075), the server
sends the [Teams packet](#sub-id-0-teams), and after
[State Data](../protocol075.md#state-data) one
[Scores packet](#sub-id-1-scores) with the target and every player and team
score not at `0`. It leaves out a packet that would carry only defaults.

The Teams packet goes before State Data and any
[Existing Player](../protocol075.md#existing-player) when the extension is
negotiated by then. Otherwise both packets go as soon as it is: a client
applies a Teams packet whenever it arrives. On negotiating the extension,
before any of its packets, a client sets every score and the target to `0`.

<!-- FIXME: a server that negotiates before it sends any Existing Player
     needs none of this; drop it once servers do. -->
When the extension is negotiated late, the correction is the server's
responsibility: if it sent the client an
[Existing Player](../protocol075.md#existing-player) with a team other than the
one that player is on, it sends that Existing Player again, with his team,
right after the Teams packet. A client replaces the player it had and shows no
join message.

During the game only the Scores packet is sent, when a score or the target
changes, and takes effect at once.

## Sub ID 0: Teams

Every team of the map, with its colour and name, and which of them the
scoreboard lists. Without one, the map has the base protocol's two teams, both
listed, with the colours and names of
[State Data](../protocol075.md#state-data). The server sends it once per map,
as the [Sequence](#sequence) says: teams do not change until the next Map
Start.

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

| Teams     | Game                                                                             | Listed entries |
|-----------|----------------------------------------------------------------------------------|----------------|
| `0`       | `SOLO`: no teams. Every player plays for themselves; the scoreboard is one list. | One, team `0`. |
| `1`–`254` | That many teams, `0` to `Teams`-1, each with its players and its score.          | `Teams`.       |

The unlisted teams follow, with the next ids, one entry each. There are at most
254 entries, teams `0` to `253`; `255` stays the spectators, as in the base
protocol. A server puts a player only on a team with an entry, or on `255`; a
client treats a player on any other team as on an unlisted team, with a colour
of its choosing.

The colours and names of the entries replace those of State Data, whichever
arrives first. A client that negotiates the extension accepts any count; how its
scoreboard lays out many teams is its own choice.

A name is encoded as a [Chat Message](../protocol075.md#chat-message) is: Code
Page 437, or UTF-8 behind the `0xff` prefix of UTF-8 Chat. It
may be empty and has no length limit; a client shows as much of it as it has
room for. Teams may share a colour or a name. Only `Teams` says who is a
teammate; a client does not infer `SOLO` from two teams looking alike.

### Joining a team

A player may join any listed team, or the spectators. A client offers them all
in its team menu, team `0` alone in `SOLO`, and asks for one with the base
protocol's [Existing Player](../protocol075.md#existing-player) or
[Change Team](../protocol075.md#change-team). Unlisted teams are the server's
to fill: a client does not offer them, and a server grants no request for one
or for a team without an entry, whoever asks. Where that player goes instead is
the server's choice.

### Unlisted teams

A player on an unlisted team is a player like any other: drawn, heard, hit and
in the kill feed. But the scoreboard leaves them out, and a client shows no join
message for a [Create Player](../protocol075.md#create-player) that puts them
on such a team and no leave message for their
[Player Left](../protocol075.md#player-left). A move to a listed team is shown
as any join, and a client always shows its own player's.

An unlisted team has scores as any other: a client keeps them and does not
show them.

### Clients without the extension

A client that did not negotiate the extension knows two teams. A server may
show it a map with more as two, sending it one of teams `0` and `1` for every
player. Otherwise the server keeps it on the spectators, sends it no World
Update and nothing about another player, does not let it join a team, and
tells it in chat to update. In `SOLO` such a client would see every player as a teammate,
so a server may hold it the same way.

### `SOLO`

The players on team `0` take its colour and nothing else: to each of them every
other player is an enemy, with no teammate name tag or map marker. An unlisted
team is still a team: its players are teammates. Who can hurt whom stays the
server's choice, as with any count.

## Sub ID 1: Scores

The target, and the scores that changed: all of them after State Data, as the
[Sequence](#sequence) says, and only the changed ones during the game.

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

A score the packet does not list keeps its value. A score belongs to a player
id: a client keeps the one it gets for an id it has not seen yet.

### Target

The score that wins: a team's, or in `SOLO` a player's. One target applies to
all of them. Every Scores packet carries it, so a server changes it by sending
one with no entry.

A client shows the target, or none at `0`, and never ends the game on it. The server decides the
win and announces it by its own means: this extension carries no win.

### Server-set scores

A client never changes a score itself, on
[Kill Action](../protocol075.md#kill-action) or any other packet. The server
sends every change. The scores in
[Existing Player](../protocol075.md#existing-player) and
[CTF State](../protocol075.md#ctf-state), and its capture limit, are ignored.

The score in Player Properties, extension `0x00`, is the same player score, its
32 bits read as signed: a server may send it either way, and a client keeps
whichever arrived last.

## Reset

[Player Left](../protocol075.md#player-left) clears that player's score.

[Map Start](../protocol075.md#map-start-075) clears every player and team score
and the target, and drops the Teams packet: the map is back to two listed teams
with State Data's colours and names. The [Sequence](#sequence) that follows
restores what the server still wants.

[Create Player](../protocol075.md#create-player) changes none of it: scores,
teams and target all survive a respawn.

See [Extensions](extension.md) for how the extension is negotiated.
