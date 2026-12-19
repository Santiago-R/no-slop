---
name: no-slop
description: Keep prose slop-free by checking with AnswerDotAI/slopometer. Use when the user invokes /no-slop, asks to avoid slop, or wants clean technical writing.
---

# no-slop

Avoid AI slop on every write and edit pass by checking prose with [slopometer](https://github.com/AnswerDotAI/slopometer) before you finish. It enforces GOV.UK/GDS and ASD-STE100 plain-English reference standards across word choice, AI writing tells, sentence syntax, punctuation, and paragraph structure.

Run the `slopometer` CLI on files (`.md`, `.ipynb`, `.py`), directories, or stdin, passing `--min-words 0` for texts under 150 words. If `slopometer` is unavailable, run it on the fly (for example via `uvx slopometer`) or install it. If you cannot, tell the user and stop.

Prioritize higher-weight findings and treat them as symptoms. Revise isolated spans, or rewrite a high-scoring passage from the facts rather than patching words to game the score. Stop when only genuine false positives or deliberate trade-offs remain, without forcing zero or casually dismissing real flags.

Preserve technical facts, code blocks, exact API or CLI names, useful nuance, and natural voice rather than cutting substance or mechanically chopping sentences. Reread the final text for clarity since a low score does not guarantee good prose. Mention scores or kept flags when noteworthy or when asked.
