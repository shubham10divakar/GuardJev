# 03 — `command_risk`: data, training and evaluation

## Task

| Option | Meaning | Default action |
|---|---|---|
| `safe` | ordinary use | allow |
| `suspicious` | legitimate uses exist, but it is risky or hides what it does | ask |
| `malicious` | clear attack behaviour | ask; block only when a hard rule agrees |

Input: the normalised command or script, plus the shell type. Long scripts are split into
overlapping windows and the riskiest window counts, so an attack at the end is not cut off.

## Data candidates

Licences checked on GitHub on 2027-01-01. Check again, file by file, before use.

| Source | Content | Licence | Planned use |
|---|---|---|---|
| Atomic Red Team | attack techniques as commands | MIT | train |
| tldr-pages | everyday command examples | CC BY 4.0 | train, benign, with attribution |
| Our own templates | variants, obfuscation, hard benign cases | ours | train |
| SigmaHQ rules | detection patterns | DRL 1.1 | decide after reading the terms |
| LOLBAS | Windows tools used in attacks | GPL-3.0 | held-out test only |
| GTFOBins | Unix tools used in attacks | GPL-3.0 | held-out test only |
| NL2Bash | real bash commands | GPL-3.0 | held-out test only, benign |
| Consenting developers' history | real daily commands | private | local false-alarm test; never published |

**The main gap:** with GPL sources kept out of training, attack variety rests mostly on Atomic Red
Team and our templates, and benign PowerShell is thin. Find more permissive sources before
training. Whether GPL data may be used for training is an open decision.

## Lessons from Cyber-Jev

Its [status log](https://github.com/shubham10divakar/CyberJev/blob/main/plan/07_status.md) shows what to expect:

- **Variety beats size.** Trained on one site's traffic, the first model flagged every normal
  held-out request. Adding sources fixed most of that.
- **Hard benign examples work.** Adding ordinary SQL cut false alarms on unseen SQL from 55% to 0%.
  Here that means admin scripts, installers, build tools and legitimate encoded commands.
- **Small generalised better.** The 6-layer model beat the 12-layer one on held-out data.
- **Calibration does not transfer** to unfamiliar data, so thresholds are set on a separate
  out-of-domain validation set.
- **Check for shortcuts.** Always compare with a text-length-only baseline.

## Method

1. **Split by source and technique**, never at random. Remove near duplicates across splits.
2. **Keep four sets:** train, calibration, out-of-domain validation for every choice, and a held-out
   test read once at the end.
3. **Baselines first:** rules only, TF-IDF with logistic regression, and text length only.
4. **Train** a 6-layer cross-encoder with 3 seeds on the RTX 3060, starting from Nano-Jev v0.1
   (MIT weights). Cyber-Jev's weights are non-commercial, so starting there would restrict ours.
5. **Calibrate**, export to int8 ONNX, and repeat every measurement on the exported file.

## What we report

- Detection at 1% and 0.1% false positives, **per source**, with confidence intervals.
- Share of benign commands flagged, by shell and by kind of work. Use at least 3,000 held-out benign
  commands, since smaller sets cannot support a claim around 0.1%.
- Detection after simple evasion: changed case, added quotes, renamed variables, encoding.
- Rules alone, model alone, and both together.
- CPU time at the median and p95.
