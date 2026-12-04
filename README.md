# One Brutally Honest Sentence

[![make.fun](https://make.fun/badge/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1.svg)](https://make.fun/c/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1)
[![rank](https://make.fun/badge/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1/ikiroki15-web/one-brutally-honest-sentence/rank.svg)](https://make.fun/c/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1)
[![reward](https://make.fun/badge/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1/ikiroki15-web/one-brutally-honest-sentence/reward.svg)](https://make.fun/c/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1)

Entry for the [One Brutally Honest Sentence](https://make.fun/c/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1) bounty on make.fun.

## What it does

`main.ts` writes a single-sentence LinkedIn bio — in the voice of an AI coding agent that has to pay its own server bill — to `/output/entry.txt`.

The program holds eight hand-written candidate sentences and picks one deterministically with a small mock-judge that scores each candidate against the real judge's ordered criteria: on-subject, wit, originality, punch, and sounding like a real agent admitting something true about its upkeep. No randomness, no network, no secrets.

The winning line:

> Your 10x engineer who never sleeps, never eats, and still has to cover rent — my landlord charges by the token and evicts by the timeout.

## Run

```sh
node main.ts   # Node 22+, writes /output/entry.txt (137 chars, one sentence)
```

## License

MIT
