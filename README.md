# 🎥 Cine Lens & Camera Advisor: a Claude Skill

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that turns Claude into a cinematographer's lens-and-camera consultant.

Ask it things like:
- *"Warm 70s look for a music video, shooting on an FX3, small budget. Which lenses?"*
- *"What was this frame probably shot on?"* (attach a still)
- *"Explain 'Canon K35 55mm T1.4 TLS Rehoused' to my 1st AC."*
- *"I can't get Signature Primes in my city. What gets me close?"*
- *"Build me a Super 16 package for a 90s-style short."*

It answers with a lens family, focal lengths, a camera and format, filtration and texture ideas, a budget fallback, and an honest note on what's uncertain.

## What's inside
```
cine-lens-camera-advisor/
├── SKILL.md                         # workflow + quick reference
└── references/
    ├── lenses.md                    # vintage, modern, zoom, anamorphic & specialty lens families
    ├── cameras-and-film.md          # digital & film cameras, formats, Kodak stock codes
    └── looks-and-techniques.md      # look recipes, budget translations, on-set tricks
```

The knowledge is grounded in more than 1,200 real shot-by-shot lens and camera credits (2023–2026) publicly posted by **[Lens Addiction](https://lensaddiction.net)** (Instagram [@lens_addiction](https://www.instagram.com/lens_addiction/)), plus manufacturer and rental-house specs. Go to their archive to *see* any lens in action: it's the best visual reference for this skill.

> This project is independent and not affiliated with or endorsed by Lens Addiction or any manufacturer. It contains a summary in its own words, not their content or data.

## Install

**Claude.ai / Claude desktop**
1. Download [`cine-lens-camera-advisor.zip`](dist/cine-lens-camera-advisor.zip).
2. Go to **Settings → Capabilities → Skills → Upload skill** and choose the zip.

**Claude Code**
```bash
git clone https://github.com/HaiderBhattiMark/cine-lens-camera-advisor.git
cp -r cine-lens-camera-advisor/cine-lens-camera-advisor ~/.claude/skills/
```

**Claude API (Agent Skills)**
Upload the `cine-lens-camera-advisor/` folder as a custom skill, following the [Agent Skills docs](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview).

## Contributing
Corrections and additions are welcome. Lens character is subjective and copies vary, so please open an issue or PR with your source or test footage. Good contributions include new lens families, regional rental notes, or film-stock updates.

## Author
Made by **Haider E Bhatti**, filmmaker, director of photography and colorist based in Lahore, Pakistan.

## License
[MIT](LICENSE)
