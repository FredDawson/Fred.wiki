- `String:` Any grouping of words or numbers surrounded by single quotes: ' ... ' or double quotes " ... ".
- `Number:` Any number, including numbers with decimals, without quotes: 4, 8, 1516, 23.42.
- `Boolean:` This is always one of two words. Either true or false, with no quotations.
- `Variable:` This a value which you can use over and over, without re-writing a `string`.
- `interpolation:` putting a variable into a `string`.
- `Function:` a block of code which can do something.
- `Call a function`: this is when you can use the function to do something; it can look like this:

```
function takeOrder(topping, crustType) {
 orderCount = orderCount + 1
  console.log('Order: pizza with ' + topping + crustType);
}

takeOrder('bacon', 'stuffedCrust');
```

the call is the last line of the code block which tells the function, what values are given to `topping` and `crustType` are (or whatever you name these values in the `takeOrder` function

- `Parameters:` let us write logic inside functions that can be modified based on when call is made to the function, which will help make functions more flexible.
- `Scope:` is the idea in programming that some variables are accessible/inaccessible from other parts of the program.
- `Global Scope:` refers to variables that are accessible to every part of the program.
- `Functional Scope:` refers to variables created inside functions, which are not accessible outside of its block.