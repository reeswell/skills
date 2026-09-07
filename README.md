# Agent Skills

Small, focused instructions for coding and product-design agents.

## Skills

| Skill | Use it for |
| --- | --- |
| [`ui-ux-design`](skills/ui-ux-design/SKILL.md) | Design, implement, or review Web / desktop / mobile UI using design values and principles—information architecture, layout, interaction, copy, forms, page templates, feedback, motion, and accessibility. |
| [`reeswell`](skills/reeswell/SKILL.md) | Clear, maintainable JavaScript and TypeScript: simple structure, immutable updates, focused files, stronger typing. |

### ui-ux-design references

Optional deep-dives live under `skills/ui-ux-design/references/`:

| File | When to open |
| --- | --- |
| [`values.md`](skills/ui-ux-design/references/values.md) | Product direction, modularity, restraint |
| [`principles.md`](skills/ui-ux-design/references/principles.md) | Layout hierarchy, alignment, editing, motion timing |
| [`visual.md`](skills/ui-ux-design/references/visual.md) | Grid, color roles, type scale, icons, elevation, dark mode |
| [`patterns.md`](skills/ui-ux-design/references/patterns.md) | Feedback, navigation, copy, buttons, forms, lists |
| [`templates.md`](skills/ui-ux-design/references/templates.md) | Detail / list / form / workspace / result / error / chart pages |

## Install

Copy the skill directory you need into your agent's skills directory. Skills
are self-contained and have no project-wide setup.

```bash
cp -R skills/ui-ux-design /path/to/your/skills/
cp -R skills/reeswell /path/to/your/skills/
```

## Use

Invoke a skill when you need its guidance:

```text
Use $ui-ux-design to design a mobile checkout flow.
Use $ui-ux-design to review this order-management page.
Use $reeswell to refactor this TypeScript module.
```

## Contribute

Keep each skill self-contained and concise. Put optional, topic-specific detail
in its `references/` directory.

## License

MIT
