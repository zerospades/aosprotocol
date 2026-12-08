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
| 1      | Scores | Server -> Client | `8+5n`   |

## Sequence

A client joining, or reloading after [Map Start](../protocol075.md#map-start-075),
receives, in this order:

1. before the first [Existing Player](../protocol075.md#existing-player): the
   [Teams packet](#sub-id-0-teams);
2. the base protocol's Existing Player for every player, then
   [State Data](../protocol075.md#state-data);
3. after State Data: one [Scores packet](#sub-id-1-scores) with the target and
   every player and team score not at `0`.

The server leaves out a packet that would carry only defaults. A client that
holds packets back while the map loads keeps them in the order they arrived;
"before" and "after" above are that order. During the game only the Scores
packet is sent, when a score or the target changes, and takes effect at once.

## Sub ID 0: Teams

Which teams the scoreboard lists, and the colour and name of each. Without one,
it lists the base protocol's two teams, with the colours and names of
[State Data](../protocol075.md#state-data). The server sends it once per map,
in step 1 of the [Sequence](#sequence).

| Field Name    | Field Type | Example | Notes                           |
|---------------|------------|---------|---------------------------------|
| Packet ID     | UByte      | `0x77`  | Always `0x77`.                  |
| Sub Packet ID | UByte      | `0`     | Always `0` for this sub-packet. |
| Teams         | UByte      | `3`     | `0`–`254`, see below.           |
| Team entries  | Team[]     |         | Team `0` first, see below.      |

Each team entry:

| Field Name | Field Type | Example | Notes           |
|------------|------------|---------|-----------------|
| Blue       | UByte      | `0`     |                 |
| Green      | UByte      | `0`     |                 |
| Red        | UByte      | `255`   |                 |
| Name       | String     | `"Red"` | NUL-terminated. |

| Teams     | Game                                                                             | Entries        |
|-----------|----------------------------------------------------------------------------------|----------------|
| `0`       | `SOLO`: no teams. Every player plays for themselves; the scoreboard is one list. | One, team `0`. |
| `1`–`254` | That many teams, `0` to `Teams`-1, each with its players and its score.          | `Teams`.       |

The teams with an entry are the listed teams. Their colours and names replace
those of State Data, which arrives later. A client that negotiates the
extension accepts any count; how its scoreboard lays out many teams is its own
choice.

A name is encoded as a [Chat Message](../protocol075.md#chat-message) is: Code
Page 437, or UTF-8 behind the `0xff` prefix of [UTF-8 Chat](utf-8-chat.md). It
may be empty and has no length limit; a client shows as much of it as it has
room for. Teams may share a colour or a name. Only the count says who is a
teammate; a client does not infer `SOLO` from two teams looking alike.

### Unlisted teams

Team `255` stays the spectators, as in the base protocol. A player on any other
team without an entry is a player like any other: drawn, heard, hit and in the
kill feed. But the scoreboard leaves them out, and a client shows no join
message for a [Create Player](../protocol075.md#create-player) that puts them
on such a team and no leave message for their
[Player Left](../protocol075.md#player-left).

Unlisted teams `0` and `1` keep the colour and name of State Data; any other
gets a colour and name of the client's choosing.

### `SOLO`

The players on team `0` take its colour and nothing else: a client treats every
other player as an enemy, with no teammate name tag or map marker. Who can hurt
whom stays the server's choice, as with any count.

### Objectives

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

A score the packet does not list keeps its value. A client ignores an entry for
a player it does not know.

### Target

The score that wins: a team's, or in `SOLO` a player's. One target applies to
all of them. Every Scores packet carries it, so a server changes it by sending
one with no entry.

A team or player reaches the target at a score at or above it. With no target,
the capture limit of [CTF State](../protocol075.md#ctf-state) applies in CTF,
and nothing in TC.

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
[Existing Player](../protocol075.md#existing-player) and
[CTF State](../protocol075.md#ctf-state) are ignored.

The score in [Player Properties](player-properties.md) is the same player score:
a server may send it either way, and a client keeps whichever arrived last.

## Reset

[Player Left](../protocol075.md#player-left) clears that player's score.

[Map Start](../protocol075.md#map-start-075) clears every player and team score
and the target, and drops the Teams packet: the scoreboard is back to two teams
with State Data's colours and names. The [Sequence](#sequence) that follows
restores what the server still wants.

[Create Player](../protocol075.md#create-player) changes none of it: scores,
teams and target all survive a respawn.

See [Extensions](extension.md) for how the extension is negotiated.
