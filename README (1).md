# Multi-Agent Poker

Multi-Agent Poker is a Texas Hold'em game in which you play against two AI agents, each with its own playing style, in a three-player tournament that ends when one player holds all the chips.

The project brings together a full poker engine, autonomous agents that make decisions with incomplete information, and a web interface that shows the game as it happens.

---

## Overview

| Component      | Description                                                         |
|----------------|---------------------------------------------------------------------|
| Game engine    | Implements the rules of Texas Hold'em: dealing, betting, side pots and showdowns |
| AI agents      | Two opponents with distinct strategies: one aggressive, one conservative |
| LLM mode       | Lets a large language model make the agents' decisions instead (optional) |
| Web interface  | A casino-style poker table in the browser, with a live hand history  |

**Built with:** Python, FastAPI, HTML, CSS and JavaScript

---

## The Agents

The game has three players: you, **Alpha** and **Beta**. The two AI agents look at the same game state but interpret it differently.

### 🐺 Alpha: the aggressor
- Starts raising with a lower hand strength than Beta
- Bluffs about 22% of the time when the cost is small compared with its stack
- Will call more loosely and puts pressure on opponents

### 🦉 Beta: the strategist
- Raises only with strong hands
- Never bluffs
- Folds weak hands when the pot odds are against it

### How an agent decides

On each turn, an agent goes through these steps:

1. **Estimates hand strength** on a scale from 0 to 1.
   - *Before the flop*, it scores the two hole cards by their rank, with bonuses for a pair, matching suits and cards close in rank.
   - *After the flop*, it finds the best five-card hand it can make and maps the hand category (pair, flush and so on) to a strength score.
2. **Calculates pot odds**: the cost of calling compared with the size of the pot.
3. **Applies its personality.** Each agent has its own thresholds for raising and calling, and Alpha adds random bluffs.
4. **Sizes its bet.** It raises half the pot with good hands and three-quarters of the pot with very strong ones.

### LLM-driven agents

The agents can also hand their decisions to a large language model through LangChain. In this mode, each agent receives a prompt describing its persona, its hole cards, the board, the pot, its stack, the legal bet range and the recent actions. The model replies with a move, which the engine checks before applying it. If the model's answer can't be used, the agent falls back to the rule-based strategy, so the game never stalls.

---

## The Game Engine

`engine.py` contains the full game logic, independent of the web layer.

- **Hand evaluation:** checks every 5-card combination from the 7 available cards and ranks the best one across all nine categories, from High Card to Straight Flush. It also handles the ace-low straight (A-2-3-4-5).
- **Betting rounds:** pre-flop, flop, turn and river, with legal checks, calls and raises, and minimum raise sizes enforced.
- **Blinds and dealer button:** the button rotates each hand, with small and big blinds of 10 and 20. The engine adjusts automatically for heads-up play once a player is knocked out.
- **All-ins and side pots:** when players are all-in for different amounts, the engine splits the pot into layers, so each player can only win what they were eligible for.
- **Split pots:** tied hands share the pot evenly.
- **Tournament flow:** everyone starts with 1,000 chips. Players are eliminated at zero chips, and the last player left wins.

---

## How It Works

```
 Browser (index.html)                     Server (FastAPI)
 ────────────────────                     ────────────────
 Player clicks Fold / Call / Raise  ──►   POST /api/action  ──►  Game engine
 Waits 1 second, then asks the next ──►   POST /api/step    ──►  The AI agent whose turn it is acts
   agent to move
 Updates the table from the reply   ◄──   Game state as JSON
```

- The server keeps a separate game for each browser session. The browser identifies its game with a session ID that it stores locally.
- When it is an agent's turn, the interface waits briefly and then asks the server for that agent's move. Agent moves therefore play out one at a time, like at a real table.
- Opponents' cards stay hidden and are shown only at a showdown.

### API

| Method | Endpoint      | Purpose                              |
|--------|---------------|--------------------------------------|
| GET    | `/api/state`  | Get the current game state           |
| POST   | `/api/action` | Make your move (fold, check, call or raise) |
| POST   | `/api/step`   | Let the next AI agent act            |
| POST   | `/api/next`   | Deal the next hand                   |
| POST   | `/api/reset`  | Start a new tournament               |
| GET    | `/health`     | Check that the server is running     |

---

## Project Structure

```
├── app/
│   ├── main.py        # API routes and session handling
│   └── engine.py      # Poker rules, hand evaluator and AI agents
├── static/
│   └── index.html     # Poker table interface
├── test.py            # Engine test
└── requirements.txt
```

---

## Running the Project

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then open <http://localhost:8000>.

---

## Testing

`test.py` plays 300 complete tournaments with random moves for your seat. After every hand, it checks that the total number of chips at the table is still exactly 3,000, so no chips are created or lost by betting, side pots or splits.

```bash
python test.py
```

---

## Possible Improvements

- Monte Carlo simulation for more accurate hand-strength estimates
- Agents that model their opponents and adapt to how they play
- More players at the table
- Saving game history and statistics between sessions
