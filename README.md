# Chess Arena

A clean, browser-based chess web application built with HTML, CSS, and vanilla JavaScript, powered by [chess.js](https://github.com/jhlywa/chess.js) for rule validation and move generation.

## Version

- **Current Release:** `v2.0.0`

## Features

- **Flexible Game Modes:** Play locally with two players on the same device or challenge the built-in bot as White or Black.
- **10:00 Turn Clocks:** Per-side countdown timers that run on the active player's turn and trigger timeout victories when time runs out.
- **Board Controls:** Flip the board manually, enable auto-flip in local 2-player mode, undo moves, toggle sound effects, and view an in-app rules guide.
- **Complete Chess Rules:** Supports legal move indicators, captures, castling, en passant, pawn promotion, check/checkmate alerts, and draw detection (stalemate, threefold repetition, insufficient material).
- **Live Match Tracking:** Real-time turn status, move counter, last move display, captured pieces tracker, and scrollable move history.
- **Legal & Policy Pages:** Includes dedicated pages for the MIT License, Privacy Policy, and Terms of Use.

## Project Structure

```text
chess-arena/
├── LICENSE             # MIT License (root-level for GitHub license detection)
├── README.md           # Project documentation
└── app/                # Web application source files
    ├── index.html      # Main start screen, board UI, side panels, and modals
    ├── style.css       # Layout, board styling, animations, and responsive design
    ├── app.js          # Game state, bot logic, turn clocks, audio, and UI rendering
    ├── license.html    # Standalone license page
    ├── privacy.html    # Standalone privacy policy page
    └── terms.html      # Standalone terms of use page
```

## Getting Started

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/alamzweb/chess-arena.git
   cd chess-arena/app
   ```
2. Open `app/index.html` in your browser, or serve the `app/` folder using a local static server (such as VS Code Live Server or `python -m http.server 8000`).

### Play Online

1. Visit [Chess Arena](https://chess-arena.wasmer.app/).
2. Play the game!!

## Time Controls

Each time control is written as **Starting Minutes + Move Increment (seconds)**:

| Preset | Starting Clock | Bonus per Move | Description |
| :--- | :--- | :--- | :--- |
| **3+0 Blitz** | 3:00 | +0 seconds | Fast-paced 3-minute game with no extra time added per move. |
| **5+0 Blitz** | 5:00 | +0 seconds | Classic 5-minute blitz game with no extra time added per move. |
| **10+0 Rapid** | 10:00 | +0 seconds | Slower 10-minute rapid game with no extra time added per move. |
| **10+5 Rapid** | 10:00 | +5 seconds | 10-minute rapid game where 5 seconds are added to your clock after each move (starting after the opening move). |

## Author

- **Saad Alam** — [Website](https://sitecroftdev.dnnengineer.com) · `contact@dnnengineer.com`

## License

This project is licensed under the **MIT License** — see the [`LICENSE`](LICENSE) file in the repository root for details.
