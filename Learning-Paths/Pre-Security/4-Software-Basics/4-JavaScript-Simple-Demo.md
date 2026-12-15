# JavaScript: Simple Demo

Learner notes from my TryHackMe journey building a "Guess the Number" game in JavaScript using Node.js to practice variables, constants, input handling, conditionals, and loops.

---

## 1. Overview

In this room, I explored **JavaScript**—originally built for interactive client-side web pages in browsers and widely used on the server side via **Node.js**—by building a "Guess the Number" game (`1` to `20`) and comparing its structure with the earlier Python room.

### Game Plan & Example Session

1. The program secretly picks a number between `1` and `20`.
2. The user keeps guessing until they get it right.
3. The program tells the user whether a guess is too low, too high, or out of range.

```text
ubuntu@tryhackme:~/JavaScript-Demo$ node guess_v3.js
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

* Declare mutable variables (`let`) and immutable constants (`const`) in JavaScript.
* Use `if`, `else if`, and `else` statements along with logical and comparison operators.
* Use a `while` loop (`!==`) to repeat turns until the user guesses the secret number.

---

## 2. Variables, Constants, and Output

* **Variables (`let`):** Used for values that change during execution, such as `let tries = 0;` and `let guess = 0;` (initialized outside `1`–`20` so it cannot accidentally match `secret`).
* **Constants (`const`):** Used for values that should not change once set, such as `const secret = Math.floor(Math.random() * (20)) + 1;`:
  * `Math.random()` generates a decimal in `[0, 1)`.
  * Multiplying by `20` scales it to `[0, 20)`.
  * `Math.floor()` rounds down to an integer (`0`–`19`).
  * `+ 1` shifts the final integer range to `1`–`20`.
* **Output (`console.log()`):** Prints messages to the console, such as `console.log("I'm thinking of a number between 1 and 20");`.
* **Running JavaScript:** Can be run in a browser's Web Developer Tools console (for example, `F12` in Firefox) or from the terminal with Node.js (`node demo.js`).

---

## 3. Prompting for Input & Clean Execution (`guess_v1.js`)

Because Node.js is designed primarily for web applications rather than waiting on interactive CLI prompts by default, `guess_v1.js` (in `/home/ubuntu/JavaScript-Demo`) uses `node:readline/promises` and `node:process` inside a `try ... finally` block:

```javascript
import * as readline from "node:readline/promises";
import { stdin as input, stdout as output } from "node:process";

const rl = readline.createInterface({ input, output });

try {
    const secret = Math.floor(Math.random() * (20)) + 1; // 1 <= secret <= 20
    let tries = 0;
    let guess = 0; // start with a value that cannot be the secret (since secret is 1..20)

    console.log("I'm thinking of a number between 1 and 20");

    const text = await rl.question("Take a guess: "); // rl.question() returns text (a string)
    guess = parseInt(text, 10); // convert the text to a number

    tries = tries + 1; // add 1 try

} finally {
    rl.close();
}
```

### Key Takeaways from Task 3

* `await rl.question("Take a guess: ")` pauses cleanly until the user types a response and returns a string.
* `parseInt(text, 10)` parses the text input as a base-10 integer.
* `try ... finally { rl.close(); }` handles execution safely and closes the `readline` interface (`rl`) when finished.
* `guess_v1.js` reads one guess and increments `tries`, but gives no feedback yet.

---

## 4. Conditional Statements (`guess_v2.js`)

In `/home/ubuntu/JavaScript-Demo/guess_v2.js`, mutually exclusive `if / else if / else` branches evaluate the guess using `||` (logical OR) and comparison operators (`<`, `>`):

```javascript
import * as readline from "node:readline/promises";
import { stdin as input, stdout as output } from "node:process";

const rl = readline.createInterface({ input, output });

try {
    const secret =
        Math.floor(Math.random() * (20)) + 1; // 1 <= secret <= 20
    let tries = 0;
    let guess = 0; // start with a value that cannot be the secret (since secret is 1..20)

    console.log("I'm thinking of a number between 1 and 20");

    const text = await rl.question("Take a guess: "); // rl.question() returns text (a string)
    guess = parseInt(text, 10); // convert the text to a number

    tries = tries + 1; // add 1 try

    // Give a hint using if / else if / else.
    if (guess < 1 || guess > 20) {
        console.log("That number is out of range. Try again.");
    } else if (guess < secret) {
        console.log("Too low, try again.");
    } else if (guess > secret) {
        console.log("Too high, try again.");
    } else {
        console.log("You got it in", tries, "tries!");
    }
} finally {
    rl.close();
}
```

### Limitation of `guess_v2.js`

`guess_v2.js` only runs a single guess attempt before exiting, so the user does not get repeated chances to keep guessing.

---

## 5. Iterations (`guess_v3.js`)

In `/home/ubuntu/JavaScript-Demo/guess_v3.js`, a `while (guess !== secret)` loop repeats prompting, parsing, incrementing `tries`, and giving feedback until `guess` equals `secret`:

```javascript
import * as readline from "node:readline/promises";
import { stdin as input, stdout as output } from "node:process";

const rl = readline.createInterface({ input, output });

try {
    const secret =
        Math.floor(Math.random() * (20)) + 1; // 1 <= secret <= 20
    let tries = 0;
    let guess = 0; // start with a value that cannot be the secret (since secret is 1..20)

    console.log("I'm thinking of a number between 1 and 20");

    // Repeat until the user guesses the secret number.
    while (guess !== secret) {
        const text = await rl.question("Take a guess: "); // rl.question() returns text (a string)
        guess = parseInt(text, 10); // convert the text to a number

        tries = tries + 1; // add 1 try

        // Give a hint using if / else if / else.
        if (guess < 1 || guess > 20) {
            console.log("That number is out of range. Try again.");
        } else if (guess < secret) {
            console.log("Too low, try again.");
        } else if (guess > secret) {
            console.log("Too high, try again.");
        } else {
            console.log("You got it in", tries, "tries!");
        }
    }
} finally {
    rl.close();
}
```

### Lab Notes

* Run with `node guess_v3.js` from `/home/ubuntu/JavaScript-Demo` (a new random `secret` is chosen on each run).
* `guess_v4.js` is also available on the VM and in the Task 3 zip archive for optional further exploration.

---

## 6. Conclusion

Walking through `guess_v1.js` to `guess_v3.js` showed how JavaScript handles `let` vs. `const`, asynchronous CLI input via `readline/promises`, `if / else if / else` branching, and `while` loops in Node.js compared to Python.

**Learn. Practice. Document.**