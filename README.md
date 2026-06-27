# Plurality — First-Past-the-Post Election in C

**Simulate a plurality election: voters cast one vote each, and the candidate with the most votes wins.**

## What It Does

Takes candidate names as command-line arguments, collects votes from N voters, then prints the winner(s). Handles ties (multiple winners) correctly.

## Tech Stack

`C` · `cs50.h` · Struct array (name + vote count)

## The Hard Part

Printing all tied winners: after voting, find the maximum vote count, then iterate through all candidates and print every one that matches — not just the first. A single-pass max-then-scan approach handles arbitrary ties cleanly.

## How to Run

```bash
make plurality
./plurality Alice Bob Charlie
```

---
*CS50x — Week 3: Algorithms*
