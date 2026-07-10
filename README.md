
# EDITS FOR EDUGAME

## 📋 Section 1: Game Concept & Overview
* **Game Title:** Neon Algebra Dodge
* **Genre:** Arcade Dodge / Educational Puzzle
* **Target Orientation:** Portrait (Vertical)
* **One-Sentence Pitch:** A fast-paced arcade game where an algebra equation is displayed on screen, and you must control a glowing neon orb to dodge wrong answers and collect the correct answer.

### 🔄 Core Game Loop
* **Start:** Tap anywhere on the title screen to launch. A simple algebra equation appears in the center of the screen (e.g., "2x = 8" or "x + 5 = 12").
* **Action:** Floating neon stars spawn containing different numbers. Tap anywhere to change your orbit direction to catch the star with the correct answer for 'x', while dodging the stars with incorrect answers.
* **Progression:** The math equations get slightly harder over time (introducing subtraction or higher numbers), and the speed of the floating numbers increases.

### 🌈 Color Palette & Vibe
* **Educational Rendering:** Ensure that the text for the numbers inside the collectible stars and the main equation are rendered clearly using ctx.fillText with a highly legible font and crisp white color so they are easily readable on a moving mobile screen.

## 🖥️ Section 5: User Interface (UI) & Game States
2. **In-Game HUD:** Render the current score at the top right. Render the Target Math Equation prominently at the center in a large, bold font so the player always knows what they are trying to solve. Include the mute toggle button.

