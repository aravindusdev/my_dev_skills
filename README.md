# my_dev_skills

Original skills for AI coding agents. Each skill is a folder with one `SKILL.md` file: plain instructions with no scripts, no hooks and no network calls of its own. The format is the shared `SKILL.md` one, which Claude and OpenAI Codex both read.

## Development

| Skill | Use it to |
|---|---|
| [shape-idea](development/shape-idea/SKILL.md) | Turn a rough idea into agreed decisions |
| [plan-work](development/plan-work/SKILL.md) | Write a spec and cut it into small tasks |
| [quick-prototype](development/quick-prototype/SKILL.md) | Try a look or a rule before building it |
| [source-research](development/source-research/SKILL.md) | Get answers from official sources, with links |
| [module-design](development/module-design/SKILL.md) | Design or untangle how code is split up |
| [test-first-build](development/test-first-build/SKILL.md) | Build in small steps, each with a test |
| [bug-hunt](development/bug-hunt/SKILL.md) | Find the real cause of a hard bug |
| [change-review](development/change-review/SKILL.md) | Review changes before merging |
| [pr-writeup](development/pr-writeup/SKILL.md) | Write a clear pull request description |
| [issue-triage](development/issue-triage/SKILL.md) | Sort bug reports and requests |
| [manual-steps-guide](development/manual-steps-guide/SKILL.md) | Get guided through setup only you can do |
| [session-wrapup](development/session-wrapup/SKILL.md) | Hand work over and learn from the session |

Usual order for a feature: shape-idea, plan-work, test-first-build, change-review, pr-writeup.

## Design

| Skill | Use it to |
|---|---|
| [website-design](design/website-design/SKILL.md) | Design and build distinctive websites |

## Editing, Animation

No skills yet.

## Adding a skill

1. Read the source material and check it for anything harmful or unwanted.
2. Get approval, then write the skill in original words.
3. Save it as `<category>/<skill-name>/SKILL.md`. The folder name must match `name` in the file.
4. Add a row above and a line in [SOURCES.md](SOURCES.md).
