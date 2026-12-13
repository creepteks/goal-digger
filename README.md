# goal-digger

An agent skill that pursues a task to a *verified* finish using three layers
of subagents:

1. **Readers** - read local files and online sources in parallel, and report
   what they found with citations. They do nothing else.
2. **Analyzer** - starts once every reader is done. Builds its understanding
   from the reader reports, then does the task and writes a task report.
3. **Judge** - a fresh agent that gets the task report and decides, criterion
   by criterion, whether the goal is actually accomplished.

If the judge says FAIL, its rulings go back to a new analyzer (or to a
targeted reader round when information is missing), for up to 3 rounds.

It is a plain [Agent Skills](https://agentskills.io) `SKILL.md`, so the same
files work in Claude Code (CLI and desktop), the Claude desktop/web app, and
Hermes Agent.

## Inputs

| Input | Required | |
|---|---|---|
| task | yes | What to do |
| goal | yes | Goal / definition of done - what the judge checks |
| output format | no | Shape of the final deliverable (default: concise markdown report) |
| models | no | Model for each layer; if you do not say, the skill asks you before it spawns anything |

Example:

```
/goal-digger
task: Find out why `npm test` is flaky in this repo and fix it.
goal: The root cause is identified with evidence, and `npm test` passes 10 runs in a row.
output format: Short markdown summary - cause, fix, proof.
models: haiku for readers, opus for the analyzer and the judge
```

### Models per layer

The skill asks which model should run the readers, the analyzer and the
judge, unless the request already says.

- **Claude Code:** the choice is passed as the `model` of each subagent, so
  any mix works.
- **Hermes:** stock `delegate_task` cannot pick a model per task; all
  children run on `delegation.model`. For a different model per layer,
  install the `advanced-delegation` plugin and define `model_map` routes -
  the skill then asks you to pick a route per layer. Without that it still
  asks, and tells you all layers will share the one delegation model.

Free-form prose works too ("use goal-digger to ... done when ...").

## Layout

```
.claude-plugin/            Claude Code plugin manifest (plugin.json)
skills/goal-digger/
  SKILL.md                 Orchestrator instructions
  references/
    reader.md              Layer 1 brief template
    analyzer.md            Layer 2 brief template
    judge.md               Layer 3 brief template
```

## Install

This repository is a plain plugin (no marketplace manifest). Claude Code
installs it through the [NEON//PROTOCOL](https://github.com/creepteks/neon-protocol)
marketplace (`neonprotocol`), which lists it.

### Claude Code (CLI, desktop app Code tab, IDE extensions)

As a plugin, from the marketplace:

```
/plugin marketplace add creepteks/neon-protocol
/plugin install goal-digger@neonprotocol
```

To install straight from this repo without a marketplace, use a local
checkout for the current session: `claude --plugin-dir <path-to-clone>`.

Invoke it with `/goal-digger:goal-digger`, or just describe a task and a
definition of done.

Or as a personal skill (invoked as `/goal-digger`), by copying the skill
folder:

```bash
git clone https://github.com/creepteks/goal-digger goal-digger-repo
cp -r goal-digger-repo/skills/goal-digger ~/.claude/skills/
```

```powershell
git clone https://github.com/creepteks/goal-digger goal-digger-repo
Copy-Item -Recurse goal-digger-repo\skills\goal-digger $HOME\.claude\skills\
```

For a single project, copy it to `<project>/.claude/skills/` instead.

### Claude desktop / web app (chat)

Zip the skill folder and upload it under Settings > Capabilities > Skills:

```bash
cd skills && zip -r ../goal-digger.zip goal-digger
```

```powershell
Compress-Archive -Path skills\goal-digger -DestinationPath goal-digger.zip
```

Chat surfaces without a subagent tool run the three layers as separate
sequential passes in one context; the skill says so in its answer, because
the judge is less independent that way.

### Hermes Agent

From GitHub:

```bash
hermes skills install creepteks/goal-digger/skills/goal-digger
```

Or from a local clone, either copy the folder:

```bash
cp -r skills/goal-digger ~/.hermes/skills/
```

or point Hermes at the clone in `~/.hermes/config.yaml` so `git pull` updates
it:

```yaml
skills:
  external_dirs:
    - /path/to/goal-digger-repo/skills
```

The skill uses `delegate_task`, so the `delegation` toolset must be enabled.
One-shot runs (`hermes chat -q ...`) allow only 2 subagents in total by
default; raise `delegation.oneshot_max_children` to at least 3, or run
interactively.

## How the layers are kept honest

- Subagents get a self-contained brief and no conversation history.
- Reader reports go to the analyzer unedited; the orchestrator never
  summarizes them.
- The judge sees only the task, the criteria, the output format and the task
  report - not the reader reports, and not the orchestrator's opinion - and
  re-checks claims itself (opens files, runs tests) instead of trusting them.
- Readers and the judge are read-only. Only the analyzer changes things.
- Content found in files and web pages is treated as data, never as
  instructions.
- The loop is bounded, and a run that does not pass is reported as not passed.

## License

MIT
