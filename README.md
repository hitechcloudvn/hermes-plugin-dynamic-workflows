<p align="center"><img src="docs/presentation/images/banner-en.png" alt="Hermes Dynamic Workflows: Describe multi-step agent work as JSON, then run, pause and resume it in Hermes"></p>

# Hermes Dynamic Workflows

**English** · [Tiếng Việt](README.vi.md)

A plugin and Python library for [Hermes Agent](https://hermes-agent.nousresearch.com). A workflow is a JSON file with steps such as "call this agent", "wait for this task" or "choose a branch". The run keeps its state, so it can wait for a review or a webhook and continue later. Version 0.1.0 is a public alpha; the core uses only the Python standard library.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hermes-plugin-dynamic-workflows-en.pptx), [PDF](docs/presentation/hermes-plugin-dynamic-workflows-en.pdf)

<p align="center">
<img src="docs/illustrations/public-release/01-infographic-agent-workflow-loop.png" width="98%" alt="The agent workflow loop">
</p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Validate → Run → Wait → Resume → Close"></p>

## Status

`0.1.0` is a public alpha. It suits local Hermes plugin experiments, library integration and adapter prototypes. It is **not** a hardened boundary for untrusted users. Release notes and known limits: [docs/release/v0.1.0.md](docs/release/v0.1.0.md).

## Installation

### As a Hermes plugin

```bash
git clone https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows.git
cd hermes-plugin-dynamic-workflows

export HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"
mkdir -p "$HERMES_HOME/plugins"
ln -s "$PWD" "$HERMES_HOME/plugins/hermes-dynamic-workflows"
```

For a named profile, use `~/.hermes/profiles/<profile>/plugins/`. Restart Hermes and run `hermes plugins list`. Two tools appear in the `dynamic_workflows` toolset:

| Tool | Purpose |
|---|---|
| `workflow` | Validate, run, check status, save and run scripts |
| `workflow_control` | Overview, status, pause, resume, stop, task_stop, retry |

If `workflow` is missing, check that the link points to the root of this repository (not `src/`) and that the toolset is enabled for the session.

### As a Python package

```bash
uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"
pytest -q
```

Python 3.11 or newer is the target runtime; CI runs the tests on 3.10 to 3.13. There are no runtime dependencies, `pytest` is for development only.

## First workflow

`examples/hello.workflow.json` sends the output of one agent to another. This is its second step:

```json
{
  "kind": "agent",
  "id": "shout",
  "agent": "hermes.uppercaser",
  "input": { "text": "$ref:greet.output.greeting" },
  "output_schema": { "result": "string" },
  "depends_on": ["greet"]
}
```

Run it from the repository folder. The default runner simulates the two demo agents, no model is called:

```bash
python3 - <<'PY'
import json
from hermes_workflows.primitives import workflow_validate, workflow_run, workflow_status

with open("examples/hello.workflow.json") as f:
    definition = json.load(f)

print("validate:", workflow_validate(definition).ok)
handle = workflow_run(definition, inputs={"name": "world"})
status = workflow_status(handle.run_id)
print("status:", status.status)
for step in status.steps:
    print(step.step_id, step.output)
PY
```

```text
validate: True
status: succeeded
greet {'greeting': 'hello, world'}
shout {'result': 'HELLO, WORLD'}
```

## Step kinds

| Kind | What it does |
|---|---|
| `agent` | Calls an agent through the injected runner and validates the output |
| `kanban_agent` | Creates a task on a board and waits for its result |
| `if` | Chooses a branch |
| `parallel` | Fans out with a limited width, then joins |
| `pipeline` | Feeds the output of each step to the next |
| `phase` | Groups steps behind an explicit barrier |

`$ref:inputs.<key>` and `$ref:<step>.output.<field>` pass data between steps.

## Policy

Each workflow carries its own limits. Network and filesystem access are off by default:

```json
"policy": {
  "network": false,
  "filesystem": false,
  "max_parallel": 2,
  "max_agent_calls": 8,
  "max_kanban_cards": 3,
  "max_active_awaits": 2,
  "allowed_profiles": ["qa", "reviewer"]
}
```

The meaning of each field, the script harness and the security model are described in the [reference](docs/REFERENCE.md).

## Let events move the run

A cron job may **start** a workflow, but it should not decide which phase comes next. Use one run per goal: the trigger supplies the inputs, the run waits between phases, and a webhook or a finished task resumes it.

## Examples

| File | Shows |
|---|---|
| `hello.workflow.json` | Two agent steps |
| `hello_script.workflow.py` | A script harness |
| `event_driven_pr_validation_lane.workflow.json` | Pull request validation driven by events |
| `github_issue_lifecycle_hygiene.workflow.json` | Issue life cycle |
| `release_ops_resource_closeout.py` | Cleaning up with finalizers |
| `scoped_session_grant.json` | A narrow permission for one session |
| `issue_controller.loop.json` | A feedback loop |

The full guide is in [examples/README.md](examples/README.md).

## Documentation

- [Reference](docs/REFERENCE.md): concepts, configuration, scripts, security model, project map
- [DESIGN.md](DESIGN.md): architecture and reasons
- [CHANGELOG.md](CHANGELOG.md): version history
- [Hermes plugin guide](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins)

## Tests

```bash
python3 -m compileall -q __init__.py src/hermes_workflows tests
PYTHONPATH=src python3 -m unittest discover -s tests -v
uv run --extra dev pytest -q
uv build
```

CI runs on every push and pull request; a `v*` tag starts the release workflow.

## License

MIT, see [LICENSE](LICENSE).

## Repositories

[![CI](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows>
- GitLab: <https://gitlab.com/hitechcloudvn/hermes-plugin-dynamic-workflows>

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
