<div align="center">

# BranchOut

**Make like a binary tree and get to the root of it.** *(O(log n) effort required.)*

[![Subjects](https://img.shields.io/badge/Subjects-CS%20·%20Physics%20·%20Business-DF2E07?style=flat-square&labelColor=2B211D)](#features)
[![Single File](https://img.shields.io/badge/Single%20File-HTML%20%2F%20CSS%20%2F%20JS-D7BAAB?style=flat-square&labelColor=2B211D)](#built-with)
[![Modes](https://img.shields.io/badge/Modes-Daily%20%26%20Practice-F4EEE8?style=flat-square&labelColor=2B211D)](#how-to-play)
[![License](https://img.shields.io/badge/License-MIT-2B211D?style=flat-square&labelColor=D7BAAB)](#license)

</div>

---

## About

**BranchOut** is a fast-paced, retro-styled daily rarity trivia game packed into a single self-contained `index.html` file. You get **7 prompts** and **25 seconds per round** to name the rarest valid concept you can think of.

The deeper your pull, the higher your score—and the further you descend down the symmetric wireframe binary tree.

| Tier | Score | Description |
| :--- | :--- | :--- |
| **Obvious** | `+10` | The first answer everyone thinks of. |
| **Common** | `+30` | Well-known staple. |
| **Sharp** | `+55` | Solid niche knowledge. |
| **Rare** | `+80` | Deep cut few players recall. |
| **Asymptote** | `+95` to `+100` | Near-impossible pull. Elite depth. |

---

## Features

- **3 Subjects x 7 Topics Each**
  - **Computer Science** — Hardware, Data Structures, Networking, Algorithms, Databases, Boolean Logic, Software
  - **Physics** — Mechanics, Electricity, Waves, Particles, Thermodynamics, Fields, Quantum
  - **Business** — Marketing, Finance, Operations, HR & People, Strategy, Ownership, Economics
- **Dynamic Symmetric Binary Tree** — High-DPI HTML5 Canvas wireframe tree that scales its depth to match the number of questions, lighting up your exact traversal path from `ROOT` down to the leaves.
- **Retro Handheld UI** — Warm cream (`#F4EEE8`), deep espresso (`#2B211D`), vermilion (`#DF2E07`), and blush (`#D7BAAB`) with hard offset shadows, `Silkscreen` branding, `Space Grotesk` display type, and `JetBrains Mono` readouts.
- **Synthesized Web Audio** — Zero external audio files; built-in retro click, urgent countdown tick, error buzz, and rarity fanfare synth.
- **Automatic Score Card** — Displays your final **Rank** (`S+ · ASYMPTOTE` down to `E · ROOKIE`), **Percentile**, **Asymptotes hit**, **Streak**, and **Best Score** with one-click clipboard sharing.
- **Daily & Practice Modes** — Persistent `localStorage` streaks and best scores tracked per subject.

---

## How to Play

1. Open the game and click **START** on the landing screen.
2. Pick a subject (**CS**, **Physics**, or **Business**) and choose:
   - **PLAY (Daily)** — One scored run per day per subject that counts toward your streak.
   - **PRACTICE** — Unlimited runs to test deeper answers and learn the tree.
3. Read the topic prompt and type a valid concept before the **25-second** timer hits zero.
4. Press **Enter** or click **SUBMIT** to lock in your answer.
5. Check the tilted score card that pops over the active tree node to see your rarity tier and points, then press **Enter** or **NEXT** to descend to the next level.
6. Complete all 7 rounds to unlock your **Run Summary Score Card** and click to copy your shareable results.

---

## Controls & Shortcuts

| Action | Input |
| :--- | :--- |
| Submit answer | `Enter` or click **SUBMIT** |
| Advance to next round | `Enter` or click **NEXT** |
| Start / Retry | Click on-screen buttons |

---

## Run Locally

No build step, no dependencies, no server required.

```bash
git clone [https://github.com/suprita-sahu/BranchOut.git](https://github.com/suprita-sahu/BranchOut.git)
cd BranchOut
```

Open `index.html` directly in any modern browser (Chrome, Firefox, Edge, Safari).

---

## Deploy on GitHub Pages

1. Go to **Settings -> Pages** in your repository.
2. Under **Build and deployment -> Source**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then click **Save**.
4. Your game will be live at `https://suprita-sahu.github.io/BranchOut/`.

---

## Project Structure

```text
BranchOut/
├── index.html   # Complete game (HTML, CSS, Canvas renderer, audio synth, trivia data)
└── README.md    # Documentation
```

---

## Built With

- **HTML5 Canvas** — High-DPI symmetric binary tree renderer with `ResizeObserver`
- **Vanilla JavaScript** — Rarity matching, alias normalization, cross-topic credit, `localStorage` persistence
- **Web Audio API** — Retro sound effects
- **Google Fonts** — `Silkscreen`, `Space Grotesk`, `DM Sans`, and `JetBrains Mono`

---

## Contributing

Want to add new trivia prompts, expand the alias dictionary, or tweak the rarity tiers?

1. **Fork** the repository.
2. **Create a branch**: `git checkout -b feature/new-topic`
3. **Commit** your changes: `git commit -m "Add new topic prompts"`
4. **Push** to the branch: `git push origin feature/new-topic`
5. Open a **Pull Request**.

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

Built by **[suprita-sahu](https://github.com/suprita-sahu)** with `O(log n)` effort.

</div>
