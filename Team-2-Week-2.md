## Arrays

Being able to manipulate arrays quickly and efficiently is an important skill in JavaScript. The language provides a number of tools to traverse and mutate them and to perform operations on the values within them. Let's look at a four useful methods available on every instance of an array.

### Array methods
* forEach
* map
* filter
* find**

** Array.prototype.find is new as of ES6/2015/16 so will need to be [polyfilled](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find) 

These methods all share the same callback argument pattern in which the first argument passed into the callback is the value of the current array item, the second is the index of the current array item and the third is the array itself.

### forEach

The easiest array method to grok. Will simply iterate over an array and run a callback function against each value within the array. Since forEach does not return a new array it cannot be chained with other array methods.

```javascript
var items = ["1", "25", "AO - Let's go!", 23, "21", "7"];
items.forEach(function(item, i) {
    items[i] = parseInt(item);
});
// [1, 25, NaN, 23, 21, 7]

```  

As these array methods all take a callback function they encourage a functional programming style.

```javascript
function log(item) {
    console.log(item);
}
var items = ["1", "25", "AO - Let's go!", 23, "21", "7"];
items.forEach(log);
// ["1", "25", "AO - Let's go!", 23, "21", "7"]

``` 

### Map

Map is very simple. It acts the same as Array.prototype.forEach, i.e. allows you to perform an operation on each item in the array, but with one distinct difference - it returns a new array leaving the original array that's being mapped untouched, whereas forEach does not return anything.

```javascript
var items = ["1", "25", "AO - Let's go!", 23, "21", "7"];
var numbers = items.map(function(item) {
    return parseInt(item);
});
// [1, 25, NaN, 23, 21, 7]

``` 

### Filter

Filter is like map - it also returns a new array. But filter specifically takes a function that contains a condition that returns a true or false value - known as a predicate - and checks each item in the array against this condition. Any array items that return false are filtered out from the returned array.

```javascript
var items = ["1", "25", "AO - Let's go!", 23, "21", "7"];
var numbers = items.map(function(item) {
    return parseInt(item);
}).filter(function(num) {
    return !isNaN(num);
});
// [1, 25, 23, 21, 7]

``` 

Because map and filter both return an array they can be chained together to keep code concise and neat. This can be further refined using ES6 function shorthand.

```javascript
var items = ["1", "25", "AO - Let's go!", 23, "21", "7"];
var numbers = items
                .map(item => parseInt(item))
                .filter(num => !isNaN(num));
```

### Find

Find is a new addition to ECMAScript and simply finds and returns an item if it exists in an array. If the item isn't found it returns undefined.

```javascript
var items = ["1", "25", "AO - Let's go!", 23, "21", "7"];
var numbers = items
                .map(item => parseInt(item))
                .filter(num => !isNaN(num))
                .map(num => num * num)
                .find(num => num === 49);
// 49

```

There are more array methods to learn but these are a good three to start with, not least because they encourage immutability and a functional programming style. Let's try and put these tools to use by doing something practical - let's take a problem of how to interrogate a specific array and try and come up with a solution.

### Task

Take the below array of TV shows and write a function that will return your favourites from this array. If you don't like any I've included, pretend. Imagine this array of TV shows contains hundreds of titles, not just the six below. The TV shows are stored as objects. The function you write should return an array of objects containing your favourites. 

```javascript
var tvShows = [{
    title : "Breaking Bad",
    userRating : 9.7,
    myRating : null,
    id : 0,
    unique: "R5tGEEE3"
}, {
    title : "Dexter",
    userRating : 7.7,
    myRating : null,
    id : 1,
    unique: "R0tGEEE4"
}, {
    title : "Game of Thrones",
    userRating : 8.8,
    myRating : null,
    id : 2,
    unique: "R6tGEEE3"
}, {
    title : "Making a Murderer",
    userRating : 8.1,
    myRating : null,
    id : 3,
    unique: "R8tGEEE3"
}, {
    title : "Marvel: Agents of Shield",
    userRating : 7.8,
    myRating : null,
    id : 4,
    unique: "R7tGEEE3"
}, {
    title : "The Sopranos",
    userRating : 9.7,
    myRating : null,
    id : 5,
    unique: "R9tGEEE3"
}];

```

