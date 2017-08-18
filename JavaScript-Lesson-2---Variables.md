****Variables****

- We can use a variable to use the same value over and over, without having to re-type out a string of some sort.
- We can also assign different variable values that can be read/changed by the program without altering any of the code.

```
var myName = 'Fred';
console.log(myName);
// Output: Fred
```

1. `var` is the variable and will be in short form instead of writing out `variable`
2. 'myName' can be whatever you want it to be
3. `=` will assign whatever is next to the variable
4. `'Fred'` is then the vule that the equal sign assigns int the varible `myName`

then once the variable is declared, it can be printed with `console.log(myName)` which yields `Fred`

you can also add in multiple variables and declare them with console.log:

```
var name = 'Fred';
var age = '28';
var hasPet = 'true'

console.log(name);
console.log(age);
console.log(hasPet);
```

which will yield to show:
```
Fred
28
true
```
then you can also ask the variable something like this:

```
var name = 'Fred';

console.log('What is your name? ', name);
```

this will yield in a outcome of the name variable, Fred

****Changing a Variable's Value****

you can alter the variable by adding in some extra little bits like this:
```
var morningAlarm = '6:30AM';
morningAlarm = '8:00AM';
console.log ('Moring alarm is set to:', morningAlarm);
```
by adding `morningAlarm = '8:00AM';` you can change the variable defined in the first variable, to the new value you declared in line 2.

**String Interpolation**

this allows you to put a `variable` into `string` by using the `+`; so it can look something like this:
```
var favoriteAnimal = 'cat';
console.log ('My farourite animal: ' + favoriteAnimal + '.');
```
which will yield in `My farourite animal: cat.`; `cat` being the variable and you put it into the `string` in line 2