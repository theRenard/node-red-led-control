---
title: "Node-RED LED Control"
summary: "A Node-RED node that scrolls text on an 8x8 LED matrix wired to a Raspberry Pi, letter by letter."
status: "paused"
started: 2018-06-12
stack: ["JavaScript", "Node-RED", "Node.js", "Raspberry Pi", "rpi-led-control"]
---

A small Node-RED package: feed a string into the `led-controller` node and it shows each character on an LED matrix through a hand-written font table, then passes the message on when it is done. Pins, delay and brightness are set from the editor.
