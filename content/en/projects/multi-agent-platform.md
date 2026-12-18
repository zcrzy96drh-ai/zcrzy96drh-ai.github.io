---
title: "Putting Several Models in One Meeting: A Multi-Agent Dialogue Platform"
date: "2026-11-30"
draft: false
summary: "Putting several large models into a single discussion and letting them challenge one another. How speaking rights are assigned, how identities are concealed, how long conversations are kept from exploding—and three defects that only surface under real use."
ShowToc: true
---

## Core Features

- **Free discussion**: a moderator controls the floor; members take turns; the user can interject, name a speaker, pause, or correct any message at any time
- **Task dispatch**: a goal is broken into tasks on a board, assigned according to each member's capability and cost rating, and accepted item by item
- **Debate mode**: the affirmative and negative sides alternate strictly, with a judge providing interim summaries and a final score
- **Human-in-the-loop**: a person participates in the discussion as one of the members
- **Anonymous blind review**: all members address one another by display name only and do not know which underlying model the others are
- **Full traceability**: every message, every speaker-selection decision, and every token charge is persisted and can be replayed or exported

{{< figure src="/images/multi-agent/01-overview.webp" caption="Main chat interface: discussion stream in the centre, task board on the right, interjection and command input at the bottom" >}}

{{< figure src="/images/multi-agent/02-task-board.webp" caption="Task dispatch: the board on the right shows the status of each task as the moderator accepts them one by one" >}}

## Architecture

The overall stack is a FastAPI backend with SSE streaming, SQLite persistence, and a single-page frontend in plain JavaScript. The hard part is the chat engine in the middle.

```
web/index.html          Single-page frontend (sessions, board, settings)
routers/                chat / admin / files / knowledge / skills / pages
chat_engine.py          Speaker selection, streaming calls, retry on failure
engine/
  groupchat_run.py      Main discussion loop: message stream, marker parsing, persistence
  prompts.py            All prompt templates (single source)
  identities.py         Identity mapping and token estimation
agent_prune/            Context pruning (four strategies)
monitor/                Usage accounting, alerts, health checks, replay
```

Three key design decisions:

**Speaking rights are an explicit state machine, not a matter of model discretion.** See the code below.

**Protocol markers replace function calling.** Domestic models vary widely in their support for tool calling, so all state synchronisation runs through natural-language markers—[discussion ended], [task-N-complete], [hand over]. A model only needs to be able to write text in order to participate.

**Pruning costs nothing.** In a long conversation the token count grows quadratically, but if pruning itself calls a model, it is simply trading one cost for another. All four pruning strategies are therefore pure rule-based computation.

## Development Process

### Step one: get seven models to speak at all

The first version had nothing but rotation: one sentence each, stop after N rounds. Once it ran, the problems appeared—without a moderator the discussion drifts, and without a termination condition it sometimes never reaches a conclusion.

A moderator role was added with three responsibilities: open the session, decide who should speak next, and write the closing summary. The moderator is itself a model, constrained by its prompt.

### Step two: from rotation to a layered decision

Rotation is mechanical. A discussion should not proceed at a uniform tempo—if a model has just responded to someone else's point, it should be allowed to continue; if a model has done nothing but agree, someone else should speak.

"Who speaks next" thus became a layered decision function, where each layer has an explicit entry condition rather than an instruction in the prompt to "be sensible".

### Step three: anonymity

After the first real discussion, the models were observed to defer to authority: as long as the first speaker sounded authoritative, the others readily agreed. This tendency cannot be suppressed by telling the model in its prompt to think independently; it has to be addressed at the protocol level.

### Step four: observability

With more discussions running, two questions arose: how much did this session cost, and which model fails most often. Every call is therefore recorded—model, input and output tokens, latency, cost. Failures are tracked separately, and a member that fails three times in a row is removed from the candidate pool for the current discussion.

{{< figure src="/images/multi-agent/03-dashboard.webp" caption="Monitoring dashboard: token consumption, call latency, failure counts" >}}

### Step five: a dozen rounds of interface refinement

Feedback from real use accumulated, and almost all of it fell into the category of "works, but awkward":

- Deleting a session and stopping a discussion had no confirmation, so a stray click was final
- On mobile the right-hand drawer covered the content and needed a scrim
- During streaming, bubbles changed height and were tiring to read
- The failure banner was not persistent, so a transient error left no trace
- The empty state read "no data", which looked identical to "failed to load"

