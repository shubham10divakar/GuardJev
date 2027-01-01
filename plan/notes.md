# Notes and open decisions

## Open decisions

The plan assumes the recommended choice until the maintainer decides otherwise.

1. **First focus.** Recommended: agents, because GuardJev can really block there. Alternative: PC
   scanning first.
2. **Default behaviour.** Recommended: ask on suspicious, block only on hard rules. Alternative:
   strict automatic blocking.
3. **If the MiniLM comparison wins.** Recommended: ship the better model and report both. Alternative:
   ship only the from-scratch model.
4. **SafeJEV.** Recommended: keep its policy and MCP proxy, since they are not a model. Alternative:
   write our own.
5. **Paper focus.** Recommended: trust-aware input for agent safety, the clearest step beyond Cyber-Jev.

## Log

### 2027-01-01 — planning

- Repository created and plan written. Nothing is implemented or trained.
- Dataset licences checked: LOLBAS, GTFOBins and NL2Bash are GPL-3.0, so they moved from training to
  held-out testing.
- Claude Code hooks let an action through when the hook fails or times out, unless `onFailure` is
  `"block"` ([docs](https://code.claude.com/docs/en/hooks)).
- The published `cyberjev` package requires PyTorch, so GuardJev will load its ONNX file directly.
- SafeJEV's `scan()` is the right entry point for the hook: it returns `ask` as a result, whereas
  `check_tool_call()` also runs an approver, which would compete with Claude Code's own prompt.

### 2027-01-01 — change of direction: own model from scratch

- The maintainer chose a multi-use security cross-encoder trained from scratch, with no other Jev model.
  This replaces the plan to load Cyber-Jev's weights and fine-tune `command_risk` from Nano-Jev.
- `03_command_risk.md` became `03_model_design.md`.
- The Cyber-Jev paper is published, so GuardJev cites it and discloses the relation.