So before starting, here's a few things to consider from the above task and data:

* The array contains hundreds of tv shows
* There are a number of object keys we can use to search for titles (title, id, unique)
* We'd probably want to pass in either an array of items or a single item to search for
* Would we want to also pass in the tv shows array into our function so that we could in future re-use it to search against arrays of other titles - films, documentaries etc?
* Can it be flexible enough so it returns multiple titles from a single search term (search via ratings for example)?

Making / asking these type of observations / questions before beginning a piece of work like this is really important and helps you plan the best way to approach the problem. The rest of this workshop is based on one approach to solving the task. That doesn't mean it's the only way or even the best way. The workshop is just meant to help highlight the thought process behind tackling these scenarios.

### Solution 1

```javascript
function getTitles(titles, targets, key) {
    key = !key ? "unique" : key;
    targets = targets instanceof Array ? targets : [targets];
    return titles.filter(function(title) {
        return targets.find(function(target) {
            return title[key] === target;
        });
    });
}

getTitles(tvShows, ["Breaking Bad", "Dexter", "Game of Thrones"], "title");
// returns an array of 3 titles

```

The function takes an array of titles, an array of targets / single target to find and an optional argument of a key to search against on each title object. Firstly the function checks to see if the key has been passed as it's optional. If not it defaults to "unique." Then it checks to see if the targets to search for is an array or a single target. If it's the latter it wraps it in an array.

Then the function filters the array of titles. It checks against search item against each title to find a match. 

From this approach there are a few things to note. Firstly as we're using filter at the top level, if no searches prove fruitful the function will just return an empty array, which is what we'd want. However, as we're checking the tv titles, title by title, and testing all searched for items against each title, the results we'll get back will be in the order they appear in the array, not in the order passed in the targets array. Something to bear in mind for later when we set up init tests. Then, and much more importantly, because the filter is ran against the array of tv titles, and there's potentially hundreds of titles in there, if you're searching for unique titles and you find them early on, you'll still have to keep searching through all the remaining titles, which seems very wasteful.

The nice thing about this approach is as it checks each title in the array regardless of whether a match has already been found it works well when trying to find multiple titles that meet a single search criteria, such as via user rating.

```javascript
getTitles(tvShows, [9.7, 8.8], "userRating");
// returns all titles with a user rating of 9.7 or 8.8

```

### Refactoring to ES6

ES6 gives us the new shorthand arrow function syntax which can tidy the above function up somewhat.

```javascript
function getTitles(titles, targets, key) {
    key = !key ? "unique" : key;
    targets = targets instanceof Array ? targets : [targets];
    return titles.filter(title => targets.find(target => title[key] === target));
}

```

We can also use the new default arguments syntax to further improve it and move each array method on to its own line for readability.

```javascript
function getTitles(titles, targets, key = "unique") {
    targets = targets instanceof Array ? targets : [targets];
    return titles
            .filter(title => targets
            .find(target => target === title[key]));
}

```

### Unit testing

Now let's write some unit tests for our function.

```javascript
describe("Get titles function tests", function() {

        // variables to use in each test
	var titles;
	var key;
	var results;

        // tests go here

});

```

Let's first test that we get an array of the expected length back when we search.

```javascript
it("Should search for three titles and return an array of three titles", function() {
	titles = ["Breaking Bad", "Dexter", "Game of Thrones"];
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(results.length).toBe(3);
});

// PASS

it("Should search for one title and return an array of one title", function() {
	titles = ["Marvel: Agents of Shield"];
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(results.length).toBe(1);
	expect(results[0].title).toBe("Marvel: Agents of Shield");
});

// PASS

it("Should search for one title that doesn't exist and return an empty array", function() {
	titles = ["Match of the day"];
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(results.length).toBe(0);
});

// PASS

```

Now let's test we can search via an array or single search term

