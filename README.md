<div align="center">

<img src="./docs/img/icon.png" alt="icon" height="150">

# Chess Boxes: Open, Lift, Play

[![HTML5](https://img.shields.io/badge/HTML5-E34F26.svg?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6.svg?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E.svg?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

A sliding-lid box with a slotted divider grid model using Three.js

</div>

> [!NOTE]
> Try it now!: [https://marfullsen.github.io/next-move/](https://marfullsen.github.io/chess-box/)

## About

A 3D concept for packing a full chess set in two protective boxes, one for the white pieces and one for the black. Each box is closed on top and opens from the bottom. Slide the bottom lid out, lift the box away, and the pieces are left on the board in the starting position.
<div align="center">
  <a href="https://marfullsen.github.io/chess-box/" rel="noopener">
    <img src="./docs/img/demo_chess_box.gif" alt="demo" width="550">
  </a>
</div>
Built for a FIDE standard vinyl set: 18 in board, 2.25 in squares, 3.75 in king.

**Live model:** <https://marfullsen.github.io/chess-box/>

## How it works

1. **Shipping:** Each box holds 16 pieces in a 2 × 8 grid of cells. The pieces stand on the bottom lid, and the dividers keep them from touching.
2. **Open:** The box sits on the board. The bottom lid slides out of the front. As it passes under each piece, the piece drops 0.25 in onto the board.
3. **Lift:** The box lifts straight up and away, leaving the pieces behind.
4. **Play:** The pieces glide to the centers of their squares.

The cells are 2.125 in apart, but the board squares are 2.25 in, so the pieces need that last small move.

## Controls

- **Drag** to rotate, **scroll or pinch** to zoom.
- **Sequence slider:** step through the animation.
- **Open and lift / Put away:** play or reverse it.
- The animation plays once when the page loads. If your device is set to reduce motion, it opens in the finished state.

## Dimensions (inches)

| Part | Size |
| --- | --- |
| Box, outer | 4.875 × 17.625 × 5.0 |
| Box, interior | 4.375 × 17.125 × 4.5 |
| Wall, top panel, bottom lid | 0.25 thick |
| Grid | 2 × 8 cells, 2 × 2 each |
| Dividers | 0.125 thick, 4 tall, hanging from the top panel |
| Two boxes side by side | about 9.75 wide |
| Board | 18 play area, 0.5 border, 19 overall |
| Board squares | 2.25 |

Modeled piece heights: king 3.75, queen 3.4, bishop 3.1, knight 2.7, rook 2.3, pawn 1.8.

## Design details

- **Bottom lid:** Slides out the front. The front wall is raised 0.25 in so the lid passes beneath it. A finger notch is cut into the lid's front edge.
- **Dividers:** Three run along the length and nine run across. They hang from the top panel and stop 0.75 in above the lid, so they never drag on it.
- **Labels:** A white or black label sits on each box top and on each lid.
- **Suggested materials:** Double-wall corrugated cardboard, or thin birch plywood for a premium feel. Line the lid with thin felt or foam.

## Assumptions and limits

- Piece base sizes are estimates (king base about 1.6 in across). Measure your set and size the cells at base diameter plus about 0.4 in.
- The dividers are drawn as plain crossing panels, not as interlocking half-height slots.
- The knights are simplified shapes.
- The locking tab is only visual. A real one needs a latch or tape so the lid can't slide open in shipping.
- Put the boxes in an outer carton with about 2 in (5 cm) of padding on all sides. The dividers protect pieces from each other, but not from a hard drop.

## Tech

One self-contained HTML file using three.js r128 and OrbitControls, loaded from jsDelivr. It needs an internet connection to load the library, and nothing else.

## Files

- `index.html`: the 3D model and animation.

## Screenshots

### Closed boxes

<div align="center">
    <img src="./docs/img/closed_boxes.png" alt="Closed Boxes" width="600">
</div>

### Opened boxes

<div align="center">
    <img src="./docs/img/opened_boxes.png" alt="Opened Boxes" width="600">
</div>