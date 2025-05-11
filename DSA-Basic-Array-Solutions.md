### **1. Find the Maximum Element in an Array**

**Approach:** Compare each element to the current max.

```js
function findMax(arr) {
  if (arr.length === 0) return null;
  let max = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] > max) {
      max = arr[i];
    }
  }
  return max;
}
```


### **2. Find the Minimum Element in an Array**

**Approach:** Compare each element to the current min.

```js
function findMin(arr) {
  if (arr.length === 0) return null;
  let min = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] < min) {
      min = arr[i];
    }
  }
  return min;
}
```

### **3. Calculate the Sum of All Elements**

**Approach:** Add each element to a sum variable.

```js
function sumArray(arr) {
  let sum = 0;
  for (let i = 0; i < arr.length; i++) {
    sum += arr[i];
  }
  return sum;
}
```

### **4. Reverse an Array**

**Approach:** Push elements from the end into a new array.

```js
function reverseArray(arr) {
  let reversed = [];
  for (let i = arr.length - 1; i >= 0; i--) {
    reversed.push(arr[i]);
  }
  return reversed;
}
```

### **5. Remove Duplicates from an Array**

**Approach:** Add elements to a new array if not already present.

```js
function removeDuplicates(arr) {
  let unique = [];
  for (let i = 0; i < arr.length; i++) {
    let exists = false;
    for (let j = 0; j < unique.length; j++) {
      if (arr[i] === unique[j]) {
        exists = true;
        break;
      }
    }
    if (!exists) {
      unique.push(arr[i]);
    }
  }
  return unique;
}
```

### **6. Find Frequency of Each Element**

**Approach:** Count occurrences using an object.

```js
function frequencyCount(arr) {
  let freq = {};
  for (let i = 0; i < arr.length; i++) {
    let el = arr[i];
    if (freq[el] === undefined) {
      freq[el] = 1;
    } else {
      freq[el]++;
    }
  }
  return freq;
}
```


### **7. Find Second Largest Element**

**Approach:** Find the largest, then the largest element smaller than that.

```js
function secondLargest(arr) {
  if (arr.length < 2) return null;
  let max = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] > max) max = arr[i];
  }
  let secondMax = null;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== max) {
      if (secondMax === null || arr[i] > secondMax) {
        secondMax = arr[i];
      }
    }
  }
  return secondMax;
}
```


### **8. Find Second Smallest Element**

**Approach:** Like second largest, but with smallest values.

```js
function secondSmallest(arr) {
  if (arr.length < 2) return null;
  let min = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] < min) min = arr[i];
  }
  let secondMin = null;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== min) {
      if (secondMin === null || arr[i] < secondMin) {
        secondMin = arr[i];
      }
    }
  }
  return secondMin;
}
```


### **9. Check if Array is Sorted (Asc or Desc)**

**Approach:** Check if every next element is >= or <= the current.

```js
function isSorted(arr) {
  let ascending = true, descending = true;
  for (let i = 0; i < arr.length - 1; i++) {
    if (arr[i] > arr[i + 1]) ascending = false;
    if (arr[i] < arr[i + 1]) descending = false;
  }
  if (ascending) return "Ascending";
  if (descending) return "Descending";
  return "Unsorted";
}
```


### **10. Merge Two Sorted Arrays**

**Approach:** Use two pointers to merge into one sorted array.

```js
function mergeSortedArrays(arr1, arr2) {
  let i = 0, j = 0, result = [];
  while (i < arr1.length && j < arr2.length) {
    if (arr1[i] < arr2[j]) {
      result.push(arr1[i++]);
    } else {
      result.push(arr2[j++]);
    }
  }
  while (i < arr1.length) result.push(arr1[i++]);
  while (j < arr2.length) result.push(arr2[j++]);
  return result;
}
```

### **11. Rotate Array Left by K Positions**

**Approach:** Shift elements left one by one, K times.

```js
function rotateLeft(arr, k) {
  for (let i = 0; i < k; i++) {
    let first = arr[0];
    for (let j = 0; j < arr.length - 1; j++) {
      arr[j] = arr[j + 1];
    }
    arr[arr.length - 1] = first;
  }
  return arr;
}
```


### **12. Rotate Array Right by K Positions**

**Approach:** Move elements to the right one at a time.

```js
function rotateRight(arr, k) {
  for (let i = 0; i < k; i++) {
    let last = arr[arr.length - 1];
    for (let j = arr.length - 1; j > 0; j--) {
      arr[j] = arr[j - 1];
    }
    arr[0] = last;
  }
  return arr;
}
```


### **13. Move All Zeros to End**

**Approach:** Keep non-zero elements in front, fill rest with 0.

```js
function moveZeros(arr) {
  let index = 0;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      arr[index++] = arr[i];
    }
  }
  while (index < arr.length) {
    arr[index++] = 0;
  }
  return arr;
}
```


### **14. Count Even and Odd Elements**

**Approach:** Loop through and count even and odd numbers.

```js
function countEvenOdd(arr) {
  let even = 0, odd = 0;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] % 2 === 0) even++;
    else odd++;
  }
  return { even, odd };
}
```


### **15. Search for an Element (Linear Search)**

**Approach:** Loop through to find the target value.

```js
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) return i;
  }
  return -1;
}
```


### **16. Difference Between Sum of Even and Odd Numbers**

**Approach:** Calculate sum of even numbers and odd numbers separately.

```js
function diffEvenOddSum(arr) {
  let evenSum = 0, oddSum = 0;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] % 2 === 0) evenSum += arr[i];
    else oddSum += arr[i];
  }
  return Math.abs(evenSum - oddSum);
}
```


### **17. Replace Every Element with the Next Greatest**

**Approach:** Traverse from the end, update each element with the greatest so far.

```js
function replaceWithNextGreatest(arr) {
  let n = arr.length;
  let maxFromRight = arr[n - 1];
  arr[n - 1] = -1;

  for (let i = n - 2; i >= 0; i--) {
    let temp = arr[i];
    arr[i] = maxFromRight;
    if (temp > maxFromRight) {
      maxFromRight = temp;
    }
  }
  return arr;
}
```


### **18. Sort an Array (Ascending Order)**

**Approach:** Use simple bubble sort.

```js
function bubbleSort(arr) {
  let n = arr.length;
  for (let i = 0; i < n - 1; i++) {
    for (let j = 0; j < n - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        let temp = arr[j];
        arr[j] = arr[j + 1];
        arr[j + 1] = temp;
      }
    }
  }
  return arr;
}
```

### **19. Find Element Appearing Only Once (All Others Twice)**

**Approach:** XOR of all elements gives the unique one.

```js
function findSingleElement(arr) {
  let result = 0;
  for (let i = 0; i < arr.length; i++) {
    result ^= arr[i];
  }
  return result;
}
```


### **20. Count Occurrences of a Given Element**

**Approach:** Loop and count if it matches the target.

```js
function countOccurrences(arr, target) {
  let count = 0;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      count++;
    }
  }
  return count;
}
```

