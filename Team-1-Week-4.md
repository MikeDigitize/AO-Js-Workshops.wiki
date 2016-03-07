### Recap

Last week we learnt about
* how for loops work
* how functions are called by using parentheses
* how functions always return a value
* how functions encapsulate a small piece of functionality and can be re-used over and over again
* how variables can have functions as properties
* how an array has a push property that is a function
* and when you call the push function on an array it will add to the array the value passed into the function

```javascript
// create an empty array
var someArray = [];
someArray.length; // 0
// call the push function - a property on the array
someArray.push("a new value!");
someArray.length; // 1

```

### Functions in the browser
Functions are used everywhere in JavaScript applications. Keep in mind they're a piece of functionality that you can re-use over and over again. So if we have common behaviour such as adding a product to your basket for example, we'd use functions to handle this process, that way when ever someone adds something to their basket the process is consistent for everyone.

### jQuery
Let's take the example of an add to basket button and write something that mimics that functionality. We'll just create something simple, so to begin with it'll just be something that adds the price of a product that's added to basket to the overall basket total. To do this we need to set our JavaScript up so we can respond to a click on the buy buttons. To do this we'll use jQuery. jQuery is a JavaScript library of helper functions that make working with the browser really easy. It's great to use when first starting out.

Create a new HTML document and include jQuery:

```html
<script type="text/javascript" src="https://code.jquery.com/jquery-2.2.1.min.js"></script>
```

Now add some markup to represent some very basic products, each with their own add to basket button:

```html
<div class="product">
	<p>Washing Machine</p>
	<p>&pound;299</p>
	<button class="buy" data-price="299">Buy Me</button>
</div>

<div class="product">
	<p>Dishwasher</p>
	<p>&pound;220</p>
	<button class="buy" data-price="220">Buy Me</button>
</div>

<div class="product">
	<p>Tumble Dryer</p>
	<p>&pound;199</p>
	<button class="buy" data-price="199">Buy Me</button>
</div>

<div class="product">
	<p>American Fridge Freezer</p>
	<p>&pound;649</p>
	<button class="buy" data-price="649">Buy Me</button>
</div>

<div class="product">
	<p>Fridge</p>
	<p>&pound;399</p>
	<button class="buy" data-price="399">Buy Me</button>
</div>

``` 

and let's add something to represent the total cost of what's in the basket. We're not going to create a list of products in the basket just yet, we're just going to concentrate on updating the basket total for the minute.

```html
<div class="total-holder">
	<p class="total">Total: &pound;<span class="amount">0</span></p>
</div>

```

Now let's add some styling for these things:

```css
.product, .total-holder { 
	border: 1px solid #ededed; 
	margin-bottom: 20px; 
	padding: 10px; 
	width: 200px; 
	font-family: Arial; 
}
.product { float: left; }
.total { font-size: 20px; font-weight: bold }

```

So now we have some products on the page, each displaying a price and each with their own respective buy button. The buttons all have the class name "buy" so we can use JavaScript to target them via the class. Each button also has a data attribute to hold the price of the product they represent. The idea is that when a buy button is clicked we can grab the price from that attribute and add it to the total amount that's in the basket.

### jQuery $(\<selector>)
So now we're ready to target the buy buttons to listen for clicks with jQuery. jQuery is a function. The jQuery function takes a CSS selector such as a class, an id, a HTML tag name etc and grabs all elements on the page that match that selector. 

```javascript
// pass in a string for the selector to target (classes are prefixed with a dot)
jQuery(".buy") // will return all elements that have a class of buy

// the jQuery function is aliased to a $ sign so you can use that as a shorthand
$(".buy");

```

Now that we've retrieved all the elements with a class of buy i.e. all our add to basket buttons, we need to tell jQuery to listen for any clicks on the buttons and respond appropriately. Fortunately jQuery has a really simple way of doing this, one which is far less verbose than when using regular JavaScript. This is when we get to see a benefit of functions. We simply pass a function into jQuery's click function which it will call whenever a click occurs, so we can re-use the same bit of functionality on every click.

