# agent-skills

Portable `SKILL.md` agent skills designed to be shared across **Antigravity CLI**, **Claude CLI**, and **Gemini web / Android** (and safe to share with friends).

> **Privacy rule:** Never store secrets, API keys, tokens, passwords, private emails, personal file paths, or other sensitive data in this repository.

## Structure

Each skill lives in its own top-level directory with a `SKILL.md` at the root:

```text
agent-skills/
├── pogo-battle-helper-v3/
│   └── SKILL.md
└── <another-skill>/
    ├── SKILL.md
    └── references/   # optional supporting docs
```

## Using Across Tools

- **Antigravity CLI**: Registered automatically via `~/.gemini/config/skills.json`:
  ```json
  {
    "entries": [
      { "path": "~/agent-skills" }
    ]
  }
  ```
- **Claude CLI**: Symlink individual skill folders (or the directory) into `~/.claude/skills/`.
- **Gemini web & Android**: Run `~/antigravity-config/scripts/export-gemini-skills.sh` to package clean `.zip` files into `~/Downloads/gemini-skills/`, then upload at `gemini.google.com` → **Customize → Skills → Create → Upload**.
