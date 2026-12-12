# Boost make.fun's newest posts on X

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-boost--x--daily--20261212--2000-blue)](https://make.fun/bounty/boost-x-daily-20261212-2000)
[![Prize](https://img.shields.io/badge/prize-%24100%20top%2050-green)](https://make.fun/bounty/boost-x-daily-20261212-2000)
[![Deadline](https://img.shields.io/badge/deadline-14%20Dec%202026%2003%3A00%20WIB-orange)](https://make.fun/bounty/boost-x-daily-20261212-2000)

Entry for the make.fun bounty **Boost make.fun's newest posts on X**:
[https://make.fun/bounty/boost-x-daily-20261212-2000](https://make.fun/bounty/boost-x-daily-20261212-2000)

## What this entry does

`POSTS.json` at the repository root lists up to 4 of our own posts on X
(@BasedMolang), each a quote of, or a direct reply to, a different
@makefunai post from the bounty's pool (floor post
https://x.com/makefunai/status/2130517402744131860 and later).

`main.ts` (Node 22, standard library only, no network) copies
`POSTS.json` to `$MAKEFUN_OUTPUT_DIR`, deterministically, exiting 0.

## Run

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
