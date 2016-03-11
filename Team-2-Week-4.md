### Arrays continued

Last week we looked at a few array methods inherited from Array.prototype

* forEach
* map
* filter
* find

We saw how they had the same callback argument pattern.

```javascript
[1,2,3].forEach(function(item, index, array) {

}, context);

```

Now let's look at some other useful methods.

### Concat

Concat is a method that concatenates values, including arrays, into a new array. It does not mutate the original array.

```javascript
var nums = [1, 2, 3, 4, 5, 6];
[0].concat(nums, 7, 8, [9, 10]);
// [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

```

Concat flattens a two dimensional array down into a one dimensional array. 

```javascript
var nums = [1, 2, 3, 4, 5, 6];
[0].concat(nums, [7, 8, [9, 10]]);
// [0, 1, 2, 3, 4, 5, 6, 7, 8, Array[2]]

```

If objects are passed as values to concat, it doesn't create new objects when it produces the new array, it retains the reference to the original object.

```javascript
var obj = { a : 1 };
var numbers = [0].concat(obj, 2, 3);
// [0, { a : 1 }, 2, 3]
obj.a = 10;
// [0, { a : 10 }, 2, 3]

```

### Reduce

Reduce is possibly the most powerful of array methods. Whilst others like filter, map and concat return new arrays, reduce can return any type of value. The easiest way to understand reduce is reducing an array of numbers down to a single value.

```javascript
[1, 2, 3, 4, 5, 6].reduce(function(total, num) {
    return total += num;
}, 0);
// 21 

```

Notice how reduce has a slightly modified callback pattern to the previous methods. The first parameter is known as the accumulator and as it accumulates values each time the callback fires. Also, in place of context as a second argument after the callback, reduce takes a starting value. 

```javascript
var startingValue = 0;
[1, 2, 3, 4, 5, 6].reduce(function(accumulator, item, index, array) {
    return accumulator += item;
}, startingValue);
// 21 

```

Whilst reduce is great for reducing numbers down to a single value, we have join that can handle reducing strings.

```javascript
["Reduce", "is", "awesome", "but", "join", "works", "for", "arrays", "of", "strings"].join(" ");
// "Reduce is awesome but join works for arrays of strings"

```

Reduce can easily produce arrays and objects from arrays of values. 

```javascript
var votes = [
	"Angular",
	"RXJS",
	"Angular",
	"React",
	"Ember",
	"React",
	"React",
	"Angular",
	"React",
	"Ember",
	"Ember",
	"React",
	"React",
	"Angular",
	"React",
	"Angular",
	"React",
	"RXJS",
	"Ember",
	"React",
	"React",
	"React",
	"Angular",
	"React",
	"RXJS",
	"Ember",
	"React",
	"Angular"
];

votes.reduce(function(record, vote) {
	if(!record.hasOwnProperty(vote)) {
		record[vote] = 0;
	}
	record[vote]++;
	return record;
}, {});
// Object {Angular: 7, RXJS: 3, React: 13, Ember: 5}

```

### Task

Write a function that returns the sum of two numbers.

Then modify it so:
* it returns the sum of three numbers
* the first argument is an array of numbers
* the first argument may or may not be an array
* there are an unknown amount of numbers and arrays passed in

Some useful methods you could use would be:

```javascript
// test to see if a value is an array
Array.isArray()

// create an array from something that's array like i.e. has a length
Array.from()

// the ES6 spread operator works in the same way as above
function spread(...args) {
    console.log(args);
    // [1, 2, 3]
}
spread(1, 2, 3);

```



