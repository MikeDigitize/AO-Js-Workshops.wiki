## Data Types

As of ES6 there are eight different data types in JavaScript - 

* String
* Number
* Boolean
* Undefined
* Null
* Function
* Object
* Symbol (ES6)

### Primitives and Objects

All types, except objects, are known as primitives. All primitive values are immutable (values that are incapable of being changed). When creating a primitive as a type literal - i.e. without the use of its constructor - the primitive simply represents a value of that type in memory, therefore leaving a very small memory footprint. Consider the following:

```javascript
// primitive string
var foo = "foo";
typeof foo === "string";  // true
// primitive number
var bar = 1;
typeof bar === "number";  // true
// primitive boolean
var foobar = true;
typeof foobar === "boolean";  // true

//primitive values
foo;  // foo
bar;  // 1
foobar; // true

// object wrappers around primitive values
// object string
var foo = new String("foo");
typeof foo === "object";  // true
// object number
var bar = new Number(1);
typeof bar === "object";  // true
// object boolean
var foobar = new Boolean(true);
typeof foobar === "object";  // true

// actual object value
foo;  // String { 0: "s", 1: "t", 2: "r", length: 3, [[PrimitiveValue]]: "str" }
bar;  // Number { [[PrimitiveValue]]: 1 }
foobar; // Boolean { [[PrimitiveValue]]: true }

// objects are coerced into primitive values for loose equality checks
foo == "foo"; // true
// but strict equality is type checked
foo === "foo";  // false

// primitives are just simple values
var foo = "foo";
var bar = "foo";
foo == bar; // true
foo === bar;  // true

// constructors are objects
var foo = new Object("foo");
var bar = new Object("foo");
foo == bar; // false
foo === bar;  // false

```

The above demonstrates the difference in resulting value when defining a variable as a literal or via a constructor. As a constructor returns an object, the memory footprint of is obviously larger than that of a primitive. But what if, for example, you had a primitive string that needed access to its length property (on the String prototype)? It wouldn't be unreasonable to assume the string would've needed to be created via its constructor to get access to this property, as a primitive is only the value and doesn't inherit from the constructor. Fortunately this is not the case.

When attempting to access a prototype property on a literal, JavaScript coerces the primitive into an object for the operation, giving temporary access prototypal properties and object-like behaviour. As soon as the operation is completed these properties are garbage collected and the variable is restored to a primitive value. 

```javascript
// primitive
var foo = "foo";
// temporary access to an object property 
foo.length; // 3
// restored to primitive
typeof foo; // string
// set property
foo.bar = "bar";
// primitives are immutable
foo.bar;  // undefined

```

### Null and Undefined

Null and Undefined are both types in JavaScript. The difference between the two is simply a case of implict or explicit declaration. Both are meant to represent a yet to be determined value. However, a null value has to be explicitly declared, it does not occur organically, unlike a value of undefined which is automatically assigned to a variable that is declared but not defined.

```javascript
// foo is declared but its value is yet to be determined
var foo;
foo;  // undefined

// explictly declared that its value is yet to be determined
foo = null;
foo;  // null

```

A common source of confusion between the two comes from the result of the <code>typeof</code> operator when used against them. Pre ES6 Undefined is recognised as a type but Null, due to a bug in the ECMAScript implementation, is interpreted as an object.

```javascript
var foo;
typeof foo === "undefined"; // true

var bar = null;
typeof bar === "object"; // true

```

Pre ES6, null was the only way to declare properties of objects that were yet to be defined.

```javascript
// Pre ES6, a yet to be determined value within an object
var foo = { bar : null };
foo.bar;  // null

// ES6 via object destructuring
var bar;
var foo = { bar };
foo.bar;  // undefined

```

### Variable binding and unbinding

JavaScript is a weakly typed, dynamic language which means that firstly variables do not have to be declared with a specific type and secondly that variables can be rebound from one value (regardless of type) to another.

```javascript
var obj = {};
typeof obj === "object"; // true
obj = function(){};
typeof obj === "function"; // true

```

