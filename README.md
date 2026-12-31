# agent-skills

Skills for Claude Code and other agents that read `SKILL.md` files.

| Skill | What it does |
| --- | --- |
| [socratic-tutor](skills/socratic-tutor/SKILL.md) | Teaches a topic by asking questions, tracks a 0-5 level per subskill, and ends with a final assessment |

## Install

Clone the repo, then link a skill into your personal skills folder:

```sh
git clone https://github.com/vaibsharma/agent-skills.git
cd agent-skills
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/socratic-tutor" ~/.claude/skills/socratic-tutor
```

Then run `/socratic-tutor <topic>` in Claude Code.

## Credits

`socratic-tutor` was written by Jane Street and comes from [janestreet/agent_skills](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md). The copy here has formatting changes only. It is used under the MIT License, copyright (c) 2026 Jane Street Group, LLC; see [the license](skills/socratic-tutor/LICENSE.md).
