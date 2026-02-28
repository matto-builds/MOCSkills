# MOCSkills

A curated library of Claude Code skills that I find useful and iterate on.

## What This Is

This repo is my personal collection of [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code) — reusable prompt-engineering packages that extend Claude's capabilities for specific workflows. I collect, refine, and version skills here so they're always ready to install into any project.

## Structure

```
skills/
  <skill-name>/
    SKILL.md          # Main skill definition (YAML frontmatter + instructions)
    *.md              # Supporting reference files, modes, templates
```

Each skill lives in its own folder under `skills/` and is self-contained.

## Skills Catalog

| Skill | Description |
|-------|-------------|
| [venture-planner](skills/venture-planner/) | End-to-end venture planning for digital products — from raw idea to live-in-market operations |

## Installing a Skill

Copy the skill folder into your project's `.claude/skills/` directory:

```bash
cp -r skills/<skill-name> /path/to/your/project/.claude/skills/
```

Then invoke it in Claude Code via its trigger phrases or with `/skill-name`.

## Contributing

This is a personal library, but if you find a skill useful or have improvements, feel free to open an issue or PR.
