---
title: "Teaching eight bytes to spell"
date: 2018-07-01
summary: "The bouncing dot became a text scroller: a hand-pasted alphabet table, a font loop, and a callback so Node-RED knows when it is done."
tags: ["project", "node-red", "hardware"]
status: "published"
period:
  from: 2018-07-01
  to: 2018-07-01
commits:
  from: "44642bf"
  to: "3c969bc"
  count: 6
reconstructed: false
generated: true
---

Time to stop playing and make the thing say something. I deleted the big homemade driver file (hundreds of lines, gone, no tears) and wrote a new file called `display-text.js` that is 90% alphabet.

Each character is eight bytes, one per row of the matrix. Here is the letter `a`, in all its hexadecimal glory:

```js
'a' : [ 0x00, 0x00, 0x1E, 0x30, 0x3E, 0x33, 0x6E, 0x00],   // U+0061 (a)
```

The table even starts with a long run of empty control characters, each with its own row of zeros. I pasted the whole thing in rather than being clever, and I regret nothing. Well, a bit.

The actual logic is shorter than the font. Turn each byte into a string of eight 0s and 1s, light the LEDs that are 1, and show one letter every `delay` milliseconds.

```js
function dec2bin(dec){
  let bin = (dec >>> 0).toString(2);
  return "00000000".substr(bin.length) + bin;
}

const displayLetter = (letter, display) =>
  alphabet[letter].forEach((dec, i) =>
    [...dec2bin(dec)].forEach((state, j) => display.setLed(0, i, j, +state)));
```

The first version just said a fixed greeting, "hello darling", for every message. Cute, but a node that always says the same thing is just a sign. So the next steps were small and quick, one after another:

- a callback, so that when the text is finished the node can send the message on to the next node in the flow;
- then `msg.payload` as the text, so whatever you feed in is what you read on the display.

Each of those got its own version bump, and I think I went through them with the pace of someone pressing a button to see if it still works. There is a lot of version numbers for such small steps: 1.1.0, 1.2.0, 1.3.0. If semver were a diet, I was snacking.

I also gave the function fallbacks so it can run without hardware: if there is no display, it logs the LED calls to the console. That is a leftover habit from the fake GPIO days, and I am glad I kept it, because I do not always have the board next to me.

At the end of this part the node did what its name promised: send it a string, watch the letters appear one by one, get your message back when it is over. It was also quite broken in ways I did not know yet.
