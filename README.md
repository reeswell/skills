# Agent Skills

Small, focused instructions for coding agents.

## Skills

| Skill | Use it for |
| --- | --- |
| [`reeswell`](skills/reeswell/SKILL.md) | Clear, maintainable coding conventions: simple structure, focused files, and restrained abstractions. |

## Install

Copy the skill directory you need into your agent's skills directory. Skills
are self-contained and have no project-wide setup.

```bash
cp -R skills/reeswell /path/to/your/skills/
```

## Use

Invoke a skill when you need its guidance:

```text
Use $reeswell to refactor this module.
```

## Contribute

Keep each skill self-contained and concise. Put optional, topic-specific detail
in its `references/` directory.

## License

MIT
