# 03 — The GuardJev model: design, data and evaluation

One small local cross-encoder with many security uses, **trained from scratch**: our own tokenizer,
architecture and weights. No weights or model code from other Jev projects.

Status: design only. Sizes and speeds marked *target* or *estimate* have not been measured.

## Relation to earlier work

GuardJev extends the line of [Cyber-Jev](https://github.com/shubham10divakar/CyberJev)
([paper](https://doi.org/10.62762/NGCST.2026.358984)), by the same author. Any GuardJev paper will
cite it, disclose the relation to the editor, state what is new, and use Cyber-Jev as a baseline.
No earlier text or result is presented as new. Scoring several options in one pass is also not new
here: [Micro-Jev](https://github.com/shubham10divakar/microjev) does it.

New compared with Cyber-Jev:

- **Trust-aware input.** Every token is marked by origin: user, agent, tool result, web or file. The
  same sentence can be fine from the user and dangerous from a web page.
- **Evidence.** The model points to the words that raised the risk.
- **Long inputs.** Overlapping windows are pooled, so an attack at the end is not cut off. Cyber-Jev
  truncates at 256 tokens.
- **"Not sure" output.** Thresholds are set for a chosen false-alarm rate; unfamiliar input leads to
  asking the user.
- **Agent and computer tasks** that Cyber-Jev does not cover.

These are design claims until the ablations below support them.

## Use cases

| Area | Decisions | Release |
|---|---|---|
| Agents | `command_risk`, `prompt_injection` in tool results, `goal_mismatch` | first |
| Agents | secrets being sent out, poisoned MCP tool descriptions | later |
| PC | `script_risk`: PowerShell, batch, Python | first |
| PC | macros, suspicious startup entries and scheduled tasks | later |
| Web and messages | phishing links, phishing emails and chats, web attacks in HTTP requests | later |
| Developers | harmful package install scripts, suspicious log lines | later |
| Custom | your own question and options | experimental |

A later task is added only once it has good training data and a separate held-out source. Program
files (`.exe`) stay with Microsoft Defender.

`command_risk` and `script_risk` use three options: `safe` (allow), `suspicious` (ask) and
`malicious` (ask; block only when a hard rule agrees).

## Architecture

```
[question + options] [user goal] [action] [untrusted content]     + origin mark per token
                               │
                 encoder, one pass, full attention
                               │
      ┌───────────────┬────────┴───────┬──────────────────┐
 score per option  attack type   evidence words   "not sure"
```

| Part | Choice |
|---|---|
| Encoder | 8 layers, width 384, 6 heads, rotary positions, SwiGLU (inner width 1,024) |
| Window | 1,024 tokens; longer inputs use overlapping windows, riskiest window counts |
| Size | about 26M parameters, about 27 MB as int8 (estimate) |
| Tokenizer | own, 32k entries, trained on shell, code, URLs, logs and prose |
| Origin marks | one learned embedding per origin, added to each token |
| Runtime | ONNX on CPU, no PyTorch; ≤ 10 ms median for a short command (target) |

Origin marks are set by GuardJev's code, never read from the text, so content cannot claim to come
from the user.

## Data

Licences are as listed on GitHub or Hugging Face on 2027-01-01. A listed licence does not prove where
the rows came from, so each set's origin is checked before use.

| Source | Use | Licence |
|---|---|---|
| FineWeb-Edu | pretraining | ODC-BY |
| CommitPack | pretraining | MIT |
| Permissively licensed PowerShell and shell code | pretraining, benign scripts | to be selected |
| Atomic Red Team | commands | MIT |
| Splunk security content | commands | Apache-2.0 |
| tldr-pages | benign commands | CC BY 4.0 |
| Our own templates | variants, obfuscation, hard benign cases | ours |
| LLMail-Inject, InjecAgent | injection | MIT |
| TS-Bench | agent actions | Apache-2.0 |
| DataDog malicious packages | install scripts, later | Apache-2.0 |
| AgentDojo | test only | MIT |
| LOLBAS, GTFOBins, NL2Bash | test only | GPL-3.0 |
| Consenting developers' history | local false-alarm test, never published | private |

- Phishing and web sets will be chosen from Apache, MIT or CC BY sources only.
- **DataDog's set contains real malware.** Handle it in an isolated VM, as text only. Never install or
  run anything from it, and never commit samples here.
- **Main gap:** varied, ordinary PowerShell and admin work.
- TS-Bench has shared rows with other agent benchmarks, so near duplicates are removed across all sets.

## Training (RTX 3060, 12 GB)

1. **Pilot:** a short run to measure speed, which then sets the pretraining budget.
2. **Pretrain** from random weights by predicting hidden words.
3. **Train all tasks together,** balanced by source, with hard benign examples: installers, admin
   scripts, build tools, legitimate encoded commands, and injection text the agent did *not* follow.
4. **Calibrate** per task, export to int8 ONNX, and repeat every measurement on that file.
5. **Comparison run:** the same tasks trained from a public MIT encoder (MiniLM). Small from-scratch
   models often lose to pretrained ones, and the gap must be known and reported.

## Evaluation

**Four sets:** train, calibration, out-of-domain validation for every choice, and a held-out test read
once. Split by source and technique, never at random.

**Baselines:** rules, TF-IDF with logistic regression, text length only, the MiniLM version,
ModernBERT-base, and Cyber-Jev on shared tasks.

**Ablations, one change at a time:** no origin marks, no evidence output, truncation instead of
windows, single-task training, a standard tokenizer, and no pretraining.

**Reported, across 3 seeds:**

- Detection at 1% and 0.1% false positives, per source, with confidence intervals.
- Share of benign items flagged, using at least 3,000 held-out benign commands.
- Detection after simple evasion: changed case, added quotes, renamed variables, encoding.
- Rules alone, model alone, and both together.
- CPU time at the median and p95.

**Lessons from Cyber-Jev's [status log](https://github.com/shubham10divakar/CyberJev/blob/main/plan/07_status.md):**
source variety matters most, hard benign examples cut false alarms, and calibration does not carry
over to unfamiliar data.

The pass mark and kill criterion are in [`00_aims.md`](00_aims.md).
