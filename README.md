# Scott Malone

Technical program manager in games, 20 years shipping AAA PC and console titles. These repos are personal projects that show how I direct AI agents: I define the goal, the acceptance checks and the stop conditions; the agents build in parallel lanes; a second model reviews; I make the call.

## Projects

| Repo | What it is | What it shows |
|---|---|---|
| [llm-eval](https://github.com/scmalone/llm-eval) | A benchmark for local LLMs doing real agent work on one RTX 4090 (llama.cpp and Strata) | What KV-cache precision, speculative decoding and long context cost in quality, measured on 35 tasks from my own agent work plus recall, tool-call and accuracy suites |
| [Reflktive](https://github.com/scmalone/reflktive) | A macOS scene editor for a USB desk LCD, with a browser preview you can try without hardware | How I carried a hardware prototype to release by verifying the browser, sender, and physical display separately |

## How the work runs

- Every project keeps a short `STATE.md` (where things stand, what's next) and a `DECISIONS.md` (why), so any agent or person can resume cold.
- I split work into bounded lanes with written acceptance checks. Automated checks never stand in for my own look at the result.
- A model from a different family reviews nontrivial changes before I approve them.
- I route each task to a model by privacy, cost and difficulty, including local models on the 4090.

Tools: Claude Code, Codex, Pi, and local open-weight models via llama.cpp.
