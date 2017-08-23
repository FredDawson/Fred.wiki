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

Then with functions, you can add in parameters to make the functions do more for you. For example, you can take this simple function:

```
function takeOrder()
```

and add parameters to it, to make this function do more for you:

```
function takeOrder(topping, crustType) {
 orderCount = orderCount + 1
  console.log('Order: pizza with ' + topping + crustType);
}
```

and you can add a call to the function, to add in values for whatever is inside said function:

```
function takeOrder(topping) {
 orderCount = orderCount + 1
  console.log('Order: pizza with ' + topping);
}

takeOrder (`bacon')
```

in this case, you are using the `call` option, to make the values of `topping` ``bacon'`

**Functions Part II**

To take this one step further, you can add in math options (add, subtrack, multiple, divide) to combine two parameters together. It can be something like this:

```
function takeOrder(topping, crustType) {
  console.log('Order: pizza with ' + topping + crustType);
}

takeOrder('bacon', 'stuffedCrust');
```

within the function, you can add in multiple parameters by separating them by comma's and then use the call, to input values for said function.

**Returns**

Instead of using `console.log()` you can just add in `return` instead which will take the result of the math operation and give it back to whatever calls it.

```
function getRemainder(numberOne, numberTwo) {
  return numberOne % numberTwo;
}

console.log(getRemainder(365, 27));
// Output: 14
```

You can also take this one step further even. When functions return their value, we can use them together and inside one another. Lets say, you want to add a Celsius to Fahrenheit operation to the above calculator example, it could be written with two functions like this:

```
function multiplyByNineFifths(celsius) {
  return celsius * (9/5);
}

function getFahrenheit(celsius) {
  return multiplyByNineFifths(celsius) + 32;
}

console.log('The temperature is ' + getFahrenheit(15) + '°F');
// Output: The temperature is 59°F
```

First look at the `getFahrenheit` function. Inside of its block, we called `multiplyByNineFifths` and passed it the degrees in celsius. The `multiplyByNineFifths` function multiplied the celsius by (9/5). Then it returned its value so the `getFahrenheit` function could continue on to add 32 to it.

Finally, on the last line, we `interpolated` the function call within a console.log statement. This works because `getFahrenheit` returns it's value.

Functions can be used to section off small bits of logic or tasks, so we can use them when we need to. Writing functions can help take large and difficult problems and break them into small and manageable problems.