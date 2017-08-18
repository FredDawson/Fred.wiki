**Basics:**

- String: Any grouping of words or numbers surrounded by single quotes: ' ... ' or double quotes " ... ". 
- Number: Any number, including numbers with decimals, without quotes: 4, 8, 1516, 23.42. 
- Boolean: This is always one of two words. Either `true` or `false`, with no quotations. 

console.log () -> this is how you can speak through JavaScript via console

**Math Operations**

+ add
- subtract
* multiply
/ divide

then you can use console.log to run a command like

console.log (3.5 28) which would then yield an out of 31.5 etc

**Math Operators II**

Now let's generate a space fact while we learn a brand new operator called – drum roll please – the modulus.

The idea behind the modulus is to show you the remainder after you divide a number.

So, if you divide 13 / 5, 5 goes into 13 two times, and there will be 3 remaining. A modulus, denoted by a %, would take 13 % 5 and return the remainder 3.

**Random**

Math.random(); -> this returns a random number between 0 and 1

to get a number great then 1, you can multiple the outcome by 50 for example; it will look like:

Math.random() * 50;

but this can yield in a decimal answer; so you can then take that and add Math.floor to create a whole number:

Math.floor (Math.random() * 50);

In this case:

1. Math.random will generate a random number between 0 and 1.
2. We then multiplied that number by 50, so now we have a number between 0 and 50.
3. Then, Math.floor will round the number down to the nearest whole number.

**Comments**

These are like little notes you can add into JavaScript so people who do not know JavaScript, can go back later and read what the script does.

A single line comment will comment out a single line, and is denoted with two forward slashes // preceding a line of JavaScript code.

```
// The first 5 decimals of pi
console.log('Pi is equal to ' + 3.14159);
```

Where, a multi-line comment will comment out multiple lines, and is denoted with /* to begin the comment, and */ to end the comment.

```
/*
console.log('All of this code');
console.log('Is commented out');
console.log('And will not be executed);
*/
```