```javascript

it("Should search by array of titles", function() {
	titles = ["Marvel: Agents of Shield", "Making a Murderer"];
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(getTitles(results, titles, key).length).toBe(2);
	titles = ["Breaking Bad", "Dexter", "Making a Murderer"];
	expect(getTitles(results, titles, key).length).toBe(1);
	titles = ["Dexter"];
	expect(getTitles(results, titles, key).length).toBe(0);
});

// PASS

it("Should search by a non array value title", function() {
	titles = "The Sopranos";
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(getTitles(results, titles, key).length).toBe(1);
	titles = "Dexter";
	expect(getTitles(results, titles, key).length).toBe(0);
});

// PASS

```

Now let's check our default argument is working by not specifying a key.

```javascript

it("Should search via unique when no key specified", function() {
	titles = ["R6tGEEE3", "R7tGEEE3"];
	expect(getTitles(tvShows, titles).length).toBe(2);
});

// PASS

it("Should search by user rating when specified", function() {
	titles = 9.7;
	key = "userRating";
	results = getTitles(tvShows, titles, key);
	expect(results.length).toBe(2);
});

// PASS

``` 

### Drawbacks

All the above tests pass fine. But we haven't tested if what's in the returned array is what we expect to be returned yet, so let's try doing that.

```javascript
it("Should search for three titles and return an array of three titles", function() {
	titles = ["Breaking Bad", "Dexter", "Game of Thrones"];
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(results.length).toBe(3);
	expect(results[0].title).toBe("Breaking Bad");
	expect(results[1].title).toBe("Dexter");
	expect(results[2].title).toBe("Game of Thrones");
});

// FAIL

```

But alas this is where our tests fail. As highlighted earlier, our function will find the titles that match the search terms but as it checks all titles one by one against all search terms, it will send them back in the order they appear in the titles array, not in the order we searched for.

The problem with this approach beyond that is that if we're searching based on a unique property such as title, once we've found those within the titles array, we don't need to check any further. The way our function works is it will check against each title regardless, which could prove costly if we're searching a large array, particularly if it's happening repeatedly.

### Refactoring the function

Let's look at how we could refactor the function to be more efficient when searching for unique values in the titles array.

```javascript
function getTitles(titles, targets, key = "unique") {
    return (targets instanceof Array ? targets : [targets])
        .map(target => titles
        .find(title => title[key] === target))
        .filter(title => typeof title !== "undefined");
}

```

So now we're taking each searched value one by one and searching the titles array for a match. As soon as it finds one it will move on to the next search term, greatly reducing the overheads. At the end it will filter out any non-found searched for items. This also means that it will return results in the order they are specified in the targets array, making the results more easy to test.

```javascript
it("Should search for three titles and return an array of three titles", function() {
	titles = ["Breaking Bad", "Dexter", "Game of Thrones"];
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(results.length).toBe(3);
	expect(results[0].title).toBe("Breaking Bad");
	expect(results[1].title).toBe("Dexter");
	expect(results[2].title).toBe("Game of Thrones");
});

// PASS
```

However one of our earlier tests now fail, as when we're searching for all titles that match a search term, not just a specific one, our newly refactored function only will return one. 

Now we can see that writing a short succinct function to satisfy all requirements of a task is not always easy / possible to do, so what's the solution? 

### Solution

Simple - use both functions. Trying to combine these into one function will make it more difficult to test and maintain. Much better to keep one to find unique instances and one to find multiple instances. We can hang them both off an object for convenience.

```javascript
var findInTitles = {
    unique : function(titles, targets, key = "unique") { 
        return (targets instanceof Array ? targets : [targets])
            .map(target => titles
            .find(title => target === title[key]))
            .filter(title => typeof title !== "undefined");
    },
    multiple : function(titles, targets, key = "userRating") {
        targets = targets instanceof Array ? targets : [targets];
        return titles
            .filter(title => targets
            .find(target => target === title[key]));
    }
};

findInTitles.unique(tvShows, ["Breaking Bad", "Dexter", "Game of Thrones"], "title");
findInTitles.multiple(tvShows, 9.7);

```

Now all our tests pass and we can get an accurate result based on the type of search we're doing.

### Summary

We can write succinct functions to manipulate arrays using their in-built methods, based on the type and format of data they contain. We should always endeavour to keep these functions short, testable and versatile. To do this, before we start writing, we should spend some time first considering the data and how best to interrogate it. But even when an effective way to do that is found we shouldn't stop questioning whether it can be further refined and its performance improved. 
