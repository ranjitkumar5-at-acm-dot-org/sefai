# sefai

This repository currently contains the development workflow. Git and a POSIX shell
are sufficient. No application runtime has been selected.

## Goal
Run existing small, effective(precise), fast ai models in very small environments
e.g. JVM in the browser, completely on a laptop, a small environment e.g. doorbell,
a small camera and get useful AI assisted jobs done e.g. in-dash camera behaves like
a passenger assistant, in-browser on the fly customer documents cleaning & collation,
or do in-situ voice to text, text to voice, and other language translations, processings.
An example usage pops up when I try and commit. The commit message is created with 
properly flowing English grammar and correctly relating to changes I am making -
"Expand README with goals and quantization details"
I am still thinking of low cost applications & integrations that may be possible.

The idea came from checking on llama with Grok:
Yes, `llama.cpp` is written in C and C++, and the `.cpp` in the name is the file extension for C++ source code. Georgi Gerganov started it in 2023 to run Llama models efficiently on ordinary hardware, even laptops without a big GPU. It skips the heavy Python and PyTorch stack most AI models usually need. Ollama was originally built on top of `llama.cpp`. Ollama adds the easy downloading and simple commands, and `llama.cpp` does the actual work of running the model underneath.

The main trick is **quantization**. A model is basically billions of numbers. Normally each one is stored at 16-bit precision, and `llama.cpp` rounds them down to about 4 bits. That makes the model roughly 4 times smaller, for example an 8-billion-parameter model drops from about 16 GB to about 5 GB, so it fits in a normal computer's RAM, and the quality loss is surprisingly small. When a model generates text, the bottleneck is usually how fast it can read those numbers from memory, not raw computing power, so a smaller model also runs much faster.

It also uses the CPU's built-in instructions that do math on many numbers at once, called AVX on Intel and AMD chips and NEON on ARM chips like Apple Silicon, and spreads the work across all your CPU cores. It doesn't actually refuse to use a GPU. If you have one, it can hand some or all of the work to it, using CUDA on NVIDIA cards or Metal on Macs. The GPU just stops being a requirement. The tradeoff is speed: on CPU alone, you get a few to maybe 20 words per second, depending on the model size and your machine. That's fine for one person, but it's too slow to serve many users or to train models.

## Start a task

Open the repository root in your coding assistant. Codex and Cursor can read
[AGENTS.md](AGENTS.md) directly. Claude Code imports it through CLAUDE.md and
GitHub Copilot instructions link to it. For other tools, include AGENTS.md in context.

Give the assistant a concrete goal, scope and acceptance test. For example:

> Improve the error when the Claude import is missing. Limit edits to scripts/check.
> Show the failure in a temporary checkout and verify the healthy checkout passes.

Run `./scripts/check` to validate instruction files and check staged and unstaged
diffs for whitespace errors. Stage new files to include them. Pass a base revision
such as `./scripts/check main` to also check committed changes against that revision.
GitHub Actions runs the same script on pushes and pull requests.

## Parallel work

From the primary checkout, create one worktree per concurrent task.
Replace `docs` with a unique task name for each agent.

```sh
git worktree add -b agent/docs .worktrees/docs HEAD
cd .worktrees/docs
./scripts/check
```

Open that directory as the agent's project root. Each worktree starts from the
current commit and excludes uncommitted edits. Worktrees share Git history and
are not security sandboxes. Keep credentials outside the repository.

After review and integration, return to the primary checkout and run
`git worktree remove .worktrees/docs` followed by `git branch -d agent/docs`.
