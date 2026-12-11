# HUOKAINGTHARA CASINO 2 (`huokaingthara_casino2`)

A multi-game neon/cyber casino web application built with HTML, CSS, and JavaScript, featuring responsive layouts for Android/mobile devices, tablets, and desktop screens, plus dynamic full-width expansion on click.

## Included Games & Modules

- **Slots & Slot Controls** — Reel stage, spin triggers, and bet controls.
- **Coin Flip** — Quick outcome toggles and arena display.
- **Crash** — Multiplier progression viewport and bet controls.
- **Roulette** — Spinning wheel disc, top pointer marker, and outside betting tiles (`Red`, `Black`, `Green`, `Even`, `Odd`).
- **Rock Paper Scissors (RPS)** — Player vs. opponent arena, avatars, and `Rock` / `Paper` / `Scissors` selection cards.
- **Mines** — `5x5` grid board with revealed gem, mine, and dimmed states.
- **Blackjack** — Felt gaming table, overlapping card stack, score badges, and `Hit`, `Stand`, `Double`, and `Split` actions.
- **Baccarat** — Player vs. Banker hands, card slots, payout indicators, and `Player`, `Banker`, and `Tie` betting zones.
- **Dice** — Central rolled number readout, interactive win-range slider, and multiplier/win-chance stat cards.
- **Wheel** — Conic-gradient spinning disc, outer ring, center hub, and risk level selectors.
- **Plinko** — Peg pyramid board, bouncing ball, pin/risk selectors, and bottom multiplier buckets.
- **Football Sim** — Virtual pitch viewport, live scoreboard, match clock, event ticker, and match betting markets.
- **Cyber Keno** — `10`-column number board with selected, drawn, and match-hit states, plus auto-pick and clear actions.
- **Fishing** — Underwater stage, crosshair marker, fish targets, turret cannon, and cannon multiplier controls.

## Responsive & Click-to-Full-Width Behavior

- **Multi-Breakpoint Layout:** Adapts across compact Android phones (`<= 380px` and `<= 480px`), phablets/tablets (`481px–1024px`), and desktop/widescreen displays (`1025px+`).
- **Click-to-Full-Width (`.is-full-active`):** Clicking a game trigger, card, or control in `script.js` toggles `.is-full-active` on the active container, window, card, arena, and controls so the active view expands cleanly to `100%` width on both mobile and desktop.

## Project Structure

huokaingthara_casino2/
├── index.html      # Main casino layout, HUD, and game containers
├── style.css       # Neon/cyber theme, game styles, and responsive overrides
├── script.js       # Game logic, UI state updates, and click-to-full-width handler
└── README.md       # Project documentation
Getting Started
Clone or download the repository:

Bash
git clone [https://github.com/tharahuokaing/huokaingthara_casino2.git](https://github.com/tharahuokaing/huokaingthara_casino2.git)
Open index.html directly in your browser or serve the folder with any local static server (such as VS Code Live Server or npx serve).

Contact & Links
Email: tharahuokaing@gmail.com

Telegram: https://t.me/huokaingthara

GitHub: https://github.com/tharahuokaing
