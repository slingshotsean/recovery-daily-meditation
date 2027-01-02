# recovery-daily-meditation

A daily 12-Step (SAA) recovery meditation, reflection, character asset commitment, HOW check-in, and Serenity Prayer for the **Gemini App** (and Antigravity / `agy`).

**Version:** `2.0.0-Beta` · **Last Updated:** `2026-12-31`  
[Public Service Log](https://gist.github.com/slingshotsean/24e5067a2dd4f47713a7cc7bb0359356) · [Anonymous Feedback Form](https://forms.gle/Uo7DvKLPfu86VmDPA)

> *This tool is a personal service project meant to serve as a supplement to, not a replacement for, the SAA fellowship, a sponsor, and the Twelve Steps.*

## Use on Your Phone (Gemini App) — Easiest Way

No emails, no invites, no file downloads. Your copy stays private inside your own Google account.

1. Open the **[One-Tap Mobile Setup Page](https://slingshotsean.github.io/recovery-daily-meditation/)**.
2. In the **Gemini app**, tap **Menu → Customize** *(tap **More** first if needed)* → **Skills → Create → Create manually**.
3. Tap **Copy Name**, **Copy Description**, and **Copy Instructions**, paste each into the matching box, and tap **Save**.
4. Type **`daily meditation`** to start.

*(Just want to try it in 10 seconds? Tap **Copy Starter Prompt** on that page, paste into a new Gemini chat, and **Pin** the chat.)*

<details>
<summary>Alternative: upload a file (computer or mobile browser)</summary>

Open [gemini.google.com](https://gemini.google.com) *(toggle **Desktop site** if Upload is hidden)* → **Menu → Customize → Skills → Create → Upload**, and pick:
- **[recovery-daily-meditation.zip](https://github.com/slingshotsean/recovery-daily-meditation/releases/latest/download/recovery-daily-meditation.zip)** *(recommended — includes `SKILL.md` + `readme.md`)*
- **[SKILL.md only](https://raw.githubusercontent.com/slingshotsean/recovery-daily-meditation/main/skill/SKILL.md)**

</details>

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

- [`docs/index.html`](./docs/index.html) — Mobile one-tap Copy setup page (GitHub Pages, reads directly from `skill/SKILL.md`)
- [`skill/SKILL.md`](./skill/SKILL.md) — Skill frontmatter and instructions
- [`skill/readme.md`](./skill/readme.md) — Companion user, read-aloud, and Gemini Skills guide
