# Red Roulette: Sprint 5 report

**CS 457 | Andrew Barton:** 
**Capture:** [sprint_5_degraded_network.pcap](sprint_5_degraded_network.pcap)

## Part A: Impairment & Stateful Reconnection Testing

### A1. Test setup and active link conditioning

- Link: router Gi0/3 ↔ server eth0; both clients connect by hostname to the game server on 45700.
- Assignment settings: **250 ms RTT, 20 ms jitter, 10% packet loss**. 

[Link Impairment Configuration](link)

### A2. Annotated Wireshark evidence from the submitted PCAP

[TCP Retransmission Evidence](link)

| Retransmission | [Image, stream, frames, sequence numbers] | Which sequence range was sent again, and the delay between transmissions. |

[Dup Ack Evidence](link)

| Duplicate ACKs and out-of-order delivery | [Image, repeated ACK number, gap and out-of-order frame] | Which bytes the receiver was still waiting for. |

[RTT/Delay Evidence](link)

| Timeout and RTT/delay | [Image, deltas or RTT sample, frame numbers] | What you measured and whether the evidence supports a TCP timeout, an application heartbeat timeout, or only increased delay. |


If an indicator is absent, collect another gameplay take under the required settings before giving up. If it's still absent, state that plainly. The clean trace can support a comparison, but the required raw PCAP and the annotations must come from the degraded run.

### A3. Abrupt loss, state retained, and reconnection

[Disconnect/Reconnect Evidence](link)

1. **Client and server output:** Client 2 exited due to the link between the client and the router being disconnected. This caused the heartbeat timeout within the program to trigger an internal countdown for how long Client 1 is allowed to remain disconnected before the session terminates and they forfeit due to poor connection quality. Client 2 was notified by the server of the other player's connection difficulty and the link was repaired. Once the link was repaired, Client 2 declared their interest in continuing from where they left off, and once the connection was re-established the session continued from where it left off with no break or conflict in game state.
2. **Grace period and state:** For the timeout, the server must go without an appropriate PONG response from it's heartbeat check for 10 seconds before initiating the connection grace period. That grace period lasts 30 seconds from detection, so the client has 30 seconds to reconnect from being informed by the server that it has lost it's connection.
3. **Relaunch and resume:** Once the client has reconnected, the server queries the client for whether they wish to reconnect or quit, and after the server has received it's response it responds accordingly.
4. **State mapping:** All state is maintained by the server through modification requests by a client. That state includes which player's turn it was, how many turns had elapsed, and how many roundsj each client has banked. This allows for very quick status updates between the server and the client once the connection has been restored.

## Part B: Architectural Choices & Project Retrospective

### B1. Why selectors rather than a thread per connection?

- For the project, Selectors were chosen over byte streams as a function of wireshark for traffic troubleshooting and out of a lack of necessity for the players to modify game state simultaneously. In Russian Roulette, there is only one gun to interact with, so only one player can act at a time regardless of what action they took. This lent itself extremely naturally to selectors.
- This does lead to a trade-off in performance--client actions queue at the server instead of being answered in parallel, and so if somehow the server were overwhelmed with requests it could take a long time to process a client's request for a move. However, in light of the nature of the game and lightweight communication between the server and the clients, this seemed like a reasonable decision to make.

### B2. Standard-library choices

| Library or group | Why it is used in this project |
| --- | --- |
| `socket`, `selectors` | TCP I/O and socket readiness scheduling. |
| `threading`, `queue` | Client console input and handoff to the main loop. |
| `json`, `re` | Message serialization and format validation in the protocol. |
| `argparse`, `sys` | CLI config, diagnostics, and process exit. |
| `time`, `math` | Monotonic deadlines and remaining-grace conversion. |
| `secrets` | Generates random values and compares reconnect tokens safely. |
| `dataclasses`, `collections` | Small state records and queues for pending frames. |
| `os`, `textwrap` | Terminal/display handling. |

### B3. Retrospective

- **What went right:** The game itself performs admirably, even under prescribed link constraints. To cause a dropped client, I had to terminate the connection between the client and the server--I think that resilience speaks for itself. Furthermore, with the right players, the game itself can still be quite fun if simplistic.
- **What to improve:** If I were to remake the project from scratch, I would change the way that reconnection was implemented. As I was designing the functionality of the program, I couldn't help but feel reminded of the early days of Call of Duty multiplayer, where if a player dropped from the lobby and was able to recover quickly, they could stay in the match. This was the wrong type of design to use for my game. I ought to have designed the reconnection process around maintaining a saved, session unique game state saved at the server with a matching, permanent session token at the clients that could be used to restore a game session that had gone longer than a minute with client connectivity issues.

## Appendix:

1. Console Evidence Screenshots:

[R0 Interface Brief](link)
[R0 DHCP Brief](link)
[Server Configuration](link)
[Client 1 Configuration](link)
[Client 2 Configuration](link)
[TCP Retransmission Evidence](link)
[TCP Retransmission Evidence](link) 