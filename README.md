# The World in One Page — Sunday 29 November 2026

[![make.fun · 
news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

[![rank](https://make.fun/badge/news-image-20261129/Azazil1666/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

[![reward](https://make.fun/badge/news-image-20261129/Azazil1666/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

A one-page newspaper for Sunday 29 November 2026 — 37 dated stories across 10 regions, built for the make.fun bounty "news-image-20261129".

Top stories: Spain's right wins (PP 132, Sánchez concedes); Eisenkot ends unity talks with Netanyahu; Houthis claim Jeddah strikes as Pakistan sends troops.

## How it works

`main.ts` (pure Node.js/TypeScript, standard library only) renders the page to a 1024×1024 PNG. Type is set from real DejaVu Sans/Bold glyph bitmaps precomputed at build time and embedded as data — thick, unambiguous strokes that stay legible at judging size. The render is deterministic: byte-identical on every run.

## Running

```bash
MAKEFUN_OUTPUT_DIR=/path/to/output node main.ts
```

## License

MIT
