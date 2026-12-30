<p align="center"><img src="images/banner-en.png" alt="Hermes Dynamic Workflows"></p>

# Hermes Dynamic Workflows: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Describe multi-step agent work as JSON, then run, pause and resume it in Hermes.

Download: [PowerPoint](hermes-plugin-dynamic-workflows-en.pptx) · [PDF](hermes-plugin-dynamic-workflows-en.pdf)

## Where agent work usually breaks

| Before | With this project |
| --- | --- |
| A timer wakes the agent and it plans the same phase again | One run with phases and waits that are written down |
| "Did QA finish?" is buried in the chat history | workflow_control status shows each step |
| Automation written by a model has too much power | Real effects go through capabilities the host approves |
| Temporary sessions and listeners are left behind | Finalizers clean up after success, failure or timeout |

## What you can use

<img src="images/features-en.png" alt="Workflows in JSON; Waits that last; Operator controls; Script harnesses; Policy per workflow; Finalizers">

## Screenshots

**The agent workflow loop**

<img src="../../docs/illustrations/public-release/01-infographic-agent-workflow-loop.png" alt="The agent workflow loop">

## Life of a run

<img src="images/flow-en.png" alt="Validate → Run → Wait → Resume → Close">

## Main modules

| Part | What it does |
| --- | --- |
| primitives.py | Public functions and tool facade |
| runtime.py | Interpreter for JSON workflows |
| vm.py, vm_guest.py | Subprocess for script harnesses |
| events.py | Event broker for waits |
| capabilities.py | Approved side effects and policy |
| controls.py, resources.py | Operator controls and finalizers |
| examples/ | Runnable workflows and scripts |

## Try it

1. Clone the repository and link it into the Hermes plugins folder
2. Restart Hermes and check hermes plugins list
3. Run examples/hello.workflow.json with the snippet in the README

```bash
git clone \
  https://github.com/hitechcloudvn/hermes-plugin-dynamic-workflows
cd hermes-plugin-dynamic-workflows

export HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"
mkdir -p "$HERMES_HOME/plugins"
ln -s "$PWD" "$HERMES_HOME/plugins/hermes-dynamic-workflows"

# restart Hermes, then
hermes plugins list
```

## Alpha limits

- **Not a sandbox for hostile users.** Use it with trusted workflows; the boundary is not hardened yet
- **The default runner simulates agents.** StubAgentRunner is for demos; the host supplies the real one
- **parallel is modelled.** Joins are deterministic, real concurrency belongs to the host adapter
- **Local stores.** Several hosts sharing runs need their own shared store adapter

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hermes-plugin-dynamic-workflows-en.pdf)
