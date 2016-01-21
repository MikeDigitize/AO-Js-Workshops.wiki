### Week 1

# Welcome

* This will be pitched at a level that works for both novices and beginners, so apologies in advance if you're already familiar with these things
* There'll be lots of terminology to learn - don't worry if you get forget the names of things
* There'll be a testing framework used alongside all these sessions. Good habit to start early!
* The first session covers mainly basic programming concepts
* [Download Sublime Text 3 for free to use as an editor](http://www.sublimetext.com/3) 

# Intro

JavaScript is the only programming language that's native to the web browser. That means EVERY web browser supports JavaScript and has since the very early days of the internet, from the time since the days of Netscape 2 and Internet Explorer 3.

As languages go it's a great language for beginners. It's relatively easy to read, there's no setup needed and you can start writing it after learning a few basic rules almost immediately.

Most JavaScript you write for use in the browser will involve two things.  
1. Handling and processing data / information to achieve an outcome based on certain conditions.  
2. Responding to events or actions.

# Examples

A user submitting a form, the form being validated and then sent off to the server to store.  
The user submitting is the action.  
The data / information is the form inputs and the validation rules.  
Processing the inputs / rules determines whether to send inputs to the server or display validation errors.

A sticky nav that sticks and unsticks at a particular point on the page.  
The user scrolling is the action / event.  
The data / information is the position at which the nav should stick / unstick.  
Processing the positional info determines whether to make the nav sticky or not.

Before we start to look at how to interact with the browser with JavaScript let's look at some of the fundamentals of the language.

# Data types

In JavaScript there are a handful of data types.
Let's look at three of these - strings, numbers and booleans.

Strings are just strings of characters and whitespace surrounded by double or single quotes.
When you're storing text based information you're using strings.
```javascript
"A string!!!! Wow!!!"
"10 Downing Street, London, SW1A 2AA"
``` 

Numbers are just that
```javascript
0
-1000
1.546
```

Booleans can only be one of two values
```javascript
true
false
```

# Variables

We can type these into the dev console as valid JavaScript values.
But once we hit return they're lost forever as we have no way to reference those values.
If we want to use them as data we need to be able to store them.
A piece of stored data is known as a variable.
We can define variables in a few ways but are going to just use one here.

```javascript
var company = "AO"
```

Use var to define a reference name and a single equals to assign it to a value.
Variable name, reference and identifier are all synoynms.
Whenever we define a variable the value is stored in memory and the name is a pointer to it.
We can access that value at any time by referencing its name.

# Comparing values

A single equals sign is used to assign a value to a reference.
A double or triple equals sign is used to compare the values of two references.
We'll just use triple equals.
A comparison results in a true or false result.

```javascript
var a = 100

a === 100   // true
```

# Control structures

In programming we need to be able to test if certain conditions are met. 
From the examples above -  
The form would only submit if all validation rules passed (i.e. if all form values were valid).  
The sticky nav would only be sticky if the scroll position was greater than the nav's position.  
Both these conditions ultimately yield a true or false result.

There are a number of control structures designed to test and respond to conditions we define.

# If / else
To test if a condition is met we can use an if / else block
```javascript
if(some condition) {
    do something
} else {
    otherwise do something else
}
```

You will notice this type of syntax throughout JavaScript
```javascript
<keyword> (parentheses) { braces }
```

The condition to test goes in the parentheses.
```javascript
var company = "AO";
if(company === "AO") {
    console.log("An AO employee!");
} else {
    console.log("Not one!");
}
```

Notice how in the above we've started using semi-colons at the end of each line.
And how we can log values to the console to help us debug. 
To check if two conditions or more are true we can group them using JavaScript's "and" symbol <code>&&</code>.

```javascript
var num = 10;
var allow = false;
if(num === 10 && allow === true) {
    console.log("Go ahead and do stuff");
}
else {
    console.log("Not permitted");
}

```
To check if at least one condition is true we can use JavaScript's or symbol <code>||</code>.

```javascript
var num = 10;
var allow = false;
if(num === 10 || allow === true) {
    console.log("Go ahead and do stuff");
}

```

We can also use the greater than > and less than < signs in comparisons and extend if statements indefinitely using else if blocks.

```javascript
var num = 10;
if(num < 10) {
    console.log("Smaller than 10!");
}
else if(num > 10) {
    console.log("Larger than 10!");
}
else {
    console.log("Is 10!");
}

```

We can include an equals sign next to a greater than > or less than < sign to see if a value is greater than or equals to another, or less than or equals to another. 

```javascript
var num = 10;
if(num <= 10) {
    console.log("Either 10 or smaller than 10!");
}
else if(num >= 11 && num <= 100) {
    console.log("Larger or equals to 11 but less than or equals to a 100!");
}
else {
    console.log("More than a 100!");
}

```

Finally we can test if a value is not equal to another using the exclamation mark <code>!</code> before the equals sign.

```javascript
var name = "Michael";
if(name != "Michael") {
    console.log("You're not Michael!");
}
else {
    console.log("Hi Michael");
}

```

# Arrays

An array is a collection of values.
You can store values of all types in an array.
Values can be put directly into arrays or via their reference.
Arrays are denoted by square brackets.

```javascript
var myString = "String!";
var myArray = ["Mike", 1000, myString];
```

Variables have properties beyond their values.
Different data types and constructs like arrays have different properties.
We can access properties via dot notation e.g. 

```javascript
<reference>.<property>
```

Arrays have a length property which indicates the number of items in the array.

```javascript
var myArray = ["Mike", 1000, "another string"];
myArray.length; // 3
```

We can access the individual values stored in an array.
Arrays are index based.
Indexes start at 0 not 1, so the first item in an array is item 0, not item 1.
We can access the individual values through square bracket notation and an index.

```javascript
var myArray = ["Mike", 1000, "another string"];
myArray[0]; // "Mike"
myArray[1]; // 1000
myArray[2]; // "another string"
```



# For loop
JavaScript gives us control structures to loop through arrays.
We'll use the for loop to demonstrate.
A for loop shares a similar structure to the if statement.

```javascript
for(loop conditions){
    do something with the data being looped over
}
```

The for loop takes 3 statements in its parentheses.  
1. The first statement is to do something before the loop begins. This is most commonly to initialise any variables used in the loop.  
2. The second statement are the loop conditions i.e. loop for x amount of times until some condition is met.  
3. The third statement is to do something after each loop.

The most common way to use a for loop to loop through an array's contents is like so:

```javascript 
for(var counter = 0; counter < myArray.length; counter++) {
    console.log(myArray[counter]);
}
```

In the first statement within the parentheses a counter variable is defined.
As arrays are index based it's set to 0 to begin with.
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
Like variables let you create a reference to a piece of data so it can be repeatedly accessed, functions let you create a reference to a piece of functionality so it can be re-used. Functions share a similar structure to for loops and if statements.

```javascript
function someFunctionName() {
    do something
}
```

A function needs a name so it can be referenced.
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
The value must be given a reference in the parentheses of the function definition so it can be accessed within the function body. Values passed into a function are known as arguments.

```javascript
function sayHi(name) {
    return "hi " + name;
}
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
Arrays also have functions as properties that modify the array in some way.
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

Write a function that returns the amount of characters in a string that's passed into it. The function should also handle the scenario of if no string is passed in.

Write a function that returns a statement saying whether a number that's passed in is less than 0, less than 1000 or greater than 1000. The function should also handle if no number is passed in.

Bonus points: Write a function that takes an array of strings and returns a new array that contains the amount of characters of each string in the array.