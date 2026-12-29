# AI Projects

A portfolio of hands-on AI engineering projects. Each project is a Git submodule pinned to a tested commit.

## Meeting Action Tracker

[Meeting Action Tracker](https://github.com/chou6716/meeting-action-tracker/tree/portfolio-freeze-01) is a local web app for reviewing commitments from structured meetings. I built it to answer a practical question. How much time can an organizer save preparing a follow-up while still checking who agreed to do what?

**Portfolio freeze 01** runs locally. The source and evaluation summaries are public. The app recommends up to 5,000 input tokens and warns above that point. Organizers can still process longer transcripts.

### Why the organizer makes the final decision

Two extractors compare their answers. SOL handles review and recovery, and Terra checks possible duplicates. In one conversational test, both extractors agreed that a suggestion about safety training was a task. Nobody had accepted it. That failure shaped the review workflow. Organizers can inspect source passages, correct assignments and separate resolved, removed and unresolved items before sharing a follow-up.

### What the tests showed

| Evidence | Result | Limitation |
|---|---|---|
| 40 automated synthetic meetings | 120 of 122 returned cards matched all 120 reference commitments. | The meetings emphasized explicit commitments. The 233 questions were ungraded. |
| 10 separate synthetic meetings reviewed by one tester | Reading alone averaged 871.4 seconds. The assisted workflow through export averaged 85.6 seconds. | Manual drafting was excluded. Repeated exposure and repetitive dialogue could affect timing. |
| Business model | The observed difference averaged 13.1 minutes and API charges averaged $0.06906 per meeting. | Actual productivity depends on adoption and how people reuse the time. |

### Reproduce the work

Try the saved sample without an API key. Select a task to inspect the supporting words, edit an owner, and preview how the change carries into the exported follow-up. Download the dashboard to explore the financial assumptions offline.

- [Freeze notes and scope](https://github.com/chou6716/meeting-action-tracker/blob/portfolio-freeze-01/PORTFOLIO_FREEZE.md)
- [Executive and master PowerPoint decks](https://github.com/chou6716/meeting-action-tracker/tree/portfolio-freeze-01/presentations)
- [Setup and offline tests](https://github.com/chou6716/meeting-action-tracker/blob/portfolio-freeze-01/RUN.md)
- [Known limitations](https://github.com/chou6716/meeting-action-tracker/blob/portfolio-freeze-01/evals/CHECKPOINT_03.md)
- [Human testing and timing method](https://github.com/chou6716/meeting-action-tracker/blob/portfolio-freeze-01/evals/uat/README.md)
- [Interactive dashboard](https://github.com/chou6716/meeting-action-tracker/blob/portfolio-freeze-01/evals/uat/Meeting-value.html) and [Excel financial model](https://github.com/chou6716/meeting-action-tracker/blob/portfolio-freeze-01/evals/uat/Meeting-value.xlsx)
- [Input length experiment](https://github.com/chou6716/meeting-action-tracker/blob/portfolio-freeze-01/evals/checkpoint-02-tokens/README.md) with the earlier 10,000-token recommendation
- [Historical RC2 build](https://github.com/chou6716/meeting-action-tracker/actions/runs/52018250489)
- [Earlier engineering case study](https://github.com/chou6716/meeting-action-tracker/blob/portfolio-freeze-01/CASE_STUDY.md) and [automated builds](https://github.com/chou6716/meeting-action-tracker/actions/workflows/mvp.yml)

## Set up a new computer

Install Git and Python 3.10 or later with virtual environment support. Clone the portfolio and enter the tracker.

```sh
git clone https://github.com/chou6716/AI_Projects.git
cd AI_Projects
git submodule update --init -- meeting-action-tracker
cd meeting-action-tracker
```

On Windows PowerShell, use the virtual environment's Python directly.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe token_budget.py
.\.venv\Scripts\python.exe -m unittest discover -q
.\.venv\Scripts\python.exe evals/routing.py
.\.venv\Scripts\python.exe app.py
```

On Linux or macOS, use the following commands.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python token_budget.py
.venv/bin/python -m unittest discover -q
.venv/bin/python evals/routing.py
.venv/bin/python app.py
```

Open [the tracker](http://127.0.0.1:56118/). Samples and offline tests work without credentials. Live extraction uses paid API calls. Set `OPENAI_API_KEY` locally on each computer. Keep keys and private notes out of Git.

## Resume development

To update an existing clean portfolio checkout, run these commands from the AI_Projects root.

```sh
git pull --ff-only
git submodule update --init --recursive
```

A submodule opens at a pinned commit. For ongoing edits, use a [standalone tracker clone](https://github.com/chou6716/meeting-action-tracker/blob/main/RUN.md#switch-between-linux-and-windows) or create a branch in the submodule before editing. Push the project branch before switching computers. Start the next session with [PROGRESS.md](https://github.com/chou6716/meeting-action-tracker/blob/main/PROGRESS.md). Git carries committed files and history. Browser edits, chat history, credentials and virtual environments stay local.
