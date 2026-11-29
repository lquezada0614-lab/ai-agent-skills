# ai-agent-skills

Gemma Skills: agent skills written for the [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) app.

## Skills

| Skill | What it does |
|---|---|
| [check-internet](check-internet/) | Tests whether the app has internet access. |

## Layout

Each skill has its own folder, named the same as the `name` in its `SKILL.md`:

```
skill-name/
├── SKILL.md          # name, description, and instructions for the model
└── scripts/
    └── index.html    # JavaScript skills only
```

See Google's [skills guide](https://github.com/google-ai-edge/gallery/blob/main/skills/README.md) for the format and how to add a skill to the app. A JavaScript skill loaded by URL needs real web hosting such as GitHub Pages; GitHub repository and raw file links will not run it.
