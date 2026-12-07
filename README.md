# Red Roulette

Red Roulette is a two-player, terminal-based game built for **CS 457: Computer Networks**. It uses a custom application protocol over TCP to demonstrate two concurrent client connections, server-enforced turns, and recovery from a temporary loss of connectivity. You can run the entire game in three terminals on one computer or deploy it across routed subnets in Cisco Modeling Labs (CML).

The server owns the match. Clients ask to take actions and display the state the server sends back. Neither client is trusted to decide whose turn it is, whether an action is legal, or who won.

## Requirements

- **Python 3.8 or newer.** The game uses only the Python standard library; no `pip install` is needed. The repository documents verification with Python 3.12 on Windows.
- Three terminals for local play: one for the server and one per player.
- An available TCP port from **1024 through 65535**. The examples use **45700**; use the same port on the server and both clients.
- For play across machines: IPv4 connectivity to the server and any local firewall rules needed to allow the chosen TCP port. A hostname must resolve to the server's IPv4 address.
- Git is optional if you download the repository as a ZIP. CML and Wireshark are optional for the networking lab; neither is required to play.

## Set up

Clone the repository or download and extract its ZIP:

```sh
git clone https://github.com/cobaltstag/Term-Project.git
cd Term-Project
cd "Red Roulette"
```

Run the following commands from the `Red Roulette` directory. Keep `server.py`, `client.py`, and `protocol.py` together. The examples use `python`; if your system provides `python3` or the Windows `py -3` launcher instead, substitute it throughout. Run your chosen command with `--version` if you need to check which interpreter you are using.

## Quick start: one computer

Open three terminals in the program directory and start the server first.

**Terminal 1: server**

```sh
python server.py -p 45700 --bind 127.0.0.1
```

**Terminal 2: first client**

```sh
python client.py -i 127.0.0.1 -p 45700
```

**Terminal 3: second client**

```sh
python client.py -i 127.0.0.1 -p 45700
```

The first client waits in the lobby. When the second joins, the server randomly chooses the starting player. Read the current prompt to see whose move it is and what actions are legal. Press **Ctrl+C in the server terminal** to stop the server. To play another match after the current one finishes, start two client sessions again; the server returns to a new lobby after it finishes sending the previous result.

## Run across the network or in CML

On the server host, start the listener without a loopback-only bind:

```sh
python3 server.py -p 45700
```

The default bind is `0.0.0.0`, which listens on all IPv4 interfaces on that host. Use `--bind <server-ip>` to restrict the listener to a specific local IPv4 address. **Do not use `0.0.0.0` as the client destination.**

On each client host, use the server's real hostname or IPv4 address. The CML lab example uses a router-served DNS record:

```sh
python3 client.py -i server.barton.edu -p 45700
```

The example layout puts Client 1 on `192.168.10.0/24`, Client 2 on `192.168.11.0/24`, and the server on `192.168.20.0/24`. The router is the default gateway for all three subnets. The local DNS name `server.barton.edu` resolves to `192.168.20.100` in that lab; it is not a public dependency or a name the program creates. For another deployment, substitute your own DNS name or address.

**Use a trusted network.** The protocol is not encrypted. Anyone with a packet capture can read the game messages and session tokens. Do not expose the listener directly to the public internet or share captures with active credentials. A loopback bind is the best default for local play.

## Command-line reference

### Server: `server.py`

| Flag | Required | Meaning |
| --- | --- | --- |
| `-p PORT`, `--port PORT` | Yes | TCP port to listen on, 1024–65535. |
| `--bind ADDRESS` | No | Local IPv4 address to listen on. Default: `0.0.0.0`; use `127.0.0.1` to limit access to this computer. |
| `-h`, `--help` | No | Print usage and exit. |

### Client: `client.py`

| Flag | Required | Meaning |
| --- | --- | --- |
| `-i SERVER`, `--hostname SERVER` | Yes | Server DNS hostname or IPv4 address. Do not put the port or a URL scheme in this argument. |
| `-p PORT`, `--port PORT` | Yes | Server's TCP port, 1024–65535. |
| `--style table`, `--style log` | No | `table` (default) shows a boxed status panel. `log` puts updates on one line, useful in short terminals. |
| `-h`, `--help` | No | Print usage and exit. |

Both styles append output to the terminal history. Set the `NO_COLOR` environment variable to a nonempty value to suppress colored borders.

## How to play

The match starts with one loaded chamber in a six-chamber cylinder. The server samples a chamber independently on each shot and does not reveal where rounds are loaded. A hit ends the match and the other player wins.

| In-game input | When to use it | What it does |
| --- | --- | --- |
| `trigger` | On a normal or forced shot turn | Takes the shot. If it misses, you enter the loading phase. |
| `pass` | On your normal turn | Dares the other player to take a shot. If they survive and finish their loading decision, you must take a return shot. |
| `load NUMBER` | After surviving a shot, if you have banked rounds | Spends that many banked rounds to fill empty chambers and completes your loading decision. The server limits the amount to your inventory and available space. |
| `end` or `end_turn` | During the loading phase | Completes the loading decision without spending inventory. |
| `reconnect` | At the reconnect prompt after an interruption | Opens a new connection and tries to reclaim the same seat. Keep the original client process running. |
| `quit` or **Ctrl+C** | To leave intentionally | Leaves the lobby or forfeits an active match if the server receives the explicit disconnect. |

