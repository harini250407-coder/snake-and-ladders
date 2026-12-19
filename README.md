# 🐍 Snakes & Ladders: BFS Edition
A gamified, browser-based version of Snakes & Ladders (Moksha Patam), built on top of a
breadth-first search solution to LeetCode 909, *Snakes and Ladders*.

Race the computer to square 100 while the game uses BFS to tell you the
shortest possible route on the board.

## Features
- **10×10 board** with randomly generated snakes and ladders, redrawn on every new game
- **Animated gameplay**: dice rolls, step-by-step token movement, ladder climbs and snake slides
- **BFS-powered hints**: shows the minimum number of rolls needed from your current square
  and the best number to roll next
- **Lucky charm**: a limited power-up that uses BFS to play the optimal roll for you
- **Star rating**: your total rolls are compared against the shortest possible path
- **Personal best** saved in the browser
- **Responsive UI** with light and dark themes

## How the algorithm works

The board is stored as a 2D array, where `-1` means a normal square and any other value
is the destination of a snake or ladder. Squares are numbered in a boustrophedon
(zigzag) pattern starting from the bottom-left.

1. Treat each square as a graph node, with up to 6 edges (one per dice roll).
2. If the landing square has a snake or ladder, follow it to its destination.
3. Run BFS from square 1. The first time square `n²` is reached, the number of
   levels traversed is the minimum number of rolls.

Time complexity is O(n²) and space complexity is O(n²).

```java
// Core idea (Java)
for (int dice = 1; dice <= 6; dice++) {
    int next = square + dice;
    if (next > target) break;
    // map `next` to (row, col), then follow any snake or ladder
    if (!visited[next]) { visited[next] = true; q.add(new int[]{next, rolls + 1}); }
}
```

## Run it

Open `index.html` in any modern browser. There are no dependencies or build step.

## Rules

- Roll the dice and move that many squares.
- Landing on the bottom of a ladder takes you up, and landing on a snake's head takes you down.
- You must roll the exact number to land on square 100.
- First to reach 100 wins.

## Tech

HTML, CSS and vanilla JavaScript, with the board's snakes and ladders drawn in SVG.
