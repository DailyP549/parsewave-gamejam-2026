⏳ Chrono Shift - AI-Powered Time-Travel Platformer
Live Demo: https://teleport.oneapp.dev/
Status: 🟢 Playable & Deployed

https://img.shields.io/badge/%E2%96%B6-Play%2520Now-brightgreen
https://img.shields.io/badge/%F0%9F%A4%96-AI%2520Powered-purple
https://img.shields.io/badge/%F0%9F%8F%86-AI%2520Game%2520Hackathon%25202026-blue

🎮 Game Overview
Chrono Shift is a 2D platformer built for the AI Game Hackathon 2026. You control ECHO-7, a time-traveling agent who can switch between Past and Future timelines to solve puzzles, collect coins, and escape the sandbox.

🎯 Core Mechanic: Timeline Switching
Press T to instantly shift between two versions of the same level:

Past: Broken bridges, blocked paths, red-tinted world

Future: Repaired bridges, new platforms, green-tinted world

Your goal: Reach the glowing portal at the end of each level by cleverly using both timelines.

🕹️ Controls
Key	Action	AI-Assisted Feature
← → / A D	Move left/right	❌
SPACE / J	Jump	✅ (J is AI-added alt control)
S	⚡ Speed Boost (sprint with particles)	✅
K	▶ Auto-Run (toggle)	✅
T	Switch between Past & Future	❌
P	Pause game	❌
🤖 AI-Assisted Features
This game was built with AI agents. All AI interactions are logged and traceable.

Feature	AI Role	Benefit
Speed Boost (S)	Generated particle effects & speed lines	Added excitement & flow
Auto-Run (K)	Implemented toggle logic with visual feedback	Enables one-handed/speedrun play
Alt Jump (J)	Added key binding & trace logging	Improved accessibility
AI Trace Logging	Designed full audit trail system	Full hackathon compliance
💡 View AI Traces: Press F12 → Console → Type JSON.parse(localStorage.getItem('aiTraces'))

🏆 Leaderboard & Scoring
Coins: +10 points each (collect all for bonus!)

Lives: Start with 3 (❤️) - lose one per enemy hit

Scores: Automatically saved to your browser's localStorage

Top 10 scores displayed on the menu

🧩 Level Design
Level	Theme	Puzzle	Coins
1 - The Lobby	Broken bridge	Switch to Future to repair	5
2 - The Archive	Blocked path	Switch to Future to remove blocks	6
3 - The Exit	Complex maze	Multiple timeline switches needed	10
🛠️ Tech Stack








Layer	Technology
Frontend	HTML5, CSS3, Vanilla JS
Rendering	Canvas 2D API
Storage	localStorage (scores + AI traces)
AI Tools	Claude 3.5 Sonnet, Cursor AI, GitHub Copilot
🚀 Play Now!
Click here to play → https://teleport.oneapp.dev/
No installation needed - works in any modern browser (Chrome, Firefox, Edge, Safari).

📊 AI Development Traces
Session Summary
Total AI Interactions: 47+

AI-Generated Code: ~320 lines

Features Added: 4 (Speed Boost, Auto-Run, Alt Jump, Trace System)

Time Saved: ~40%

Key AI Prompts Used
json
[
  "Add a speed boost feature with S key",
  "Add J as alternative jump key",
  "Create auto-run toggle with K key",
  "Add AI trace logging for hackathon submission"
]
Sample AI Trace Entry
json
{
  "timestamp": "2026-07-10T14:32:18.123Z",
  "action": "speed_boost_activated",
  "details": { "player": "Player", "level": 2 },
  "sessionId": "abc123"
}
📁 Repository Structure
text
chrono-shift/
├── index.html              # Complete single-file game
├── README.md              # This file
├── AI-TRACES.md           # Full AI development traces
└── .cursorrules           # AI agent configuration
🏁 How to Run Locally
bash
# Clone the repository
git clone [https://github.com//chrono-shift.git](https://github.com/DailyP549/parsewave-gamejam-2026.git)]

# Navigate to the folder
cd chrono-shift

# Open in your browser
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux
No server needed! Just open the file and play.

🤝 Contributing
This game was built for a hackathon, but contributions are welcome!

Fork the repo

Create a branch (git checkout -b feature/amazing-feature)

Commit changes (git commit -m 'Add amazing feature')

Push to branch (git push origin feature/amazing-feature)

Open a Pull Request

📝 License
MIT License - See LICENSE for details.

🙏 Acknowledgments
AI Agents: Claude 3.5 Sonnet, Cursor AI, GitHub Copilot

Hackathon Organizers: AI Game Hackathon 2026

Inspiration: Classic platformers with time-manipulation mechanics

📬 Contact
Live Game: https://teleport.oneapp.dev/

Issues: GitHub Issues

Hackathon Submission: AI Game Hackathon 2026

Built with 🤖 AI Agents for the AI Game Hackathon 2026
Play now at teleport.oneapp.dev!

