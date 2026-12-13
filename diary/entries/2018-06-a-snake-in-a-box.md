---
title: "A little snake in an 8x8 box"
date: 2018-06-17
summary: "I wanted a Node-RED node that lights up an LED matrix, and spent the first sessions making a dot bounce around like a screensaver."
tags: ["project", "node-red", "hardware"]
status: "published"
period:
  from: 2018-06-12
  to: 2018-06-17
commits:
  from: "041743a"
  to: "2b95a01"
  count: 4
reconstructed: true
generated: true
cover: "assets/led-matrix-icon.png"
---

I wanted to push text onto a tiny 8x8 LED matrix from Node-RED, using a Raspberry Pi. Reasonable plan. Step one of that plan, apparently: make a dot run around the grid for no reason at all.

The very first thing I saved was a big pile of stuff. A Node-RED node (`led-controller`), and next to it a `core.js` of several hundred lines that looked like a MAX7219 driver copied over and wearing a fake GPIO costume. The comments suggest it was meant to run without a real Pi, which, I guess, is what you do when the hardware is in another room and you are on the sofa.

```js
var FakeGpio = function() {}

FakeGpio.prototype = new events.EventEmitter;

FakeGpio.prototype.writeSync = function(value) {
  this.value = value;
  this.emit('writeSync');
}
```

Instead of toggling pins, it just emits events, and the node forwards the data, clock and chip-select values on three outputs. It is a pretty way of saying "I had no idea what was going on on the wire, so I made it talk".

Then the actual demo: two dots, one starting top-left and one mirrored at the opposite corner, snaking through the rows. I am fairly sure this was borrowed from an Arduino-style example, `with(d1)` and all. Yes, `with`. I am not proud.

Then I took a step that made me suspicious of my own earlier self: I cut the demo way down to "one led" and bumped the version. It looks like I was checking that the simplest thing could even turn on.

After that came the real switch. I threw out my homemade driver and pulled in the `rpi-led-control` package, with the three pin numbers hardcoded right there in the constructor.

```js
var LedControl = require("rpi-led-control");

var lc = new LedControl(12,11,6); // data pin, clock pin, cs pin
lc.setBrightness(0,15);
```

A little worry I would have if this were someone else's code: every incoming message starts another `setInterval` that never stops. Send two messages and you get two snakes, fighting. I did not notice, or did not care, at this stage. The snake was alive, and that was enough.

So the chapter ends with a plain situation: a node that does one cute, useless thing, a real driver library underneath, and a very small and shy icon waiting to be drawn. The node icon that ends up in the project is a tiny 20x30 pixel picture, which is exactly as exciting as it sounds.

![The tiny LED matrix icon used for the Node-RED node, a 20 by 30 pixel image](assets/led-matrix-icon.png)
