# Setup

```bash
git clone https://github.com/hernanyperla-design/screenplay-craft ~/screenplay-craft
mkdir -p ~/.claude/skills/screenplay-craft
cp ~/screenplay-craft/skill/SKILL.md ~/.claude/skills/screenplay-craft/SKILL.md
```

On claude.ai, install `skill/SKILL.md` as a skill. It fetches the current notes each time it
runs, so later changes here need no reinstall. **An account skill that bundles its own
`reference/craft-codex.md` does not update.** Replace it with this one.

The local `inbound-polish` tool finds this checkout at `~/screenplay-craft`, or at the path in
`SCREENPLAY_CRAFT_ROOT`.

Edit the notes in this repository only. Do not force-reset a checkout to update it.
