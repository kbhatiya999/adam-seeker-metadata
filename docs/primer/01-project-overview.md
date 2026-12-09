# Primer 1: The project at a glance

**You need:** nothing. **Read next:** [02-metadata-and-entry-points.md](02-metadata-and-entry-points.md).
**Reference:** [../architecture.md](../architecture.md) for the code, [../../README.md](../../README.md) to install and
run things, [../../AGENTS.md](../../AGENTS.md) for the dense version of everything below.

## The idea in one minute
This repo keeps a list of every video on the YouTube channel @AdamSeekerOfficial, in
`data/videos_master.json`. A GitHub Action checks every day for new videos and commits them.

On top of that list the repo can:

1. download **transcripts** (captions),
2. turn them into a **knowledge store** (passages or notes),
3. answer questions about the videos in a **chat** app, quoting the passages it used,
4. **evaluate** how good those answers are.

The code is Python, split into small packages. Each job that has more than one way of doing it is a
**plugin**, and you always choose the one you want (there is no hidden fallback).

## The folders

```
adam-seeker-metadata/
├── pyproject.toml        the uv workspace: one .venv, one uv.lock, many packages
├── mise.toml             the tools to install and every task (mise run ...)
├── fnox.toml             secrets (encrypted with age) and settings profiles
├── Tiltfile              the dashboard: tests per package, reports, buttons
├── .actrc                settings for running the workflows in Docker with act
├── sdks/                 libraries: all the real logic, each one its own wheel
├── apps/                 thin front ends: CLI, terminal menu, web chat
├── services/             reserved for a later API or service (empty today)
├── scripts/              shell and Python helpers behind the tasks, plus repo-wide tests
├── data/                 the master list (committed) and local work (git-ignored):
│                         transcripts/, knowledge/, llm/ (queue and cache), eval/
├── eval/questions/       one TOML file of test questions per video
├── docs/                 architecture, findings, these primers
├── logs/                 logs of the update and rebuild scripts (committed by the workflow)
└── .github/workflows/    the three GitHub workflows
```

## The packages and who depends on whom
This is the real output of `mise run local:workspace:graph` (built by `scripts/workspace_graph.py`
from the `pyproject.toml` files), shortened:

| Package | Folder | Depends on | Plugins it provides |
|---|---|---|---|
| `seeker-sdk-core` | `sdks/core` | nothing at all | none (it holds the plugin **registry**) |
| `seeker-sdk-videos` | `sdks/videos` | core | `seeker.video_sources`: `youtube_api`, `ytdlp` |
| `seeker-sdk-transcripts` | `sdks/transcripts` | core | `seeker.transcript_methods`: `ytdlp`, `youtube_transcript_api` |
| `seeker-sdk-llm` | `sdks/llm` | core | `seeker.llm_providers`: `queue` |
| `seeker-sdk-gemini` | `sdks/gemini` | core, llm | `seeker.llm_providers`: `gemini` |
| `seeker-sdk-knowledge` | `sdks/knowledge` | core, llm, transcripts | `seeker.processing_strategies`: `chunks`, `english-notes` |
| `seeker-sdk-chat` | `sdks/chat` | core, llm, knowledge | `seeker.chat_strategies`: `keyword`, `multilingual` |
| `seeker-sdk-eval` | `sdks/eval` | core, llm, knowledge, chat | none |
| `seeker-cli` (command `seeker`) | `apps/cli` | every SDK except gemini | none |
| `seeker-tui` (command `seeker-tui`) | `apps/tui` | core | none |
| `seeker-chat` (command `seeker-chat`) | `apps/chat` | core, llm, gemini, knowledge, chat | none |

Three rules keep this tidy:

- **Arrows point one way:** apps and services use SDKs, SDKs use core. Core never imports anything.
- **Apps are thin.** They parse options, set up logging, print and choose exit codes. The logic lives in
  an SDK, so the CLI, the menu and the chat share it.
- **SDKs are quiet.** They never configure logging, never call `sys.exit` and never read the current
  folder at import time. They raise the errors defined in `sdks/core/src/seeker_sdk_core/errors.py`.

Why plugins, and how a name like `ytdlp` becomes a Python class, is primers 2 and 3.

## The tools
`mise install` installs all of these from `mise.toml`. You do not install them one by one.

| Tool | What it does here |
|---|---|
| Python 3.12 and **uv** | packages, the workspace, the lock file |
| **mise** | installs the tools below and runs every task |
| **fnox** and **age** | keep secrets in git, encrypted, and hand them to a command only while it runs |
| **act** (needs Docker or Colima) | runs a GitHub workflow on your machine |
| **gh** | starts the real workflows on GitHub, sets repository variables |
| **gcloud** | helps you make a YouTube Data API key |
| **tilt** | the dashboard at http://localhost:10350 |

