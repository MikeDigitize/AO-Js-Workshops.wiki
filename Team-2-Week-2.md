WORK IN PROGRESS

## Arrays

Being able to manipulate arrays quickly and efficiently is an important skill in JavaScript. The language provides a number of tools to traverse and mutate them and to perform operations on the values within them. We're going to look at how to use these tools and what we need to consider when using arrays.

### Task

Take an array of TV shows and write a function that will return your favourites from this array. The TV shows are stored as objects. The function you write should return them as objects. Imagine the array of TV shows contains hundreds of titles, not just the six given here.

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