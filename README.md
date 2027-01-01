# GuardJev

**A local security guard for your PC and your AI agents.** GuardJev checks commands, scripts,
files, links and agent actions on your own machine, then a fixed policy decides: **allow**,
**ask** or **block**.

> **Status: planning.** Nothing is implemented and there is no PyPI release yet.
> Everything below describes the intended design.

GuardJev is part of the Jev family of small, local decision models: text in, a probability per
option out, no generated text. It builds on two sibling projects:

- [Cyber-Jev](https://github.com/shubham10divakar/CyberJev): prompt injection, phishing URL and
  web attack checks.
- [SafeJEV](https://github.com/shubham10divakar/safejev): policy, approvals, audit log and MCP proxy.

Its new part is `command_risk`: is this shell command or script safe, suspicious or malicious?

## Planned use

```bash
pip install guardjev
guardjev check "powershell -enc ..."      # score one command, script, file or URL
guardjev install claude-code              # check every agent tool call before it runs
guardjev proxy -- <mcp server command>    # same, for any MCP client
guardjev scan                             # review startup entries, tasks, ports, Defender status
guardjev watch                            # watch Downloads and startup locations
```

## What it is not

GuardJev is a second layer, **not an antivirus replacement**. Keep Microsoft Defender (or your
own antivirus) on. A Python package has no kernel driver, so GuardJev can only *block* actions
that pass through it, such as agent tool calls. For everything else it detects and alerts.

## Plan

- [Aims, scope and success criteria](plan/00_aims.md)
- [Implementation plan](plan/01_implementation_plan.md)
- [Threat model](plan/02_threat_model.md)
- [`command_risk`: data, training and evaluation](plan/03_command_risk.md)
- [Notes and open decisions](plan/notes.md)
