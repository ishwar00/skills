# Skills

My personal skills that I use, for Claude Code and Codex.

- [`be-thorough`](be-thorough/SKILL.md): be thorough and hard working, no assumptions or guesses, own the work.
- [`simplify-by-design-review`](simplify-by-design-review/SKILL.md): solve the right problem, get the full picture, question each design choice, pick the simplest option that holds.

## Install

```sh
git clone https://github.com/ishwar00/skills.git ~/work/skills
for s in be-thorough simplify-by-design-review; do
  ln -s ~/work/skills/$s ~/.claude/skills/$s
  ln -s ~/work/skills/$s ~/.codex/skills/$s
done
```
