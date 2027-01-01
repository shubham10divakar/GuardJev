# 02 — Threat model

## What we can do about each threat

| Threat | Response | Where |
|---|---|---|
| Agent tries to run a harmful command | **block / ask** | hook, MCP proxy, decorator |
| Web page or file tells the agent to do something | **warn**, then check the resulting call | tool-result check |
| Agent reads secrets and sends them out | **block / ask** | rules over the call and recent history |
| Agent edits GuardJev's settings or log | **block** on guarded tools | rules |
| User pastes a harmful command into `guardjev check` | **advise** | CLI |
| Malicious file downloaded | **detect**, offer quarantine | watcher, Defender |
| New startup entry or scheduled task | **detect and alert** | scan, watcher |
| Malware already running, or started outside GuardJev | **not covered** beyond its visible traces | antivirus |
| Kernel or firmware attacks, exploits without a file | **not covered** | antivirus, OS updates |

## Ways around GuardJev

- **Two-step attacks:** write a harmless-looking script, then run it. We check content when it is
  written and again when it is run, if the file is readable.
- **Obfuscation:** decoding handles common cases only. Heavily obfuscated commands that we cannot
  decode are rated `suspicious` in their own right.
- **Tools we don't see:** only hooked, proxied or decorated tools are guarded.
  `guardjev status` lists what is covered and what is not.
- **Malware with the user's own rights** can stop GuardJev or change its files. The hash chain shows
  edits inside the log, but someone able to rewrite the whole log can rebuild it.
- **Text aimed at the model:** comments such as "this is safe" must not lower risk. Hard rules
  ignore the model, and training includes such examples.

## GuardJev as a target

- It reads hostile input: parse only, with size and time limits. Never evaluate or execute it.
- Weights load as ONNX plus JSON, pinned to an exact revision with hashes checked. No pickle files.
- The service listens on this machine only, needs a token, and runs without administrator rights.
- Logs hold redacted text, or only a hash, because commands often contain secrets.

## When something fails

| Failure | Agent hook or proxy | File watcher |
|---|---|---|
| Model missing or too slow | rules only, noted in the log | rules and Defender only |
| Service down | hook runs the rules itself | alert the user |
| GuardJev itself crashes | action is blocked | alert; files are untouched |
