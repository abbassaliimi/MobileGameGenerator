
# EDITS FOR EDUGAME

## 📋 Section 1: Game Concept & Overview
* **Game Title:** Neon Algebra Dodge
* **Genre:** Arcade Dodge / Educational Puzzle
* **Target Orientation:** Portrait (Vertical)
* **One-Sentence Pitch:** A fast-paced arcade game where an algebra equation is displayed on screen, and you must control a glowing neon orb to dodge wrong numbers and collect the correct answer.

### 🔄 Core Game Loop
* **Start:** Tap anywhere on the title screen to launch. A simple algebra equation appears in the center of the screen (e.g., "2x = 8" or "x + 5 = 12").
* **Action:** Floating neon stars spawn containing different numbers. Tap anywhere to change your orbit direction to catch the star with the correct answer for 'x', while dodging the stars with incorrect answers.
* **Progression:** The math equations get slightly harder over time (introducing subtraction or higher numbers), and the speed of the floating numbers increases.

### 🌈 Color Palette & Vibe
* **Theme / Vibe:** Cyberpunk Neon (Dark blue space, glowing cyan & magenta lasers).
* **Clarity:** Ensure high contrast between the background, the player, obstacles, and collectibles so gameplay is readable on small mobile screens.
* **Educational Rendering:** Ensure that the text for the numbers inside the collectible stars and the main equation are rendered clearly using ctx.fillText with a highly legible font and crisp white color so they are easily readable on a moving mobile screen.

## 🖥️ Section 5: User Interface (UI) & Game States
1. **Main Menu / Title Screen:** Display bold game title, high score, and a clear "Tap Anywhere to Start" call to action. Include a 1-line simple instruction.
2. **In-Game HUD:** Render the current score at the top right. Render the Target Math Equation prominently at the center in a large, bold font so the player always knows what they are trying to solve. Include the mute toggle button.
3. **Game Over Screen:** Translucently overlay the canvas. Display Final Score and High Score (with "NEW HIGH SCORE!" banner if beaten). Provide a large, easy-to-tap "Play Again" button.
*Note: Implement menu UI overlay elements using clean HTML/CSS over the canvas where appropriate for crisp mobile rendering.*

