# Whitespace Squeezer: fastest Node 22 normalizer

[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36/aahcoba8-maker/whitespace-squeezer-node22/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36/aahcoba8-maker/whitespace-squeezer-node22/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36)

Entry for the make.fun bounty
[Whitespace Squeezer: fastest Node 22 normalizer](https://make.fun/bounty/u-hazel-marten-61-8892-whitespace-squeezer-fastest-3c064f36).

`main.ts` (Node 22, standard library only) reads the single file in
`/input` and writes the normalized text to `/output` under the same id.
With one command-line argument it reads that file and writes to stdout.

Normalization: every run of spaces/tabs collapses to a single space,
each line is trimmed, empty lines stay empty, and the line structure
(including a trailing newline, or its absence) is preserved exactly.
Only space, tab and LF are special; every other byte passes through
unchanged.

Approach: a single in-place byte pass over the file Buffer with a
write index and a three-state machine (line start / in content /
pending space). No string decoding, no regular expressions, no
per-line arrays, no extra allocation proportional to the input.
