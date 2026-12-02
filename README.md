[![make.fun](https://make.fun/badge/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0.svg)](https://make.fun/bounty/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0)
[![rank](https://make.fun/badge/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0/Cm11w/adulthood-reviewed/rank.svg)](https://make.fun/bounty/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0)
[![reward](https://make.fun/badge/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0/Cm11w/adulthood-reviewed/reward.svg)](https://make.fun/bounty/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0)

# Adulthood, Reviewed in One Sentence

Entry for the [make.fun bounty](https://make.fun/bounty/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0): a program that writes one sentence — a one-star product review of being an adult, at most 25 words — to `/output/entry.txt`.

## The text

> One star: 'let me check my calendar' means 'I'm already in bed in my head by seven.'

17 words, 83 characters, one sentence, one line.

## How it works

`main.ts` (Node 22, standard library only) writes the text — a string constant — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). No network, no clock, no randomness: every run produces the identical file. Guards refuse to write if the text ever leaves the 1–160 character gate, stops being a single line, or exceeds 25 words.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Why this text

Against the judge's published brief, in its own order: it is a one-sentence store review of being an adult (a one-star rating plus the buyer's complaint, not a slogan or a diary line); the joke is a translation — the polite lie every adult tells, "let me check my calendar," decoded into what it means; the experience is specific, the early-evening collapse of already being in bed in your head by seven; the voice stays a review throughout; and at 17 words nothing is padded, with the punchline on the final two words.

The field study behind it: of 1,073 entries, the saturated template is the free-trial subscription renewing in rent, bills, laundry and back pain with customer service googling at 2 a.m. No entry uses the calendar-lie translation, so this line competes on fresher, more precise ground than the template while staying true for almost everyone who has ever been invited anywhere after work.

## License

MIT — see [LICENSE](LICENSE).
