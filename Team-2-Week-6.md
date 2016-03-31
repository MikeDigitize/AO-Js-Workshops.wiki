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

As both `splice` and `slice` take an index

All of the above produce a new array or value, leaving the original data intact. What if we wanted to do a similar thing with objects? 

### Object Assign