In JavaScript functions and variables are given names to associate them with the objects or values they represent. The names given are often referred to as identifiers or references. It is important to remember whenever dealing with idenitifiers that they point only at values and not at each other. Consider the following example:

```javascript
var foo = { name : "bar" };
var bar = foo;

bar.name; // bar
foo === bar;  // true

```

It wouldn't be unreasonable after seeing the above to think that <code>bar</code> is a reference to <code>foo</code> as, firstly we assigned <code>bar</code> to <code>foo</code>, secondly it has access to a property on <code>foo</code> and a strict equality check between the two returns true. This isn't the case though. By assigning <code>bar</code> to <code>foo</code> we've just pointed another identifier to wherever the object value of <code>foo</code> is held in memory. Therefore any comparisons between the two are comparing the same value in memory. Consider the following:

```javascript
// re-assign `foo` to a new object
foo = { name : "foo" };

// `bar` still points to the old object
bar.name; // bar
// therefore their values are no longer the same
foo === bar;  // false

```

Assigning the <code>foo</code> identifier to another object in memory does not affect <code>bar</code> which still points to the original value of <code>foo</code>. This may all seem fairly obvious but it's a concept often not fully appreciated and is worth highlighting.

### Mutation

Mutation is similar to but not the same as rebinding. Rebinding affects the identifiers whilst mutation affects the values. Consider the following:

```javascript
var foo = { name : "bar" };
// mutation
foo.name = "foo";
// rebinding
foo = { name : "foo" };

// rebinding
foo = [1, 2, 3];
// mutation
foo.push(4);
// mutation
foo[0] = 0;

```

### Summary

Variables defined as type literals, besides object, are known as primitives. They are represented in memory as their primitive values. Variables defined from a type constructor are objects and are stored in memory as objects. They consequently contain all properties from their constructor's prototype and therefore have a larger memory footprint than primitives. Since primitives can still temporarily access properties on their type constructor's prototype they are nearly always the preferable choice when defining variables over their constructor counterparts. When pointing a variable at another, the identifier points to its value, not to the reference itself.

## Constructor vs Literal

### Arrays
```javascript
var foo = new Array(); // constructor
var bar = [];  // literal

```

#### Difference?
```javascript
// constructor - inconsistent API
foo = new Array(100);   // creates array with 100 undefined values
foo = new Array(1,2,3); // creates an array with three values - 1,2,3

// literal - consistent API
bar = [100];    // creates an array with one value of 100
bar = [1,2,3];  // creates an array with three values - 1,2,3

```

### Object
```javascript
foo = new Object();
bar = {};

```

#### Difference?
```javascript
// literal is better because you can define properties?
bar = { 
    cantDoThisWithConstructor : false 
};

// no, you can also with constructor, but it's more verbose and less readable
foo = new Object({
    canDoThisWithConstructor : true 
});

```

### Function
```javascript
// ...don't ask
bar = new Function(["iAmArgument", "imAnother"], "return iAmArgument + ' ' + imAnother");
bar("This is", "not good"); // This is not good
function bar(){
}

```

#### Difference?
```javascript
// Function constructor means:
// no lexical scope
// no access to globals
// uses eval
// kill with fire

// literal is literally infinitely better in a figurative way
function foo(iAmArgument, imAnother) {
    return `${iAmArgument} ${imAnother}`;
}

```

### RegExp
```javascript
// literal
foo = /\d/;
foo.test("try1");   // true

// constructor
// extra escape needed - point dropped
bar = new RegExp("\\d");
bar.test("try1");   // true

```

#### Difference?
```javascript
// dynamic arguments - point gained
var foobar = "foobar";
bar = new RegExp(foobar);
bar.test("foobario");   // true

```

### Date
There's no Date literal which is understandable due to number of Date constructor argument variations.