Each player's survival rewards cycle independently through **1, 2, 4, and 5** banked rounds, then repeat. The console shows each player only their own inventory. An outdated prompt can occur if the state changes while you're typing; press **Enter** to refresh, then use the offered choices.

## Disconnects and recovery

A socket failure and a deliberate quit are different events:

1. **Detect loss.** The server can detect a lost connection from EOF, a socket I/O failure, or an expired application heartbeat. Heartbeat probes are scheduled on a five-second cadence when no previous probe remains outstanding. Once a probe is fully sent, the peer has ten seconds to respond with a matching `PONG` or qualifying game traffic. The heartbeat is not a turn timer.
2. **Pause and reserve the seat.** On detected loss during a match, the server notifies the other player, retains the match in memory, and starts a **30-second reconnect grace period**. The 30 seconds start at detection, not when the physical link first went down.
3. **Reclaim the seat.** Restore connectivity and enter `reconnect` in the original client. Its in-memory match ID and session token identify the seat on the new TCP connection. The server verifies the token and returns `WELCOME` and current state; when both seats are back online, it restores the saved gameplay phase.
4. **Expire or leave.** If the grace period expires, the remaining online player wins by reconnect timeout, or the match is aborted if no opponent is online. An explicit quit during an active match forfeits instead of preserving the seat.

**Recovery limit:** a newly launched client does not retain the old credentials and cannot resume by alias. The server also does not persist matches across a restart. If the link returns before either side detects loss, the original TCP connection may simply continue; no reconnect handshake occurred in that case.

## How the protocol and application work

- **Transport and framing.** TCP supplies an ordered byte stream, not application message boundaries. One compact UTF‑8 JSON object followed by one LF byte is a message. The receiver buffers incomplete lines and can extract multiple lines from one read. A frame may contain up to 4,096 bytes before the LF.
- **Message flow.** A new client sends `CONNECT`; the server assigns its seat in `WELCOME`. When both players join, `GAME_START` and `STATE_UPDATE` synchronize the clients. Clients send `MOVE` requests, and the server checks the action, turn ID, state revision, and player's seat before applying a change. Snapshots include turn, phase, allowed actions, connection state, and the recipient's private inventory. Control messages include `PING`, `PONG`, `DISCONNECT`, and token-based `RECONNECT`.
- **Concurrency.** The server uses Python's `selectors` to handle multiple nonblocking sockets in one event loop. It serializes match-state updates instead of having separate server threads mutate shared state. The client reads terminal input on a background thread, so waiting for the player does not stall socket I/O or heartbeat handling.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `can't open file 'server.py'` or `client.py` | Change to the `Red Roulette` directory. Quote the directory name because it contains a space. |
| Server cannot bind | Check whether the TCP port is already in use and whether the bind address belongs to the server host. Pick another valid port if necessary, and use it on both clients too. |
| Client cannot resolve the hostname | Verify the client's DNS server and the hostname's IPv4 record. In the lab, compare the result with `192.168.20.100`. Connecting by IP can isolate a DNS problem. |
| Connection refused or timed out | Start the server first. Check matching ports, the bind address, routing, and the host firewall. A server bound only to `127.0.0.1` cannot accept remote clients. |
| Client says the prompt changed | Press Enter to refresh rather than retrying an action from the old prompt. |
| Reconnect doesn't restore the match | Keep the original process running, restore connectivity, and use its reconnect prompt before grace expires. A fresh launch or server restart cannot recover the old session. |

## Tests

Run the included suite from the program directory:

```sh
python -B -m unittest -v test_game
```

It includes protocol framing and validation, game transitions, recovery timing, and local TCP integration tests. The integration tests need permission to open loopback sockets. See [Play and verification](Red%20Roulette/Play%20and%20verification.md) for the documented test runs and coverage limits.

## Repository layout

```text
Term-Project/
├── README.md                              # This guide
├── Red Roulette/
│   ├── server.py                          # TCP listener, match state, and server loop
│   ├── client.py                          # CLI, display, and client loop
│   ├── protocol.py                        # JSON framing, message rules, and socket helpers
│   ├── test_game.py                       # Unit and local TCP integration tests
│   └── Play and verification.md           # Play notes and verification results
├── CS457_AndrewBarton_TermProjectSOW.md    # Statement of work
├── protocol_blueprint.md                  # Application protocol and wire examples
├── fsm_specification.md                   # Match state machine and transitions
├── concurrency_design.md                  # Concurrency design rationale
├── sequence_diagram.md                    # Application message sequence
└── ai_prompts.md                          # Development prompts and implementation notes
```
