# Cloverwick — Your Rule, Their Town

A playful browser-only town simulation game where you pass, pause, and repeal rules for a tiny fictional town — and watch its 5 AI residents react with moods, quotes, shifting metrics, and unexpected side effects.

Built for Pollinations Quest [#24033](https://github.com/pollinations/pollinations/issues/24033).

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## Live Demo
https://robloxscripter23.github.io/your-rule-their-town/

## Features
- **Interactive Law Book**: Enact, pause/resume, or repeal multiple rules simultaneously.
- **Town Map & Live Pulse**: SVG town map plus live `Order`, `Happiness`, `Chaos`, and `Trust` meters.
- **5 AI Residents**: Mayor Moss, Bram (baker), Iris (tinkerer), Old Pip (ferryman), and Tessa (teen) — each reacts with a mood and quote every day.
- **Persistent state (`localStorage`)**: Your town chronicle survives reloads.
- **Pollinations Pay (`<polli-connect>`)**: Runs completely in the browser on quest credit (`openai/gpt-5.4-nano` default).
- **XSS-safe**: Structured JSON rendered exclusively via `textContent`.
