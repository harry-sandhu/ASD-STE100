# asd-ste100

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that
applies [ASD-STE100](https://asd-ste100.org) (Simplified Technical
English) writing principles to AI-generated explanations, technical
documentation, research write-ups, coding/debugging explanations, and
code-review feedback — plain words, short direct sentences, active voice,
one idea at a time, consistent terminology — without cutting technical
depth or accuracy.

## What's here

- [`SKILL.md`](SKILL.md) — the skill definition: default (~80% STE)
  writing rules, how they adapt per task (learning, research, coding,
  code review, documentation, general conversation), when to switch to
  strict mode, and explicit limitations.
- [`reference/rules.md`](reference/rules.md) — which rules come from the
  actual ASD-STE100 standard versus which are adaptations made for AI
  communication, with attribution.
- [`reference/strict-mode.md`](reference/strict-mode.md) — the stricter,
  hard-constraint version of the rules, used for procedures/manuals or
  on explicit request for full ASD-STE100.

## Install

Copy this repo into your Claude Code skills directory so Claude can
discover it:

```bash
# Personal skill (available in every project)
git clone https://github.com/<owner>/ASD-STE100.git ~/.claude/skills/asd-ste100

# Or, project-only skill
git clone https://github.com/<owner>/ASD-STE100.git <your-project>/.claude/skills/asd-ste100
```

Claude recognizes when it's relevant from the `description` in
`SKILL.md`'s frontmatter — no manual invocation needed. You can also ask
for it explicitly ("use ASD-STE100 for this", "explain that in Simplified
Technical English").

## Limitations

This skill changes how a response is phrased. It does not improve Claude's
reasoning, factual accuracy, or research quality, and it does not
guarantee a response is correct. See the "Limitations" section of
[`SKILL.md`](SKILL.md) for the full list of things it deliberately does
not do.
