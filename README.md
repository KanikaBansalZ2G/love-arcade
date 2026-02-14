# 👾 Love Arcade

> *A gamified Valentine's Week adventure where love meets pixels*

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://[username].github.io/love-arcade)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Made with Love](https://img.shields.io/badge/made%20with-%E2%9D%A4-red)](https://github.com/[username]/love-arcade)

---

## 🎮 What is Love Arcade?

Love Arcade transforms Valentine's Week into an **interactive story mode adventure**. Instead of sending a generic e-card, challenge your partner to unlock romantic messages by beating retro arcade games—one for each day of Valentine's Week.

No backends. No databases. No frameworks. Just **pure vanilla JavaScript, pixel art, and nostalgia**.

---

## ✨ Features

- 🕹️ **7 Retro Mini-Games** - Snake, Space Invaders, Pac-Man, Donkey Kong, Simon Says, Flappy Bird, Frogger
- 💌 **Personalized Rewards** - Each completed level unlocks a unique romantic message
- 📱 **Mobile-First Design** - Touch controls with on-screen D-Pad
- 🎨 **Cyberpunk Aesthetic** - Neon blue/red palette with authentic pixel art
- 💾 **Progress Saves Automatically** - Pick up where you left off
- 🚫 **Zero Dependencies** - No React, no Vue, no build tools—just open and play

---

## 🎯 The Challenge

```
┌─────────────────────────────────────────┐
│  Feb 7  → 🌹 Rose Day    → Snake        │
│  Feb 8  → 💍 Propose Day → Space Invaders│
│  Feb 9  → 🍫 Chocolate   → Pac-Man      │
│  Feb 10 → 🧸 Teddy Day   → Donkey Kong  │
│  Feb 11 → 🤝 Promise Day → Simon Says   │
│  Feb 12 → 🤗 Hug Day     → Flappy Bird  │
│  Feb 13 → 💋 Kiss Day    → Frogger      │
└─────────────────────────────────────────┘
```

Beat the games. Unlock the love.

---

## 🚀 Quick Start

### Play Online
Visit **[username].github.io/love-arcade** (Deploy link coming soon!)

### Run Locally
```bash
# Clone the repo
git clone https://github.com/[username]/love-arcade.git

# Open in browser
cd love-arcade
open index.html
```

That's it. No `npm install`. No build step.

---

## 🕹️ How to Play

1. **Enter your player name** (or use the default "Player 2")
2. **Accept the "terms"** (with a playful twist 😉)
3. **Complete Level 1** to unlock Level 2, and so on
4. **Enjoy your rewards** - personalized messages and pixel art

### Controls

**Desktop:**
- Arrow Keys: Movement
- Spacebar: Action (shoot, jump, etc.)

**Mobile:**
- On-screen D-Pad for movement
- Red action button for special moves

---

## 📸 Screenshots

> *Screenshots coming soon after initial deployment*

---

## 🛠️ Technical Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Vanilla JavaScript (ES6+) |
| **Rendering** | HTML5 Canvas API |
| **Styling** | Pure CSS3 (No frameworks) |
| **Storage** | Browser localStorage |
| **Hosting** | GitHub Pages |
| **Dependencies** | None (Intentionally zero) |

### Why No Frameworks?

This project is a **technical exercise** in building a complete game engine from scratch. It demonstrates:
- Deep understanding of the DOM and Canvas APIs
- Game loop architecture and state management
- Collision detection algorithms (AABB, grid-based)
- Responsive design without Bootstrap
- Progressive Web App principles

Plus, it loads instantly. No 200KB React bundle. Just pixels and love.

---

## 📁 Project Structure

```
love-arcade/
├── index.html          # Single-file application (HTML + CSS + JS)
├── assets/
│   └── favicon.svg     # Pixel heart icon
├── docs/
│   ├── DESIGN.md       # Comprehensive technical documentation
│   └── screenshots/    # UI demos
├── README.md           # You are here
└── LICENSE             # MIT License
```

