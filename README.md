# Ledger

Reads contracts and invoices and tells you when they don't match.

Give it a vendor's papers: the contract, the changes made to it later, and the invoices. It pulls out the rates, dates, limits, and payment terms, and remembers exactly where each one was written. Then it compares them and shows you what's off. You approve or reject each problem, and only then is anything saved.

## What it finds

The repo comes with eight made-up papers from two vendors, with mistakes in them on purpose. Ledger finds ten problems. The main ones:

| Problem | Why |
|---|---|
| An invoice charges $1,000 too much | 100 hours at $195 is $19,500, but the total says $20,500 |
| An invoice uses the wrong rate | It bills $180 an hour, after a change to the contract had set it to $195 |
| Two liability limits are too high | The rule is twice the yearly fees at most |
| A contract renews itself for 36 months | The rule is 12 months at most |

The rules are in [`rules/playbook.yaml`](rules/playbook.yaml), so you can change them without touching the code.

## Run it

You need Docker and a Gemini key.

```bash
cp .env.example .env    # paste your key into GEMINI_API_KEY
docker compose up
```

In a second terminal, give it the sample papers:

```bash
cp corpus/seed/* inbox/
curl -X POST localhost:8000/watch/poll
```

Then open <http://localhost:8000> to see what it found. You can also drag files onto that page.

If you skip the `.env` file it still starts, but with a stand-in instead of the model. The stand-in can't really read, so it won't find the mistakes.

The page is on port 8000 and the database on 55432. If one is taken, set `API_HOST_PORT` or `DB_HOST_PORT`.

## How it works

1. **Sort.** It works out what kind of paper each file is. If it isn't sure, it asks a person.
2. **Read.** It pulls out the facts, each with the exact spot in the text it came from.
3. **Compare.** Plain code looks for things that clash: two values for the same thing, dates that don't fit, sums that don't add up. There's no AI in this step.
4. **Judge.** The model only sees the clashes. It says whether each one is real and how serious it is, and explains it.
5. **Check.** A separate step checks every line against its source again. If one fails, the run stops and nothing is saved.
6. **Decide.** A person approves or rejects each problem.

Some things that aren't obvious from the outside:

- **It only redoes what changed.** When a new paper comes in, the parts it doesn't touch stay exactly as they were. In one test, a new amendment changed 2 of 15 sections and took 4 seconds.
- **The same papers don't cost twice.** The first run made 33 model calls. Running it again made none.
- **You can pick up after a crash.** `POST /runs/<run_id>/resume` goes on from the last step that finished.

## Use it from another AI tool

All of it also works over MCP, the approvals included. The 11 tools are in [`mcp_server.py`](mcp_server.py).

```json
{
  "mcpServers": {
    "ledger": {
      "command": "python",
      "args": ["mcp_server.py"],
      "cwd": "/path/to/ledger",
      "env": { "DATABASE_URL": "postgresql+psycopg://ledger:ledger@localhost:55432/ledger" }
    }
  }
}
```

With a SuperDocs key, it can also turn the result into a document there and keep it up to date.

## Tests

```bash
python -m venv .venv && source .venv/Scripts/activate    # .venv/bin/activate on macOS and Linux
pip install -r requirements-dev.txt
pytest
```

435 tests in about 21 seconds, with no key and no internet. 350 of them don't need the database either: `pytest -m "not integration"`.

## What it can't do yet

- It reads Markdown and PDF files, nothing else.
- It can't search by meaning. The database has a column ready for that, but nothing uses it.
- If it crashes in the middle of a step, that step's model calls are paid for again.
- It's built to run as a single process.

## Where things are

```
main.py          starts the server
mcp_server.py    the same features for other AI tools
services/        runs the steps, resumes them, watches the folder
domain/          sort, read, compare, judge, check
providers/       Gemini, and the stand-in for when there is no key
rules/           the contract rules
corpus/seed/     the made-up sample papers
web/             the page (React)
tests/           the tests
```

Built with Python, FastAPI, LangGraph, PostgreSQL, Gemini, and React.
