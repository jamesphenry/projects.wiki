# Game Design Document: GuessTheNumber

1. OverviewGuess the Number is a classic introductory computer game. The core concept involves the computer selecting a secret random number within a predefined range (e.g., 1 to 100). The player then attempts to guess this number. After each guess, the computer provides feedback, indicating whether the guess was too high or too low compared to the secret number. The objective is to guess the number correctly, often within a limited number of attempts. It serves as a fundamental exercise in handling user input, implementing conditional logic, and basic game loop structure within a console environment.

## 2. Core Gameplay
*(Describe the main loop, player actions, rules, and objectives.)*
- Goal: Guess the secret number.
- Input: Player enters a number.
- Feedback: "Too high", "Too low", "Correct!".
- Win Condition: Guessing the correct number.
- Lose Condition: (Optional: e.g., running out of attempts).

3. Features(List the key features.)Random number generation within a configurable range (e.g., 1-100).User input handling for guesses.Feedback mechanism based on guess comparison ("Too high", "Too low", "Correct!").Tracking number of attempts.(Future) Difficulty levels (adjust range/attempts).(Future) Play again option.

## 4. Console UI (gui.cs)
*(Brief description of the intended console interface.)*
- Display prompts for input.
- Show feedback messages.
- Display number of attempts remaining/used.
- Clear win/lose message.

## 5. Technical Design
**(Brief notes on implementation.)**
- Core logic in `GuessTheNumber.Core`
- Console interface in `GuessTheNumber.ConsoleGui` 
- using gui.cs.Unit tests in `GuessTheNumber.Core.Tests` for core logic.
- Secret number generation using `System.Random`.
 
## 6. Mil   estones
*(Optional: Break down development.)*
- M1: Core logic (number generation, guess checking, attempt tracking) + TDD tests.
- M2: Basic Console UI (input/output).
- M3: Integrate gui.cs for improved interface.
- M4: Add 'Play Again' functionality.
