# Antastic: Idle Ant Colony 🐜

An idle / clicker web game: hatch ants, dig chambers, discover rare mutant ants, and migrate your colony for Royal Jelly — your ants keep working while you're away.

🎮 **Status:** resubmitted to CrazyGames on Nov 29, 2026 — awaiting review (Game ID 190978).

![Antastic — underground colony, berry pile, mutant ants](assets/cover-1920x1080.png)

## How to play

- Click the berry pile (or the Forage button) to gather food
- Spend food to hatch Worker, Scout and Soldier ants
- Buy upgrades and dig four underground chambers: Nursery, Food Larder, Queen's Chamber, Mutation Chamber
- Discover 8 rare mutant ants (1% chance each) — each boosts the whole colony by +20% forever
- Migrate when the nest outgrows its hill to earn Royal Jelly (+25% production per jelly) and start again stronger
- Offline earnings for up to 8 hours; progress autosaves in your browser

## Play it

Open `index.html` in any modern browser — no build step, no server, no backend. (Rewarded ads only serve on crazygames.com; elsewhere the game falls back to simulated ads.)

## Tech

- Single-file HTML5 game (vanilla JS, ~66 KB)
- CrazyGames SDK v3 (rewarded ads, gameplay lifecycle)
- localStorage autosave (15s interval + on hide/close)

## License

MIT — see [LICENSE](LICENSE).
