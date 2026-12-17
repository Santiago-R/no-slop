# no-slop

Minimal skill for keeping prose slop-free, using [AnswerDotAI/slopometer](https://github.com/AnswerDotAI/slopometer).

`slopometer` checks prose in milliseconds against plain-English standards (GOV.UK/GDS and ASD-STE100) plus common AI writing tells. It reports each rule, span, and weight.

Instead of repeating rules in a prompt, `no-slop` checks prose with `slopometer` and revises what it flags. It warns against Goodhart's Law so the model preserves nuance, technical facts, and voice instead of chasing zero.

## Setup

Install `slopometer` in your Python environment, then symlink `skills/no-slop` into your agent harness's skills directory:

```bash
ln -s "$(pwd)/skills/no-slop" ~/.agents/skills/no-slop
# or ~/.claude/skills/no-slop, ~/.codex/skills/no-slop, ~/.gemini/config/skills/no-slop
```

Invoke `/no-slop` so the agent checks any prose it writes or edits on every pass.

Licensed under [MIT](LICENSE).
