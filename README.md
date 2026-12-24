# AI Projects

A portfolio of hands-on AI engineering projects. Each project is a Git submodule pinned to a tested commit.

## Meeting Action Tracker

[Meeting Action Tracker · D3B-3 with SOL recovery](https://github.com/chou6716/meeting-action-tracker/tree/ff91b8baf84738f9431f8c503317a7a15807cb0a) turns meeting notes into editable action cards. Two extractors debate disputed cards for up to three rounds. If one or both time out, SOL uses the original transcript and any surviving draft. SOL also repairs unsupported questions and directs unresolved items to human review. Luna checks duplicate candidates in Graph 10K batches. Each traced request links to its OpenAI trace.

The private MVP completed 500 of 500 synthetic meetings in one live comparison, with 97.58% task precision and 99.51% recall. Recovery was tested separately with simulated timeouts. Human review remains part of the workflow.

- [Run the local MVP](https://github.com/chou6716/meeting-action-tracker/blob/ff91b8baf84738f9431f8c503317a7a15807cb0a/START.md) · [Automated builds](https://github.com/chou6716/meeting-action-tracker/actions/workflows/mvp.yml)
- [System diagram and design decisions](https://github.com/chou6716/meeting-action-tracker/blob/ff91b8baf84738f9431f8c503317a7a15807cb0a/PROJECT.md#current-system-design)
- [500-meeting benchmark and limitations](https://github.com/chou6716/meeting-action-tracker/blob/ff91b8baf84738f9431f8c503317a7a15807cb0a/evals/SOL_RECOVERY.md)
- [Trace and recovery guide](https://github.com/chou6716/meeting-action-tracker/blob/ff91b8baf84738f9431f8c503317a7a15807cb0a/RUN.md#openai-traces)
- [MVP release policy](https://github.com/chou6716/meeting-action-tracker/blob/ff91b8baf84738f9431f8c503317a7a15807cb0a/evals/RELEASE_POLICY.md) and [manual release checks](https://github.com/chou6716/meeting-action-tracker/actions/workflows/release-policy.yml)
- [Previous hybrid with compound policy v2](https://github.com/chou6716/meeting-action-tracker/tree/85857ee5d592f7e5da968f4dce3e68c6ed7acea8)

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
.\.venv\Scripts\python.exe -m unittest discover -q
.\.venv\Scripts\python.exe evals/routing.py
.\.venv\Scripts\python.exe app.py
```

On Linux or macOS, use the following commands.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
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
