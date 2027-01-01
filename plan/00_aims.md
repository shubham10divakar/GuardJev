# 00 — Aims, scope and success criteria

## Goal

A pip-installable guard that runs on a personal computer, needs no cloud service, and protects:

1. **AI agents**, from running harmful commands or obeying instructions planted in web pages,
   files and tool results.
2. **The PC**, by flagging suspicious downloads, scripts and changes to startup locations.
3. **Any other tool**, through a Python API, a CLI and MCP.

## Principles

- **Local.** The only network use is an optional weight download. No telemetry.
- **Rules before models.** Hard rules decide the clear cases. A model can raise risk; it can
  never turn a hard block into an allow.
- **Useful without a model.** The rules-only version must be worth installing on its own.
- **Few false alarms.** A guard that interrupts too often gets switched off.
- **Reversible.** Files are quarantined, never deleted. Nothing on the PC changes without consent.

## In scope

- Shell commands and scripts: PowerShell, cmd, bash, Python one-liners.
- Agent tool calls and tool results.
- New files in chosen folders; URLs.
- Windows posture: startup entries, scheduled tasks, services, listening ports, Defender and
  firewall status. Linux and macOS come later.

## Out of scope

- Replacing an antivirus, or removing an active infection.
- Kernel drivers, blocking processes system-wide, memory scanning.
- Packet or network-flow intrusion detection.
- Our own malware classifier for binaries. Defender does that; GuardJev asks Defender.

## Success criteria

| | Must | Target |
|---|---|---|
| Benign commands flagged (ask or block), held-out sources | ≤ 1% | ≤ 0.3% |
| Benign commands **blocked** | ≤ 0.1% | 0 seen |
| Hard-rule cases in our test suite caught | 100% | 100% |
| `command_risk` detection at 1% false positives, held-out | better than rules and TF-IDF | ≥ 0.80 |
| Added delay per agent call, service running (median / p95) | ≤ 100 / 250 ms | ≤ 50 / 120 ms |
| Model time per command, CPU | ≤ 10 ms median | ≤ 5 ms |
| Core install | no PyTorch | no PyTorch |

Why 1% matters: at 200 agent commands a day, 1% is two needless interruptions daily.

## Kill criterion for the model

`command_risk` becomes a default only if, on held-out sources and across 3 seeds, its detection at
1% false positives beats **both** the rules and a TF-IDF baseline by at least 0.05. If not, the
rules stay the default and the result is written up as it is.
