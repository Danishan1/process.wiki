
# 📌 Arrays in JavaScript

### 👉 What is an Array?

* An **Array** is a collection of values stored in a single variable.
* Values can be numbers, strings, objects, or even other arrays.

```js
let fruits = ["Apple", "Banana", "Mango"];
```

---

## 🔹 Common Array Methods (Functions)

I’ll list the **most important ones** with **examples**.

---

### 1. **push()**

👉 Adds element at the **end** of the array.

```js
let fruits = ["Apple", "Banana"];
fruits.push("Mango");
console.log(fruits); // ["Apple", "Banana", "Mango"]
```

---

### 2. **pop()**

👉 Removes element from the **end** of the array.

```js
let fruits = ["Apple", "Banana", "Mango"];
fruits.pop();
console.log(fruits); // ["Apple", "Banana"]
```

---

### 3. **unshift()**

👉 Adds element at the **beginning** of the array.

```js
let fruits = ["Banana", "Mango"];
fruits.unshift("Apple");
console.log(fruits); // ["Apple", "Banana", "Mango"]
```

---

### 4. **shift()**

👉 Removes element from the **beginning** of the array.

```js
let fruits = ["Apple", "Banana", "Mango"];
fruits.shift();
console.log(fruits); // ["Banana", "Mango"]
```

---

### 5. **length**

👉 Gives total number of elements in array.

```js
let fruits = ["Apple", "Banana", "Mango"];
console.log(fruits.length); // 3
```

---

### 6. **indexOf()**

👉 Finds the index (position) of an element.

```js
let fruits = ["Apple", "Banana", "Mango"];
console.log(fruits.indexOf("Banana")); // 1
```

---

### 7. **includes()**

👉 Checks if an element exists in array.

```js
let fruits = ["Apple", "Banana", "Mango"];
console.log(fruits.includes("Banana")); // true
```

---

### 8. **concat()**

👉 Joins two arrays.

```js
let arr1 = [1, 2];
let arr2 = [3, 4];
let combined = arr1.concat(arr2);
console.log(combined); // [1, 2, 3, 4]
```

---

### 9. **slice()**

👉 Returns a **copy** of a portion of array.

```js
let fruits = ["Apple", "Banana", "Mango", "Orange"];
console.log(fruits.slice(1, 3)); // ["Banana", "Mango"]
```

---

### 10. **splice()**

👉 Adds/Removes items from array.

```js
let fruits = ["Apple", "Banana", "Mango"];
fruits.splice(1, 1, "Orange"); 
console.log(fruits); // ["Apple", "Orange", "Mango"]
```

---

### 11. **forEach()**

👉 Loops through array.

```js
let fruits = ["Apple", "Banana", "Mango"];
fruits.forEach((fruit) => console.log(fruit));
```

---

### 12. **map()**

👉 Creates a new array by applying function to each element.

```js
let numbers = [1, 2, 3];
let doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6]
```

---

### 13. **filter()**

👉 Creates new array with elements that match condition.

```js
let numbers = [1, 2, 3, 4, 5];
let even = numbers.filter(num => num % 2 === 0);
console.log(even); // [2, 4]
```

---

### 14. **reduce()**

👉 Reduces array to a single value.

```js
let numbers = [1, 2, 3, 4];
let sum = numbers.reduce((total, num) => total + num, 0);
console.log(sum); // 10
```

---

### 15. **sort()**

👉 Sorts elements.

```js
let fruits = ["Mango", "Apple", "Banana"];
fruits.sort();
console.log(fruits); // ["Apple", "Banana", "Mango"]
```

---

### 16. **reverse()**

👉 Reverses array order.

```js
let fruits = ["Apple", "Banana", "Mango"];
fruits.reverse();
console.log(fruits); // ["Mango", "Banana", "Apple"]
```

---

## 📌 Array Practice Questions (React Use Cases)

---

### 1. **Render a List of Items**

* Create an array of fruits:

  ```js
  ["Apple", "Banana", "Mango", "Orange"]
  ```
* Use `map()` in React to display them inside an `<ul>`.

---

### 2. **Dynamic Cards**

* Create an array of user objects:

  ```js
  [
    { name: "Zuber", age: 22 },
    { name: "Aman", age: 25 },
    { name: "Sara", age: 20 }
  ]
  ```
* Display each user inside a **card** with `name` and `age`.

---

### 3. **Filter Example**

* Create an array of numbers ` [1, 2, 3, 4, 5, 6]`.
* Show **only even numbers** in the UI using `filter()`.

---

### 4. **Search in Array**

