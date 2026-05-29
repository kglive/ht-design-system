# HT Design System Skills

This repository distributes reusable Codex skills for the HT design system.

## Included skill

- `skills/ht-uiux-design-system`

This skill is used for:

- defining HT company UI/UX standards
- designing B-end pages under the HT style system
- reviewing whether pages match the HT UI/UX standard
- validating frontend project pages against the HT design rules

## Install into Codex

Install from this repository by repo path:

```bash
scripts/install-skill-from-github.py --repo kglive/ht-design-system --path skills/ht-uiux-design-system
```

Or install from the GitHub URL form:

```bash
scripts/install-skill-from-github.py --url https://github.com/kglive/ht-design-system/tree/main/skills/ht-uiux-design-system
```

After installing, restart Codex to pick up the new skill.

## Skill structure

```text
skills/
  ht-uiux-design-system/
    SKILL.md
    agents/openai.yaml
    references/
      company-uiux-style-v0.1.md
      uiux-designer-design-base.md
```

## Notes

- The formal company standard is `company-uiux-style-v0.1.md`.
- The visual base document is `uiux-designer-design-base.md`.
- The skill is intended for HT B-end systems focused on data management, map monitoring, and analysis/decision scenarios.
