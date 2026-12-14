# WordDecoder

An Android solver for **Code Cracker** puzzles: crossword-style grids where every letter is replaced by a number from 1 to 26, and you have to work out which number is which letter.

Written by hand in Java in 2019, before AI coding tools. It's part of a pair with [GridGrabber](https://github.com/maxinpar/GridGrabber), which was meant to read the puzzle grid from a photo.

## How it works

- **Model.** The puzzle is a `WordGrid` of numbered squares and a 26-entry `LetterGrid` of known and unknown letters. `Word` objects are the runs of squares across and down.
- **Dictionary.** Candidate words live in a local SQLite database, one table per word length (3 to 11+ letters), so lookups only scan words of the right size.
- **Solver.** A backtracking search:
  1. Pick the first unsolved word.
  2. Find dictionary words that fit its pattern, including repeated numbers (a word coded `4-7-7-2` must have a double letter in the middle).
  3. Reject matches that would give a letter to two different numbers.
  4. Apply the new letters across the whole grid and recurse; undo and try the next match on a dead end.

## Project layout

```
MainActivity.java      demo: loads a sample 13×13 grid, seeds three letters and solves it
Models/                WordGrid, LetterGrid, Word, CodeCrackerGame
utils/Solver.java      the backtracking solver
DBUtils/               SQLite dictionary helper and schema
```

## Status

A working prototype: the solver runs against a hard-coded sample puzzle and logs the result. The source files are the core of an Android Studio project rather than the full project.