* Create an array of movie names.
* Add an `<input>` field.
* When user types, show only movies that **include** that text.

---

### 5. **Add New Item**

* Create an array of tasks `["Learn React", "Build Project"]`.
* Show them in a list.
* Add a button **"Add Task"** → when clicked, add a new task `"Practice Arrays"` to the list using `push()` (or spread operator).

---

### 6. **Remove Item**

* Create a list of items using an array.
* Beside each item, add a **"Delete"** button.
* When clicked, remove that item from the array using `filter()`.

---

### 7. **Sort Example**

* Create an array of names: `["Rohan", "Zuber", "Aman", "Sara"]`.
* Add a button **"Sort Names"**.
* When clicked, sort the names alphabetically and update the UI.

---

### 8. **Reverse Example**

* Create an array of numbers `[1, 2, 3, 4, 5]`.
* Display them in the UI.
* Add a button **"Reverse"** → When clicked, reverse the array and display.

---

### 9. **Reduce Example**

* Create an array of prices `[100, 200, 300, 400]`.
* Use `reduce()` to calculate the total.
* Show the result in the UI:

  ```
  Total: 1000
  ```

---

### 10. **Mini Project: Todo List**

* Start with an empty array.
* Add an `<input>` + button **"Add"**.
* When user types and clicks Add → insert item into array.
* Show all items below with a **Delete button**.
* Bonus: Add a **"Clear All"** button that empties the array.



# 📌 More React Array Practice Questions (Set - 2)

### 11. **Conditional Styling in a List**

* Create an array of scores:

  ```js
  [45, 80, 32, 95, 60]
  ```
* Render them in a list.
* If score ≥ 50 → text should be **green**.
* If score < 50 → text should be **red**.

---

### 12. **Unique Values**

* Create an array with duplicate values:

  ```js
  ["React", "JS", "React", "CSS", "JS"]
  ```
* Remove duplicates using `filter()` or `Set`.
* Display unique skills in JSX.

---

### 13. **Find in Array**

* Create an array of users:

  ```js
  [
    { id: 1, name: "Zuber" },
    { id: 2, name: "Aman" },
    { id: 3, name: "Sara" }
  ]
  ```
* Create an `<input>` to enter an `id`.
* On button click → find the user with that id and display their name.

---

### 14. **Pagination with Slice**

* Create an array of 20 numbers `[1…20]`.
* Show only 5 numbers at a time (page 1 → 1-5, page 2 → 6-10).
* Add **Next** and **Previous** buttons to change the page using `slice()`.

---

### 15. **Toggle Completed in Todo**

* Create a todo array like:

  ```js
  [
    { id: 1, task: "Learn React", completed: false },
    { id: 2, task: "Practice JS", completed: true }
  ]
  ```
* Show tasks with a checkbox.
* When checkbox is clicked → toggle `completed`.
* If completed → show task with a line-through style.

---

### 16. **Chaining Map + Filter**

* Create an array of numbers `[1, 2, 3, 4, 5, 6, 7, 8, 9]`.
* Show only even numbers, but doubled.
* Output → `[4, 8, 12, 16]`.

---

### 17. **Sort Objects**

* Create an array of products:

  ```js
  [
    { name: "Laptop", price: 800 },
    { name: "Phone", price: 500 },
    { name: "Tablet", price: 300 }
  ]
  ```
* Add a button **"Sort by Price"**.
* When clicked, sort products from lowest → highest price.

---

### 18. **Group by Category**

* Create an array of items:

  ```js
  [
    { name: "Shirt", category: "Clothes" },
    { name: "Pants", category: "Clothes" },
    { name: "Apple", category: "Fruits" },
    { name: "Banana", category: "Fruits" }
  ]
  ```
* Group them by category and display like:

  ```
  Clothes:
   - Shirt
   - Pants
  Fruits:
   - Apple
   - Banana
  ```

---

### 19. **Shuffle an Array**

* Create an array of numbers `[1,2,3,4,5]`.
* Add a button **"Shuffle"** → when clicked, randomize the order and update the UI.

---

### 20. **Mini Project – Shopping Cart**

* Create a product array:

  ```js
  [
    { id: 1, name: "Shoes", price: 120 },
    { id: 2, name: "Bag", price: 80 },
    { id: 3, name: "Watch", price: 200 }
  ]
  ```
* Render all products with an **"Add to Cart"** button.
* When clicked → add product to a cart array.
* Show the cart items and total price (using `reduce()`).

---

# 📌 React Array Practice – Intermediate Level

### 21. **Selectable List**

