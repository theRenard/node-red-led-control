---
title: "One message at a time, please"
date: 2018-07-01
summary: "Pins, brightness and delay moved into the editor panel, a running guard stopped messages from trampling each other, and the node got an icon."
tags: ["project", "node-red"]
status: "published"
period:
  from: 2018-07-01
  to: 2018-07-01
commits:
  from: "9ddeec3"
  to: "2292cef"
  count: 15
reconstructed: true
generated: true
cover: "assets/led-matrix-icon.png"
---

The next problem: overlapping messages. My first answer was to add an "is running" flag inside `display-text.js`. I tried it, then reverted it, then did the version bump dance. At some point the number was 1.8.0 three separate times and there is even a save called "revert version number". I would like to say it was a plan. It was not.

The idea survived, though, just in a different place. Before that, I made the node configurable, since the pins and delay were hardcoded and the text was still a fixed string in places. I added fields to the editor, and the runtime reads them from the node config:

```js
var brightness = config.brightness; // ex: 15
var delay = config.delay; // ex: 500
var dataPin = config.dataPin; // ex: 12
var clockPin = config.clockPin; // ex: 11
var csPin = config.csPin; // ex: 6
```

On the editor side, six defaults, with brightness and delay pre-filled and the pins left empty:

```js
defaults: {
    name: {value:""},
    brightness: {value:"15"},
    delay: {value:"500"},
    dataPin: {value: ""},
    clockPin: {value: ""},
    csPin: {value: ""},
},
```

Then the guard, this time in the node itself, where it was simpler and much harder to get wrong. A boolean, set when a message starts, cleared inside the callback:

```js
node.on('input', function (msg) {
  if (!isRunning) {
    isRunning = true;
    displayText(msg.payload, delay, display, function() {
      node.send(msg);
      isRunning = false;
    });
  }
});
```

It is blunt: a message that arrives while the display is busy is simply ignored. No queue, no apology. For a toy that scrolls text on a tiny board, I think that is exactly the right amount of engineering. I also dropped a leftover `console.log(config)` while I was there.

Finally, the node got a face. I added a small icon and moved the node into its own "Matrix" category with a teal colour. The first try pointed at a file that did not match, so there is a "fix: icon" right after: I renamed the image to `led-matrix-icon.png` so the editor could find it.

![The finished 20 by 30 pixel LED matrix icon that represents the node in the Node-RED palette](assets/led-matrix-icon.png)

And with version 1.12.0, that is where the story stops, at least for now: a node that takes a string, shows it letter by letter on an 8x8 matrix, ignores you politely if it is busy, and passes your message along when it is done. There is no README, no tests, and a `package.json` whose test script is the default "no test specified" line. Maybe that is next. Maybe not.
