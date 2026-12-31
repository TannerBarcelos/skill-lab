# Skill lab

**Skill lab will show whether an AI coding skill actually helps.** It is planned as a web app where you build, test and score skills, plus a small client that reports how each version does in real coding sessions. It is meant to work with any coding agent, such as Claude Code or Codex.

> **Status: idea stage.** Nothing is built yet, so there is nothing to install or run. This README describes the design so far, and any of it can change. "Skill lab" is a working name.

- [The problem](#the-problem)
- [Who it is for](#who-it-is-for)
- [How it will work](#how-it-will-work)
- [Examples](#examples)
- [Any coding agent](#any-coding-agent)
- [Safety and privacy](#safety-and-privacy)
- [How it differs from existing tools](#how-it-differs-from-existing-tools)
- [Still to decide](#still-to-decide)
- [Words used here](#words-used-here)

## The problem

A **skill** is a folder of instructions that a coding agent loads when a task needs it, such as "how our team writes React tests." The main file is called `SKILL.md`, and the format is an [open specification](https://agentskills.io/specification.md).

People write a skill, install it and hope it works. The evidence so far says that hope isn't enough:

- **Popularity is easy to find, and results are not.** The skills.sh directory passed one million listed skills in 2026, with nearly 280 million installs. An install count doesn't say whether a skill helps. ([Groundy, September 2026](https://groundy.com/articles/skills-sh-crossed-1-million-agent-skills-what-teams-actually-install/), using figures from Vercel, which runs skills.sh)
- **Some skills make results worse.** In the SkillsBench study, curated skills raised the average pass rate by 16.2 percentage points, but 16 of 84 tasks got worse. Skills that AI models wrote for themselves gave no benefit on average. ([SkillsBench](https://huggingface.co/papers/2602.12670))
- **A one-line prompt can do as well.** In a small test of five popular skills, 76 sessions on Codex and Claude Code, a short plain prompt matched the skill's scored result on every task. ([Implicator.ai, November 2026](https://www.implicator.ai/coding-agent-skills-tested-codex-claude-code/))

## Who it is for

Developers and teams who write skills for coding agents and want proof that a new version is better before they share it.

## How it will work

Skill lab borrows its main idea from [MLflow](https://mlflow.org/), a tool that machine learning teams use to record every attempt at a model, compare the attempts and ship the best one. Skill lab would do the same for skills.

It has two parts that share one record for each version of a skill:

- **The web app** is where you build, test, compare and score skill versions. It will use [TanStack Start](https://tanstack.com/start), a framework for building full web apps with React.
- **The workflow client** is a command-line tool that runs next to your coding agent. It installs the approved version of each skill and notes how real sessions went.

```mermaid
flowchart LR
  A[Build] --> B[Experiment]
  B --> C[Evaluate]
  C --> D[Benchmark and score]
  D --> E[Promote]
  E --> F[Track real sessions]
  F -->|failures become new tests| C
```

| Stage | What you would do there |
| --- | --- |
| **Build** | Write or import a skill. Each save becomes a numbered version you can compare with the others or go back to. |
| **Experiment** | Run the same coding tasks three ways: with no skill, with a one-line prompt, and with the skill. Each run starts from the same copy of a repo. |
| **Evaluate** | Check each run. Code checks come first, such as "do the tests pass?" An AI judge covers only what code can't check. |
| **Benchmark and score** | Run a fixed set of tasks that never changes between versions, and see the results on one score card. |
| **Promote** | Mark the best version as the one to use. The client installs it for the whole team. |
| **Track real sessions** | Record which version loaded in daily work and what happened next, such as passing tests or a reverted change. |

### Why each task runs many times

A coding agent can pass a task once and fail it the next time. One run proves very little, so Skill lab would repeat each task and show a pass rate with its likely range. For example, 7 passes out of 10 could mean a true rate anywhere from about 40% to 89%. When the ranges are too wide to call, the score card would say "no clear difference" instead of naming a winner.

### What the score card would show

The main number is how much the skill improves on a **one-line prompt**. If one sentence does the same job, the skill isn't worth installing.

This example uses made-up numbers for a "write React tests" skill:

| Agent | Change against a one-line prompt | Likely range | Result | Cost per run |
| --- | --- | --- | --- | --- |
| Agent A | +14 points | +4 to +24 | Clearly helps | $0.21 |
| Agent B | +3 points | -8 to +14 | No clear difference | $0.18 |

Results from real sessions would sit beside the lab results, with their own count, and never be mixed into them.

## Examples

- **Is my skill worth it?** You run your "write React tests" skill on the same 20 tasks with no skill, with a one-line prompt and with the skill. The score card shows how often each one passed, what it cost and how long it took.
- **Which version should we use?** Version 3 passes more often than version 2 at the same cost. You promote version 3, and the client installs it for everyone on your team.
- **Does it hold up in daily work?** The client notes each time version 3 loads and whether the session ended with passing tests.
- **Can we stop this happening again?** A real session where the skill failed becomes a new test case.

## Any coding agent

Skills, tests and score cards would not be tied to one agent. Each agent gets an **adapter**, a small piece of code that knows how to install a skill, run a task and report what happened. Supporting a new agent means writing one adapter. The first two planned are Claude Code and Codex.

This TypeScript sketch shows the idea. It is a design note, not working code:

```ts
type Condition = "noSkill" | "plainPrompt" | "skill";

interface AgentAdapter {
  id: string; // "claude-code", "codex", ...
  installSkill(skill: SkillVersion, dir: string): Promise<void>;
  runTask(task: EvalTask, condition: Condition, sandbox: Sandbox): Promise<RunResult>;
  // How sure the adapter can be about which skill loaded in a real session.
  skillSignal: "exact" | "inferred" | "none";
}
```

The two agents differ here. Claude Code reports which skill it loaded. Codex's documentation lists no event for that, so its adapter would have to work it out and mark the result as less certain.

## Safety and privacy

These are design rules for when it is built:

- **Isolated runs.** A skill can contain scripts, so each lab run happens in a **sandbox**: a locked-down, temporary computer that is deleted afterwards. It holds none of your secrets and has no open internet access.
- **Your sessions stay with you.** The client keeps session records on your own machine. It shares counts, such as tests passed or changes reverted, only if you turn that on.
- **The client only watches.** It never blocks or changes what your agent does.
- **Public scores come from Skill lab's own runs.** Nobody can upload their own results.

## How it differs from existing tools

Good tools already cover parts of this. This is how they compared in December 2026:

| Tool | What it does | What Skill lab would add |
| --- | --- | --- |
| [`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals) | Tests a Claude Code plugin with and without the plugin, and reports the difference | Other agents, a one-line prompt as a third comparison, and results from real sessions |
| [MLflow Skill Registry](https://mlflow.org/docs/latest/genai/skill-registry/) (experimental) | Stores skills with version numbers and labels such as `production` | Tests that run each version through coding agents, with the results next to the version |

The plan is to read and write the `claude plugin eval` test format, so tests can move between the two tools.

## Still to decide

- Whether to build on `claude plugin eval` for Claude Code or run those tests separately.
- Which service hosts the sandboxes, and what one run costs there.
- Which agents come after Claude Code and Codex.
- The final name.

**Saved for later:** a public ranking of skills by measured results, support for MCP servers, and a gateway that gives agents their skills and tools from one place. An [MCP server](https://modelcontextprotocol.io/docs/learn/architecture) connects an agent to outside tools and data. Its tool descriptions steer an agent much as a skill does, so they could be tested the same way.

The test runner and the client are planned as open source. No license has been chosen yet.

## Words used here

- **Coding agent:** an AI tool that reads and changes code for you, such as Claude Code or Codex.
- **Skill:** a folder of instructions an agent loads when a task needs it.
- **Eval:** an automated test for an AI agent. It runs a task, checks the result and records a score.
- **Pass rate:** how often the agent passed, such as 7 of 10 runs.
- **Benchmark:** a fixed set of tasks that every version runs, so their scores can be compared.
- **Sandbox:** a locked-down, temporary computer for running code safely.
