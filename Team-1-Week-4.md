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

Now that we've retrieved all the elements with a class of buy i.e. all our add to basket buttons, we need to tell jQuery to listen for any clicks on the buttons and respond appropriately. Fortunately jQuery has a really simple way of doing this, one which is far less verbose than when using regular JavaScript. This is when we get to see a benefit of functions. We simply pass a function into jQuery for it to call whenever a click occurs, so we re-use the same bit of functionality on every click.

```javascript
// listen for clicks against each buy button
$(".buy").click(function() {
    // do something each time the button is clicked
});

```