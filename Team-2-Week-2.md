WORK IN PROGRESS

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

These type of observations and questions should always be asked before beginning a piece of work like this.