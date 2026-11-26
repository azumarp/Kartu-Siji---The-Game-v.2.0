<div align="center">

# 🃏 KARTU SIJI - THE GAME 🃏

### *Mas Muza & Sahra Cantik Battlefield*
### *Version 2.0 (Entirely Vibe Code)*

**Fast. Loud. Friendship-testing.**
A free online card game for 2 to 4 players. Make a room, send the link, and let the battle begin.

</div>

> 🎴 **Fan-made & original.** KARTU SIJI has its own name, its own artwork and its own twisted rules. It's not affiliated with or endorsed by any commercial card game publisher.

---

## 😈 Why it's different

Plenty of games ask you to play one card at a time. This one lets you go **wild**:

- 🔥 **Multi-play:** dump several cards with the same number or symbol in a single turn. The *last card you place* decides the color.
- 💥 **Stacking:** someone hits you with a +2? Hit back with a +2 or a +4. Someone hits you with a +4? Only another +4 will save you. The pile keeps growing until somebody has to eat it all.
- 🧠 **Strategic passing:** draw once, then keep or pass. Hoarding a Wild for the perfect moment is allowed.
- 😱 **The SIJI! showdown:** down to one card? You have **3 seconds** to shout it before anyone can catch you.

## ✨ Features

| | |
|---|---|
| 🌐 **Online multiplayer** | Invite links and room codes, 2 to 4 players |
| 🙈 **Secret hands** | The server keeps everyone's cards private |
| ⏸️ **Pause & reconnect** | Lost connection? The game freezes, and you jump back in exactly where you left off |
| ⏱️ **Turn timer** | Think fast, with a countdown bar on every turn |
| 💬 **Chat & emoji bubbles** | Trash talk in the lobby and during the game |
| 🎨 **3D-style cards** | Shadows, animations and sound effects (with a mute button) |
| 🏆 **Round scoring** | Play to a score cap you choose |
| 📱 **Works everywhere** | Desktop and mobile browsers, nothing to install |

## 🎮 How to play

**Goal:** be the first to get rid of all your cards.

On your turn, play a card that matches the top card by **color**, **number** or **symbol**, or drop a **Wild**. Can't play? Draw one card, then play it or pass.

| Card | What it does |
|---|---|
| ⊘ **Skip** | The next player loses their turn |
| ⇄ **Reverse** | Flips direction (with 2 players it works as a Skip) |
| **+2** | Next player draws 2, unless they stack |
| ★ **Wild** | Play it any time and pick the color |
| **+4 Wild** | Wild plus a +4 punch, with no restrictions and no challenges |

**Scoring:** the round winner scores the points left in opponents' hands. Numbers are face value, Skip, Reverse and +2 are worth 20, and Wild and +4 are worth 50. First to the score cap wins the match. 🏆

## ⚙️ Everything is adjustable

The room creator sets the rules in the lobby:

| Option | Default |
|---|---|
| Max players | 4 |
| Score cap to win | 500 |
| Starting cards | 7 |
| SIJI! window | 3 seconds |
| SIJI! penalty | 2 cards |
| Turn timer | 30 seconds (0 = off) |
| Max pause time | 120 seconds |
| Multi-play (numbers, Skip, Reverse, +2, +4) | On |
| Stacking (equal or higher) | On |

## 🚀 Run it yourself

You need [Node.js](https://nodejs.org) 18 or newer.

```bash
npm install
npm start
```

Open `http://localhost:3000` and you're in.

## ☁️ Put it online (example: Railway)

1. Push these files to a GitHub repository.
2. On [Railway](https://railway.com), create a project and deploy from your repository.
3. Open the service's **Settings**, go to **Networking**, and click **Generate Domain**.
4. Open your new address, create a room and send the invite link to your friends. 🎉

Any host that runs Node.js and supports WebSockets will work. Every time you push to GitHub, it redeploys on its own.

> ⚠️ **Heads up:** rooms live in the server's memory, so a restart or redeploy ends any running match. Free plans may also nap when nobody is playing, so the first visit can take a minute to wake up.

## 🧰 What's inside

| File | Job |
|---|---|
| `server.js` | The brain: rooms, rules, timers, pause and reconnect, chat |
| `index.html` | The face: cards, animations, sounds and everything you see |
| `package.json` | Project settings and the one dependency (`ws`) |

## 🛠️ Built with

Node.js and [`ws`](https://github.com/websockets/ws) · plain HTML, CSS and JavaScript · Web Audio · Google Fonts (Bungee, Nunito, Pacifico)

## 📜 License

Add the license of your choice here (for example, MIT).

---

<div align="center">

**Made with ❤️ for game nights and friendly rivalry.**

*Now go shout SIJI! before your friends catch you.* 😎

</div>
