The purpose of this room is to give you an idea about one popular programming language: JavaScript. It is almost certain that you have come across the name JavaScript; however, throughout this room, we assume that you have never studied or written programs in this language.

JavaScript is used in most of the web pages that you visit on a day-to-day basis. Consequently, when we think of JavaScript engines, web browsers come to mind. In fact, JavaScript was initially developed to run on client machines, in particular, within a web browser. However, this has changed with the release of Node.js, which enables developers to build web applications with JavaScript. Consequently, as Node.js spread, JavaScript was no longer just a client-side programming language but also a server-side one.

In this room, we will create a “Guess the Number” game. Our plan will be as follows:

1. The computer secretly picks a number between 1 and 20.
2. The user keeps guessing until they get it right.
3. The computer tells the user whether their guess is too low or too high.

An example session running the program is shown below.

Terminal

           `ubuntu@tryhackme:~/JavaScript-Demo$ node guess_v3.js I'm thinking of a number between 1 and 20 Take a guess: 10 Too high, try again. Take a guess: 5 Too low, try again. Take a guess: 7 You got it in 3 tries!`

You can follow along by starting the attached VM by clicking the **Start Lab Machine** button shown above. Visual Studio Code should open automatically as shown in the screenshot below.

![JavaScript demo opened](https://cdn-images.tryhackme.com/user-uploads/5f04259cf9bf5b57aed2c476/room-content/5f04259cf9bf5b57aed2c476-1770747367231.png)

## Setting the Stage

Before starting, we should point out that JavaScript files can be executed in various ways; one way is to use your web browser, and another way is to use Node.js. However, for our purposes, the easiest way to get started is by using [Node.js](https://nodejs.org/). It is easy to download for your system and run your JavaScript files from the command line.

If you are curious about running JavaScript in your web browser, it is pretty simple. In your favorite web browser, access the Web Developer Tools. For example, I need to press F12 in Firefox to open the console, where I can run my JavaScript code. A screenshot of a web browser running JavaScript code is shown below.

![Running JavaScript code within a web browser](https://cdn-images.tryhackme.com/user-uploads/5f04259cf9bf5b57aed2c476/room-content/5f04259cf9bf5b57aed2c476-1771247689654.png)

Note that in this room, we will test our JavaScript code exclusively using Node.js. This process can be run by typing `node demo.js` at the command line, where `demo.js` is the name of our JavaScript file.

## Creating Variables

Going back to our “game”, we need to start by declaring variables. We think of a variable as a space in memory that stores a value and allows us to change this value later. For example, we want to keep track of the number of `tries` (attempts) a user has made, as well as the user’s `guess`. We can do this by declaring these two variables:

```javascript
let tries = 0;
let guess = 0;
```

The `let` indicates that we are declaring variables. When the user starts, they have not made any attempts, so `tries` is set to `0`; moreover, we initialize `guess` to a value that cannot accidentally be the `secret` number that the user is trying to guess. (On a side note `secret` is constant and will be covered in the next subsection.) Remember that the secret number is between 1 and 20.

## Creating Constants

We use `let` to declare variables, whose value can change throughout the program; however, we use `const` to declare constants, whose value cannot change throughout the program.

The `secret` holds the number that we will try to find by guessing, and it should not change. As already mentioned, to declare a constant, we use the keyword `const`, for example, `const secret = 12`. To ensure that `secret` gets a new random value each time we run the program, we need to use JavaScript’s `Math.random()` method.

```javascript
const secret = Math.floor(Math.random() * (20)) + 1;
```

Although the details of this expression are not the key purpose of this room, we will share a brief breakdown for the curious readers.

- `Math.random()` gives a random decimal between 0 (inclusive) and 1 (not including 1). Example: `0.372`.
- `* 20` stretches that range from 0 to (almost) 20. Example: `7.44`.
- `Math.floor()` removes the decimal by rounding down. Example: `7.44` becomes `7`.
- `+ 1` shifts the range from `0–19` to `1–20`.

As a result, `secret` ends up being 1, 2, 3, …, up to 20.

## Displaying Output

Once the secret number is picked, the program should inform the user that this step is complete. To display on the screen, `console.log()` can be used. In the example expression below, the string included between the double quotes will be displayed on screen.

```javascript
console.log("I'm thinking of a number between 1 and 20");
```

Before starting, please note that you can download the attached zip file. It includes all versions of the program that are present on the target VM. This archive allows you to review the project's evolution, compare implementations, or test each version independently on your local machine. Having all iterations in one package should make your work more efficient.

In the previous task, we set our variables and constants; moreover, we picked a random `secret` number for the user to guess. Now, we need to prompt the user to take a guess and enter a number. In the first line, we wait for the user to input a value and save it in `text`. In the second line, we parse the `text` as an integer of base `10` using `parseInt(text, 10)`. The `parseInt()` method takes the user input and converts it from text into an integer value.

```javascript
const text = await rl.question("Take a guess: ");
guess = parseInt(text, 10);
```

Optional Notes  

## Putting it All Together

The first draft we have built so far is listed below and is also available on the system as `guess_v1.js`, which can be found in the `/home/ubuntu/JavaScript-Demo` directory.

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

## What’s Missing?

The most glaring missing component is that the user receives no feedback, even if they get the correct answer. Let’s get this implemented in the next task.

So far, you are playing the “guess the number” game, and the current program has no way to provide feedback on your choices. It asks you to make a guess, and it goes silent! Let’s make things more engaging and advance our program so it can evaluate user input and provide feedback.

We will follow the following logic steps:

- If it is outside the valid range, i.e., not between 1 and 20, we tell the user that their “number is out of range”
- If it is less than the `secret` number, we inform the user that it is “too low”
- If it is greater than `secret`, we inform the user that it is “too high”
- If it is not greater than and not less than the `secret` number, this means that it is equal to the `secret` number, and the user has successfully guessed it

From the above comparisons, you can see that if the first condition holds, there is no point in checking the second condition. Moreover, if the second condition holds and it is less than `secret`, there is no point in checking the third condition. Because the conditions are mutually exclusive, we can make use of `else`. We will present the conditions using JavaScript and discuss them afterwards.

```javascript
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
```

The above `if`, `else if`, and `else` statements will execute as follows:

- `if (guess < 1 || guess > 20)`: If the guess is less than 1 or the guess is greater than 20, then use `console.log()` to tell the user that the “number is out of range”. Note that `||` represents "or" in JavaScript.
- `else if (guess < secret)`: The `else` means that if the previous condition is not true, run this statement. `if (guess < secret)` will evaluate whether the guess is less than the secret. If this is the case, it will use `console.log()` to display “too low” on the screen
- `else if (guess > secret)`: Similarly, the `else` will ensure that this statement won’t run unless the previous `if` has evaluated to `false`. Assuming that the last `if` condition evaluated to false, `if (guess > secret)` will assess its condition. In the case that `guess` is greater than `secret`, the `console.log()` displays “too high”
- Finally, we see an `else` sitting by itself. This `else` means that if all previous `if` conditions are evaluated to false, the enclosed statement will execute. As we established earlier, if all previous conditions are evaluated to false, it means that the user guessed the number.

## Putting it All Together

Our draft can be updated to include the conditions we covered in this task. The previous draft will be expanded to provide the user with feedback on their guesses. The updated program we have constructed so far is listed below and is also available on the system as `guess_v2.js` in the `/home/ubuntu/JavaScript-Demo` directory.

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

Let’s quickly review what this code does:

- It picks a random `secret` number between 1 and 20
- It keeps track of the user’s `guess` and number of `tries`
- Then it asks the user to “_Take a guess:_”
- The user’s guess is received as `text` and converted to a number, and saved in `guess`
- We compare `guess` with `secret` and give feedback to the user about their attempt

Make sure that you have a good understanding of the script so far. You are not expected to write it yourself; however, you should be able to explain it by looking at it.

## What’s Missing?

This code runs once, giving the user a single chance. This situation is shown in the interaction below.

Terminal

           `ubuntu@tryhackme:~/JavaScript-Demo$ node guess_v2.js I'm thinking of a number between 1 and 20 Take a guess: 10 Too low, try again.`
        

Obviously, that’s not a fun game if the user gets only one chance. We need to give the user more chances until they make the correct guess. In the next task, we will get our script to provide the user with many chances to make the game more fun.

The script we have so far efficiently provides feedback on the user’s guess; however, it does not give them a second chance. In this task, we will make the necessary changes so that it keeps prompting the user for new guesses until they figure it out.

One way to achieve this is to keep prompting the user to make new guesses as long as their guess is wrong, i.e., `while` their `guess` is **not equal** to `secret`. That’s quite easy to express in JavaScript: `while (guess !== secret)`. The `!==` means “not equal”. This is called a `while` loop and is written as shown below:

```javascript
// Repeat until the user guesses the secret number.
while (guess !== secret) {
    // Loop body: instructions to be repeated
}
```

The next part to decide is what to include in the body of this `while` loop. Based on the program logic we have built so far, we should repeat the following:

- Prompt the user to take a guess
- Convert the user’s input to a number and save it in `guess`
- Increase the number of `tries` by one
- Check `guess` with respect to the lower and upper limits
- If it is within the limits, compare it to the `secret` number
- Display feedback to the user about their choice

And we will repeat if the users didn’t make the correct guess.

The JavaScript code with the `while` loop filled is shown below.

```javascript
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
```

## Putting it All Together

The program we have constructed so far is listed below and is also available on the system as `guess_v3.js`.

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

You can test it on the system by running `node guess_v3.js`; it can be found in `/home/ubuntu/JavaScript-Demo`. Every time you rerun the program, it should pick a new secret number for you to guess.

Terminal

           `ubuntu@tryhackme:~/JavaScript-Demo$ node guess_v3.js I'm thinking of a number between 1 and 20 Take a guess: 10 Too low, try again. Take a guess: 15 Too high, try again. Take a guess: 13 Too low, try again. Take a guess: 14 You got it in 4 tries!`
        

It should be noted that the file `node guess_v4.js`, on the VM and in the `zip` file attached to Task 3, further improves this program. You are encouraged to take a look; however, it is not critical for this introductory room.

