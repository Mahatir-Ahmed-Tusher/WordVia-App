# WordVia 🧩

WordVia is a production-ready WebView-based Android application that brings a cherished childhood word game into the digital age. Originally played with pen and paper, WordVia is now a cross-platform experience featuring sophisticated AI, multiple game modes, and a "Challenge Mode" for competitive play.

---

## 📖 The Story of WordVia
WordVia began as a cherished childhood pastime, played with nothing but pen and paper in notebooks. The game was introduced to me by my cousin, **Limon Ahmed**, during my early years learning English as a second language. Though the game never had an official name back then, it fundamentally shaped my lexical resources and turned learning into an engaging challenge.

During the COVID-19 lockdown, I reintroduced the game to my younger siblings, **Punno and Nourin**, using the same old-fashioned notebooks. Since then, WordVia has become the highlight of every family gathering. Six years have passed, and frankly, the students have surpassed the teacher—they beat me in almost every match!

Inspired by these memories, I decided to evolve the game from the pages of a notebook into a modern application. I named it **"WordVia"** as a tribute to those childhood afternoons with Limon Bhaia and as a dedication to Punno and Nourin, the two people who loved this game as much as I did.

---

## 🎮 Game Modes

### Human vs Human (PvP)
*   **Players:** 2-4 human players.
*   **Gameplay:** Take turns placing letters on a shared grid.
*   **Challenge Mode:** Optional mode where players can challenge each other's words.

### Human vs Bot (PvB)
*   **Players:** 1-3 human players + 1 AI bot.
*   **Bot Difficulty Levels:**
    *   **Easy:** Random valid moves.
    *   **Medium:** Prioritizes longer words.
    *   **Hard:** Balances word length and board position.
    *   **Expert:** Maximum optimization for both length and control.
*   **Challenge Mode:** Available - The Bot automatically provides word meanings when challenged.

---

## 📋 Official Game Rules

1.  **Players:** 2 to 4 players. Currently, all players play on the same device.
2.  **Game Board:** A square grid (minimum 5x5, up to 10x10). Each cell holds one letter.
3.  **Turns:** On each turn, a player may place **exactly one letter** in any empty cell or pass.
4.  **Word Formation Rules:**
    *   **Direction:** Words must read Left → Right (horizontal) or Top → Bottom (vertical).
    *   **Length:** Minimum 2 letters.
    *   **Dictionary:** Must be valid base-form English words. No proper nouns, plurals ending in "s", verb tenses (ED, ING), or slang.
    *   **Uniqueness:** Once a word is scored, it cannot be scored again by any player.
5.  **Scoring:** Points equal the number of letters in the valid word. Multiple words formed in one turn are added together.
6.  **Disambiguation:** If the last placed letter creates multiple possible valid words, the player must confirm which word they intended.
7.  **End Game:** The game ends when a player presses "End Game." The player with the highest total score wins.

---

## 🎯 Challenge Mode
Challenge Mode adds an extra layer of strategy and verification:
*   **Word Meanings:** Hidden during gameplay.
*   **Challenges:** Players can challenge words created by opponents.
*   **Verification:** The defender must provide the word's meaning. Verification is handled via the **Groq API**.
*   **Bot Handling:** When challenged, the bot automatically fetches definitions from local resources or the Dictionary API and submits them for verification.

---

## 🤖 WordVia Bot AI Architecture
The bot uses a rule-based heuristics system designed for fast responses (<5 seconds) without external AI/ML dependencies.

### Move Generation Pipeline
1.  **Strategic Cell Identification:** Scans empty cells, prioritizing those adjacent to existing letters (center cell if empty).
2.  **Letter Selection:** Tests letters based on frequency (E, A, R, I, O, T, N, S, L, C, D, G).
3.  **Word Extraction:** Extracts complete horizontal/vertical words and filters out used ones.
4.  **Dictionary Validation:** A three-tier system:
    *   Local 2-letter set (instant).
    *   Common words set (3000+ words, instant).
    *   Dictionary API (fallback).
5.  **Score & Select:** Move score = `immediateScore (length)` + `boardControlScore (proximity to center)`.

---

## 📱 Android Application (WordVia Wrapper)
The Android app is built as a high-performance native wrapper for the [WordVia Web App](https://wordvia.vercel.app/).

### Features:
*   **Java-Based:** Built using pure Java for maximum compatibility.
*   **Edge-to-Edge:** Properly handles system window insets (status bar, navigation bar, and notches).
*   **WebView Optimization:** 
    *   Enabled JavaScript and DOM storage.
    *   Responsive scaling and viewport support.
    *   In-app navigation handling (links stay inside the app).
*   **Back Button Support:** Integrated with `OnBackPressedDispatcher` for native history navigation.
*   **Lifecycle Management:** Handles orientation changes without reloading the web content.

### System Requirements:
*   **Min SDK:** 28 (Android 9.0 Pie)
*   **Target SDK:** 36 (Android 15 Preview / Future-ready)

---

## 🛠️ Development & Build
1.  Open the project in **Android Studio**.
2.  Ensure you have the latest **Android SDK** installed.
3.  Sync Gradle dependencies.
4.  Run the `:app` module on an emulator or physical device.

---

*WordVia — Dedicated to Punno and Nourin.*
