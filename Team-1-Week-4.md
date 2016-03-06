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
Let's take the example of an add to basket button and write something that mimics that functionality. First of all we need to set our JavaScript up so we can respond to a click on the buy buttons. To do this we'll use jQuery. jQuery is a JavaScript library of helper functions that make working with the browser really easy. It's great to use when first starting out.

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

and let's add something to represent the total cost of what we've added to basket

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