* You have an array of colors:

  ```js
  ["Red", "Green", "Blue", "Yellow"]
  ```
* Display them as buttons.
* When a button is clicked → show `"You selected: Green"` (or whichever).

---

### 22. **Toggle Favorite Items**

* You have an array of songs:

  ```js
  ["Song A", "Song B", "Song C"]
  ```
* Display them in a list with a **heart icon ❤️** beside each.
* When clicked, toggle between **favorite / not favorite**.

---

### 23. **Live Search Filter**

* You have an array of book titles.
* Add a search input.
* As user types → show only books that **match** the search text (case insensitive).

---

### 24. **Sorting with Toggle**

* You have an array of student names.
* Add a button **"Sort A-Z / Z-A"**.
* Clicking should toggle between ascending and descending order.

---

### 25. **Table with Array of Objects**

* You have an array of users:

  ```js
  [
    { name: "Zuber", age: 22, city: "Delhi" },
    { name: "Sara", age: 20, city: "Mumbai" },
    { name: "Aman", age: 25, city: "Pune" }
  ]
  ```
* Render them in a **table** with columns (Name | Age | City).

---

### 26. **Remove Multiple Items**

* You have an array of numbers `[10, 20, 30, 40, 50]`.
* Display them with checkboxes.
* Select multiple numbers → click **"Delete Selected"** → remove them from array.

---

### 27. **Highlight Search Term**

* You have an array of sentences.
* Add a search input.
* When user types → highlight the matching word inside the text.

---

### 28. **Paginated Product List**

* You have an array of 30 product names.
* Show 5 products per page.
* Add **Next / Previous** buttons for pagination.

---

### 29. **Expandable List Items**

* You have an FAQ array:

  ```js
  [
    { q: "What is React?", a: "React is a JS library" },
    { q: "What is JSX?", a: "JSX is JavaScript + XML" }
  ]
  ```
* Show only questions.
* When clicked → expand and show the answer.

---

### 30. **Mini Project – Playlist Manager** 🎶

* Start with an empty playlist array.
* Add an input box + **"Add Song"** button → adds song to playlist.
* Show all songs with **Delete** and **Move Up / Move Down** buttons.
* Bonus: Prevent duplicate songs.

---


# 📌 React Array Practice – Advanced Level

### 31. **Editable List**

* You have an array of tasks.
* Each task has a **"Edit"** button → clicking it turns the text into an `<input>`.
* On pressing Enter → update the task in the array.

---

### 32. **Nested Arrays (Categories & Items)**

* You have an array of categories with items:

  ```js
  [
    { category: "Fruits", items: ["Apple", "Mango", "Banana"] },
    { category: "Veggies", items: ["Carrot", "Potato"] }
  ]
  ```
* Display them grouped by category.
* Add a button → **Add new item** under each category.

---

### 33. **Drag & Drop Reordering**

* You have an array of tasks.
* Allow user to **drag & reorder** the tasks (using `react-beautiful-dnd` or native drag/drop).

---

### 34. **Multi-Field Search**

* You have an array of user objects:

  ```js
  [
    { name: "Aman", city: "Delhi" },
    { name: "Sara", city: "Mumbai" },
    { name: "Rohan", city: "Pune" }
  ]
  ```
* Create a search bar → typing should match **name OR city**.

---

### 35. **Complex Filtering (Checkbox Filters)**

* You have an array of products with categories:

  ```js
  [
    { name: "iPhone", category: "Electronics" },
    { name: "Shoes", category: "Fashion" },
    { name: "Laptop", category: "Electronics" }
  ]
  ```
* Show checkboxes → **Electronics, Fashion**.
* When user selects filters → show only matching products.

---

### 36. **Debounced Search with Array**

* You have an array of movies.
* Implement a **search input with debounce (500ms)** so API-like search doesn’t trigger on every keystroke.

---

### 37. **Infinite Scroll with Array**

* Start with an array of 100 items.
* Display first 10.
* When user scrolls to bottom → load 10 more (like Instagram feed).

---

### 38. **Undo Delete Feature**

* You have a todo list.
* When user deletes a task, show **"Undo"** for 5 seconds.
* If clicked → restore the deleted task to the array.

---

### 39. **Persist Array in Local Storage**

* You have a shopping cart array.
* Save it in **localStorage** whenever updated.
* On page reload → load cart items from localStorage.

---

### 40. **Mini Project – Kanban Board (Trello Clone)**

* Have 3 arrays: `Todo`, `In Progress`, `Done`.
* Display them in 3 columns.
* Allow tasks to move between columns (drag & drop or button).
* Bonus: Save state in localStorage.