The main Python libraries are yt-dlp and youtube-transcript-api (YouTube), google-genai (Gemini),
Textual (the menu), Chainlit (the chat) and pytest.

## The configuration: four files, four jobs

| File | Its one job |
|---|---|
| `pyproject.toml` (root) | says which folders are packages: everything under `sdks/*`, `apps/*`, `services/*` |
| `mise.toml` | the tools, and every task you run |
| `fnox.toml` | the names of all secrets and settings, the secret values encrypted, and the profiles |
| `.actrc` | how act runs: pinned image, every container labelled `project=adam-seeker-metadata` |

Each package also has its own `pyproject.toml`: its name, what it depends on and the plugins it offers.

### Task names say where they run
Every task is `<where>:<area>:<action>`:

- `local:` runs the code on your machine: `mise run local:videos:update`
- `act:` runs the GitHub workflow in Docker. It **never** commits, pushes or opens issues.
- `gh:` runs the **real** workflow on GitHub. It really commits and opens issues.

A few tasks have no "where" because they are about the whole repo: `install`, `setup`, `test`, `menu`,
`nuke`, `build:*` and `sdk:new`.

### Secrets and profiles, step by step
1. `fnox.toml` lists every secret (`YOUTUBE_API_KEY`, `GEMINI_API_KEY`, the proxy ones) and every
   setting (`MASTER_LIST_METHOD`, `TRANSCRIPT_METHOD`, ...).
2. Secret **values** are stored there only encrypted with age. Two keys can decrypt them: your
   personal key in `~/.config/fnox/age.txt`, and the CI key, which exists only as the GitHub secret
   `FNOX_AGE_KEY`. You change them with `mise run local:secrets:...` (`scripts/secrets.py`), never by
   hand.
3. **Profiles** are named sets of settings: `ytdlp` and `youtube-api` pick the methods, `subagents`,
   `gemini` and `gemini-lite` pick the model, and `proxy` (plus `cookies`, once you run
   `mise run local:cookies:setup`) picks the network. You stack them:
   `mise run local:profile:use -- ytdlp gemini-lite`.
4. Your own private settings go in the git-ignored `fnox.local.toml`, in the `overrides` profile. That
   profile is always applied last.
5. Every task that needs secrets starts with `scripts/fx.sh`. It asks `scripts/fnox_profile.py` for
   the active stack and runs `fnox exec -P <stack> -- <your command>`. So switching the profile once
   changes every task.

## Where the work happens

### The GitHub workflows

| Workflow | When | What it does |
|---|---|---|
| `update-videos.yml` | every day at 06:00 UTC, and by hand | finds new videos and commits them |
| `rebuild-videos.yml` | only by hand | rebuilds the whole list from a fresh fetch |
| `download-transcripts.yml` | only by hand | downloads a few transcripts through direct, proxy or cookies; read-only, commits nothing, uploads them as an artifact |

The two video workflows share the concurrency group `videos-master-data`, so they never push at the
same time. None of the workflows has a `push:` trigger.

### One daily update, step by step
Open `.github/workflows/update-videos.yml` next to this list:

1. **Install dependencies:** `mise run setup:cli`. Only the CLI and its SDKs, not Chainlit or Gemini.
2. **Unlock secrets:** `scripts/ci_unlock.sh` checks that `FNOX_AGE_KEY` can decrypt `fnox.toml`, and
   fails loudly if not (fnox alone would hand over empty values without a word).
3. **Run video update script:** `mise run local:videos:update`. The same command you run at home.
4. **Check for new videos:** counts the added `"video_id"` lines in the diff of
   `data/videos_master.json`. A run that only changed `last_updated` counts as zero.
5. **Commit and push**, and **Create notification issue**, run only if that count is above zero. The
   issue is always the same open one, "📺 New Videos Available for Review"; the workflow comments on it.
6. **Upload logs** runs every time, so a quiet run still leaves its logs as an artifact.

### Follow one command into the code
Step 3 above goes through these files, in this order:

1. `mise.toml`: the task `local:videos:update` runs `scripts/fx.sh uv run seeker videos update`.
2. `scripts/fx.sh` adds the secrets and settings of the active profile stack.
3. `apps/cli/src/seeker_cli/videos.py`, `cmd_update`: picks the video source from
   `MASTER_LIST_METHOD` and calls `update(...)`.
4. `sdks/videos/src/seeker_sdk_videos/service.py`, `update`: loads the list, asks the source for recent
   videos, adds the new ones.
