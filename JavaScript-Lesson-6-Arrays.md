**Arrays**

- `Arrays` are lists and are a way to store data in JavaScript. Each item inside of an array is at a numbered position. Arrays are created with square brackets `[]`.
- We can access one item in an `array` using it's numbered position, with syntax like: `myArray[0]`.
- `Arrays` have a length property, which allows you to see how many items are in an array. You can add `.length` to see the amount of words or characters (if there is only one item listed in the `array`) in the `array` you make.
- `Arrays` also have their own methods, including `push` and `pop`, which add (`push`) and subtract (`pop`) items from an array, respectively. To add either a `push` or `pop` to the `array`, it would look like this:

```
let myArray = [`1`, `2`, `3`]

myArray.push(`4`, `5`);

console.log(bucketList); 
// Output: [`1`, `2`, `3`, `4`, `5`]
```

```
let myArray = [`1`, `2`, `3`]

myArray.pop();

console.log(myArray); 
// Output: [`1`, `2`]
```