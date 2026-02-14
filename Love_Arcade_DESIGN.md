# 👾 Project Design Document: Love Arcade

## Metadata

  Field          Details
  -------------- --------------------
  Project Name   Love Arcade
  Version        2.0 (Master Plan)
  Status         In Development
  Developer      Player 1
  Target User    Player 2 (Partner)

------------------------------------------------------------------------

# 1. Introduction / Description

## 1.1 Problem Statement

Traditional digital greetings are static, predictable, and lack
experiential engagement. They do not create effort-based interaction or
a sense of achievement.

## 1.2 Objective

To develop Love Arcade, a gamified Progressive Web Application (PWA)
that transforms Valentine's Week into an interactive story-driven arcade
experience. Romantic messages are unlocked only after completing
retro-style mini-games.

## 1.3 Target Users

-   Primary: Player 2 (Partner)
-   Secondary: Developers exploring gamified romantic experiences

## 1.4 Scope

-   Registration and onboarding
-   Playful prank interaction
-   7 sequentially unlocked arcade mini-games
-   Digital reward screens after each completion
-   Local progress persistence

## 1.5 Assumptions & Constraints

### Architecture Constraint

Client-side only. No backend services.

### Visual Constraint

Strict palette: - Neon Blue (#3b82f6) - Neon Red (#ef4444) - White
(#ffffff) - Background Black (#050505)

No additional colors allowed.

### Asset Constraint

No emojis. All graphics rendered using CSS or Canvas pixel art.

### Device Constraint

Mobile-first design with touch controls.

------------------------------------------------------------------------

# 2. System Architecture

## 2.1 Architecture Type

Client-Side Monolithic Single Page Application (SPA).

### Frontend

-   HTML5
-   CSS3
-   JavaScript (ES6)
-   HTML5 Canvas

### Data Layer

-   localStorage

## 2.2 Data Flow

User Input → Input Handler → Game Engine → Renderer → State Manager →
localStorage → UI Transition

------------------------------------------------------------------------

# 3. Functional Requirements

## 3.1 Onboarding

-   User enters name
-   Accepts contract checkbox
-   Prank interaction screen
-   Redirect to Level 1

## 3.2 Level Progression

Levels unlock sequentially.

  Level   Day         Game       Win Condition
  ------- ----------- ---------- -----------------------------
  1       Rose        Snake      Collect 10 roses
  2       Propose     Shooter    Clear enemies & catch heart
  3       Chocolate   Maze       Eat all dots
  4       Teddy       Platform   Reach top
  5       Promise     Memory     Repeat sequence
  6       Hug         Runner     Pass obstacles
  7       Kiss        Crossing   Reach destination

## 3.3 Dashboard

-   Display Level X of 7
-   Locked levels visually disabled

------------------------------------------------------------------------

# 4. Non-Functional Requirements

## Performance

-   60 FPS using requestAnimationFrame
-   Load time \< 1 second

## Usability

-   Mobile responsive (max-width 450px)
-   On-screen controls
-   Clear visual feedback

## Reliability

-   Automatic save
-   Refresh-safe progress restoration

------------------------------------------------------------------------

# 5. Module Design

## NavigationManager

Handles screen transitions.

## GameEngine

Controls game loop and win/loss state.

## AssetGenerator

Draws pixel art elements.

## StorageManager

Handles localStorage persistence.

------------------------------------------------------------------------

# 6. Data Design

## Storage Key

love_arcade_save_v1

## JSON Schema

{ "playerName": "String", "currentLevel": 1, "completedLevels": \[true,
false, false, false, false, false, false\], "unlockedCodes": { "lvl2":
"DEBUG_MY_LIFE" }, "timestamp": "Date String" }

------------------------------------------------------------------------

# 7. Algorithm Design

## Game Loop

function gameLoop() { if (isRunning) { updatePhysics();
checkCollisions(); drawFrame(); requestAnimationFrame(gameLoop); } }

## AABB Collision

if (rect1.x \< rect2.x + rect2.w && rect1.x + rect1.w \> rect2.x &&
rect1.y \< rect2.y + rect2.h && rect1.y + rect1.h \> rect2.y) { return
true; }

------------------------------------------------------------------------

# 8. Interface Design

## Visual Hierarchy

-   Header: LOVE ARCADE
-   Sub-header: Level Title
-   Canvas Viewport
-   On-screen Controls

## Navigation Flow

Splash → Register → Home → Prank → Level 1 → Reward → Level 2 → ...

------------------------------------------------------------------------

# 9. Testing Strategy

-   Refresh persistence test
-   Mobile responsiveness test
-   Edge case input validation

------------------------------------------------------------------------

# 10. Deployment Plan

## Hosting

GitHub Pages

## Repository Structure

love-arcade/ │ ├── index.html ├── DESIGN.md ├── favicon.svg └──
README.md

## Version Plan

-   Commit 1: Core UI
-   Commit 2: Level 1
-   Commit 3: Level 2
-   Commit 4: Level 3
-   Commit 5: Final polish

------------------------------------------------------------------------

End of Document
