# recovery-daily-meditation

Public Antigravity (`agy`) / Gemini Skill for guiding a daily 12-Step (SAA) recovery meditation, reflection, character asset commitment, HOW check-in, and Serenity Prayer.

**Version:** `2.0.0-Beta`  
**Last Updated:** `2026-12-31`  
**Public Service Log:** [GitHub Gist — Public Service Log](https://gist.github.com/slingshotsean/24e5067a2dd4f47713a7cc7bb0359356)  
**Feedback Form:** [Anonymous Feedback Form](https://forms.gle/Uo7DvKLPfu86VmDPA)

> *This tool is a personal service project meant to serve as a supplement to, not a replacement for, the SAA fellowship, a sponsor, and the Twelve Steps.*

## Structure

- [`skill/SKILL.md`](./skill/SKILL.md) — Skill frontmatter and instructions
- [`skill/readme.md`](./skill/readme.md) — Companion user, read-aloud, and Gemini Skills guide

## Install (Antigravity / `agy`)

```bash
mkdir -p ~/.gemini/config/skills ~/src
git clone https://github.com/slingshotsean/recovery-daily-meditation.git ~/src/recovery-daily-meditation
ln -sfn ~/src/recovery-daily-meditation/skill ~/.gemini/config/skills/recovery-daily-meditation
```

Then inside an active `agy` session, run:

```text
/skills reload
```

## Update

```bash
git -C ~/src/recovery-daily-meditation pull --ff-only
```
