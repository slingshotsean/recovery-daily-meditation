# recovery-daily-meditation

A daily 12-Step (SAA) recovery meditation, reflection, character asset commitment, HOW check-in, and Serenity Prayer for the **Gemini App** (and Antigravity / `agy`).

**Version:** `2.0.0-Beta` · **Last Updated:** `2026-12-31`  
[Public Service Log](https://gist.github.com/slingshotsean/24e5067a2dd4f47713a7cc7bb0359356) · [Anonymous Feedback Form](https://forms.gle/Uo7DvKLPfu86VmDPA)

> *This tool is a personal service project meant to serve as a supplement to, not a replacement for, the SAA fellowship, a sponsor, and the Twelve Steps.*

## Use on Your Phone (Gemini App)

No emails or invites needed — your copy stays private inside your own Google account.

1. **Download** the skill package:
   - **[Download recovery-daily-meditation.zip](https://github.com/slingshotsean/recovery-daily-meditation/releases/latest/download/recovery-daily-meditation.zip)** *(recommended — includes `SKILL.md` + `readme.md`)*
   - Or grab **[SKILL.md only](https://raw.githubusercontent.com/slingshotsean/recovery-daily-meditation/main/skill/SKILL.md)**
2. Open the **Gemini app** (or [gemini.google.com](https://gemini.google.com)).
3. Tap **Menu → Customize** *(tap **More** first if needed)* → **Skills**.
4. Tap **Create / `+` → Upload**, choose the file you downloaded, and tap **Save**.

To start, type **`daily meditation`**, **`hi`**, or **`@recovery-daily-meditation`**.

---

## Use in Antigravity (`agy`)

```bash
mkdir -p ~/.gemini/config/skills ~/src
git clone https://github.com/slingshotsean/recovery-daily-meditation.git ~/src/recovery-daily-meditation
ln -sfn ~/src/recovery-daily-meditation/skill ~/.gemini/config/skills/recovery-daily-meditation
```

Then inside an active `agy` session, run:

```text
/skills reload
```

To update later:

```bash
git -C ~/src/recovery-daily-meditation pull --ff-only
```

## Repo Contents

- [`skill/SKILL.md`](./skill/SKILL.md) — Skill frontmatter and instructions
- [`skill/readme.md`](./skill/readme.md) — Companion user, read-aloud, and Gemini Skills guide
