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
