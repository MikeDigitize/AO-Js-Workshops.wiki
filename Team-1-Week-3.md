# Recap
Last week we learnt
* a little about HTML and how to set up a basic web page
* how to include an external script file and an inline script in a web page
* how to trigger some native browser popups - alert, confirm and prompt
* that these browser popups are functions and are triggered using parentheses next to their name
* how to respond to the values these functions return

This week we're going to look at two really important constructs in JavaScript - the for loop and the function.

# For loop
Beyond the if / else block, JavaScript gives us other useful control structures. One in particular is a control structure that allows us to repeat a particular action or set of actions x amount of times.
There are multiple means of achieving this within JavaScript but the most common by far is called the "for loop."
A for loop shares a similar structure to the if statement.

```javascript
for(loop conditions){
    do something with the data being looped over
}
```

The for loop takes 3 semi colon separated statements in its parentheses.  
1. The first statement is to do something before the loop begins. This is most commonly used to initialise any variables used in the loop.  
2. The second statement is the loop conditions i.e. loop for x amount of times until some condition is met.  
3. The third statement is to do something after each loop.

A common use case for a for loop is to loop through an array's contents and do something to each value in the array, like so:

```javascript 
var myArray = ["Hey", "You", "Guys"];
for(var counter = 0; counter < myArray.length; counter = counter + 1) {
    console.log(myArray[counter]);
}
```

In the first statement within the parentheses a counter variable is defined.
As arrays are index based the counter is set to 0 to begin with.
The second statement says continue to loop as long as the counter variable is less than the amount of items in the array.
The third statement says after each loop cycle, increment the counter by 1.

```javascript
counter++; // shorthand
counter = counter + 1; // is the same as
```

In the above the loop will begin with the counter set to 0.  
Counter is less than the array length (3 items).  
The loop body is executed and the first value from the array is logged (item 0).  
Then the counter is incremented from 0 to 1 and the loop condition checked to make sure it's still true.  
The loop body runs again and the second value from the array is logged (item 1).  
Then the counter is incremented from 1 to 2 and the loop condition checked to make sure it's still true.  
The loop body runs again and the third value from the array is logged (item 2).  
Then the counter is incremented from 2 to 3 and the loop condition checked to make sure it's still true.  
At this point it is now false as the counter is no longer less than the array length, so the loop ends.

# Functions

Functions are another data type in JavaScript.
They allow you to encapsulate pieces of functionality.
Like variables allow you to create a reference to a piece of data so it can be repeatedly accessed, functions let you create a reference to a piece of functionality so it can be re-used. Functions share a similar structure to for loops and if statements (you should by now recognise this pattern).

```javascript
function someFunctionName() {
    do something
}
```

A function usually needs a name so it can be referenced.
To call a function you use its name followed by a pair of parentheses.
Every time the function below is called it will log "hi" to the console.

```javascript
function sayHi() {
    console.log("hi");
}
sayHi(); // call the function
```

Functions return values.
To return something from a function use the keyword "return."

```javascript
function sayHi() {
    return "hi";
}
sayHi(); // "hi"
```

You can pass values into a function through the parentheses when the function is called.
The value must be given a reference name in the parentheses of the function definition so it can be accessed within the function body. These references are known as parameters. Values passed into a function are known as arguments.

```javascript
// name is a parameter
function sayHi(name) {
    return "hi " + name;
}
// Mike is an argument
sayHi("Mike"); // "hi Mike"

```

We can use an if statement within the function to handle cases when no argument is passed in. If in the above example no name is passed in, the name reference will be undefined as it has not been assigned a value. Undefined is a keyword in JavaScript so we can reference it without the need for quote marks.

```javascript
function sayHi(name) {
    if(name === undefined) {
        return "hi anonymous!";
    }
    else {
        return "hi " + name;
    }
}
sayHi(); // "hi anonymous!"

```

# Functions as properties
We saw earlier how an array has a length property. The length property is a value.
We learnt how variables have properties that either reveal information about the variable or allow us to modify it in some way.
Arrays, like all things in JavaScript, have functions as properties that modify it in some way.
If you imagine the types of action you'd need to be able to perform against a collection of data.
* add stuff into the collection
* remove stuff from the collection
* find a value's position within the collection
* perform some kind of action against each item in the collection
* filter the collection based on certain criteria etc. etc.
 
These actions are performed through pre-defined functions (properties) which are available on every array you create.
The one we'll look at today is a property called "push."
Calling an array's push function and passing in a value will push that value to the end of an array.

```javascript
var arr = []; // empty array
arr.length; // 0
arr.push("a new value!");
arr.length; // 1
arr[0]; // "a new value!"
```

Push, like any property, is accessed via dot notation.
```javascript
<reference>.<property>
```

## Task

Strings, like arrays have a length property. Whereas an array's length reveals the amount of items in the array, a string's length reveals the amount of characters in a string.

```javascript
var name = "Mike";
name.length; // 4
```
Write a function that returns the amount of characters in a string that's passed into as an argument. The function should also handle the scenario of if no string is passed in.

Write a function that returns a statement saying whether a number that's passed in is less than 0, less than 1000 or greater than 1000. The function should also handle if no number is passed in.

Bonus points: Write a function that takes an array of strings and returns a new array that contains the amount of characters of each string in the array. 