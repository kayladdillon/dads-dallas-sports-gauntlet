# Dad's Dallas Sports Gauntlet — CueYou Father's Day Edition

Interactive, host-driven trivia game for Tyler. CueYou midnight game-show design with Dallas sports-broadcast accents. **Everything is in one self-contained `index.html`** — the two posters are embedded directly in the file, so it works anywhere with no extra files.

## Play it

Double-click `index.html`, or serve the folder:

```
python3 -m http.server 8000   # then open http://localhost:8000
```

For TV: open full-screen on a laptop and cast/HDMI to the TV. The board reads from across a room.

## Host controls

- **Board is the hub.** Click a point tile → clue takeover → Reveal Answer → mark Dad correct (+pts) / missed (–pts). Used tiles dim out.
- **Bonus rounds** (Championship Clipboard, Franchise Scoreboard Kings): each team has tap-to-award buttons right on the answer screen. They lock with a ✓ so you can't double-count.
- **Final Jeopardy**: enter Dad's wager, then "Dad nailed it" / "Missed" adds or subtracts it.
- **Scoreboard** top-right tracks Dad's total. The +/– buttons re-apply the last clue value for manual corrections (Replay Review half-credit, etc.).
- **Sound** 🔊 toggle: one consistent male broadcaster calls the whole game with short, live-style reactions. Calls are **pre-recorded neural-voice clips** (in `audio/`) so they sound the same on every device — not the robotic browser voice. If a clip can't load, it falls back to the browser voice automatically. The Hall of Fame screen plays an original victory fanfare, crowd cheer, and confetti.
  - Reactions are category-specific (Cowboys = football, Stars = hockey, Rangers = baseball, Mavs = basketball) and scale with the point value: regular-season energy for 100–300, playoff energy for 400–700, legacy/banner energy for 800–1000.
  - Each category keeps its own pool and won't repeat a line until the rest have been used; never the same call twice in a row.
  - Bonus rounds have **+points** and **Missed** buttons so the right call (win, runner-up, or miss) plays for each team.
- **Back / Next** at the bottom walk the screens. Arrow keys work; **Esc** closes a clue.

> Browsers only allow audio after a click, so the first sound fires once you've pressed a button — which the flow always does.

## Deploy: GitHub first, then Vercel

**Order:** push the code to GitHub, *then* point Vercel at the repo. (Vercel imports from GitHub, so GitHub goes first.)

### 1. Push to GitHub (run in Terminal on your Mac)

```bash
cd "/Users/kayladillon/Documents/Claude/Projects/CueYou/outputs/dads-dallas-sports-gauntlet"
git init
git add index.html README.md .gitignore
git commit -m "Dad's Dallas Sports Gauntlet"
git branch -M main
git remote add origin https://github.com/kayladdillon/dads-dallas-sports-gauntlet.git
git push -u origin main
```

If it asks you to authenticate, log in with your GitHub account (or a personal access token). The `.gitignore` keeps the original poster PNGs and `.DS_Store` out of the repo — they aren't needed because the posters are embedded in `index.html`.

### 2. Deploy on Vercel

1. vercel.com → **Add New… → Project → Import** `dads-dallas-sports-gauntlet`.
2. Framework Preset: **Other**. Build Command: none. Output Directory: leave default (root).
3. **Deploy.** Vercel serves `index.html` at your project URL. Share that link to play anywhere.

Any time you change the game, `git add -A && git commit -m "update" && git push` — Vercel redeploys automatically.

## Notes

- All game content (clues, correct responses, bonus rounds, scoring, ending copy) is verbatim from the source brief and locked.
- Jeopardy-format mechanics are kept per Kayla's call: private family gift, not a published/sold CueYou product. Do **not** reuse this format styling on any public-facing CueYou surface (handoff §2.4 trademark guardrails).
- No official team logos. Team identity is carried by color accents, banners, and the embedded poster art.
- Victory music is an original generated fanfare — no copyrighted song, no licensing.
