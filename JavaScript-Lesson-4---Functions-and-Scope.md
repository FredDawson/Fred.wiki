**Functions**

How does this code work?

```
var calculatorOn = false;

function pressPowerButton() {
  if (calculatorOn) {
    console.log('Calculator turning off.');
    calculatorOn = false;
  } else {
    console.log('Calculator turning on.');
    calculatorOn = true;
  }
}

pressPowerButton();
// Output: Calculator turning on.

pressPowerButton();
// Output: Calculator turning off.
```

1. On line 1, we have a variable named `calculatorOn` set to `false` (which will mean the calculator is set to off at the start).
2. On line 3, there's a function named `pressPowerButton`. Functions follow this syntax:

• `Functions` begin with the JavaScript `keyword`.

• After `function` comes the name of the `function`. `pressPowerButton` is the name of this function. There isn't any spaces in the name and now each new word will is capitalized; which is called `camelCase`.

• After the function's name, comes parentheses ().

• Finally, the function has a block of code it executes between the curly braces {}.

3. Inside the function is an `if/else` statement.

4. On the last few lines, the function runs by writing pressPowerButton(). This term for this is calling the `function`. We call it with pressPowerButton(), and it runs all the code in the block of the function.

5. We executed the code in the block of the function twice without having to write it twice. Functions can make code reusable!
