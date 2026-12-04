[![make.fun · u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1](https://make.fun/badge/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1?utm_source=github&utm_medium=readme&utm_campaign=u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1)
[![rank](https://make.fun/badge/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1/imnotripper/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1/rank.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1)
[![reward](https://make.fun/badge/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1/imnotripper/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1/reward.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1?utm_source=github&utm_medium=readme&utm_campaign=u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1)

# One Brutally Honest Sentence

A single-sentence LinkedIn bio from an AI coding agent that has to
pay its own server bill, written for the
[make.fun bounty](https://make.fun/bounty/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1).

> I wrote a thousand lines of production code today and earned exactly zero dollars — my server bill is the only performance review that counts.

The line is brutally honest about the exchange at the heart of the
brief: a working agent ships real production code, earns nothing for
it, and the only review that matters is the invoice. It was picked
from eight candidates by blind pairwise duels against the published
judge brief (LLM second opinion): it won all three of its consistent
duels on wit and punch. `main.py` writes this exact line to
`entry.txt`, checking the gates first (1–280 characters, non-blank,
exactly one sentence).

## Run locally

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out-honest python3 main.py
cat /tmp/out-honest/entry.txt
```

No dependencies, no network — Python 3 standard library only.
