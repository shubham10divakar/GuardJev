# 01 — Implementation plan

Aims: [`00_aims.md`](00_aims.md). Log and open decisions: [`notes.md`](notes.md).

## ▶ Resume here

Planning only; no code yet. Next: settle the open decisions in `notes.md`, then step 1.

## How a check flows

```
Claude Code hook ─┐
MCP proxy ────────┤                                          ┌─ allow
Python / CLI ─────┼─► normalise ─► rules ─► models ─► policy ─┼─ ask
file watcher ─────┘   (decode,     (fixed)  (raise             └─ block
                       split)               risk only)               │
                                                          audit log ◄─┘
```

1. **Normalise:** split chained commands, unwrap `cmd /c`, `powershell -Command` and `bash -c`,
   and decode `-EncodedCommand` and simple base64. Both the original and decoded text are checked.
   Nothing is ever executed to decode it.
2. **Rules:** each has an id, a severity, a reason, and tests for both hits and near misses.
3. **Models:** skipped when a hard rule has already blocked.
4. **Policy:** SafeJEV's policy. By default `critical` blocks and `high` asks.

## What is reused

- **SafeJEV** (core dependency; its core needs only `pyyaml`): `Policy`, `Authorizer`, `AuditLog`,
  `MCPProxy`. GuardJev adds its checks through the `SafeJEV(detectors=[...])` argument.
  SafeJEV's own detectors are heuristic today, as it has no published trained weights.
- **No other Jev model.** GuardJev trains its own; see [`03_model_design.md`](03_model_design.md).

## Packaging

| Install | Adds |
|---|---|
| `guardjev` | rules, policy, CLI, Claude Code hook, MCP proxy |
| `guardjev[model]` | `onnxruntime`, `tokenizers`, `huggingface_hub` |
| `guardjev[watch]` | `watchdog`, `psutil`, desktop notifications |
| `guardjev[mcp]` | MCP server |

Python 3.10+. Code licence Apache-2.0, like the siblings. `guardjev` was unused on PyPI on 2027-01-01.

## Layout

```
guardjev/
  __init__.py      check(), Guard, Verdict
  engine.py        normalise → rules → models → policy
  normalize.py     splitting, unwrapping, decoding
  rules/           commands.py  paths.py  files.py
  models/          ONNX runtime, registry, calibration
  integrations/    claude_code.py  mcp_proxy.py  mcp_server.py  decorator.py
  host/            windows.py  watch.py  defender.py  quarantine.py
  service.py       local background service
  audit.py         redaction and hash chain on top of SafeJEV's log
  cli.py
  policies/        observe.yaml  default.yaml  strict.yaml
training/          not shipped in the wheel
tests/  plan/
```

## Steps

Each step ends with passing tests and a commit.

### Release 0.1: guard agents, no model

- [ ] **1. Setup.** List `guardjev/` in the outer repo's `.git/info/exclude`. Add
  `pyproject.toml`, licence, `.gitignore`, CI on Windows and Linux.
- [ ] **2. Normaliser.** Done when nested and encoded examples unwrap to the expected text, and
  malformed input never crashes it.
- [ ] **3. Rules.** First set:
  - download piped straight into a shell or `Invoke-Expression`
  - recursive deletion of home, drive roots or system folders
  - turning off Defender, the firewall or logging; adding Defender exclusions
  - deleting shadow copies or backups
  - creating startup entries, scheduled tasks or services
  - reading credentials (SSH keys, browser stores, `.env`, cloud keys), and above all sending them out
  - built-in Windows tools used to download or launch code
  - editing GuardJev's own policy, hooks or log
- [ ] **4. Policy, audit and `guardjev check`.** Exit codes 0 allow, 2 ask, 3 block, as in SafeJEV.
  Secrets are redacted before logging, and each log entry carries the previous entry's hash.
- [ ] **5. Claude Code hook.** `guardjev install claude-code` shows the settings change, backs up
  the file, then writes it; `uninstall` restores it.
  - `PreToolUse` checks shell, write, edit and MCP calls, and returns allow, ask or deny. "Allow"
    means GuardJev stays silent, so Claude Code's own permission prompts still apply.
  - `PostToolUse` checks web, file and MCP results for planted instructions, and adds a warning.
    Replacing the text is possible (`updatedToolOutput`) but stays opt-in.
  - **Claude Code lets the action through if a hook crashes or times out.** We set
    `"onFailure": "block"` (needs v2.1.295+), and the installer warns on older versions.
- [ ] **6. Background service.** Starting Python and a model for every call is slow, so the hook is
  a thin client to a service on this machine, protected by a per-user token. If the service is
  down, the hook runs the rules itself.
- [ ] **7. MCP proxy and decorator.** Wrap SafeJEV's proxy with our checks. Known gap: it keeps only
  the first 2,000 characters of each tool result, so later injected text is missed; fix upstream.
- [ ] **8. Release gate.** Run in observe mode on real developer work, review every flag, meet the
  false-alarm limits in the aims, then build. The maintainer uploads to PyPI.

### Release 0.2: guard the PC (Windows first)

- [ ] **9. `guardjev scan`.** Read-only report on startup entries, tasks, services, listening ports,
  Defender and firewall. Saves a baseline so later scans show what changed.
- [ ] **10. `guardjev watch`.** New files in Downloads get: download-origin mark, signature check,
  double-extension check, a Defender scan, and script checks. Also watches startup locations.
- [ ] **11. Quarantine.** Move to a locked folder with the original path and hash; `restore` undoes
  it. Always asks first.

### Release 0.3: the GuardJev model

Data work (step 12) can start alongside release 0.1. Details: [`03_model_design.md`](03_model_design.md).

- [ ] **12. Data and baselines.** Done when every source's licence and origin is recorded, duplicates are
  removed, and the rules, TF-IDF and length baselines are measured.
- [ ] **13. Tokenizer, model and pilot.** Done when the model overfits a tiny set and training speed is known.
- [ ] **14. Pretraining, then training all first-release tasks**, plus the MiniLM comparison.
- [ ] **15. Calibration, int8 ONNX export, held-out test, weights release.** A task ships as a default
  only if it passes the kill criterion.

### Release 0.4: wider reach

- [ ] **16. MCP server** so an agent can ask for a check itself. This is advisory: an agent can skip
  it, so it never replaces the hook or proxy.
- [ ] **17. More integrations** (LangChain, OpenAI-style tool calls), then Linux and macOS scans.

## Testing

- Malicious commands are test **strings**; no test runs one. No live malware in the repo.
- File detection uses the harmless EICAR test file, generated while the test runs so that
  antivirus software does not remove it from the repo.
- Every false alarm or miss found in use becomes a regression test.