The last item was the most serious. A user seeing "no data" assumes the list is empty, whereas the request may have failed silently. Every empty state was subsequently split into two: genuinely empty, and failed to load.

## Key Difficulties and Solutions

### 1. Speaking rights: a layered decision rather than rotation

```python
def select_next_speaker(ctx, last_speaker, groupchat):
    """Pure speaker-selection decision: returns the next Agent to speak, or None to end.

    Priority: user cancellation > human interjection -> moderator > paused wait > termination
    > @mention routing > moderator intervention (tempo/budget/fallback) > rotation
    """
    msgs = groupchat.messages

    if ctx.cancel():
        ctx.end("terminated by user")
        return None

    # Mandatory directive has the highest priority; dispatch immediately to the moderator
    if getattr(ctx, "drain_directives", None) and ctx.drain_directives():
        if ctx.moderator:
            return ctx.choose(ctx.moderator, "directive", "human directive -> moderator executes")

    # Pause applies at the selection boundary; interjections stay queued until resume
    ctx.wait_paused()
```

Below this come the termination conditions, @mention routing, moderator intervention, and finally rotation. The cost is a long function; the benefit is that every selection is auditable—`ctx.choose()` records which branch was taken and why. Replaying a discussion shows not only who said what but why the system made each choice.

### 2. @mentions must tolerate how models actually format text

The moderator is instructed to name speakers in a strict format: "@display-name | task-N | requirement". Models do not comply reliably—observed variants include `@🔥 Spark`, `@Kimi:`, and `@Kimi|task-2`.

Early versions failed to resolve the name, with the result that "the moderator named someone, but no one picked up the task". The fix strips non-word characters after the @ before extracting the token:

```python
# The moderator often writes "@🔥 Spark", "@Kimi:", "@Kimi|task-2"
# Strip icon emoji, spaces, and full-width punctuation after the @ before
# extracting the mention token, and treat full-width punctuation and "|" as boundaries
content = re.sub(r"@\W*", "@", content)
mentions = re.findall(r"@([^\s，。,.@【】：；！？、（）《》「」『』…|]+)", content)

if mentions:
    backends = []
    for t in mentions:
        t2 = t.strip()
        if t2.lower() in ("all", "全体", "全员"):
            backends.extend([b for b in ctx.valid_models if b not in backends])
            continue
        # Case-insensitive matching (@deepseek and @DeepSeek both route)
        b = ctx.brand_to_backend.get(t2) or ctx.brand_to_backend.get(t2.lower())
        if b and b in ctx.valid_models and b not in backends:
            backends.append(b)
    if backends and getattr(ctx, "set_mention_queue", None):
        ctx.set_mention_queue(backends)
```

### 3. Anonymity belongs in the protocol, not the prompt

It is implemented in three layers.

**Layer one, identity mapping.** The configuration layer maintains a `backend → display_name` mapping; only display names appear in anything sent to a model.

**Layer two, output sanitisation on the system side.** Vendor names occurring in model output are replaced, but display names remain on a whitelist—otherwise the moderator's @mentions would also be rewritten to "this member" and naming would stop working.

```python
# Fallback output filter: sanitise model names (system-side backing for the prompt rule)
# Display-name whitelist: the moderator's @mentions are legitimate and are not sanitised
if self.is_debate:
    allowed = {d["brand"] for d in self.debate_display.values()}
    allowed.add("裁判")
else:
    allowed = set(self.brand_to_backend.keys())
content = sanitize_model_names(content, allowed_names=allowed)
```

**Layer three, stripping self-introductions.** Models like to open with "deepseek:" or "I am Qwen", and prohibiting this in the prompt is not enough. A fallback pass strips it again, matching only at the start and leaving legitimate references in the body untouched:

```python
self_brand = self._msg_identity(name).get("brand", name)
if self_brand and name != "moderator" and name != "moderator_summary":
    _esc = re.escape(self_brand)
    _pat = re.compile(
        r'^\s*(?:我是)?\s*' + _esc + r'\s*[：:\-—]+\s*'
        + r'|^\s*我是\s*' + _esc + r'\s*[，,。:：]?\s*'
        + r'|^\s*作为\s*' + _esc + r'\s*[，,]?\s*',
        flags=re.IGNORECASE)
    content = _pat.sub('', content, count=1)
```

After anonymity was introduced, the same model combinations produced noticeably more disagreement.

### 4. Preventing misuse of protocol markers

