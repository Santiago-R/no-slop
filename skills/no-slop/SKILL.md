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

Check any prose you write or edit with `slopometer` before finishing, prioritizing higher-weight findings. Treat flags as symptoms. Revise isolated spans, or rewrite a high-scoring passage from the facts instead of patching words to game the score. Stop once remaining flags are genuine false positives or deliberate trade-offs. Do not force zero or casually dismiss real flags.

Keep technical facts, code blocks, exact API or CLI names, useful nuance, and natural voice. Never cut substance or mechanically chop sentences. Reread the result as a reader because a low score does not guarantee clear prose. Mention scores or kept flags when noteworthy or when asked.
