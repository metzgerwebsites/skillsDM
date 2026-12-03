# skillsDM

A Claude Code marketplace. Each skill is its own plugin, and each plugin starts off. You choose which skills to install, then turn each one on or off.

The skills were written by [DannyMac180](https://github.com/DannyMac180). This catalog is [metzgerwebsites/skillsDM](https://github.com/metzgerwebsites/skillsDM).

## Go deeper

I write [**Attention Heads**](https://www.attentionheads.ai/?utm_source=github&utm_medium=readme&utm_campaign=skills) — deep, evidence-backed writing on AI, cognition, and agentic engineering. The **Agentic Engineering Field Notes** series is where I publish practical advice on the craft of using AI. [Subscribe](https://www.attentionheads.ai/subscribe?utm_source=github&utm_medium=readme&utm_campaign=skills) to get new posts to your inbox.

## Available Skills

- [`modsmith`](./modsmith/) - ModSmith: ready-made Claude Mods (quiz after the turn, assumption ledger, next-steps supervisor, mode registry, effort modes, shared Kanban dashboard) plus the judgment Claude Code's built-in mod authoring leaves out: per-turn token and prompt-cache review, vetting someone else's mod before installing, and rules for mods that compose.
- [`codex-dynamic-workflows`](./codex-dynamic-workflows/) - Plan and run supervised AI-agent dynamic workflows with goal mode, subagents or simulated work packets, approval gates, integration, verification, and reusable workflow artifacts.
- [`codex-relay`](./codex-relay/) - Relay: open one new native Codex task from your current task with a compact handoff, end your turn, and receive a single completion or blocker message back. Honors your chosen model and effort, or your default.
- [`be-superintelligent`](./be-superintelligent/) ([homepage](https://www.attentionheads.ai/be-superintelligent?utm_source=github&utm_medium=readme&utm_campaign=be-superintelligent)) - Break dual conservatism on any project, task, roadmap, or backlog by modeling your agent as a superintelligence: runs the ÷30 constraint triage (Real, Inherited, Verification), designs a 4-layer anti-slop verification harness with kill criteria, emits an unscripted goal + guardrails prompt, and maintains an `IMPOSSIBLE.md` log in your repo when ambitious runs hit a wall.
- [`be-ambitious`](./be-ambitious/) - Ask for a deeper version of a task, not a bigger one: what a top professional would add, the rawest source material, the specific methods and tools, and an external check that the result is right. Then it rewrites your prompt to ask for exactly that.
- [`be-delusional`](./be-delusional/) - Take any task or improvement idea and push the target by an order of magnitude (10x–100x leap, radical subtraction, total systematization, or formal proof) paired with a hard invariant and an objective proof bar. Then it rewrites your prompt and stops for approval.
- [`move-37`](./move-37/) ([homepage](https://www.attentionheads.ai/move-37?utm_source=github&utm_medium=readme&utm_campaign=move-37)) - Step back from a proposed solution to the underlying problem, surface hidden assumptions, and generate three structurally distinct approaches—including a grounded, non-obvious "Move 37" option—before writing any code.
- [`fable-5-2-prompt-audit`](./fable-5-2-prompt-audit/) - Audit a project's prompts and instructions for lines written for earlier Claude models that Anthropic says to reconsider on Claude Fable 5.2. Reports each finding with file and line, the guidance behind it, and a proposed change; edits nothing without approval.
- [`explain-this`](./explain-this/) - Explain any digital artifact (papers, articles, code) shaped by a persistent learner profile, with comprehension quizzes and spaced-repetition review. On first use it interviews you (~10 min) and creates `~/.explain-this/`.

## Install, enable, and disable

Add this marketplace once:

```text
/plugin marketplace add metzgerwebsites/skillsDM
```

Install only the skills you want. The same command works in Claude Code 2.1.275 or later:

```text
/plugin install be-superintelligent --marketplace metzgerwebsites/skillsDM
/plugin install be-ambitious --marketplace metzgerwebsites/skillsDM
/plugin install be-delusional --marketplace metzgerwebsites/skillsDM
/plugin install move-37 --marketplace metzgerwebsites/skillsDM
/plugin install fable-5-2-prompt-audit --marketplace metzgerwebsites/skillsDM
/plugin install codex-dynamic-workflows --marketplace metzgerwebsites/skillsDM
/plugin install codex-relay --marketplace metzgerwebsites/skillsDM
/plugin install explain-this --marketplace metzgerwebsites/skillsDM
/plugin install modsmith --marketplace metzgerwebsites/skillsDM
/plugin install quiz-after --marketplace metzgerwebsites/skillsDM
/plugin install next-steps-supervisor --marketplace metzgerwebsites/skillsDM
/plugin install assumption-ledger --marketplace metzgerwebsites/skillsDM
/plugin install mode-registry --marketplace metzgerwebsites/skillsDM
/plugin install effort-modes --marketplace metzgerwebsites/skillsDM
/plugin install artifact-dashboard --marketplace metzgerwebsites/skillsDM
```

`modsmith-all` installs ModSmith and all six mods together:

```text
/plugin install modsmith-all --marketplace metzgerwebsites/skillsDM
```

Turn one installed skill off, or back on, without removing the others. In Claude Code, open `/plugin` and use the switch next to that skill. From the shell, use the plugin id `name@skillsdm`:

```text
/plugin disable be-ambitious@skillsdm
/plugin enable be-ambitious@skillsdm
```

```bash
claude plugin disable be-ambitious@skillsdm
claude plugin enable be-ambitious@skillsdm
```

Replace `be-ambitious` with any plugin name from the list above.

**Any agent.** If your AI agent supports skills, you can point it at the GitHub URL for a skill and ask it to install that skill:

```text
Install the AI agent skill at https://github.com/metzgerwebsites/skillsDM/tree/main/codex-dynamic-workflows
```

You can also clone this repo and copy a skill folder into your agent's skills directory. Adjust the destination path for your agent; this example uses Codex's user-scope skills folder (`~/.agents/skills`):

```bash
git clone https://github.com/metzgerwebsites/skillsDM.git
cd skillsDM
mkdir -p "$HOME/.agents/skills"
cp -R codex-dynamic-workflows "$HOME/.agents/skills/"
```

Then start a new agent session and invoke it with:

```text
Use $codex-dynamic-workflows to plan and run a supervised multi-agent workflow for this task: ...
```

## License

MIT
