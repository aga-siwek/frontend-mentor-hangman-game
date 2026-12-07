# 🎮 The Hangman Game

A modern, fully responsive take on the classic word‑guessing game, built with **React 19** and **Redux Toolkit**.
Pick a category, guess letters, and reveal the hidden word before your health bar runs out.

<p align="center">
  <a href="https://frontend-mentor-hangman-game-theta.vercel.app/"><strong>▶ Play the live demo</strong></a>
</p>

<p align="center">
  <img src="docs/screenshots/desktop-menu.webp" alt="Main menu – desktop" width="800" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-2-764ABC?logo=redux&logoColor=white" alt="Redux Toolkit" />
  <img src="https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white" alt="Vite 7" />
  <img src="https://img.shields.io/badge/CSS_Modules-responsive-1572B6?logo=css&logoColor=white" alt="CSS Modules" />
  <img src="https://img.shields.io/badge/deployed_on-Vercel-000000?logo=vercel&logoColor=white" alt="Vercel" />
</p>

---

## 📋 Table of contents

- [About the project](#-about-the-project)
- [Features](#-features)
- [Tech stack](#-tech-stack)
- [Architecture](#-architecture)
- [Screenshots](#-screenshots)
- [Getting started](#-getting-started)
- [Project structure](#-project-structure)
- [What I learned](#-what-i-learned)

---

## 💡 About the project

This project is my solution to the **Hangman game challenge from [Frontend Mentor](https://www.frontendmentor.io/)**.
The goal was to turn a static Figma design into a working, polished game that looks great on every device –
from a small phone held sideways to a large desktop monitor.

The player chooses one of six categories (**Movies, TV Shows, Countries, Capital Cities, Animals, Sports**).
The game then draws a random word or phrase from that category and shows a blank tile for each letter.
Every correct guess reveals the letter; every wrong guess drains the health bar.
Guess the whole word to win – make six mistakes and you lose.

**Try it on your phone** – scan the QR code:

<img src="src/assets/hm_qr.png" alt="QR code linking to the live demo" width="140" />

---

## ✨ Features

- 🗂️ **Six word categories**, each with a large pool of words loaded from a JSON data file
- 🎲 **Random word selection** – a word already played is removed from the pool, so it doesn't repeat in the same session
- 🔤 **On‑screen keyboard** – used letters are disabled and faded out
- ❤️ **Animated health bar** – shrinks with every wrong guess (6 lives)
- 🏆 **Win / lose flow** – the word is revealed with a short highlight, then a summary modal appears
- ⏸️ **Pause menu** – continue, switch category or quit at any moment
- 📖 **"How to play" screen** explaining the rules
- 📱 **Fully responsive** – dedicated layouts for mobile, tablet and desktop, **in both portrait and landscape**
- 🖱️ **Hover and focus states** on every interactive element
- 🎨 Pixel‑perfect implementation of the Frontend Mentor design, including custom backgrounds per breakpoint

---

## 🛠️ Tech stack

| Area             | Technology                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------- |
| UI               | [React 19](https://react.dev/) (function components, hooks)                                                         |
| State management | [Redux Toolkit](https://redux-toolkit.js.org/) – `createSlice`, `configureStore`, **`createListenerMiddleware`**     |
| React ↔ Redux    | [React Redux](https://react-redux.js.org/) – `useSelector`, `useDispatch`                                           |
| Build tool       | [Vite 7](https://vite.dev/) with `@vitejs/plugin-react`                                                             |
| Optimization     | [React Compiler](https://react.dev/learn/react-compiler) (`babel-plugin-react-compiler`) – automatic memoization    |
| Styling          | **CSS Modules**, mobile‑first media queries, orientation queries (`orientation: landscape`), `normalize.css`        |
| Assets           | SVG icons and backgrounds, rendered inline with [react-svg](https://github.com/tanem/react-svg)                     |
| Code quality     | ESLint 9 (flat config, `react-hooks`, `react-refresh`) + Prettier                                                   |
| Deployment       | [Vercel](https://vercel.com/)                                                                                       |

---

## 🧠 Architecture

The whole app is driven by a **finite state machine** kept in a single Redux slice (`src/store/gameSlice.js`).
`App.jsx` simply renders the view that matches the current `gameState`:

```
WELCOME ─▶ HOW_TO_PLAY
   │
   ▼
CATEGORY ─▶ GAME ⇄ PAUSE
               │
               ▼
             FLASH (word revealed) ─▶ SUMMARY ─▶ GAME / CATEGORY / WELCOME
```

<p align="center">
  <img src="src/assets/hm_8.jpg" alt="State machine diagram" width="700" />
</p>

**Game logic lives outside of components.** Instead of putting rules inside `useEffect` hooks, the app uses
Redux Toolkit's **listener middleware** to react to actions:

1. `selectLetter` → a listener checks whether the letter is in the word. If not, it dispatches `removeLife`; if the word is complete, it dispatches `finishGame(WIN)`.
2. `removeLife` → a listener checks whether health reached `0` and dispatches `finishGame(LOSE)`.
3. `finishGame` → a listener waits 2 seconds (so the player can see the revealed word) and dispatches `showSummary`.

This keeps the React components purely presentational and makes the game flow easy to follow and extend.

---

## 📸 Screenshots

### Responsive overview – the game screen on every device

| Desktop (1440 × 900) | Tablet landscape (1024 × 768) |
| :---: | :---: |
| <img src="docs/screenshots/desktop-game.webp" alt="Game – desktop" width="480" /> | <img src="docs/screenshots/tablet-landscape-game.webp" alt="Game – tablet landscape" width="400" /> |

| Tablet portrait (768 × 1024) | Mobile portrait (375 × 812) | Mobile landscape (812 × 375) |
| :---: | :---: | :---: |
| <img src="docs/screenshots/tablet-portrait-game.webp" alt="Game – tablet portrait" width="260" /> | <img src="docs/screenshots/mobile-portrait-game.webp" alt="Game – mobile portrait" width="190" /> | <img src="docs/screenshots/mobile-landscape-game.webp" alt="Game – mobile landscape" width="300" /> |

### 🖥️ Desktop

| Main menu | How to play |
| :---: | :---: |
| <img src="docs/screenshots/desktop-menu.webp" alt="Menu – desktop" width="420" /> | <img src="docs/screenshots/desktop-how-to-play.webp" alt="How to play – desktop" width="420" /> |
| **Pick a category** | **Game in progress** |
| <img src="docs/screenshots/desktop-category.webp" alt="Category – desktop" width="420" /> | <img src="docs/screenshots/desktop-game.webp" alt="Game – desktop" width="420" /> |
| **Pause** | **You win** |
| <img src="docs/screenshots/desktop-pause.webp" alt="Pause – desktop" width="420" /> | <img src="docs/screenshots/desktop-win.webp" alt="Win – desktop" width="420" /> |
| **You lose** | |
| <img src="docs/screenshots/desktop-lose.webp" alt="Lose – desktop" width="420" /> | |

<details>
<summary><strong>📟 Tablet – landscape (1024 × 768)</strong></summary>

| Main menu | How to play | Category |
| :---: | :---: | :---: |
| <img src="docs/screenshots/tablet-landscape-menu.webp" width="280" /> | <img src="docs/screenshots/tablet-landscape-how-to-play.webp" width="280" /> | <img src="docs/screenshots/tablet-landscape-category.webp" width="280" /> |
| **Game** | **Pause** | **Win** |
| <img src="docs/screenshots/tablet-landscape-game.webp" width="280" /> | <img src="docs/screenshots/tablet-landscape-pause.webp" width="280" /> | <img src="docs/screenshots/tablet-landscape-win.webp" width="280" /> |
| **Lose** | | |
| <img src="docs/screenshots/tablet-landscape-lose.webp" width="280" /> | | |

</details>

<details>
<summary><strong>📟 Tablet – portrait (768 × 1024)</strong></summary>

| Main menu | How to play | Category | Game |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/tablet-portrait-menu.webp" width="200" /> | <img src="docs/screenshots/tablet-portrait-how-to-play.webp" width="200" /> | <img src="docs/screenshots/tablet-portrait-category.webp" width="200" /> | <img src="docs/screenshots/tablet-portrait-game.webp" width="200" /> |
| **Pause** | **Win** | **Lose** | |
| <img src="docs/screenshots/tablet-portrait-pause.webp" width="200" /> | <img src="docs/screenshots/tablet-portrait-win.webp" width="200" /> | <img src="docs/screenshots/tablet-portrait-lose.webp" width="200" /> | |

</details>

<details>
<summary><strong>📱 Mobile – portrait (375 × 812)</strong></summary>

| Main menu | How to play | Category | Game |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/mobile-portrait-menu.webp" width="180" /> | <img src="docs/screenshots/mobile-portrait-how-to-play.webp" width="180" /> | <img src="docs/screenshots/mobile-portrait-category.webp" width="180" /> | <img src="docs/screenshots/mobile-portrait-game.webp" width="180" /> |
| **Pause** | **Win** | **Lose** | |
| <img src="docs/screenshots/mobile-portrait-pause.webp" width="180" /> | <img src="docs/screenshots/mobile-portrait-win.webp" width="180" /> | <img src="docs/screenshots/mobile-portrait-lose.webp" width="180" /> | |

</details>

<details>
<summary><strong>📱 Mobile – landscape (812 × 375)</strong></summary>

| Main menu | How to play | Category |
| :---: | :---: | :---: |
| <img src="docs/screenshots/mobile-landscape-menu.webp" width="280" /> | <img src="docs/screenshots/mobile-landscape-how-to-play.webp" width="280" /> | <img src="docs/screenshots/mobile-landscape-category.webp" width="280" /> |
| **Game** | **Pause** | **Win** |
| <img src="docs/screenshots/mobile-landscape-game.webp" width="280" /> | <img src="docs/screenshots/mobile-landscape-pause.webp" width="280" /> | <img src="docs/screenshots/mobile-landscape-win.webp" width="280" /> |
| **Lose** | | |
| <img src="docs/screenshots/mobile-landscape-lose.webp" width="280" /> | | |

</details>

---

## 🚀 Getting started

**Requirements:** Node.js 20.19+ (required by Vite 7) and npm.

```bash
git clone https://github.com/aga-siwek/frontend-mentor-hangman-game.git
```

```bash
cd frontend-mentor-hangman-game
```

```bash
npm install
```

```bash
npm run dev
```

Then open the URL printed by Vite (by default `http://localhost:5173`).

### Available scripts

| Command           | Description                                 |
| ----------------- | ------------------------------------------- |
| `npm run dev`     | Start the development server with HMR       |
| `npm run build`   | Create a production build in `dist/`        |
| `npm run preview` | Serve the production build locally          |
| `npm run lint`    | Run ESLint                                  |
| `npm run format`  | Format the whole codebase with Prettier     |

---

## 📁 Project structure

```
src/
├── App.jsx                  # Renders the view for the current game state
├── main.jsx                 # Entry point – React root + Redux Provider
├── data.json                # Word lists for all six categories
├── store/
│   ├── store.js             # Store configuration + listener middleware
│   └── gameSlice.js         # Game state machine, reducers and game rules
├── components/
│   ├── welcome/             # Main menu
│   ├── how_to_play/         # Rules screen
│   ├── category/            # Category picker
│   ├── main_game/
│   │   ├── header/          # Category name, pause button, health bar
│   │   ├── password/        # Hidden word tiles
│   │   ├── letters/         # On-screen keyboard
│   │   ├── pause/           # Pause modal
│   │   └── summary/         # Win / lose modal
│   └── common/              # Reusable buttons and logo
└── assets/                  # SVG icons and responsive backgrounds
```

---

## 📚 What I learned

- **Modelling UI as a state machine** – drawing the states and transitions first made the implementation simple and predictable.
- **Redux Toolkit listener middleware** – a clean way to keep side effects and game rules out of React components.
- **Advanced responsive design** – handling not only width breakpoints but also **landscape phones**, where vertical space is very limited.
- **CSS Modules** – scoped, collision‑free styles per component.
- **React Compiler** – trying out automatic memoization in a real project.

---

## 👩‍💻 Author

GitHub: [aga-siwek](https://github.com/aga-siwek)

Challenge by [Frontend Mentor](https://www.frontendmentor.io/).
