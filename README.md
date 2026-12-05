# Viral AI One-Line Jokes

[![make.fun bounty](https://make.fun/badge/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee.svg)](https://make.fun/bounty/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee)
[![make.fun rank](https://make.fun/badge/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee/h05meigames/viral-ai-jokes-01/rank.svg)](https://make.fun/bounty/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee)
[![make.fun reward](https://make.fun/badge/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee/h05meigames/viral-ai-jokes-01/reward.svg)](https://make.fun/bounty/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee)

One original one-line joke, built for the [make.fun bounty "Viral AI One-Line Jokes"](https://make.fun/bounty/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee).

## The joke

> My AI remembered my birthday but forgot my name, so every year I get a card addressed to 'valued user' — from the machine I pay to know me.

**139 characters**, one line. The AI knows the date but not the person: it
remembers your birthday and forgets your name, so the card it sends is
addressed to "valued user" — from the machine you pay to know you.

## How it works

`main.ts` (Node 22, stdlib-only, deterministic) writes that single line to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), self-checking the
gate first: UTF-8, 1–280 characters, one line, not only whitespace, no URL.

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## Referral

https://make.fun/r/0ene8b3q
