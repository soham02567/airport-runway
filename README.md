# Game 10: Airport Runway — Priority Queue (Min-Heap)

An interactive educational browser game demonstrating a real **Binary Min-Heap Priority Queue** in action. You act as the airport air traffic controller, clearing circling aircraft for landing in strict priority order while fuel ticks down in real time.

## Priority Rules (Min-Heap Comparator)
1. **Emergency planes first** — any plane with an active emergency has highest priority.
2. **Lowest fuel next** — breaks ties among multiple emergencies and orders all normal aircraft.
3. **FIFO arrival order** — breaks ties when two aircraft have identical emergency status and fuel percentage.

## Features
- **Real `MinHeap` implementation** (`src/logic/MinHeap.js`) with `insert()`, `extractMin()`, `peek()`, `heapifyUp()`, `heapifyDown()`, `size()`, `isEmpty()`, `rebuild()`, and `removeById()`.
- **3 Progressive Levels**: Beginner (4 planes), Intermediate (up to 6 planes), Expert (up to 8 planes).
- **Cartoon 2D Airport Environment**: Animated circling airplanes, drifting clouds, control tower with radar beacon, fuel bars, emergency alerts, runway touchdown & taxi animation, and Web Audio sound effects.
- **3 Game Screens + Guide**: Home Screen, Gameplay Screen, How To Play (with Min-Heap tree visual), and Game Over Report.

## Local Installation & Running

```bash
npm install
npm run dev
```

Open in your browser at:
`http://localhost:5173`

## Running Tests & Production Build

```bash
npm test
npm run build
```
