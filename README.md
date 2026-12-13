<img src="docs/logo.png" alt="VoteFiesta" width="160" align="right">

# VoteFiesta

**Vote Party with Pinata and events for Java and Bedrock**, Paper and Folia. Votes from your voting sites fill a
counter (73/100). At the goal, a real event starts for everyone, in the same place: a pinata to hit, a rain of loot,
a boss to beat together, a treasure hunt or a quiz. The events are the same on Java and on Bedrock (Geyser), with the
same chances for a player on a phone.

Nothing starts at a restart unless a party was won by votes. A vote for an offline player is given at the next join.
A network of servers shares one counter in MySQL or MariaDB. Every party and every reward is written to the database
before it is given. VoteFiesta works with VotingPlugin (it keeps the vote rewards, VoteFiesta runs the party) or alone,
with its own Votifier receiver.

> **Status:** version 1.0.0: free edition on [SpigotMC](https://www.spigotmc.org/resources/votefiesta-free-vote-party-pinata-java-bedrock.141437/)
> and [CurseForge](https://www.curseforge.com/minecraft/bukkit-plugins/votefiesta-free), and in
> [Releases](../../releases/latest); full edition on [Payhip](https://payhip.com/b/2tPa5).

## What buyers of other vote party plugins complain about

| Complaint | What VoteFiesta does |
|---|---|
| The pinata starts at every restart | A restart with no party due starts nothing. A party won by votes and not played yet starts after the restart, with a new countdown. A party cut by a crash is closed and listed in `/vf pending` |
| Offline voting does not work | The vote waits in the database and is given at the next join, on any server of the network |
| No Bedrock | Same events, native forms (quiz, `/vote`, join button), particles instead of the glow Geyser does not show. Votes for Bedrock names (Floodgate prefix, linked accounts) are found |
| No MySQL, no network | One MySQL or MariaDB database for all servers: one counter, one party per goal, one reward per vote |
| Author gone, no config example | Commented config, ready rewards (OmniCrates keys, Vault, LuckPerms), a [wiki](../../wiki), GitHub issues |

## Editions

The pinata, the delivery box, the crash recovery and Folia are never limited in the free edition. The free edition
starts with `/vf start`, or from a command of another plugin.

| | Free | Full (8.99 USD) |
|---|---|---|
| Pinata, all its settings | yes | yes |
| `/vf start`, `/vf stop`, `/vf pending`, `/fiesta claim` | yes | yes |
| Crash recovery, delivery box, Folia | yes | yes |
| Drop party, boss, treasure hunt, quiz | no | yes |
| Vote counter and goal (fixed or growing), `/vf addvote`, `/vf setcount` | no | yes |
| Built-in Votifier receiver (v1, v2), NuVotifier and VotingPlugin bridges | no | yes |
| Reward of each vote, offline votes | no | yes |
| Bedrock identity of votes | no | yes |
| `/vote` menu and Bedrock form | no | yes |
| Only recent voters win rewards | no | yes |
| Network: shared counter, `event-servers`, `event-mode`, `/fiesta join` | no | yes |
| Storage | SQLite | SQLite or MySQL/MariaDB |
| PlaceholderAPI | no | yes |
| Languages | server language | each player's game language |

In the free edition, `/vf start boss` (or `drop`, `hunt`, `quiz`) answers with a line pointing to the full edition, and
`storage.type: mysql` is refused with a warning (SQLite is used).

## Events

| Event | Edition | What players do |
|---|---|---|
| `pinata` | free | hit a mob together; its life is the number of hits. Rewards per hit, at the last hit and at the break |
| `drop` | full | pick up items that fall around a point for 45 s; weighted loot table, cap per player |
| `boss` | full | beat a tough mob together; damage counted per player, ranking, rewards by rank and participation, two phases |
| `hunt` | full | find chests (or heads) hidden on registered spots; the first to click wins each one |
| `quiz` | full | answer 5 questions from `quiz.yml`; chat click on Java, form on Bedrock, typing works too |

How the event of a party is chosen: `fixed`, `rotation` or `weighted` (`selection` in `config.yml`). A party waits for
`min-players` players on the event server, then a countdown (60 s) in boss bar and titles. One event at a time per
server; another goal reached meanwhile waits its turn.

## Java and Bedrock

- Bedrock players are detected by Floodgate (or Geyser on the same server). Forms need Floodgate or Geyser on the
  server; without them everyone gets the chat.
- The pinata has a colored glow on Java and particles on Bedrock (Geyser does not show the glow). Its size (`scale`
  1.5) is seen and hit by finger on a phone.
- The quiz shows a form with one button per answer; the answer time is written in the form title.
- `/vote` shows a form with one button per site. A browser cannot be opened from Bedrock, so the button shows the
  address to type (see the [Bedrock page](../../wiki/Bedrock)).
- Hits are limited to 4 per second and per player: an autoclicker wins nothing more, and a Bedrock latency of 200 ms
  costs nothing.

## Never a party twice, never a reward twice

- Every party has a state in the database (`due`, `countdown`, `running`, `done`). The transaction that brings the counter
  to the goal creates the party with a conditional update: one winner, even with 2 servers receiving the last vote in the
  same millisecond.
- A vote has a key (site, lower-case name, time sent by the site): the same vote delivered to every server of a network, or
  replayed hours later, counts once.
- Every reward is written before it is given and marked delivered after. After a crash, undelivered rewards are listed in the
  console, in `logs/votefiesta.log` and in `/vf pending`: an admin gives them once or drops them.
- A full inventory sends items to the delivery box (`/fiesta claim`), never on the ground.
- Event entities are never saved with the world, and are removed at the start. The treasure hunt writes the blocks it
  replaces to the database first, and puts them back at the end or at the next start after a crash.

Tested with bots, a real MariaDB and a real Android phone (Geyser):
- 204 unit tests and 13 MariaDB tests, 0 failure. Paper 1.21.11 (Java and Bedrock bots): 26 scenarios, 265 checks; Paper
  26.3 (Bedrock bots): 23 scenarios, 228 checks; Folia 26.3 (Bedrock bots): 23 scenarios, 203 checks; 0 failure.
- 200 votes sent at the same time to two servers on the same MariaDB, goal 100: exactly 2 parties, a correct counter.
- The same vote delivered to two servers and replayed one hour later: counted once, paid once.
- `kill -9` in the middle of a pinata or a treasure hunt: party closed and listed in `/vf pending`, original blocks put
  back, no entity left; replayed once, paid once.
- A server frozen in the middle of a pinata: another server takes the party over after 30 s; the frozen one stops without
  end rewards when it wakes up (15 hits paid before, 15 after, 0 end reward, 0 duplicate).
- Not tested: a real Java client on a PC (Java is tested with bots), a Java client on 26.x.

## Commands

| Command | What it does | Permission (default) |
|---|---|---|
| `/vote` | voting sites, voted or not, time before the next vote (full edition) | `votefiesta.use` (everyone) |
| `/fiesta` | counter, next event, join button during a party (full edition) | `votefiesta.use` |
| `/fiesta join` | go to the server of the running party (full edition) | `votefiesta.use` |
| `/fiesta claim` | take the items waiting in your delivery box | `votefiesta.use` |
| `/vf start [event] [server]`, `/vf stop` | start an event, stop it (without a running event: cancel the oldest waiting party) | `votefiesta.admin` (op) |
| `/vf addvote <player> [n]`, `/vf setcount <n>` | votes by hand, same path as a real vote (full edition) | `votefiesta.admin` |
| `/vf <event> setspawn` | spawn point of `pinata`, `drop` or `boss`, where you stand | `votefiesta.admin` |
| `/vf hunt add [hint] \| remove [x y z [world]] \| list` | treasure hunt spots (full edition) | `votefiesta.admin` |
| `/vf pending [give <id> \| drop <id> \| drop party <id> \| replay <id>]` | undelivered rewards, interrupted parties, waiting parties | `votefiesta.admin` |
| `/vf reload`, `/vf version` | admin (`/votefiesta` is an alias of `/vf`) | `votefiesta.admin` |

Details in the [wiki](../../wiki/Commands-and-permissions).

## PlaceholderAPI (full edition)

`%votefiesta_count%` (votes since the last party), `%votefiesta_goal%`, `%votefiesta_remaining%`, `%votefiesta_event%`
(event of the running party), `%votefiesta_votes%` (votes of the player), `%votefiesta_next_<site>%` (seconds before the
player can vote again on that site, 0 when possible).

## Configuration

`plugins/VoteFiesta/config.yml` (storage, network, votes, sites), `events.yml` (one block per event, with its rewards),
`quiz.yml` (questions in English and French), `lang/en.yml` and `fr.yml` (MiniMessage). Works without any change once
the spawn points are set. Reward example (the same in `events.yml`, `vote-rewards` and the quiz):

```yaml
pinata:
  rewards:
    break:
      - item: EMERALD
        amount: 2
      - command: oc key give {player} vote 1 virtual     # OmniCrates key
      - command: lp user {player} parent addtemp vip 1d  # temporary LuckPerms rank
        chance: 5
```

Full commented files and recipes: [Configuration](../../wiki/Configuration), [Reward examples](../../wiki/Reward-examples),
[Vote sources](../../wiki/Vote-sources) (built-in Votifier, NuVotifier, VotingPlugin), [Network](../../wiki/Network).

## Several servers (full edition)

Set `storage.type: mysql` with the same MySQL or MariaDB database on every server, give each server a `server-id` (its
name in the proxy), and list the servers that play the event in `event-servers`. `event-mode: one` plays on the first server
of the list that is online and everyone joins it with `/fiesta join`; `all` makes every online server play its own event.
No Redis, no plugin on the proxy. See [Network](../../wiki/Network).

## Protection plugins

A hit or a click that another plugin cancels does not count, and the console says so once per party. With WorldGuard,
allow in the region of the event `damage-animals` (pinata) and `chest-access` (treasure hunt, `block: CHEST`) or `interact`
(`block: PLAYER_HEAD`). See [Protection plugins](../../wiki/Protection-plugins).

## Performance

Measured on Paper 1.21.11 with a 2 GB heap, 50 Java bots around the event and spark: TPS 20.0 on an empty server;
20.0 around a pinata of 4 000 hits while the bots hit it (median tick 7.6 to 8.7 ms, 95th percentile 21 to 31 ms,
max 51 ms); 20.0 around a boss of 5 100 life (median tick 8.4 to 8.6 ms, 95th percentile 12 to 13 ms, max 35 ms). Only the join
of the 50 bots weighs (TPS 18.0 over 10 s). Database writes run on their own thread.

## Requirements

- Paper or Folia 1.21.4 to 26.x, Java 21+ (tested on Paper 1.21.11, Paper 26.3 and Folia 26.3, with Geyser)
- Optional: [Floodgate](https://geysermc.org/download) (Bedrock forms and identity), WorldGuard.
- Optional (full edition): [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/), VotingPlugin,
  NuVotifier or an equivalent.
- No license server, no IP lock, no external service (one update check on GitHub, switch it off with
  `update-check: false`). No PacketEvents, no NMS, no resource pack.

## Data

`plugins/VoteFiesta/data.db` (SQLite) or your MySQL database. Logs in `plugins/VoteFiesta/logs/votefiesta.log`.

## Support

Bug reports and questions: [issues](https://github.com/TheMax98000/VoteFiesta/issues).

## Also by the author

- [OmniCrates](https://www.spigotmc.org/resources/omnicrates-free.141378/): crates and keys with animations for Java and
  Bedrock, dupe-proof.
- [ActiveRewards](https://www.spigotmc.org/resources/activerewards-free.140095/): daily login, streaks and AFK-proof
  playtime rewards, with native Bedrock menus.
- [CrossplayMarket](https://www.spigotmc.org/resources/crossplaymarket-free.139834/): auction house with native
  Bedrock menus, duplication-proof.
- [CrossplayShield](https://www.spigotmc.org/resources/crossplayshield.139762/): anti-exploit for cross-play servers
  that does not kick Bedrock players.
- [BedrockGuard](https://www.spigotmc.org/resources/bedrockguard-free.139718/): anti-cheat built for Bedrock players.
