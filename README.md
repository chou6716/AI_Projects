# AI Projects

A portfolio of hands-on AI engineering projects. Each project is a Git submodule pinned to a tested commit.

## Meeting Action Tracker

[Meeting Action Tracker · D3B and Graph 10K](https://github.com/chou6716/meeting-action-tracker/tree/5a294fd8f5fafd2c892469cac37904e8f9c456c5) turns meeting notes into editable action cards. Two extractors debate disputed cards until they agree or reach five rounds. Sol checks remaining flags and looks for related commitments. Luna checks duplicates and replacements against the full transcript. Graph 10K splits oversized requests and reconciles overlapping decisions.

- [Run the local MVP](https://github.com/chou6716/meeting-action-tracker/blob/5a294fd8f5fafd2c892469cac37904e8f9c456c5/START.md) · [Automated builds](https://github.com/chou6716/meeting-action-tracker/actions/workflows/mvp.yml)
- [System diagram and design decisions](https://github.com/chou6716/meeting-action-tracker/blob/5a294fd8f5fafd2c892469cac37904e8f9c456c5/PROJECT.md#current-system-design)
- [Paired stress test and limitations](https://github.com/chou6716/meeting-action-tracker/blob/5a294fd8f5fafd2c892469cac37904e8f9c456c5/evals/GRAPH_BATCHING.md)
- [MVP release policy](https://github.com/chou6716/meeting-action-tracker/blob/5a294fd8f5fafd2c892469cac37904e8f9c456c5/evals/RELEASE_POLICY.md) and [manual release checks](https://github.com/chou6716/meeting-action-tracker/actions/workflows/release-policy.yml)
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
