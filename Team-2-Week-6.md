### Arrays continued (and some objects!)

In previous sessions we looked at various array methods that enforce immutability:
* map
* reduce
* filter

When removing items from an array we can use `filter` but by nature filter iterates over each item in the array which could potentially be expensive on large arrays. To get around this we have two other methods from `Array.prototype` - `splice` and `slice`.

### Slice and splice

The difference between the two is that `splice` is destructive whereas other `slice` is not.

```javascript
var arr = [1,2,3,4,5];
var arr2 = arr.splice(0,2);

// arr [3,4,5]
// arr2 [1,2]
```

`splice` takes a start index and the amount of items to remove from this point, removing those items from the array, producing a new one with the spliced values in the process.

```javascript
var arr = [1,2,3,4,5];
var arr2 = arr.slice(0,2);

// arr [1,2,3,4,5]
// arr2 [1,2]
```

`slice` is slightly different and takes a start index and end index and removes items between these. `slice` leaves the original array intact so is seen as not destructive.

The other difference between the two is that `splice` can take additional parameters to insert in place of the spliced values.

```javascript
var arr = [1,2,3,4,5];
var arr2 = arr.splice(0,2, "Some numbers", "starting from 3");

// arr ["Some numbers", "starting from 3", 3, 4, 5]
// arr2 [1,2]
```

### indexOf

`indexOf` is another method that we can use as an alternative to `filter` depending on the use case. `indexOf` simply returns the index of an item in an array. If the item is not found `indexOf` returns -1.

```javascript
var arr = [1,2,3,4,5];
var index = arr.indexOf(5); // 4
```

As both `splice` and `slice` take an index it can be used in conjunction with either of those.

```javascript
var arr = [1,2,3,4,5];
arr.splice(arr.indexOf(2), 1);
// [1,3,4,5] 
```

### Push

Another mutating method from `Array.prototype` is `push` which simply adds value(s) to the end of an array.

```javascript
var arr = [1,2,3];
arr.push(4, 5);
// [1,2,3,4,5]

```

### Task

So now we have a good understanding of the toolkit JavaScript provides with arrays, let's try and put those things to use by creating a simple pub sub object. A pub sub is an object of some description that allows you to subscribe callback functions to custom events and then publish custom events which trigger these callbacks, passing data in in the process. 

```javascript
PubSub.subscribe("myCustomEvent", data => console.log("event fired", data));
PubSub.publish("myCustomEvent", "Some data");
// "event fired", "Some data"
```

A pub sub also should have the ability to unsubscribe from an event. `redux` has a nice way of handling this unsubscribe functionality by returning an unsubscribe function from its subscribe method.

```javascript
var unsub = PubSub.subscribe("myCustomEvent", data => console.log("event fired", data));
PubSub.publish("myCustomEvent", "Some data");
// "event fired", "Some data"
unsub(); // unsubscribe
PubSub.publish("myCustomEvent", "Some data");
// *tumbleweed*

```

#### Prerequisites 

Here's a few useful things to know.

### ES6 Object shorthand
```javascript
// ES5
var obj = {
    meth : function() {}
} 

// ES6
var obj = {
    meth(){}
}

// ES5
var someValue = "blah";
var obj = {
    someValue : someValue
}

// ES6
var someValue = "blah";
var obj = {
    someValue
}

```

#### Checking if an object has a property

```javascript
var someValue = "blah";
var obj = {
    someValue
}
obj.hasOwnProperty("someValue"); // true

```

#### Deleting a property
```javascript
var someValue = "blah";
var obj = {
    someValue
}
delete obj.someValue

```

Remember if you are using an object for your pub sub that, particularly after last week's session(!), you also should be able to use `this` internally to get access to its properties. With your knowledge of how context is set within array methods and how fat arrows affect context you should be able to incorporate `this` in your pub sub to good effect! 