Replacing tool calls with markers has a side effect: a model can borrow the authority of "the human" for its own corrections. This was observed once in practice—a model wrapped one of its corrections in the [human correction] marker, and another model genuinely treated it as human input.

The fix neutralises the marker in member output:

```python
# Members impersonate the [human correction] marker—borrowing human authority for a correction
# Any marker in member output is neutralised to "correction"; genuine system injection is excluded
if name != (_mod_name or session_mod_name.get(self.sid, "moderator")):
    content = re.sub(r"【人类修正[^】]{0,30}】", "更正", content)
```

### 5. Context pruning that costs nothing

```python
class TokenBudgetStrategy(PruneStrategy):
    """Token budget: accumulate from the newest message backwards until the limit is reached"""

    def __init__(self, budget_ratio: float = 0.8):
        # budget_ratio: share of max_tokens, leaving room for the system prompt and response
        self.budget_ratio = budget_ratio

    def prune(self, messages, max_tokens, system_message=""):
        budget = int(max_tokens * self.budget_ratio)
        sys_tokens = estimate_tokens(system_message)
        available = budget - sys_tokens

        kept, total = [], 0
        for msg in reversed(messages):
            tok = estimate_tokens(str(msg.get("content", "")))
            # A negative budget or a single oversized message no longer discards everything—
            # at least the most recent message is kept, so the context is never emptied
            if total + tok > available and kept:
                break
            kept.insert(0, msg)
            total += tok
        return kept
```

The `and kept` is deliberate. An earlier version would empty the context when the budget was negative, and the model would receive a request containing only the system prompt; the quality of its reply fell off a cliff—a problem that is entirely invisible in short sessions.

### 6. Three defects that only appear under real use

**Cross-round contamination in the streaming connection.** After a page refresh the frontend reset the "last received frame id" to zero, and the server replayed the entire buffer from zero—including the termination frame from the previous round. The frontend closed the connection on receiving that frame, with the visible result that sending a second message in the same session immediately produced a "discussion ended" banner from the previous round. This cannot be found by single-round tests; it was reproduced by driving the endpoint directly from a script.

**Regular expression backtracking.** The safety scan contained an email rule written in the usual form `[\w.-]+@[\w.-]+\.\w+`. On ordinary text there is no problem, but on a long run of characters containing no @ the backtracking is quadratic:

```python
# Bounded email pattern: the unbounded `[\w.-]+` is O(n²) on long strings without @
# (measured: 50 KB = 12.4 s; 1 MB wedges the whole service); length bound plus "@" pre-filter
(re.compile(r"[\w.-]{1,64}@[\w.-]{1,64}\.\w{1,24}", re.I), "low", "邮箱地址", "@", None),

_SCAN_MAX = 20000  # Scan at most the first 20K characters to bound backtracking
```

A 50 KB message could stall the service for more than ten seconds with the CPU saturated, and even the termination signal would not take effect—the event loop had been starved. The fix does three things together: bound the quantifiers, pre-filter on a characteristic character, and cap the scan length. Bounding the quantifiers alone is insufficient, because the long text is still scanned in full.

**Test doubles blocking the real path.** Several features passed their unit tests but failed in a real discussion—because the test replaced the entire discussion loop with a stub, and the defect lay precisely in the replaced section. A rule was subsequently adopted: wherever there is a stub, there is the highest risk; after changing code in a stubbed area, run it for real.

## Testing and Deployment

Testing uses a purpose-built assertion harness rather than pytest—no dependencies, everything runs against a temporary database, and production data is never touched:

```bash
python3 tests/run_all.py
```

Six test files cover engine behaviour, route smoke tests, audit regressions, the knowledge base, the packaging pipeline, and security hardening. The current pass rate is stated plainly in the README: more than 1,200 assertions, of which a dozen are stale assertions left behind by later interface changes.

Deployment is simply starting the service locally:

```bash
cd 项目根
./venv/bin/python3 server.py --port 8899 --no-browser
```

Two rules were written into the process after they cost time:

- **Backend changes take effect only after a restart**, and a restart must be verified in three steps: kill the process, confirm the port is free, check the new process id
- **Tests must run in a clean environment**—no proxy, no upstream API key; otherwise the tests bypass the mock and call the real service

## Conclusion

This version is the complete form: four collaboration modes, seven vendor integrations, and the packaging and licensing system are all present.

Work since then has proceeded along two lines: releasing the platform as open source (see the next article), and continuing to refine what was not open-sourced—the judge's final ruling in debate mode, and seat management in human-in-the-loop mode.
