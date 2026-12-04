# Hold'em Royale

A browser-based Texas Hold'em poker game in which you play against two AI agents with distinct playing styles. The backend is built with **FastAPI**. The frontend is a single-page, casino-style table. The opponents use a built-in rule-based strategy by default, and can optionally be driven by an **OpenAI** language model.

---

## Features

- **Full Texas Hold'em engine**: blinds, a rotating dealer button, betting rounds from pre-flop to river, all-ins, side pots and showdown hand evaluation.
- **Two AI opponents with distinct styles**
  - **Alpha**: aggressive and high-variance, and bluffs often.
  - **Beta**: tight, conservative and analytical.
- **Optional LLM mode**: when an OpenAI API key is provided, the agents choose their moves with a language model (default `gpt-4o-mini`). If the model is unavailable, they fall back to the rule-based strategy.
- **One table per session**: each browser session gets its own independent game.
- **Tournament play**: every player starts with 1,000 chips, and the game ends when one player holds all of them.
- **Container-ready**: ships with a Dockerfile, Docker Compose and a health-check endpoint for cloud deployment.

## Tech Stack

| Layer      | Technology                                   |
|------------|----------------------------------------------|
| Backend    | Python 3.12, FastAPI, Uvicorn                |
| Frontend   | HTML, CSS and vanilla JavaScript (no build step) |
| AI agents  | Rule-based heuristics; optional LangChain + OpenAI |
| Deployment | Docker, Docker Compose                       |

## Project Structure

```
.
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI app: API routes and static file serving
│   └── engine.py        # Game engine, hand evaluator and AI agents
├── static/
│   └── index.html       # Poker table user interface
├── test.py              # Engine simulation test
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── .dockerignore
```

## Getting Started

### Prerequisites

- Python 3.10 or newer, **or** Docker

### Run locally

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open <http://localhost:8000> in your browser.

### Run with Docker

```bash
docker build -t holdem .
docker run --rm -p 8000:8000 holdem
```

### Run with Docker Compose

```bash
docker compose up --build -d     # start
docker compose logs -f           # follow logs
docker compose down              # stop
```

## Enabling LLM Agents (optional)

By default, the agents use the built-in rule-based strategy, and no API key is needed. To let an OpenAI model make their decisions instead:

```bash
docker build --build-arg INSTALL_LLM=1 -t holdem .
docker run --rm -p 8000:8000 -e OPENAI_API_KEY=your-key-here holdem
```

When running without Docker, install the extra dependency first:

```bash
pip install langchain-openai
export OPENAI_API_KEY=your-key-here
```

> **Security:** Never commit API keys to the repository. Supply them as environment variables or as your hosting platform's secrets.

## Configuration

| Variable         | Default       | Description                                       |
|------------------|---------------|---------------------------------------------------|
| `PORT`           | `8000`        | Port the server listens on (set by most cloud platforms) |
| `OPENAI_API_KEY` | *(empty)*     | Enables LLM-driven agents when set                |
| `MODEL_NAME`     | `gpt-4o-mini` | OpenAI model used by the agents                   |

| Build argument   | Default | Description                                  |
|------------------|---------|----------------------------------------------|
| `INSTALL_LLM`    | `0`     | Set to `1` to install the LLM dependencies   |

## Deployment

The app runs on any platform that can build a Dockerfile, such as Render, Railway or Fly.io.

**Example: Render**

1. Push this repository to GitHub.
2. In Render, choose **New → Web Service** and select the repository.
3. Set **Runtime** to **Docker**.
4. Set the **Health Check Path** to `/health`.
5. *(Optional)* Add `OPENAI_API_KEY` under **Environment** to enable LLM agents.
6. Deploy. Render provides a public URL when the build completes.

The container reads the `PORT` environment variable automatically.

## API Reference

Every endpoint except `/health` identifies the player's table by the `X-Session` request header.

| Method | Endpoint       | Description                                              |
|--------|----------------|----------------------------------------------------------|
| GET    | `/health`      | Health check; returns `{"status": "ok"}`                 |
| GET    | `/api/state`   | Returns the current game state                           |
| POST   | `/api/action`  | Submits the player's move: `{"action": "fold" \| "check" \| "call" \| "raise", "amount": int}` |
| POST   | `/api/step`    | Lets the AI agent whose turn it is make one move         |
| POST   | `/api/next`    | Deals the next hand                                      |
| POST   | `/api/reset`   | Starts a new tournament                                  |

Interactive API documentation is available at `/docs` while the server is running.

## Testing

`test.py` simulates 300 full tournaments with random moves and checks that the total number of chips stays constant after every hand:

```bash
python test.py
```

## Game Rules at a Glance

- Small blind: 10, big blind: 20
- Starting stack: 1,000 chips per player
- Players: You, Alpha and Beta
- A player is eliminated on reaching zero chips. The last player with chips wins the tournament.

## Known Limitations

- Game state is held in memory, so active games are lost when the server restarts or redeploys.
- The server keeps up to about 500 concurrent sessions, and removes the oldest when that limit is passed.
