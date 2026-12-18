---
name: no-slop
description: Keep prose slop-free by checking with AnswerDotAI/slopometer. Use when the user invokes /no-slop, asks to avoid slop, or wants clean technical writing.
---

# no-slop

Avoid AI slop on every write and edit pass by checking prose with [slopometer](https://github.com/AnswerDotAI/slopometer) before you finish. It enforces GOV.UK/GDS and ASD-STE100 plain-English reference standards across word choice, AI writing tells, sentence syntax, punctuation, and paragraph structure.

Score a file (`.md`, `.ipynb` Markdown cells, or a Python module docstring):

```bash
python3 -c 'import sys; from slopometer.score import score_path; print(score_path(sys.argv[1], min_words=0))' PATH
```

Score a snippet from stdin:

```bash
python3 -c 'import sys; from slopometer.score import score_text; print(score_text(sys.stdin.read(), min_words=0))' <<'EOF'
<text>
EOF
```

If the active Python environment lacks `slopometer`, run it on the fly or install it. If you cannot, tell the user and stop.

On every prose write or change:

1. Write plainly.
2. Run `slopometer` on every prose file or snippet you create or update. Review each finding by weight.
3. Revise flagged spans for plain, direct wording. Keep technical facts, code blocks, exact API or CLI names, and useful nuance. Never cut substance or mechanically chop sentences to chase a lower score.
4. Re-run `slopometer` after each edit. Stop once remaining flags are false positives or deliberate trade-offs (such as domain terms or proper nouns) rather than forcing a zero.
5. State the final score briefly and note any flags you chose to keep.
