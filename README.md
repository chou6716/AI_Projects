# AI Projects

A portfolio of hands-on AI engineering projects. Each project is a Git submodule pinned to a tested commit.

## Meeting Action Tracker

[Meeting Action Tracker](https://github.com/chou6716/meeting-action-tracker/tree/v1.0.0-rc.1) is a local web app for reviewing commitments from structured meetings. The organizer checks the source, corrects assignments and exports a follow-up to Word, Excel or PDF.

**Private MVP release candidate v1.0.0-rc.1** freezes the tracker and its evaluation evidence. Two extractors compare their results. SOL handles review and recovery. Terra checks potential duplicates. Suggestions can still appear as tasks, so the organizer should verify the final list.

In a trial with ten synthetic meetings, one tester averaged 871.4 seconds reading each transcript alone and 85.6 seconds using the assisted workflow through export. The financial model lets readers vary adoption and the share of time reused. These projections do not establish payroll savings.

- [Release notes and scope](https://github.com/chou6716/meeting-action-tracker/blob/v1.0.0-rc.1/RELEASE_CANDIDATE.md)
- [Setup and offline tests](https://github.com/chou6716/meeting-action-tracker/blob/v1.0.0-rc.1/RUN.md)
- [Known limitations](https://github.com/chou6716/meeting-action-tracker/blob/v1.0.0-rc.1/evals/CHECKPOINT_03.md)
- [Human testing and timing method](https://github.com/chou6716/meeting-action-tracker/blob/v1.0.0-rc.1/evals/uat/README.md)
- [Interactive dashboard](https://github.com/chou6716/meeting-action-tracker/blob/v1.0.0-rc.1/evals/uat/Meeting-value.html) and [Excel financial model](https://github.com/chou6716/meeting-action-tracker/blob/v1.0.0-rc.1/evals/uat/Meeting-value.xlsx)
- [Earlier engineering case study](https://github.com/chou6716/meeting-action-tracker/blob/v1.0.0-rc.1/CASE_STUDY.md) and [automated builds](https://github.com/chou6716/meeting-action-tracker/actions/workflows/mvp.yml)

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
