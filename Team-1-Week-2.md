# Recap

Last week we looked at some basic JavaScript fundamentals.

* How data is categorised by its type - number, string, boolean etc.
* How we can hang on to data by creating a reference to it - a variable (create a variable name and assign a value)
* How we can do different comparisons of data (equals to, larger / less than, not, and, or etc)
* How arrays are collections of data
* How pieces of data have properties beyond their value
* How properties can be accessed by using dot notation
* How values in an array can be accessed using square bracket notation and an index

# HTML

I asked everyone to familiarise themselves with the basics of HTML for this lesson.   
HTML tags / elements are the raw building blocks of a web page and semantically describe the content they represent, e.g. an image, a paragraph, a nav, a heading, a video, an article etc.   
CSS is the presentation language that provides dimension, colour, position and a huge amount of other stylistic choices to HTML.   
JavaScript provides interactivity to web pages and has access to influence the behaviour of nearly everything in the browser.   
CSS and JavaScript need to be included in HTML to get access to it.   
With CSS this is done through a style tag or a link tag (link a CSS file to the HTML document)
JavaScript is connected up through a script tag.   

# Creating a basic web page
1. Create a new directory somewhere on your PC.
2. Open up Sublime Text and create a new file.
3. Save the file as index.html or any other name.html.
4. Back in sublime text, type "html" (no quotes) at the top of the document and press the tab key to create a basic HTML skeleton for your page.
5. Give your page a title by typing in between the title tags e.g. <code>\<title>My awesome web page\</title></code>.
6. Now go to [jQuery.com](http://code.jquery.com/jquery-2.2.0.min.js) to download the jQuery library and save it to your working directory.
7. In your html document, just before the closing body tag, create a script file that references the jQuery script. It should look something like this <code>\<script src="name-of-the-file.js">\</script></code>.
8. Beneath that script, create another one with no "src" attribute. We're going to write all our JavaScript today between this opening and closing script tag.

# Quick warmup

Let's try and build on what we learnt last week. We're going to start working with the browser. It's important to understand that JavaScript can communicate with the browser because the browser provides an interface in JavaScript to allow it to do so. That ability is not part of the JavaScript language. The browser's interface is known as the DOM (Document Object Model) and allows JavaScript to hook into nearly all the features of the browser, in particular the HTML document and the CSS for that document.

# Native browser popups

The browser provides a few simple popup windows to communicate with the user. These are known as alert, prompt and confirm. Let's try and make use of the confirm popup, which gives the user to choice to either allow or deny some form of action.

```javascript
confirm("Are you sure?");
```

A confirm prompt will return a value of true if the user chooses OK, or a value of false if they cancel it or close the prompt. To get access to the user's choice we need to assign the confirm message to a variable.

```javascript
var allow = confirm("Send your bank details to this Nigerian Prince?");
```

Now we have a reference to the user's response and so can use a control statement to test the response and handle either scenario of the user allowing or denying the action to happen. 

# Task 

Write a control statement that logs something to the console based on the user's response to a confirm pop up.

# For loop
Beyond the if / else block, JavaScript gives us other useful control structures. One in particular is a control structure to create a loop that repeats a particular set of actions x amount of times.
There are a few that provide this functionality but the most common is called the for loop.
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