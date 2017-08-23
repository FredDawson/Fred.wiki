**Global Scope**

`Scope` is a big idea in programming; `Scope` refers to where in a program a variable can be accessed. The idea is that some variables are unable to be accessed everywhere within a program.

Think of it like a an apartment building. Everyone who lives in the apartment building is under the global scope of the building and its manager. So, if there are rats in the shared laundry room, everyone has access to the laundry machines, and the rats.

When a `variable` is written outside of a `function` in JavaScript, it's in the `global scope` and can be used by any other part of the program, just like the laundry room can be used by everyone in an apartment.

For example;

```
let laundryRoom = 'Basement'
let mailRoom = 'Room 1A'

console.log('Laundry: ' + laundryRoom +  ', Mail: ' + mailRoom);
```

In this example, the two variables at the top of this block of code, are `global variables' since they will be used across the entire block of code.

**Functional Scope**

In this theoretical apartment building, you have your own apartment. It has stuff in it that is yours. Other people in the building can't access it. This is like `functional scope`. You have access to your stuff inside your apartment, and in the building – but not anyone else's apartment.

When `variables` are writen inside a `function`, only that `function` has access to its own `variables`. Therefore, they are in the `functional scope`.

In addition to a `function` having access to its own `variables`, it also has access to `variables` in the `global scope` (since these are accessible to everything in the block of code).

Using the appartment example from above:

```
let laundryRoom = 'Basement'
let mailRoom = 'Room 1A'

function myApartment() {
  let mailBoxNumber = 'Box 3';
  laundryRoom = 'In-unit';
  console.log('Mail box: ' + mailBoxNumber + ', Laundy:' + laundryRoom);
}

myApartment('mailBoxNumber')
```

in here, we have the `global scopes` at the top, then the `function` and within the `function`, is the `functional scope`.

In short, the `global scope` are the `variables` at the top of the block of code, then you have the `function` and within the `function`, you can have a `functional scope` which is a `variable` which only the function uses.