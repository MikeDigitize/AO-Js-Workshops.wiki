### Recap

In the previous week we looked at creating a function that would return our favourite tv shows from an array of tv titles. We looked at some array methods that are inherited from Array.prototype, specifically 
* forEach
* map
* filter
* find

and looked to use these in our function. It initially looked like this:

```javascript
function getTitles(titles, targets, key) {
    key = key || "unique";
    targets = targets instanceof Array ? targets : [targets];
    return titles.filter(function(title) {
        return targets.find(function(target) {
            return title[key] === target;
        });
    });
}

getTitles(tvShows, ["Breaking Bad", "Dexter", "Game of Thrones"], "title");

```

### Refactoring to ES6

ES6 gives us the new shorthand arrow function syntax which can tidy the above function up somewhat.

```javascript
function getTitles(titles, targets, key) {
    key = key || "unique";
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
