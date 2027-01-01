# Notes and open decisions

## Open decisions

The plan assumes the recommended choice until the maintainer decides otherwise.

1. **First focus.** Recommended: agents, because GuardJev can really block there. Alternative: PC
   scanning first.
2. **Default behaviour.** Recommended: ask on suspicious, block only on hard rules. Alternative:
   strict automatic blocking.
3. **Weights licence.** Recommended: train `command_risk` on permissive data only, and keep
   Cyber-Jev's non-commercial weights as an optional extra. Alternative: non-commercial weights
   with more data to choose from.
4. **Starting weights.** Recommended: Nano-Jev, whose weights are MIT. Cyber-Jev's are closer to the
   task but non-commercial. Compare both on the validation set if the licence choice in 3 allows it.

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
