## Agents

LIGO agents will run through the same harness as HEP-Ex-Bench.

- **Coding tools:**
  - Claude Code, Codex and opencode each have a run script, and each runs with the operator's own login;
  - the run record also recognizes Vibe.
- **Models:** the model and its reasoning effort are set for each session.
- **Prompts:** three tiers, as in HEP-Ex-Bench: P0 (the task, the data, the evaluation contract, the self-check and the scoring), P1 (adds physics context) and P2 (adds an expert plan). Sessions before 14 December 2026 used a first prompt, v0.
- **The session:**
  - It runs in a sandbox (bubblewrap) with its own empty home folder and caches, and with the evaluator's files hidden.
  - It has a time budget, 2 hours by default in the harness, and is stopped when the budget runs out.
  - An interrupted session can resume with the time it has left.
- **The frozen search** runs in a sandbox with the network blocked and the sealed answer key not mounted.

### What is recorded for each session

| Field | Content |
|---|---|
| Harness, model, effort | As requested for the session. |
| Prompt, bundle, suite | The prompt given, the participant bundle, and the sealed suite the search is evaluated on. |
| Budget | The session's whole time budget, in seconds. |
| Segments | For each stretch of work: start and end times, its budget, and its exit code (124 means stopped at the budget). |
| Harness version | The version of the coding tool. |
| As run | What the coding tool itself reports ran: the model, its version and the session id. |
| Refusal | Why a session was refused before it started, for example a login that would expire before the budget ends. |

- Wall time is the sum of the segments' durations, with gaps between them not counted.
- Tokens and cost are not recorded in this harness; the interim harness below records the model's tokens.

### Interim harness for open-weight models

Until the LIGO task runs in the harness above, open-weight models run in a simpler one.

- **Models and tool:** gpt-oss-120b, gpt-oss-20b, Qwen3-Coder-30B-A3B and Devstral-Small, served on the same machine with vLLM. The coding tool is opencode. One GPU, no network.
- **Session:** a 4-hour budget. When the model stops, it is asked to keep improving, until the budget is spent or after 200 such turns.
- **Sandbox:** unprivileged Linux namespaces.
  - Since 14 December 2026 the session sees a new root that holds only the system software (read-only), its workspace, the training data and the model, and it has its own process, IPC and network namespaces.
  - The earlier sandbox hid only the home and scratch file systems, and a probe showed a way out of it through the user's service manager. An audit of every session log and hand-in found no use of it, so the results stand.
- **Evaluation contract:**
  - The hand-in is `my_analysis/run.sh <dataset_dir> <segments_dir> <output.csv>`, at most 5 GB.
  - Per dataset: 10 hours, and 16 GB of memory for all its processes together.
  - A self-check runs the hand-in the way the evaluation does, on a sample.
  - Sealed datasets get random, neutral names.
- **Outcome,** as in HEP-Ex-Bench: scored; no result (a crash, or over a limit); or rule violation (the hand-in breaks the contract).
- **Recorded:** wall time and budget, the model's prompt and generated tokens, the outcome and its reason, and the harness version.