```javascript
// constructor 
var date = new Date(2016, 1, 21);
// headsup: months - not day or year - is index based
// so the above is Sun Feb 21 2016 00:00:00 GMT+0000 (GMT Standard Time)
// not Sun Jan 21 2016 00:00:00 GMT+0000 (GMT Standard Time)
// beware JavaScript's inconsistencies!

```

### Strings
```javascript
// constructor
foo = new String("foo");
bar = "bar";

```

#### Difference?
```javascript
foo = new String("foo");
foo;    // foo is an object and inherits properties from String prototype
foo.length; // 3

// literal
bar = "bar"; // is the literal value "bar"
bar; // and therefore is less of a memory footprint than an object
// but still gets co-erced into an object to access properties from String prototype!
bar.length; 

```

### Number  
Same as string

### Summary
If you need dynamic regular expressions use a constructor, otherwise use a literal!

## Task

The focus of the next session will be on arrays and objects. To warm up for that session, here's an object of football results to use to get you to explore ways to navigate arrays and objects. The results object has two keys - both date strings whose values are also objects and hold the football results from that particular date. Results are stored in an array in the form of an object containing details for team A and team B.

```javascript

var results = {
    "02-01-2016" : {
        results : [{
            teamA : {
                name : "Manchester United",
                goals : 2,
                scorers : ["Rooney", "Martial"],
                booked : ["Rooney", "DeGea", "Carrick"],
                sentOff : [],
                subs : [{ name : "Memphis", replaced : "Rooney", time : 82 }] 
            },
            teamB : {
                name : "Watford",
                goals : 0,
                scorers : [],
                booked : ["Ekstrand", "Deeney"],
                sentOff : [ { name : "Deeney", time : 57 }],
                subs : [
                    { name : "Johnson", replaced : "Britos", time : 58 }, 
                    { name : "Watson", replaced : "Behrami", time : 58 }
                ] 
            }
        }, {
            teamA : {
                name : "Liverpool",
                goals : 1,
                scorers : ["Sturridge"],
                booked : ["Allen"],
                sentOff : [],
                subs : [{ name : "Benteke", replaced : "Sturridge", time : 65 }] 
            },
            teamB : {
                name : "Chelsea",
                goals : 1,
                scorers : ["Costa", "Costa"],
                booked : ["Terry", "Costa", "Mikel"],
                sentOff : [ { name : "Costa", time : 67 }],
                subs : [{ name : "Mikel", replaced : "Willian", time : 71 }] 
            }
        }]
    },
    "03-01-2016" : {
        results : [{
            teamA : {
                name : "Manchester City",
                goals : 3,
                scorers : ["Aguero", "Aguero", "Aguero"],
                booked : ["Hart"],
                sentOff : [],
                subs : [{ name : "Bony", replaced : "Aguero", time : 70 }] 
            },
            teamB : {
                name : "Newcastle",
                goals : 0,
                scorers : [],
                booked : ["Collocini", "Cisse", "Perez"],
                sentOff : [ 
                    { name : "Collocini", time : 34 },
                    { name : "Krul", time : 55 }
                ],
                subs : [{ name : "Elliot", replaced : "Sissoko", time : 34 }] 
            }
        }, {
            teamA : {
                name : "Leicester",
                goals : 1,
                scorers : ["Vardy"],
                booked : [],
                sentOff : [],
                subs : [{ name : "Marrez", replaced : "Ulloa", time : 56 }] 
            },
            teamB : {
                name : "Arsenal",
                goals : 0,
                scorers : [],
                booked : ["Cech"],
                sentOff : [],
                subs : [
                    { name : "Ramsey", replaced : "Ozil", time : 71 },
                    { name : "Sanchez", replaced : "Giroud", time : 71 }
                ] 
            }
        }]
    }
};

```
Try and find a way to navigate through this object, creating an array of result summaries including teams competing, score and scorers and anything else you'd like to include. You might want to store a summary as an object in the array and hang the summary details off the object.

```javascript
// e.g.
{ 
    game : "Man utd vs Liverpool",
    score : "1-1",
    scorers : [Array of scorers]
}

```