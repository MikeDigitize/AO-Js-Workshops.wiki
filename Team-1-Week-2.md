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

Write a control statement that handles the user's response to a confirm or a prompt pop up.

```javascript
var allow = confirm("Are you sure you want to install this malware?");
if(allow === true) {
    alert("Sucka!!!");
} else {
    alert("Wise");
}


var answer = prompt("What's the best programming language?");
if(answer != "JavaScript") {
    alert("Traitor!");
}

```