### Practical Session

In previous sessions we looked at various array methods that enforce immutability:
* map
* reduce
* filter

When removing items from an array we can use `filter` but by nature filter iterates over each item in the array which could potentially be expensive on large arrays. To get around this we have two other methods from `Array.prototype` - `splice` and `slice`.

The difference between the two is that `splice`is destructive whereas other `slice` is not.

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

### Task

So now we have a good understanding of the toolkit JavaScript provides with arrays, let's try and put those things to use by creating a simple pub sub object. A pub sub is an object of some description that allows you to subscribe callback functions to custom events and then publish custom events, passing data in in the process. 

```javascript
PubSub.subscribe("myCustomEvent", data => console.log("event fired", data));
PubSub.publish("myCustomEvent", "Some data");
// "event fired", "Some data"
```

A pub sub also should have the ability to unsubscribe from an event. Redux has a nice way of handling this by returning an unsubscribe function from its subscribe method.

```javascript
var unsub = PubSub.subscribe("myCustomEvent", data => console.log("event fired", data));
PubSub.publish("myCustomEvent", "Some data");
// "event fired", "Some data"
unsub(); // unsubscribe
PubSub.publish("myCustomEvent", "Some data");
// *tumbleweed*

```

#### Prerequisites 

Here's a few useful things to be aware of.
