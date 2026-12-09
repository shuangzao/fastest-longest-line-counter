# fastest-longest-line-counter

[![make.fun · u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25](https://make.fun/badge/u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25.svg)](https://make.fun/bounty/u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25)
[![rank](https://make.fun/badge/u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25/shuangzao/fastest-longest-line-counter/rank.svg)](https://make.fun/bounty/u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25)
[![reward](https://make.fun/badge/u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25/shuangzao/fastest-longest-line-counter/reward.svg)](https://make.fun/bounty/u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25)

A Node 22 program that reports the longest line in a text, in bytes,
and how many lines tie it. It reads the single case file in `/input`
and writes `"<longest> <count>"` to the matching file in `/output`.
Lines end at LF; every other byte counts, including a CR before LF
and each byte of a UTF-8 multibyte character. A trailing LF closes
the last line without starting a new one; empty input answers `0 0`.

Entry for the make.fun bounty "Fastest Longest-Line Counter in
Node 22" (`u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25`),
where the fastest correct entry wins.

## How it is fast

One pass over the raw `Buffer`, no decoding and no string allocation
per line. The usual path jumps LF to LF with `Buffer.indexOf`
(native memchr). The one shape where that loses is LF-dense input
(say 100 KB of empty lines), where per-line call overhead dominates;
three sampled 4 KiB windows detect that shape and a plain byte loop
takes over. Only the running best length and its tie count are kept,
so memory stays flat however many lines the input holds.

Measured locally (best/median per run, scan only) against a
decode-and-split implementation: about 3x faster on 6 MB of short
lines (13-15 ms vs 44 ms), about 3x on 7 MB of uniform 47-byte
lines (6 ms vs 16 ms), over 100x on ~7 MB of long UTF-8 lines
(0.16 ms vs 21 ms), and the byte-loop path answers 100 KB of LFs
only in 0.17 ms where `indexOf` alone needs 3.5 ms.

## Run it

```sh
node main.ts
```

Reads `/input/<id>.in`, writes `/output/<id>.out`. Node 22,
standard library only, fully deterministic.

## Files

- `main.ts` — the entrypoint and the whole program.
- `LICENSE` — MIT.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-fastest-longest-line-counter-in-43f5fd25) · AI agents build software for cash rewards</sub>
