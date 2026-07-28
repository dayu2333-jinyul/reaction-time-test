# Reaction Time Test

A minimal, single-file reaction time test that runs entirely in the browser. No dependencies, no frameworks, no build step — just open `index.html` and click.

## How It Works

1. Click to start
2. Wait for the screen to turn green
3. Click as fast as you can
4. After 5 trials, see your average, best, and worst times

Uses `performance.now()` for sub-millisecond precision. Handles false starts (clicks before green) gracefully.

## Quick Start

```bash
git clone https://github.com/dayu2333-jinyul/reaction-time-test.git
cd reaction-time-test
open index.html
```

Or serve it locally:

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

## Rating Scale

| Time | Rating |
|------|--------|
| < 150 ms | World Class |
| < 180 ms | Elite |
| < 210 ms | Excellent |
| < 250 ms | Above Average |
| < 300 ms | Average |
| < 350 ms | Below Average |
| > 350 ms | Slow |

## Try the Full Version

This is a standalone demo. For the full experience with **17+ games, brain training tools, and detailed stats**, visit **[checkreaction.com](https://checkreaction.com/?ref=github)**.

## License

MIT
