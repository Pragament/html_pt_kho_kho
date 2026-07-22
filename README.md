# 🏃 Kho‑Kho Match Scorekeeper

A lightweight, client‑side web application for scoring Kho‑Kho matches in real time. It provides a quick‑entry interface for tagging defenders and awarding bonus points, automatic local storage, and one‑click export of match results.

---

## ✨ Features

- **Quick scoring** – one‑tap buttons for **Tag** (defender out) and **Bonus** (extra point).
- **Live scoreboard** – shows points, defenders out, and current chasing/defending status for both teams.
- **Automatic innings management** – when all defenders are out, the innings ends and roles swap automatically. Manual “End Innings” button also available.
- **Two‑innings match** – each team gets one chasing innings; the match ends after both innings are complete.
- **Defender tracking** – individual defender status (out/active) displayed for the defending team.
- **Match setup** – configure team names, toss winner, chase/defend decision, and number of defenders per innings.
- **Persistent storage** – all data is automatically saved to `localStorage`; you can close the browser and resume later.
- **Export results** – download a plain‑text scorecard summary as a `.txt` file.
- **Interactive tour** – floating “?” button launches an intro.js walkthrough explaining the interface.

- **Responsive** – works on desktop, tablet, and mobile devices.
- **No server or database required** – runs entirely in the browser.

---

## 🖥️ How to Use (User Guide)

### Getting Started
1. Open the `index.html` file in any modern web browser (Chrome, Firefox, Edge, Safari).
2. The app loads with default team names (“India” and “Australia”). You can change them.
3. Choose the toss winner and what they elected to do (chase or defend).
4. Set the number of defenders per innings (default 9).
5. Click **“Start Match”** – the match begins, and the entry panel becomes active.

### Scoring Actions
- **Tag** – click to mark a defender (from the defending team) as out. This awards **1 point** to the chasing team. The app automatically finds the first not‑out defender and marks them out.
- **Bonus** – click to award an **extra 1 point** to the chasing team without a defender being out.
- **End Innings** – manually ends the current innings. Use this if you need to switch roles before all defenders are out (e.g., time constraint). After the second innings, the match is marked as completed.

### Match Flow
- The **chasing team** accumulates points by tagging defenders and earning bonuses.
- The **defending team** tries to prevent tags. When all defenders are out, the innings ends automatically.
- After the first innings, the teams swap roles for the second innings.
- At the end of the second innings, the match is completed. The team with the higher points wins.

### Managing the Match
- The scoreboard updates instantly. The chasing team is highlighted.
- Defenders are listed below the score with ✅ (active) or ❌ (out) indicators.
- A history log shows all tags, bonuses, and innings changes in chronological order.

### Resetting & Exporting
- Click **“Reset”** to clear all data and return to the setup state (confirmation required).
- Click **“Export”** to download a `khokho_scorecard_YYYY‑MM‑DD.txt` file containing a complete summary of the match.

> 💡 **Tip:** All data is automatically saved to your browser’s local storage – you can refresh the page or close the browser and your match will be restored.

---

## 📦 Installation & Setup

This is a single‑page application with no dependencies. To run it:

1. Download the `index.html` file (provided in this repository).
2. Double‑click to open it in your browser.
3. That’s it – no installation, no server, no internet required.

---

## 🛠️ Developer Guide

### Tech Stack
- **HTML5** – structure
- **CSS3** – custom styling (no frameworks)
- **Vanilla JavaScript** – all logic in a single file
- **localStorage** – persistent data storage
- **intro.js** – for the interactive tour (loaded via CDN)


### File Structure
```
index.html          # Complete application (HTML + CSS + JS)
README.md           # This file
```

### Data Model
The entire match state is stored in a JavaScript object (`match`) and serialized to `localStorage`. Below is the core structure:

```javascript
match = {
  team1: {
    name: string,
    points: number,
    outs: number,           // number of defenders out
    totalDefenders: number,
    defenders: [ { name: string, out: boolean } ]
  },
  team2: { /* same structure */ },
  chasing: 'team1' | 'team2',
  defending: 'team1' | 'team2',
  status: 'setup' | 'ongoing' | 'completed',
  inning: 1 | 2,
  maxInnings: 2,
  defenderCount: number,
  events: [ { type, team, defender, inning, points, outs } ],
  toss: { winner: 'team1' | 'team2', choice: 'chase' | 'defend' }
}
```

### Key Functions
| Function | Description |
|----------|-------------|
| `startMatch()` | Initialises the match based on setup inputs. |
| `recordTag()` | Marks the next not‑out defender as out; awards 1 point to chasing team. |
| `recordBonus()` | Awards 1 bonus point to chasing team. |
| `endInnings()` | Swaps chasing/defending roles for the next innings (or ends match). |
| `renderAll()` | Updates the entire UI from the `match` object. |
| `saveState()` | Serializes `match` to `localStorage`. |
| `exportResults()` | Generates a text scorecard and triggers a download. |
| `startTour()` | Launches the intro.js walkthrough. |


### Extending the App
- **Add more innings** – increase `maxInnings` and adjust logic accordingly.
- **Implement undo** – currently a stub; you could push actions to a stack and reverse them.
- **Add timing** – integrate a clock for each innings.
- **Customise defender naming** – allow user input for individual defender names before match start.
- **Add win/loss logic** – compare points after both innings and declare a winner.

### Building / Testing
No build tools are required. Simply edit the `index.html` file and refresh the browser to test changes. For larger modifications, consider extracting CSS and JS into separate files.

---

## 🤝 Contributing
Contributions are welcome! If you find a bug or have an idea for an enhancement, please open an issue or submit a pull request.

---

## 🙌 Acknowledgments
Built with ❤️ using pure web technologies – no frameworks, no libraries, just the browser. Tour functionality powered by [intro.js](https://introjs.com/).
