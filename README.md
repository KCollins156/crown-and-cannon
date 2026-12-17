# Crown & Cannon

A world-conquest strategy game for 2–6 players, in the tradition of the classic dice-and-armies board games: reinforce, attack with dice, collect card sets, hold regions for bonuses, fortify, and take over the map.

**Play in your browser: https://kcollins156.github.io/crown-and-cannon/**

It is an original game (its own name, map, and artwork), not a copy of any published board game. The whole thing is **one file**: `index.html`. No install, no build step, no account.

## Play right now

Double-click `index.html`. It opens in your browser.

- **Play on this device**: solo against AI opponents, or pass-and-play with people in the same room.
- **Host an online game** / **Join a game**: play with friends over the internet.

## Play with friends online

1. One person (the host) opens the game, types a name and clicks **Host an online game**. A 5-character room code appears.
2. Everyone else opens the game, types a name, enters the code and clicks **Join a game**.
3. The host adds AI opponents if wanted, picks the rules and clicks **Start game**.

Two ways to get the game to your friends:

- **Send a link.** Open the game at the address above, host a game, then click **Copy invite link** in the lobby and paste it into your chat. The link has the room code built in, so friends only type their name. This is the smoothest option, especially on phones.
- **Send the file.** Share `index.html` (chat, email, cloud drive). Each friend opens it in their browser and types the room code.

### Good to know

- Online play is peer-to-peer. The host's browser is the referee and holds the real game; each player is sent only what they are allowed to see (their own cards and objective).
- A free public matchmaking service (PeerJS) is used only to introduce the browsers to each other, so online play needs an internet connection. Solo and pass-and-play work offline.
- **The host must keep their tab open.** If the host closes or reloads, the game is saved in their browser: **Resume your last game** on the main menu reopens the same room and everyone reconnects automatically.
- If a guest drops out, the AI covers their turns after a short wait. They rejoin with the same room code and the same name and get their seat back.
- Some locked-down networks (certain offices, schools, hotel Wi-Fi) block peer-to-peer connections. If someone cannot connect, a different network or a phone hotspot usually fixes it.
- Up to 6 seats, any mix of online players, players sharing a device, and AI. Latecomers can join a running game as spectators.

## How a turn works

1. **Reinforce.** You get armies equal to your territories ÷ 3 (minimum 3), plus the bonus for every region you hold completely, plus armies from trading cards. Click your territories to place them.
2. **Attack.** Choose one of your territories with 2+ armies, then a connected enemy territory. You roll up to 3 dice (one fewer than your armies there), the defender up to 2. Highest dice are compared, then the second highest; ties go to the defender; each loss removes one army. **Blitz** keeps rolling until the fight is decided. Capture the territory and you choose how many armies move in.
3. **Fortify.** One move of armies between two of your territories, then the turn ends.

**Cards.** Capture at least one territory in a turn to earn a card. Trade a set (three of a kind, one of each, or anything with a wild Crown) for bonus armies while reinforcing. A traded card showing a territory you hold drops 2 extra armies there. At 5 cards you must trade. Eliminate a player and you take their cards.

**The map.** Each landmass is a region. Dotted lines are sea routes that connect territories; one route wraps around the edge of the world.

## Options (set by the host in the lobby)

| Option | Choices |
| --- | --- |
| World | Any name generates a map; the same name always gives the same map. **New world** rolls a fresh one. |
| Starting positions | Quick start (dealt and placed for you), dealt at random with manual placement, or take turns claiming territories |
| Card sets | Escalating (4, 6, 8, 10, 12, 15, then +5 each time) or fixed values |
| Fortifying | Through any chain of your territories, or to a neighbour only |
| Victory | World domination, or secret objectives (hold certain regions, hold a number of territories, eliminate a rival) |
| AI | Easy, normal (bold) or hard (more careful while the table is crowded). Click an AI's tag in the lobby to change it. |

Two-player games add a neutral army that defends its territories but never attacks.

## Controls

- Drag to pan, scroll or pinch to zoom, hover or tap a territory for details.
- **Enter** confirms the main action, **Esc** cancels a selection.
- Top bar: AI speed, show/hide territory names, sound, rules, leave.
- Chat with everyone from the panel on the right.

## Files

- `index.html` — the entire game (interface, rules, AI, networking).
- `README.md` — this file.
