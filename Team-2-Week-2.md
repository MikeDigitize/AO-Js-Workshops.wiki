## Arrays

Being able to manipulate arrays quickly and efficiently is an important skill in JavaScript. The language provides a number of tools to traverse and mutate them and to perform operations on the values within them. We're going to look at how to use these tools and what we need to consider when using arrays.

### Task

Take an array of TV shows and write a function that will return your favourites from this array. Imagine the array of TV shows contains hundreds of titles, not just the six given here. The TV shows are stored as objects. The function you write should return your favourites as an array of objects. 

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

So from the above task and data, a few initial observations:

* The array contains hundreds of tv shows
* There are a number of keys we can use to search for titles (title, id, unique)
* We'd probably want to pass in an array of items to search for
* Would we want to also pass in the tv shows array into our function so that we could in future re-use it to search againts arrays of other titles - films, documentaries etc?
* Can it be flexible enough so it returns multiple titles from a single search (search via ratings?)

Always make / ask these type of observations / questions before beginning a piece of work like this. 

The rest of this workshop is based on one approach to solving the task. That doesn't mean it's the only way or even the best way. It's meant to help highlight the thought process behind tackling these scenarios.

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

```

The function takes an array of titles, an array / single target to find and an optional argument of the object key to search against. Firstly the function checks to see if the key has been passed. If not it defaults to "unique." Then it checks to see if the targets to search for is an array or a single target. If it's the latter it wraps it in an array.

Then the function filters the array of titles. It checks against search item against each title to find a match. 

From this approach there are a few things to note. Firstly as we're using filter at the top level, if no searches prove fruitful the function will just return an empty array, which is what we'd want. However, as we're checking the tv titles, title by title, and testing all searched for items against each title, the results we'll get back will be in the order they appear in the array, not on the order passed in the targets array. This order of returned items may or may not be important initially, but might prove harder to unit test.

As this approach checks each title in the array it works well when trying to find multiple titles that meet a single search criteria, such as user rating.

```javascript
getTitles(tvShows, [9.7, 8.8], "userRating");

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

We can also use the new default arguments syntax to further improve it.

```javascript
function getTitles(titles, targets, key = "unique") {
    targets = targets instanceof Array ? targets : [targets];
    return titles.filter(title => targets.find(target => title[key] === target));
}

```

Let's move the line that tests if the search items is an array or single search term into the return statement.

```javascript
function getTitles(titles, targets, key = "unique") {
    return titles
            .filter(title => (targets instanceof Array ? targets : [targets])
            .find(target => title[key] === target));
}

```

Now let's write some unit tests for our function.

```javascript
describe("Find titles test", function() {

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

it("Should search for one title and return an array of one title", function() {
	titles = ["Marvel: Agents of Shield"];
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(results.length).toBe(1);
	expect(results[0].title).toBe("Marvel: Agents of Shield");
});

it("Should search for one title that doesn't exists and return an empty array", function() {
	titles = ["Match of the day"];
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(results.length).toBe(0);
});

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

it("Should search by a single string title", function() {
	titles = "The Sopranos";
	key = "title";
	results = getTitles(tvShows, titles, key);
	expect(getTitles(results, titles, key).length).toBe(1);
	titles = "Dexter";
	expect(getTitles(results, titles, key).length).toBe(0);
});

```

Now let's check our default argument is working by not specifying a key.

```javascript

it("Should search via unique when no key specified", function() {
	titles = ["R6tGEEE3", "R7tGEEE3"];
	expect(getTitles(tvShows, titles).length).toBe(2);
});

it("Should search by user rating when specified", function() {
	titles = 9.7;
	key = "userRating";
	results = getTitles(tvShows, titles, key);
	expect(results.length).toBe(2);
});

``` 