```javascript
// listen for clicks against each buy button
$(".buy").click(function() {
    // do something each time the button is clicked
});

// let's separate out the function and give it a name for readability
function onBuyButtonClick() {
    // do something each time the button is clicked
}

// pass in the function to call when ever a click occurs
$(".buy").click(onBuyButtonClick);

```

The function we're passing in is known as an event handler. So now we can react to clicks so what next? Well we need to get the price of the product whose button has been clicked. JavaScript gives us a key word <code>this</code> within an event handler to use to access the element that an event has occurred on. Try this out and see what gets logged to the console when you click on a button.

```javascript
function onBuyButtonClick() {
    console.log(this);
}

$(".buy").click(onBuyButtonClick);

```

You see that logging <code>this</code> logs the button that's been clicked. Perfect! So now we can again use jQuery to access the data attribute on the button to get the product's price. jQuery has, of course, a function that retrieves any data attribute for you.

```javascript
function onBuyButtonClick() {
    // pass in the data name as a string
    console.log($(this).data("price")); // get the price from the data attribute
}

$(".buy").click(onBuyButtonClick);

```

Now we can get the price directly from the button. 

We want to keep our functions as tiny as possible. Ideally a function should only have one responsibility. As soon as you start to fill it with more stuff the likelihood of bugs rises quickly. So let's write another function that will update the total price of products we've added to basket. Currently this total is 0.

```javascript
function updatePrice(price) {
    var total = $(".amount").text();
    var newTotal = total + price;
    console.log(newTotal); // uh-oh something's wrong!
}

function onBuyButtonClick() {
    var price = $(this).data("price");
    updatePrice(price);
}

$(".buy").click(onBuyButtonClick);

```

So now we retrieve the price, store it as a variable and then pass it into another function called updatePrice. This function checks the span element that displays the total to see what it's currently displaying. The total is the element's text content. So we use jQuery's text function to retrieve it. 

The problem now is that the text is returned as a string. And when you try and add a number and a string together you don't get the result you were looking for!

```javascript
var a = "100"; // string
var b = 75; // number
a + b; // get a string of "10075"

```

So we need to convert the string into a number. Fortunately JavaScript has a Number function that will take a string and convert it into a number.

```javascript
var a = "100"; // string
var b = 75; // number
Number(a) + b; // 175

```

So when we retrieve the total we need to do the same thing to convert the text into a number;

```javascript
function updatePrice(price) {
    var total = $(".amount").text();
    var newTotal = Number(total) + price; // now we can add the numbers together
    console.log(newTotal);
}

```

So let's separate out the bit of functionality that gets the total from the element that displays it and write a function that sets the total.

```javascript

function getTotal() {
    return Number($(".amount").text());
}

function setTotal(total) {
    $(".amount").text(total);
}

function updatePrice(price) {
    var total = getTotal();
    var newTotal = total + price;
    setTotal(newTotal);
}

function onBuyButtonClick() {
    var price = $(this).data("price");
    updatePrice(price);
}

$(".buy").click(onBuyButtonClick);

```

Voila! That's it. Now when you click a buy button it adds the price from that product to the total in the basket. Congratulations you've just built your first browser based JavaScript application!

So let's just re-establish what we've done here. We've
* set up an event listener with jQuery for clicks on the buy buttons
* created an event handler function for when this happens
* we get the price from the button's data attribute
* pass that price into a function that calculates the new total
* and pass the new total into a function that updates the total on the page

All in four easy functions and an event listener! Hopefully this will begin to demonstrate how JavaScript is used to respond to user actions and how functions are used to contain little pieces of functionality that we can re-use.

### Task

Create an array in your script and every time a buy button is clicked, push the title of the product into the array. You might want to consider adding the product title as a data attribute like we did with the price. Then create an element in the HTML that displays the amount of products in the basket and updates every time an add to basket button is clicked. 