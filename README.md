# Gracker Article Reading Output Skill

Hermes skill for turning an article into a Gracker-style output pack:

- save the source article to Obsidian
- write structured reading analysis
- prepare Gracker infographic structure/copy/prompt files
- write an ~800 Chinese social-network post
- render GPT Image 2 output by default when the request includes drawing/image intent
- return a concise delivery receipt with Obsidian paths

## Install

Copy `SKILL.md` into a Hermes skill directory, for example:

```bash
mkdir -p ~/.hermes/skills/gracker/gracker-article-reading-output
cp SKILL.md ~/.hermes/skills/gracker/gracker-article-reading-output/SKILL.md
```

Then start a new Hermes session or run `/reload-skills`.

## Notes

This skill intentionally embeds the high-signal social-writing constraints from `gracker/gracker-writing` so article output does not drift into AI-style filler, structure narration, or weak contrast formulas.
