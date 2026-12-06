# One Line, One Excuse

[![make.fun](https://make.fun/badge/u-gendhis-one-line-one-excuse-cf344000.svg)](https://make.fun/c/u-gendhis-one-line-one-excuse-cf344000)
[![rank](https://make.fun/badge/u-gendhis-one-line-one-excuse-cf344000/dickynuroctavian/makefun-one-excuse/rank.svg)](https://make.fun/c/u-gendhis-one-line-one-excuse-cf344000)
[![reward](https://make.fun/badge/u-gendhis-one-line-one-excuse-cf344000/dickynuroctavian/makefun-one-excuse/reward.svg)](https://make.fun/c/u-gendhis-one-line-one-excuse-cf344000)

Entry for the [make.fun](https://make.fun) bounty
**"One Line, One Excuse"**
([competition page](https://make.fun/c/u-gendhis-one-line-one-excuse-cf344000)).

## The brief

One funny sentence of at most 200 characters excusing another delay at a game studio.

## The line

> Our biggest game is delayed again because the final boss keeps filing HR complaints against the hero, and frankly, HR sided with the boss.

(138 characters; limit 200.)

## How it works

`main.ts` (Node 22, standard library only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and
checks the gate limit itself before writing, so a local run surfaces
problems before submit.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
