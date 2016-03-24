### Context and `this`

Context i.e. the value of `this` is defined at runtime, so after the compilation stage and as the code is executed. It points to the owner object of the function that was executed, often referred to as the "call site." Context occurs organically in JavaScript but can also be defined artificially.

#### Locations
Context can be found
* in the global scope
* in a function
* in a method
* in an eval statement

#### The default context rule 

```javascript
function bar() {
  console.log(this.a);  
}
var a = "bar";
bar();  // bar

```

In the above example <code>bar</code> is called in the global scope so the JavaScript interpreter looks for <code>a</code>, and finds it, against the global object. 

##### Caveat!

In strict mode the default context rule is ignored if the scope is global; if that's the case <code>this</code> will be <code>undefined</code>.

#### Object ownership

To get a better appreciation of the default context rule, let's expand upon the above example.

```javascript
function bar() {
  console.log(this.a);
}
var a = "bar";

// create an object `foo`
var foo = {
  a : "foo",
  b : bar
};
foo.b();  // foo

```

Now <code>bar</code> is owned by <code>foo</code> which (fortunately!) also has a property named <code>a</code>. If it didn't have that property <code>bar</code> would log <code>undefined</code>.

#### Event handlers

The DOM automatically binds context of event handlers to the element they are registered on.

```html
<p id="peeTag">Click me!</p>
```

```javascript
function onPeeClick() {
    console.log(this); // <p id="peeTag">Click me!</p>
}
peeTag.addEventListener("click", onPeeClick, false);

```

This is because the event handler gets copied as a method on the element object, which means that the element becomes the owner. 

##### Caveat!

Event handlers context binding doesn't work on inlined event handlers.

```html
<p id="peeTag" onclick="onPeeClick()">Click me!</p>
``` 

Because the above translates to

```javascript
function onclick() {
    onPeeClick();
}

```

meaning context is lost and reverts back to the global scope or, if in strict mode, <code>undefined</code>. 

#### Constructors

Constructor functions assign the context of `this` to the object (instance) they return.

```javascript
function Foo(name) {
    this.name = name;
}

Foo.prototype.sayName = function() {
  return this.name;
};

var foo = new Foo("mike");
foo.sayName();  // mike
foo.name; // mike

```

Now for a potentially confusing scenario regarding constructors, prototypes and POJOs (Plain Old JavaScript Objects).

```javascript
var foo = {};
foo.name = "Foo";
foo.bar = function() {
    console.log(this.name);
}
foo.bar(); // Foo

```

If we go one level deeper and create an object on an object we switch contexts to the child object in any methods attached.

```javascript
foo.foobar = {};
foo.foobar.bar = function() {
    console.log(this.name);
}

foo.foobar.bar(); // undefined

```

But when you're adding a property to a constructor's prototype the context is preserved.

```javascript
function Foo(name) {
    this.name = name;
}
Foo.prototype.bar = function() {
    return this.name;
}
new Foo("Mike").bar(); // Mike 

```

In the above `this` remains pointing to the instance despite being owned by the prototype property.

#### Array methods

Most array methods take a second argument after the callback which sets the context of this within the callback.

```javascript
[1,2,3].map(function(item) {
    return item + this;
}, 100);
// [101, 102, 103]

``` 

### Manually setting context - Call and Apply

On the function constructor's prototype, there are two methods which can explicitly set the context of <code>this</code> on any function - <code>call</code> and <code>apply</code>. They both take as a first argument the context of the function.

```javascript
function foo() {
  return this.bar;
}
var bar = "bar";
var obj = { 
  bar : "foo"
};
foo.call(obj);  // foo

```

They both take precedence over the default context rule.

```javascript
var addTwo = {
    num : 2,
    calc : function(val) {
        return this.num + val;
    }
};
var num = 5;
console.log(addTwo.calc(2));  // 2
console.log(addTwo.calc.call(this, 5)); // 10

```

The difference between the two is in the second argument they take. `call` takes an indefinite list of comma separated values to pass in as arguments into the function, whilst `apply` takes an array of values.

```javascript
function Total(startingValue) {
    this.startingValue = startingValue;
}

Total.prototype.calc = function() {
    var total = this.startingValue;
    for (let i = 0; i < arguments.length; i++) {
        total += arguments[i];
    }
    return total;  
};

var count = new Total(0);
count.calc(1,2,3);  // 6

var startingValue = 10;
count.calc.call(this, 7, 1, 2);  // 20
count.calc.apply(this, [7, 1, 2]); // 20

```