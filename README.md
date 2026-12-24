# AI Projects

A portfolio of hands-on AI engineering projects. Each project is a Git submodule pinned to a tested commit.

## Meeting Action Tracker

[Meeting Action Tracker](https://github.com/chou6716/meeting-action-tracker/tree/checkpoint-01) is a private web MVP for turning notes into tasks with owners, deadlines and supporting quotes. The organizer can correct and resolve each item before sharing it.

**The engineering question** — How do you find the tasks an AI system leaves out? In a 20-meeting synthetic stress test, an earlier build returned 248 correct cards out of 252. Four meetings failed. Across all 440 expected tasks, recall fell to 56.36%. The project documents how timeout recovery, duplicate screening and human review interact.

- [Case study, presentation outline and interview questions](https://github.com/chou6716/meeting-action-tracker/blob/checkpoint-01/CASE_STUDY.md)
- [Architecture timeline and evidence index](https://github.com/chou6716/meeting-action-tracker/blob/checkpoint-01/CHECKPOINT.md)
- [Live stress tests and offline projections](https://github.com/chou6716/meeting-action-tracker/blob/checkpoint-01/evals/CHECKPOINT_01.md)
- [Separate 500-meeting synthetic comparison](https://github.com/chou6716/meeting-action-tracker/blob/checkpoint-01/evals/SOL_RECOVERY.md)
- [System diagram](https://github.com/chou6716/meeting-action-tracker/blob/checkpoint-01/PROJECT.md#current-system-design) · [Run locally](https://github.com/chou6716/meeting-action-tracker/blob/checkpoint-01/START.md) · [Tracing](https://github.com/chou6716/meeting-action-tracker/blob/checkpoint-01/RUN.md#openai-traces)
- [Release criteria](https://github.com/chou6716/meeting-action-tracker/blob/checkpoint-01/evals/RELEASE_POLICY.md) · [Automated builds](https://github.com/chou6716/meeting-action-tracker/actions/workflows/mvp.yml)

The submodule pins the private D3B-3 app with SOL recovery and dynamic Luna batching. The [workload-aware prototype](https://github.com/chou6716/meeting-action-tracker/tree/checkpoint-01-shadow) has only been evaluated offline. The portfolio tag **checkpoint-01** preserves the matching project pointer.

## Set up a new computer

Install Git and Python 3.10 or later with virtual environment support. Clone the portfolio and enter the tracker.

```sh
git clone --recurse-submodules https://github.com/chou6716/AI_Projects.git
cd AI_Projects/meeting-action-tracker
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
