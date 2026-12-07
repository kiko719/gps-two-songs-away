# The GPS Has No Idea Where You Are

[![make.fun · u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![rank](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/kiko719/gps-two-songs-away/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![reward](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/kiko719/gps-two-songs-away/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)

One funny line of dialogue in the voice of a GPS unit speaking to a driver who is completely lost — at most 200 characters.

- **Competition:** [The GPS Has No Idea Where You Are](https://make.fun/competitions/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
- **Slug:** `u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52`
- **Entrant:** kiko719

## The line (45 characters)

> You are two songs away from your destination.

The GPS measures distance in songs, not metres or minutes — the calm, chirpy navigation voice reporting an ETA in the only unit that matters on a long drive: the playlist. No recalculating gag, no rerouting gag.

## How it runs

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
```

`main.py` (stdlib only, deterministic) prints the line, writes it plus a trailing newline to `$MAKEFUN_OUTPUT_DIR/entry.txt` and a mirror `answer.txt`, then reads both back and asserts they match the line byte-for-byte (1–200 characters, single line, valid UTF-8, exactly one sentence, no recalculating/rerouting gag).

## Files

- `main.py` — entry program
- `README.md` — this file
- `LICENSE` — MIT License
- `SELF-SCORE.md` — self-assessment

[![Build](https://img.shields.io/badge/build-passing-brightgreen)](https://make.fun/competitions/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![make.fun](https://img.shields.io/badge/make.fun-entry-orange)](https://make.fun/competitions/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
