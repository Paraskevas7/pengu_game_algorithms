# CS Penguins

**[▶ Play it here](https://paraskevas7.github.io/pengu_game_algorithms/)** (works on phone, tablet and computer, nothing to install) · [Ελληνικά](README.el.md)

[![CI](https://github.com/Paraskevas7/pengu_game_algorithms/actions/workflows/ci.yml/badge.svg)](https://github.com/Paraskevas7/pengu_game_algorithms/actions/workflows/ci.yml)

A free website (and later app) that teaches **computer science** (systems, programming, algorithms, data structures, data, internet safety) to ages 7 to 15 with penguins, in English and Greek. The 39 lessons are shelved in six topics (PenguMachines, Pengramming, Pengurithms, Pengustructures, PenguData, PenguNet), and many have small games (59 game levels in total, 3 stars each).
Plain HTML/CSS/JS with no accounts, no log-in and no tracking. Wrapped for iOS and Android with [Capacitor](https://capacitorjs.com).

<p align="center">
  <img src="assets/screens/home-en.png" width="19%" alt="Home screen with the six topics">
  <img src="assets/screens/topic-algorithms.png" width="19%" alt="A topic page with lessons and games">
  <img src="assets/screens/lesson-bfs.png" width="19%" alt="The Breadth-First Search lesson with an animated penguin map and a waiting line">
  <img src="assets/screens/game-level.png" width="19%" alt="A game level: put the steps in order">
  <img src="assets/screens/home-el.png" width="19%" alt="The same home screen in Greek">
</p>

## Run it on your computer
```bash
npm run serve        # then open http://localhost:8080
npm test             # unit tests (no install needed)
python3 tools/build.py   # makes dist/index.html, one self-contained file
```
Open it in Chrome and use the phone view (F12 → device toolbar) to see the mobile layout.

## Project layout
```
www/index.html        entry page
www/style.css         look and feel
www/js/algos.js       pure algorithm logic (BFS, DFS, quick sort traces) - unit tested
www/js/frames.js      turns the traces into explained lesson steps - unit tested
www/js/game.js        menu, practice levels, progress
www/js/learn.js      the Learn pages (theory text, animated example, controls)
tools/build.py        bundles everything into dist/index.html
test/                 unit tests
assets/               app icon (SVG + PNGs)
capacitor.config.json native wrapper settings
```

## Lessons
39 short lessons, each with an animated player, a storyboard, a short "how it works", a Remember box, a Time formula and pseudocode, in English and Greek.
- Beginner: Binary Numbers, Loops, Variables, If and Else, Find the Bug, Robot Penguin, Flowcharts, Data Types
- Algorithms: Breadth-First Search, Depth-First Search, Bubble, Selection, Insertion, Quick and Merge Sort, Binary Search, Speed of Algorithms
- Data structures and graphs: Stack and Queue, Heap, Topological Sort, Dijkstra, Bellman-Ford, Prim, Kruskal
- Programming ideas: Arrays, Functions, Logic Gates, Recursion
- Computers and digital life: Inside the Computer, Files and Folders, Spreadsheets, Databases, Passwords and Phishing, Digital Citizenship
- Computer science: Data as Numbers, Secret Messages, The Internet, Data and Charts, Teach the Computer (machine learning)

Practice: playable levels for BFS, DFS, Quick Sort, Program the Penguin (`robot.js`) and Light the Lamp (`circuits.js`); a "what happens next?" quiz for the others. See `CURRICULUM.md` for the curriculum map and the originality statement.

## Code layout (`www/js`)
`algos.js` (grid + sorting logic), `graphs.js` (maps, BFS/DFS/Dijkstra/Prim/Kruskal), `frames.js` (quick, merge and bubble sort frames), `draw.js` (SVG/HTML pictures), `content.js` (all lesson text, English), `game.js` (menu + practice levels), `learn.js` (lesson page), `quiz.js` (quiz), `sound.js` (optional sounds), `extras.js` (daily puzzle and certificate). `tools/make_workbook.py` builds the teacher workbook PDFs in `www/worksheets/`; `www/teachers*.html` is the page for schools.
Build with `python3 tools/build.py` (writes `dist/` and `docs/`), test with `npm test`.