---

## 🎨 Design Philosophy

### Visual Identity
- **Color Palette**: Neon Blue (#3b82f6), Neon Red (#ef4444), Dark Mode (#0a0a0a)
- **Typography**: 'Press Start 2P' (Google Fonts)
- **Aesthetic**: Cyberpunk meets 1980s arcade cabinets

### Code Philosophy
- **Vanilla JS Only**: No libraries, no abstractions you don't control
- **Single-File Approach**: Entire app in one HTML file for maximum portability
- **Mobile-First**: Touch-optimized before keyboard
- **Progressive Enhancement**: Works offline after first load

---

## 🎮 Game Details

### Level 1: Snake (Rose Day 🌹)
Collect 10 roses without hitting walls or yourself. Classic Snake mechanics with romantic rewards.

### Level 2: Space Invaders (Propose Day 💍)
Clear waves of enemies and catch the falling heart. Shoot first, ask questions later.

### Level 3: Pac-Man (Chocolate Day 🍫)
Navigate a maze, collect chocolates, avoid ghosts. Sweet victory awaits.

### Level 4: Donkey Kong (Teddy Day 🧸)
Platforming challenge—rescue the teddy from obstacles.

### Level 5: Simon Says (Promise Day 🤝)
Memory game—repeat the sequence to prove your commitment.

### Level 6: Flappy Bird (Hug Day 🤗)
Timing-based runner—navigate through obstacles.

### Level 7: Frogger (Kiss Day 💋)
Cross the road safely to reach the final reward.

---

## 📚 Documentation

For developers and curious minds:

- **[DESIGN.md](docs/DESIGN.md)** - Full technical specification
  - System architecture
  - Module design
  - Algorithm explanations
  - Testing strategy
  - Deployment guide

---

## 🤝 Contributing

This is a **personal project** built as a Valentine's gift, but you're welcome to:

1. **Fork it** and customize for your own partner
2. **Submit issues** if you find bugs
3. **Share your version** - I'd love to see creative adaptations!

### Customization Guide

To personalize for your relationship:

1. Update romantic messages in the reward screens (search for `// REWARD TEXT`)
2. Change player name defaults
3. Adjust difficulty (game speed, enemy count)
4. Swap color palette (change CSS variables at top of `<style>`)

---

## 📝 License

MIT License - See [LICENSE](LICENSE) for details.

**TL;DR:** You can use this code for anything, including commercial projects. Just don't sue me if your partner doesn't like retro games. 😄

---

## 💡 Inspiration

This project was inspired by:
- **Classic Arcade Games**: Snake, Pac-Man, Space Invaders, Donkey Kong
- **Valentine's Week Tradition**: 7 days, 7 themes, 7 challenges
- **Cyberpunk Aesthetics**: Neon lights, pixel art, dark mode
- **The Desire to Build Something Unique**: Because love deserves more effort than a store-bought card

---

## 🎯 Roadmap

- [x] Core game engine
- [x] Level 1: Snake
- [x] Level 2: Space Invaders
- [ ] Level 3: Pac-Man
- [ ] Level 4: Donkey Kong
- [ ] Level 5: Simon Says
- [ ] Level 6: Flappy Bird
- [ ] Level 7: Frogger
- [ ] Sound effects (optional)
- [ ] PWA manifest for "Add to Home Screen"
- [ ] Difficulty selector

---

## ❤️ Special Thanks

To **Player 2**, who inspired this entire project.

And to you, dear reader, for checking this out. May your code be bug-free and your relationships be merge-conflict-free. 🚀

---

## 📞 Contact

**Developer**: [Your Name]  
**GitHub**: [@username](https://github.com/username)  
**Email**: your.email@example.com (optional)

---

<div align="center">

**Made with ❤️ and JavaScript**

*"Love is temporary, but git commits are forever"* 💾

[⬆ Back to Top](#-love-arcade)

</div>