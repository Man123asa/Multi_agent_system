# Multi-Agent Poker

Multi-Agent Poker is a Texas Hold'em game in which you play against two AI agents, each with its own playing style, in a three-player tournament that ends when one player holds all the chips.

**Built with:** Python, FastAPI, HTML, CSS and JavaScript

## The Agents

- **🐺 Alpha:** aggressive. Raises with weaker hands and bluffs often.
- **🦉 Beta:** conservative. Plays only strong hands and folds when the odds are against it.

Each agent estimates the strength of its hand, weighs the pot odds, and then acts according to its personality. The agents can also use a large language model to make their decisions, and they fall back to the rule-based strategy if the model doesn't respond.

## Features

- Full Texas Hold'em rules: blinds, a rotating dealer button, four betting rounds and showdowns
- A hand evaluator covering every category from High Card to Straight Flush
- All-ins, side pots and split pots
- A casino-style table in the browser, with a live hand history

## Project Structure

```
├── app/
│   ├── main.py        # API routes
│   └── engine.py      # Game engine and AI agents
├── static/
│   └── index.html     # Game interface
└── test.py            # Engine test
```

## Running the Project

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then open <http://localhost:8000>.

## Testing

```bash
python test.py
```

The test plays 300 simulated tournaments and checks that no chips are created or lost.
