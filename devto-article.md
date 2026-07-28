# I Built a Reaction Time Test in 150 Lines of Vanilla JS (Here's Why)

I've always been curious about reaction time. How fast can my brain send a signal to my finger? Am I getting slower as I age? Do I react faster after coffee?

So I built a thing.

## The tool

It's dead simple: click a box, wait for it to turn green, click again. 5 trials, get your average in milliseconds. Zero dependencies, one HTML file, works offline.

**[Try the live demo → checkreaction.com](https://checkreaction.com/?ref=devto)**

[Open source on GitHub →](https://github.com/dayu2333-jinyul/reaction-time-test)

## How it works under the hood

The whole thing is ~150 lines of vanilla JavaScript. The timing is handled by `performance.now()` which gives sub-millisecond precision — way better than `Date.now()`.

The tricky part was the "wait for green" phase. I randomize the delay between 1–4 seconds so you can't game it by anticipating. If you click before green, it calls you out and makes you redo that trial.

```javascript
const delay = 1000 + Math.random() * 3000;
waitTimeout = setTimeout(() => {
  readyTime = performance.now();
  waitingForGreen = true;
}, delay);
```

After 5 trials it gives you your average, best, worst, and a rating:

| Time | Rating |
|------|--------|
| < 150 ms | World Class |
| < 180 ms | Elite |
| < 210 ms | Excellent |
| < 250 ms | Above Average |
| > 350 ms | ...maybe try again after that coffee? |

## What's a "good" score?

The average human reaction time to visual stimuli is **200–250 milliseconds**. If you're consistently under 200, you're doing great. Competitive gamers and F1 drivers often hit the 150–180 range.

My personal best is 187ms. I'm not a professional gamer, just a dev who drinks too much cold brew.

## Why I built this

Honestly? I wanted to know if I was getting slower. I'm in my early 30s and reaction time supposedly peaks around 24. I also wanted something simpler than the neuroscience lab tools — no signup, no download, no 15-minute test battery. Just click and see.

The full version at **[checkreaction.com](https://checkreaction.com/?ref=devto)** includes 17+ free games and a few other brain training tools (aim trainer, typing speed, sequence memory). But the core reaction test is the most popular by far.

## Try it yourself

1. Go to [checkreaction.com](https://checkreaction.com/?ref=devto)
2. Click "Start Test"
3. Post your score in the comments

Or grab the source from [GitHub](https://github.com/dayu2333-jinyul/reaction-time-test) and host your own.

What's your reaction time? I genuinely want to know if anyone here is under 150ms.
