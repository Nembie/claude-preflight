# Pull Request

## Summary

<!-- One or two sentences. What changes and why. -->

## Type of change

- [ ] Bug fix (skill activated when it shouldn't, format drift, install bug, etc.)
- [ ] New skill
- [ ] Heuristic / threshold change in an existing skill
- [ ] Docs only
- [ ] Other:

## Real-world test

<!--
Paste the actual prompt you tested against and a short before/after of Claude's output.
This is required for any change that touches the skill or commands.
-->

**Prompt used:**

```
...
```

**Before:**

```
...
```

**After:**

```
...
```

## Checklist

- [ ] Frontmatter is compact (no blank lines inside `---`).
- [ ] `description` field still reads as a trigger ("Use when ...").
- [ ] Skill is still read-only, or new tools in `allowed-tools` are justified above.
- [ ] `/preflight` and `/safe-task` still resolve in the Claude Code picker after the change.
- [ ] `README.md` updated if install steps changed.
- [ ] `CHANGELOG.md` updated under `[Unreleased]`.
