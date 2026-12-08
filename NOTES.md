# Notes — One-Line Memecoin Pitch

## The entry

> $SOCK is the official currency of every sock the dryer has ever eaten: fixed supply, zero utility, and somehow still up 400% this year.

135 characters, one sentence.

## Why this line

The judging brief rewards, in order: the name and the pitch belonging
together; the joke landing on the first read; the name being quotable the
next day; the pitch reading like a real pitch with a claim or a promise;
and the angle being fresh rather than the first coin joke anyone would
reach for.

- **Name and pitch belong together:** $SOCK is the coin of lost socks, so
  "the official currency of every sock the dryer has ever eaten" is the
  only pitch this name could carry.
- **Joke lands on first read:** everyone has lost a sock to the dryer, so
  the image is instant — no setup needed.
- **Quotable name:** $SOCK is two syllables, a real word, and easy to
  repeat tomorrow.
- **Reads like a real pitch:** "fixed supply, zero utility" is deadpan
  tokenomics, and "up 400% this year" is the kind of claim a real pitch
  makes — the straight face is the joke.
- **Fresh angle:** it is not a dog, a frog, a rocket, or a coin that goes
  to the moon. It is laundry.

## Program

`main.ts` (Node 22, no dependencies, no network, no randomness) writes the
pitch deterministically to `/output/entry.txt`. The entry is assembled from
a name fragment, a tokenomics fragment and a gain fragment joined by spaces,
so the program is a fixed string builder rather than a generator.
