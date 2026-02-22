# 🎯 Number Guessing Game

A simple and interactive **Number Guessing Game** built using **HTML, CSS, and JavaScript**.
The player has 10 attempts to guess a randomly generated number between **1 and 100**.

## 📌 Features

* 🎲 Random number generated between 1 and 100
* 🔢 10 attempts to guess the correct number
* 📋 Displays previous guesses
* 📉 Shows remaining attempts
* ⬆️ Indicates whether the guess is too high or too low
* 🔄 Option to restart the game after it ends
* 🎨 Clean and modern UI with gradient background

## 🛠️ Technologies Used

* **HTML5** – Structure
* **CSS3** – Styling and layout
* **JavaScript (Vanilla JS)** – Game logic and interactivity

## 🎮 How to Play

1. Enter a number between **1 and 100**.
2. Click **Submit Guess**.
3. The game will tell you:

   * If your guess is too high
   * If your guess is too low
   * If you guessed correctly
4. You have **10 attempts** to guess the correct number.
5. After the game ends, click **Start New Game** to play again.
   
## 🧠 Game Logic Overview

* A random number is generated using:

  ```javascript
  Math.random()
  ```
* User input is validated to ensure:

  * It is a number
  * It is between 1 and 100
* The game tracks:

  * Number of guesses
  * Previous guesses
  * Remaining attempts
* The game disables input when finished and provides a restart option.
