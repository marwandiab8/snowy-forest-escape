# Snowy Slice Sandbox

A small 3D sandbox set in a snowy clearing. Walk up to a table and slice
the object on the cutting board with a small knife. Every cut follows
the exact angle of the blade, so you can chop rounds, cut diagonals or
split it lengthwise. The pieces fall and settle on the board, and you can
keep cutting them smaller.

Runs in a desktop or phone browser and in VR (WebXR). In VR you get
Gorilla-style arm movement.

## Features
- **Slicing at any angle** – the cut follows the blade edge and the
  direction of the swing. Each cut face is a different colour from the
  outside.
- **Four objects** – cucumber, salami, baguette and wooden dowel
  (simple shapes, no textures)
- **Gorilla-style VR movement** – plant your hands on the ground or walls
  and push off. When you let go you keep your speed.
- **A simple player model** – in VR the body follows your head and your
  arms reach to your hands. A third-person view is also available.
- **Snowfall, pine trees and synthesized sound effects**

## Controls
| Action | Keyboard/mouse | Phone | VR |
|---|---|---|---|
| Move | WASD, Shift to run | Left-thumb joystick, RUN | Push off with your hands (click left stick for stick walking) |
| Look / turn | Mouse | Drag on the right side | Head, right stick snap-turns |
| Jump | Space | JUMP | Y while stick walking is on |
| Slice | Click where you aim (or F) | Tap or SLICE | Swipe the knife through the object |
| Blade angle | Q / E | ANGLE | Tilt your wrist |
| Swap object | C | SWAP | X |
| Reset object | R | RESET | B |
| Hide or show the knife | – | – | A |
| Third person | V | VIEW | – |

## Running it
Everything is in `index.html`. Open it in a modern browser, or put it on
any static host (GitHub Pages works). Use the HTTPS address for VR,
because browsers only allow VR on secure pages. Tested setup: three.js
r128 loaded from cdnjs.

## How the slicing works
The blade is checked against each piece several times per frame. When it
touches a piece, the cutting plane is built from the blade's direction and
the way it is moving. Each triangle of the piece is split along that plane
and sorted into one of two new pieces. The new flat face at the cut is
filled in to close each piece. Every cut of a cylinder leaves pieces with
no dents or hollows, so this way of filling the face always works.

## Credits
The movement code comes from my earlier game, *Snowy Forest Escape*.
