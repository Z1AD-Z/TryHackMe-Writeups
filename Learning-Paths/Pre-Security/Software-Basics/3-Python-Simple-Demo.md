# Python: Simple Demo

Learner notes from my TryHackMe journey building a "Guess the Number" game in Python to practice variables, conditionals, and imperative programming concepts.

---

## 1. Overview

In this room, I explored **Python**—a high-level, general-purpose programming language—by walking through a "Guess the Number" game where the program selects a secret number between `1` and `20`, prompts for guesses, and gives feedback until the user guesses correctly.

### Game Plan & Example Session

1. The program secretly picks a number between `1` and `20`.
2. The user keeps guessing until they get it right.
3. The program tells the user whether a guess is too low, too high, or out of range.

```text
ubuntu@tryhackme:~$ python guess_the_number.py
I'm thinking of a number between 1 and 20
Take a guess: 10
Too high, try again.
Take a guess: 5
Too low, try again.
Take a guess: 7
Too low, try again.
Take a guess: 8
You got it in 4 tries!
```

### Learning Objectives

By completing this room, I learned how to:

* Work with Python variables and type conversion.
* Use conditional statements (`if`, `elif`, `else`) and comparison operators for decision-making.
* Understand how iteration (`while` loops) fits into imperative programming alongside variables and conditionals.

---

## 2. Variables (`guess_v1.py`)

In `/home/ubuntu/Python-Demo/guess_v1.py`, the initial draft sets up the game state, reads user input, and counts attempts without comparing the guess yet:

```python
import random  # gives us tools for picking random numbers

secret = random.randint(1, 20)  # a <= secret <= b
tries = 0
guess = 0  # start with a value that cannot be the secret (since secret is 1..20)
print("I'm thinking of a number between 1 and 20")

text = input("Take a guess: ")  # input() returns text (a string)
guess = int(text)  # convert the text to a number

tries = tries + 1  # add 1 try
```

### Key Takeaways from Task 2

* `random.randint(1, 20)` from the `random` module generates a random integer from `1` to `20` inclusive.
* `input()` returns a string (`text`), which `int(text)` converts to an integer for numeric comparison.
* `tries = tries + 1` increments the attempt counter after each guess.
* Because `guess_v1.py` has no comparison logic yet, it cannot tell the player how their guess compares to `secret`.

---

## 3. Conditional Statements (`guess_v2.py`)

In `/home/ubuntu/Python-Demo/guess_v2.py`, `if / elif / else` branching evaluates the player's guess against the valid range (`1`–`20`) and against `secret`:

```python
import random  # gives us tools for picking random numbers

secret = random.randint(1, 20)  # a <= secret <= b
tries = 0
guess = 0  # start with a value that cannot be the secret (since secret is 1..20)
print("I'm thinking of a number between 1 and 20")

text = input("Take a guess: ")  # input() returns text (a string)
guess = int(text)  # convert the text to a number

tries = tries + 1  # add 1 try

# Give a hint using if / elif / else.
if guess < 1 or guess > 20:
    print("That number is out of range. Try again.")
elif guess < secret:
    print("Too low, try again.")
elif guess > secret:
    print("Too high, try again.")
else:
    print("You got it in", tries, "tries!")
```

### Branching Behavior (Assuming `secret = 10`)

| Input (`guess`) | First Evaluated Branch | Output |
|---|---|---|
| `30` | `if guess < 1 or guess > 20:` (True) | `That number is out of range. Try again.` |
| `5` | `elif guess < secret:` (True) | `Too low, try again.` |
| `15` | `elif guess > secret:` (True) | `Too high, try again.` |
| `10` | `else:` (all prior conditions False) | `You got it in <tries> tries!` |

### Limitation of Draft 2

`guess_v2.py` only gives the user **one chance** per run—extending it for repeated guesses until a match introduces looping (`while`), which sets up the next step and the upcoming **JavaScript: Simple Demo** room.

---

## 4. Conclusion

This room introduced core imperative programming building blocks—**variables**, **conditionals** (`if` / `elif` / `else`), and **loops** (`while`)—through a hands-on "Guess the Number" progression (`guess_v1.py` to `guess_v2.py`).

**Learn. Practice. Document.**