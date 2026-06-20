# CodeAlpha_Hangman

## Task 1: Hangman Game
**Internship:** Python Programming — CodeAlpha

### Description
A simple text-based Hangman game built in Python. The program randomly
selects a word from a predefined list, and the player guesses it one
letter at a time. The game ends when the player either guesses the
full word correctly or makes 6 incorrect guesses.

### Features
- Random word selection from a list of 5 predefined words
- Tracks guessed letters and incorrect guess count
- Input validation (single alphabetic character, no repeated guesses)
- Win/lose conditions with clear console feedback
- Option to play again after each round

### Key Concepts Used
`random`, `while` loop, `if-else`, strings, lists

### How to Run
```bash
python3 hangman.py
```

### Example
```
Word: _ _ _ _ _ _
Incorrect guesses: 0/6
Guess a letter: p
Good guess! 'p' is in the word.
```

---
Submitted as part of the CodeAlpha Python Programming Internship.
