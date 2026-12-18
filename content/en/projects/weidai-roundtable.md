---
title: "From My Tool to Someone Else's Tool: Open-Sourcing the Platform"
date: "2026-12-03"
draft: false
summary: "Open-sourcing is not pushing code to a remote. It means dismantling every vendor assumption, deleting half of what you built, writing a threat model you never needed before—and discovering three long-standing defects on the eve of release."
ShowToc: true
---

> **Repository**: [github.com/zcrzy96drh-ai/weidai-roundtable](https://github.com/zcrzy96drh-ai/weidai-roundtable)

## Core Features

- **Group discussion**: members speak in turn, with the moderator deciding who speaks next and when to close
- **Blind review experiments**: members do not know one another's underlying models and see only display names
- **Task dispatch**: a goal is broken into board tasks, assigned by capability and cost, and accepted independently
- **Traceability**: every message, every selection decision, and every token charge is persisted, replayable, and exportable

```bash
git clone https://github.com/zcrzy96drh-ai/weidai-roundtable.git
cd weidai-roundtable

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env          # Enter your model configuration
python3 server.py             # http://127.0.0.1:8899
```

{{< figure src="/images/roundtable/02-chat.webp" caption="A discussion after startup" >}}

## Architecture

```
server.py          FastAPI assembly layer (entry point)
chat_engine.py     Chat engine core (selection, task markers, streaming, sanitisation)
engine/            Discussion loop, prompts, identities, strategy
routers/           admin / chat / files / knowledge / pages / skills
monitor/           Session monitoring, metrics, health checks, alerts
knowledge/         Knowledge base (history and summaries)
web/               Frontend pages
tests/             Tests
```

Stack: FastAPI, pyautogen 0.9, SQLite, plain JavaScript, any OpenAI-compatible endpoint.

The central trade-off: **no dependency on any single vendor's features.** Model integration recognises only three values—`base_url`, `model`, and `api_key`—and the core contains no vendor branching.

## Development Process

### Step one: dismantle every vendor assumption

The development version hard-coded seven vendors: a backend identifier for each, a set of default endpoints and model names, and individual special cases.

Convenient for personal use, and a burden once open-sourced. Anyone wanting to connect their own model would first have to work through a list of names they did not recognise.

All of it was therefore removed:

```bash
# Only three values remain in .env
OPENAI_API_KEY=sk-...
OPENAI_BASE_URL=https://your-provider.example.com/v1
OPENAI_MODEL=your-model-name
```

Removing it revealed something: the core had never actually depended on any vendor's particular features. Those special cases all lived in the configuration and adaptation layers, and the collaboration logic was unchanged by their removal.

### Step two: delete half of what you built

The development version also carried an entire packaging and licensing system. Useful to me, useless to a user. More awkward still, it was scattered widely—a handful of database tables that existed only for licensing, a licensing redaction stage in the diagnostics bundle, and a licensing object embedded in the API.

Removal was more troublesome than expected: several tables had long since lost their writers, leaving only queries. After deletion the tests revealed assertions that had been checking fields of those dead tables all along—they had never failed because they had never really been executed.

The modes were narrowed as well: of four collaboration modes, debate and human-in-the-loop were less complete than the other two, and keeping them would only suggest something was broken. The open-source version retains only free discussion and task dispatch, but retains them in full rather than in a reduced form.

### Step three: consolidate the version number

The version number appeared in several places: the server entry point, the startup banner, and an API response. Forget one, and the interface reports v3.1 while the API reports v3.2.

It was consolidated into a single constant referenced everywhere. Left alone this does no immediate harm, but it makes the project look unreliable at first glance to anyone taking it over.

### Step four: rewrite the README

The first README was a feature list and read like marketing copy. The second was rewritten around concrete scenarios:

```markdown
# weidai-roundtable

Put several large models at the same table and hold a discussion with a moderator.

You ask a question and seat several models as members. The moderator opens the session,
calls on speakers, and keeps the pace; when the discussion ends it writes a summary in
four parts—conclusion, evidence, disagreements, open questions. Members address one
another only by display name and do not know which model is which.
```

A section titled "a pitfall we hit" was added as well:

```markdown
### A pitfall we hit

Reasoning models can be particular about parameters. In testing, Kimi's `kimi-k2.6`
accepts only `temperature=1`; any other value returns 400 from the provider, and the
visible symptom is that this member fails three times and is removed from the discussion.
If a model goes quiet for no apparent reason, check the provider error in the server log.
```

## Key Difficulties and Solutions

An independent review was carried out before release: another agent read the code without making changes and searched specifically for defects. Three of its findings were memorable because none had been introduced by recent code—all three had been there all along.

### 1. After pressing Stop, the interface reports a normal completion

When a user terminates a session, the termination reason is "user terminated", but the cleanup logic read the cancellation flag one step too late—at the moment of reading it had not yet been set.

The consequence was not merely incorrect wording: the system treated the round as having completed normally and issued another moderator summary call. The user pressed Stop; the bill increased.

The fix moves the flag read ahead of the cleanup.

### 2. Certain exceptions lock a session permanently

While running, a session holds a "running" marker that is cleared on normal completion. If an unhandled exception is raised midway, the cleanup code never executes—and the session can never be started again; every attempt returns 409 "already running".

The characteristic of this class of bug: it is invisible as long as nothing crashes, and once something has crashed the session is ruined.

```markdown
- **Exit paths closed (P0)**: sessions no longer lock permanently at 409 after an exception
  or CancelledError; the cleanup list includes session_pause; the three error paths—"no
  models, early return", "runtime exception", and "unexpected exception"—all emit a done
  frame with ended_by=error, and SSE replay terminates on done.
```

### 3. Read endpoints require a token, write endpoints did not

This is, on reflection, somewhat absurd. To prevent others on the local network from reading my sessions, I added authentication to the read endpoints—but none to the write endpoints: start a discussion, send a message, upload a file.

On the surface it seemed acceptable, since the data could not be read anyway. But the most expensive write endpoint is "start a group chat", and it genuinely calls the models. Anyone able to reach the machine could consume my API quota for free.

```markdown
- **Write-endpoint authentication closed (P2)**: all seventeen session write endpoints
  (start, upload, interject, pause, stop, task board, rename, and others) now follow the
  same rule as read endpoints—permitted from the loopback interface, 401 from remote
  clients without a token. Previously the rule was inverted: reads required a token and
  writes did not, so the most expensive LLM call could be triggered anonymously.
```

### 4. The threat model

Software for personal use does not need a threat model; open-source software does. Writing the document forced a number of assumptions that I knew but had never written down into explicit statements:

```markdown
## Threat model

- **Loopback binding**: by default the service listens on 127.0.0.1:8899 and is reachable
  only from the local machine.
- **`sid` is the only session credential**: anyone who can guess or enumerate a `sid` can
  read and write the corresponding session.
- **Content is sent to a third-party LLM**: discussion text and knowledge-base summaries
  are sent to the model provider you configure. Do not enter confidential data.
- **API keys are stored in plaintext**: database files and `.env` have permissions
  restricted to 0600.
- **ADMIN_TOKEN**: mandatory for any external deployment; without it the server refuses
  to start.
```

The final boundary was stated too: boundary markers in prompts and model-name sanitisation are mitigations, not a security sandbox. Under adversarial input there is no guarantee that model identity will not leak. Writing that sentence was uncomfortable, but stating it plainly is more useful than pretending otherwise.

### 5. The licence boundary

MIT was chosen because the project exists to be modified. But MIT covers only what I wrote.

Among the several dozen dependencies, one deserves attention: the official `lxml` wheel statically links an LGPL build of iconv. This project is distributed as source without a bundled virtual environment, so it is not a distributor of that binary; anyone who packages the entire environment for delivery would need to reassess the obligation.

This is recorded in the third-party notices—not to disclaim responsibility, but so that whoever takes the project over knows where the boundary lies.

## Testing and Deployment

Tests require no API key and run entirely against a temporary database:

```bash
python3 tests/run_all.py
```

A batch of previously uncovered paths was added before release: SSE termination, session deletion, and exit paths. One further item is worth mentioning—three assertions were "green for the wrong reason": they checked source strings rather than behaviour, and converting them to real behavioural assertions revealed that the corresponding features had in fact been broken for some time.

CI runs on GitHub Actions, and the first run surfaced two observability and race-condition problems—the kind that almost never appear locally, where timing is more forgiving.

Deployment takes three steps: clone, create a virtual environment, fill in `.env`. The default binding is loopback only; any external deployment must set `ADMIN_TOKEN`, or the server refuses to start.

## Conclusion

After the repository was published, the first person to open an issue pointed out that a parameter name in a README example was wrong. Fixing it made me realise this was probably the first time anyone had actually read the project—until then, every judgement about whether something was clear had been my own guess.

Planned work: finish debate mode and return it to the open-source version, and add a connectivity self-check to model integration so that new users do not discover a misconfiguration only after it fails.
