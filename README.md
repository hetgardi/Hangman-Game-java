# Java Hangman Game

A simple and fun text-based Hangman game you can play in your terminal, written in Java.

## How to Play

- The game randomly picks a secret word.
- The word is shown as underscores (e.g., `_ _ _ _ _`).
- Guess one letter at a time, or try to guess the whole word.
- Correct guesses reveal the letter(s) in the word.
- Wrong guesses draw a part of the hangman and are shown in the "Misses" list.
- You have 6 wrong guesses before the game ends.
- After each game, you can choose to play again.

## Features

- Shows a hint: the word length and first letter.
- Displays the number of attempts left.
- Lets you guess the whole word at once.
- Shows all your missed guesses.
- Option to play again after each round.

## Getting Started

1. **Clone this repository:**
   ```bash
   git clone https://github.com/hetgardi/Hangman-Game-java.git
   cd Java-Hangman-Game
   ```

2. **Compile the Java code:**
   ```bash
   javac Hangman.java
   ```

3. **Run the game:**
   ```bash
   java Hangman
   ```

4. **Follow the instructions in your terminal to play!**

## Customization

- To add or change words, edit the `words` array in `Hangman.java`.

## Contributing

Pull requests and suggestions are welcome!

---

Enjoy playing Hangman!