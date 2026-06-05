# Contributing to Claude Preflight

Thanks for taking the time to contribute. This pack lives or dies by how well the skill and the two skills match real Claude Code workflows, so concrete feedback from real tasks is the most valuable thing you can send.

## Ways to contribute

- **Bug reports** — the skill activated when it shouldn't, didn't activate when it should, output format drifted, install steps failed.
- **Risk heuristics** — propose better thresholds (file counts, scope buckets) backed by a real task you ran.
- **New skills** — small, focused, single-purpose. Big "do everything" commands will be rejected.
- **Docs** — clearer install steps, more verification examples, translations.

## Project layout

```
.claude/
  skills/
    preflight/
      SKILL.md
    safe-task/
      SKILL.md
README.md
```

## Skill conventions

- **Frontmatter is compact**, no blank lines inside the `---` block.
- **`description`** is the most important field — it drives auto-activation. Lead with *when* to use the skill ("Use when the user asks for..."), and include the slash trigger (e.g. `the user types /preflight`) so the picker resolves it cleanly.
- **Skills are read-only by default.** If a skill needs write access, justify it in the PR description.
- **No emojis** in skill bodies unless the user explicitly asks for them.
- **No bloat.** Every line of a skill is loaded into the model's context — drop anything that isn't earning its keep.

## Pull requests

1. Fork and create a branch from `main`.
2. Keep PRs small and focused — one bug, one heuristic change, one new command.
3. In the description, include:
   - the real task or prompt you tested against
   - the output Claude produced before and after your change
   - whether the change affects auto-activation behavior
4. Update `README.md` and `CHANGELOG.md` when behavior or install steps change.
5. Make sure both `/preflight` and `/safe-task` still resolve in the Claude Code picker and that `preflight` still auto-activates on a vague prompt after your change.

## Reporting bugs

Open an issue with:

- the exact user prompt
- the Claude Code version (`claude --version`)
- which skill or command was involved
- expected vs. actual behavior
- a copy of the relevant report output if the format drifted

## Code of Conduct

By participating, you agree to follow the [Code of Conduct](./CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](./LICENSE.md).
