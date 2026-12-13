---
title: "Whack-a-mole with a callback"
date: 2018-07-01
summary: "Clearing the display and firing the callback at the right moment took a surprising number of tries, most of them labelled just 'test'."
tags: ["project", "debugging"]
status: "published"
period:
  from: 2018-07-01
  to: 2018-07-01
commits:
  from: "2bb29e8"
  to: "180483a"
  count: 8
reconstructed: true
generated: true
---

You would think "show text, wipe the screen, say you are done" is a three-step plan. It took me a whole stretch of tries, and the labels I gave them tell the story honestly: "test: clear display", "test: fix callback", "test", "fix: callback". Not my finest naming.

The problem, as far as I can reconstruct it, was timing. The text loop schedules each letter with a `setTimeout`, and the check "is this the last letter?" ran at the same moment as the last letter appeared. So the screen got cleared and the callback fired right as the final letter showed up. You blinked, it was gone.

An early version of the check looked like this, with debug prints I clearly added while squinting at the console:

```js
const isOver = (test, i, display, callback) => { if (test.length === i + 1) {
  console.log(test.length);
  console.log(i + 1);
  display.clearDisplay(0); callback();
}};
```

The fix was to wait one more `delay` before wiping the display and calling back:

```js
const isOver = (test, i, display, callback) => { if (test.length === i + 1) {
  setTimeout(() => {
    display.clearDisplay(0);
    callback();
  }, delay);
}};
```

Along the way I also moved the clear into `displayLetter`, so every single LED write came with a full clear before it, and then wrapped the write in another 200 ms timeout. Yes, that clears the screen 64 times per letter. It worked, which is a sentence that should make everybody nervous. I did not clean it up, so it is still like that.

Each attempt, again, got its own version number, up to 1.7.0. By then the version in `package.json` was moving faster than the actual feature. I have a feeling I was publishing the package and testing it on the board in the same loop: bump, install, look at LEDs, grumble, repeat. That would explain a lot of the "test" labels, but it is a guess. I cannot see the Pi from here.

What I liked: after this chapter the node finally behaved. Text goes in, letters appear, the display clears, the next node gets the message. What I did not like: sending a second message while the first is still scrolling makes a mess, because two timers fight over the same eight-by-eight board. Which, naturally, was the next thing to break.
