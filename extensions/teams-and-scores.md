# Teams and Scores

How many teams a map is played with, their colours and names, player and team
scores set by the server, and the score that wins.

| ------------: | ------------- |
| Extension ID: | `0x37`        |
| Packet ID:    | `0x77`        |
| Version:      | 1             |
| Type:         | `HAS_PACKETS` |

### Sub Packets:

| Sub ID | Name   | Direction        | Size     |
|--------|--------|------------------|----------|
| 0      | Teams  | Server -> Client | variable |
| 1      | Scores | Server -> Client | `7+5n`   |

## Sequence

A client joining, or reloading after [Map Start](../protocol075.md#map-start-075),
receives, in this order:

1. before the first [Existing Player](../protocol075.md#existing-player): the
   [Teams](#sub-id-0-teams);
2. the base protocol's Existing Player for every player, then
   [State Data](../protocol075.md#state-data);
3. after State Data: one [Scores](#sub-id-1-scores) with the target and every
   player and team score not at `0`.

The server leaves out a packet that would carry only defaults. A client that
holds packets back while the map loads keeps them in the order they arrived;
"before" and "after" above are that order. During the game only Scores is sent,
when a score or the target changes, and takes effect at once.

## Sub ID 0: Teams

How many teams the map is played with, and the colour and name of each. Without
one, the map has the base protocol's two teams, with the colours and names of
[State Data](../protocol075.md#state-data).

| Field Name    | Field Type | Example | Notes                            |
|---------------|------------|---------|----------------------------------|
| Packet ID     | UByte      | `0x77`  | Always `0x77`.                   |
| Sub Packet ID | UByte      | `0`     | Always `0` for this sub-packet.  |
| Teams         | UByte      | `3`     | See below.                       |
| Team entries  | Team[]     |         | `Teams` of them, team `0` first. |

Each team entry:

| Field Name | Field Type | Example | Notes           |
|------------|------------|---------|-----------------|
| Blue       | UByte      | `0`     |                 |
| Green      | UByte      | `0`     |                 |
| Red        | UByte      | `255`   |                 |
| Name       | String     | `"Red"` | NUL-terminated. |

| Teams     | Game                                                                             |
|-----------|----------------------------------------------------------------------------------|
| `0`       | `SOLO`: no teams. Every player plays for themselves; the scoreboard is one list. |
| `1`-`254` | That many teams, `0` to `Teams`-1, each with its players and its score.          |
| `255`     | Reserved for a later version: never sent. A client ignores the packet.           |

The extension supports up to 254 teams, `0` to `253`; `255` stays the
spectators. A client that negotiates it accepts any count from `0` to `254`.
How its scoreboard lays out many teams is its own choice.

The packet lists every team, `0` and `1` included, and their colours and names
replace those of State Data, which arrives later. In `SOLO` it has no entry, and
team `0` keeps the colour State Data gives it. A client ignores a Teams that
ends before its last entry.

A name is encoded as a [Chat Message](../protocol075.md#chat-message) is: Code
Page 437, or UTF-8 behind the `0xff` prefix of [UTF-8 Chat](utf-8-chat.md). It
is not limited to the 10 characters of State Data, and may be empty. Teams may
share a colour or a name. Only the count says who is a teammate; a client does
not infer `SOLO` from two teams looking alike.

Teams holds for the whole map: count, colours and names do not change until the
next Map Start. A client takes one only if it arrives between Map Start and
State Data, and ignores it otherwise.

This extension allows more than 32 players only when
[Player Limit](player-limit.md) is negotiated too. Without it the limit stays
the base protocol's 32, ids `0` to `31`, however many teams there are.

Every player is on one of the map's teams, or on `255` as a spectator. A client
treats a player on any other team as a spectator, but leaves them off the
scoreboard and shows no join or leave notification for them. Spectators on
`255` are the exception: their joins and leaves are shown as in the base
protocol. A server refuses a [Change Team](../protocol075.md#change-team) from
a client to a team the map does not have, leaving the player where they were.

Who can hurt whom stays the server's choice. In `SOLO` every player is on team
`0`, which gives them its colour and nothing else: a client treats every other
player as an enemy, with no teammate name tag or map marker, and team chat
reaches whom the server chooses.

Objectives stay the base protocol's, between teams `0` and `1`, so only a map
of two teams or more has them. A team past `1` holds no intel and captures no
territory, and in [CTF State](../protocol075.md#ctf-state),
[TC State](../protocol075.md#tc-state),
[Move Object](../protocol075.md#move-object) and
[Territory Capture](../protocol075.md#territory-capture) a team of `2` still
means neutral. In `SOLO` and with one team, the server still sends the CTF or TC
State the base protocol requires, with no territory in TC, but no
[Intel Pickup](../protocol075.md#intel-pickup),
[Intel Drop](../protocol075.md#intel-drop),
[Intel Capture](../protocol075.md#intel-capture),
[Territory Capture](../protocol075.md#territory-capture) or
[Progress Bar](../protocol075.md#progress-bar).

## Sub ID 1: Scores

The target, and the scores that changed: all of them after State Data, as the
[Sequence](#sequence) says, and only the changed ones during the game.

| Field Name     | Field Type | Example | Notes                                  |
|----------------|------------|---------|----------------------------------------|
| Packet ID      | UByte      | `0x77`  | Always `0x77`.                         |
| Sub Packet ID  | UByte      | `1`     | Always `1` for this sub-packet.        |
| Target         | LE Int     | `10`    | Signed. `0` or less: no target.        |
| Team Scores    | UByte      | `1`     | How many team entries follow.          |
| Team entries   | Entry[]    |         | `Team Scores` of them.                 |
| Player entries | Entry[]    |         | Every entry left, to the packet's end. |

Each entry:

| Field Name | Field Type | Example | Notes                 |
|------------|------------|---------|-----------------------|
| ID         | UByte      | `0`     | Team ID or Player ID. |
| Score      | LE Int     | `7`     | Signed, absolute.     |

A score the packet does not list keeps its value. A client ignores an entry for
a player it does not know or a team the map does not have, and a Scores that
ends inside an entry.

### Target

The score that wins: a team's, or in `SOLO` a player's. One target applies to
all of them. Every Scores carries it, so a server changes it by sending a Scores
with no entry.

A team or player reaches the target at a score at or above it. Every score
starts at `0`, so a target of `0` or less would be reached at once; it means
there is none instead. Until the first Scores there is none.

The capture limit in [CTF State](../protocol075.md#ctf-state) is ignored: a CTF
server sends its limit as the target.

A client shows the target and never ends the game on it. The server decides the
win and announces it as it does today: the winning flag of
[Intel Capture](../protocol075.md#intel-capture) in CTF, and its own means, such
as chat, otherwise. This extension carries no win.

### Server-set scores

A client never changes a score itself, on
[Kill Action](../protocol075.md#kill-action),
[Intel Capture](../protocol075.md#intel-capture),
[Territory Capture](../protocol075.md#territory-capture) or any other event. The
server sends every change. The scores in
[Existing Player](../protocol075.md#existing-player),
[CTF State](../protocol075.md#ctf-state) and
[Player Properties](player-properties.md) are ignored: this extension is the only
source of scores.

## Reset

[Player Left](../protocol075.md#player-left) clears that player's score.

[Map Start](../protocol075.md#map-start-075) clears every player and team score
and the target, and drops the Teams: the map is back to two teams with State
Data's colours and names. The [Sequence](#sequence) that follows restores what
the server still wants.

[Create Player](../protocol075.md#create-player) changes none of it: scores,
teams and target all survive a respawn.

See [Extensions](extension.md) for how the extension is negotiated.