5. `sdks/videos/src/seeker_sdk_videos/sources/` holds the two sources, `youtube_api.py` and `ytdlp.py`.
6. `sdks/core/src/seeker_sdk_core/masterlist.py`: `MasterList` sorts newest first, keeps a `.backup`
   and saves with `indent=2, ensure_ascii=False`.

### Test in three places, in this order
`local:` first, then `act:`, then `gh:`. The workflows call the `local:` tasks, so all three run the
same code. Only the last one can publish anything.

### The knowledge pipeline (on your machine)

```
transcripts ──► seeker knowledge process  (strategy: chunks | english-notes)
                    └─► data/knowledge/<strategy>@<version>/   passages and notes
                              │
                              ▼
              seeker ask, or the chat app  (strategy: keyword | multilingual)
                              │
                              ▼
              seeker eval run / compare  (questions from eval/questions/)
                    └─► data/eval/   and a summary you write into eval/RESULTS.md
```

When a step needs a language model, it never calls an API directly. It uses a **tool** (a versioned
prompt plus the shape of the answer) and a **provider**:

- `queue` (the default): the command writes a request file into the pending queue under data/llm and
  exits with code **75**, which means "waiting". A worker writes the answer; you run the command again.
- `gemini`: asks Gemini directly. The free tier allows about 20 requests a day per model.

Answers are cached per provider and model, so the same question is never paid for twice.

## The tests that keep things honest
`mise run test` runs every package's tests and these repo-wide checks:

| Test | Fails when |
|---|---|
| `scripts/tests/test_primer_docs.py` | a primer (like this one) names a file that does not exist |
| `scripts/tests/test_readme_docs.py` | a README names a task, a path or a `#section` that does not exist |
| `scripts/tests/test_tui_cli_parity.py` | the menu builds a command the CLI rejects, or a CLI option or task is missing from the menu |
| `scripts/tests/test_eval_questions.py` | an evaluation question is malformed |

## Try it (read-only)
None of these change anything.

```bash
mise run local:workspace:graph
```

```bash
uv run seeker plugins
```

```bash
mise run local:profile:show
```

```bash
mise tasks
```

```bash
gh run list --workflow update-videos.yml --limit 5
```

What to look for:

- `workspace:graph` prints the table above. Check that `seeker-sdk-core` depends on nothing.
- `seeker plugins` prints the five plugin groups and, for each name, the class it loads.
- `profile:show` prints the active stack, each setting's value, and for secrets only **set** or
  **not set**, never the value.
- `gh run list` shows the daily runs. Most finish green in under a minute and commit nothing, because
  there was no new video that day.

**Exercise:** pick one task in `mise.toml`, for example `local:transcripts:manage`, and follow it the
way "Follow one command into the code" does. Write down each file you open. If you get lost, the
`docs/architecture.md` section on plugins is the map.

## Mistakes we want to avoid
- **Adding a `push:` trigger to a workflow.** A push that touched a script once started a real rebuild
  on main. The workflows run on a schedule or by hand only.
- **Using `gh:` to try something out.** It commits and opens issues for real. Use `local:`, then
  `act:`.
- **Writing a secret in plain text,** anywhere. The repo is public and git keeps history forever. Use
  the setup tasks; they encrypt the value before it reaches a file.
- **Putting a setting at the top of `fnox.local.toml`.** The local file beats the committed
  `fnox.toml`, so a setting at the top of the local file quietly wins over every profile you pick. Use
  `mise run local:method:set`, which writes it into the local `overrides` profile instead.
- **Putting logic in an app.** Then the CLI, the menu and the chat drift apart. Put it in an SDK.
- **Adding a CLI option or a mise task and forgetting the menu.** The parity test fails. Add it to
  `ACTIONS` in `apps/tui/src/seeker_tui/app.py`, or add an exception with a reason.
- **Expecting a fallback.** If you chose `ytdlp` and it fails, the run fails. Nothing switches to the
  YouTube API behind your back.
- **Saving the master list another way.** Both save paths sort newest first and use the same JSON
  format. A new write path must do the same, or every diff becomes noise.

## Where to go next
1. [02-metadata-and-entry-points.md](02-metadata-and-entry-points.md): how an installed package
   describes itself.
2. [03-plugins-and-entry-points.md](03-plugins-and-entry-points.md): how plugins are found and loaded.
3. [04-the-master-list.md](04-the-master-list.md): the list, its format, how update and rebuild merge.
4. [05-youtube-sources.md](05-youtube-sources.md): where video information comes from (the YouTube
   API, yt-dlp, RSS) and what each one can see.
5. [06-transcripts-and-caption-formats.md](06-transcripts-and-caption-formats.md): transcripts and
   caption formats.
