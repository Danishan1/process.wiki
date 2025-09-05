# 📌 JavaScript Objects – Concepts

### 🔹 1. What is an Object?

* An **object** is a collection of **key–value pairs**.
* Keys (properties) are strings (or symbols), values can be any type (string, number, array, function, another object, etc.).

```js
const person = {
  name: "Zuber",
  age: 22,
  isStudent: true,
  greet: function () {
    return "Hello, " + this.name;
  }
};
```

---

### 🔹 2. Ways to Create Objects

1. **Object Literal**

```js
const obj = { name: "Aman", age: 25 };
```

2. **Using new Object()**

```js
const obj = new Object();
obj.name = "Sara";
```

3. **Using Constructor Function**

```js
function Person(name, age) {
  this.name = name;
  this.age = age;
}
const p1 = new Person("Rohan", 21);
```

4. **Using Class (ES6)**

```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}
const p2 = new Person("Alia", 20);
```

---

### 🔹 3. Accessing Object Properties

1. **Dot Notation**

```js
console.log(person.name);
```

2. **Bracket Notation** (useful for dynamic keys)

```js
console.log(person["age"]);
```

---

# 📌 Common Functions/Methods for Objects

### 1. **`Object.keys(obj)`**

👉 Returns all keys of an object in an array.

```js
const person = { name: "Zuber", age: 22 };
console.log(Object.keys(person)); // ["name", "age"]
```

---

### 2. **`Object.values(obj)`**

👉 Returns all values of an object in an array.

```js
console.log(Object.values(person)); // ["Zuber", 22]
```

---

### 3. **`Object.entries(obj)`**

👉 Returns key-value pairs in an array of arrays.

```js
console.log(Object.entries(person));
// [["name", "Zuber"], ["age", 22]]
```

---

### 4. **`Object.assign(target, source)`**

👉 Copies properties from one object to another.

```js
const obj1 = { a: 1 };
const obj2 = { b: 2 };
const merged = Object.assign({}, obj1, obj2);
console.log(merged); // { a: 1, b: 2 }
```

---

### 5. **Spread Operator `{ ...obj }`**

👉 Easy way to copy/merge objects.

```js
const obj3 = { ...obj1, ...obj2 };
```

---

### 6. **`Object.freeze(obj)`**

👉 Makes object immutable (cannot add, delete, or update).

```js
const car = { brand: "BMW" };
Object.freeze(car);
car.brand = "Audi"; // ❌ won’t change
console.log(car.brand); // "BMW"
```

---

### 7. **`Object.seal(obj)`**

👉 Prevents adding/removing properties, but allows modification of existing ones.

```js
const car2 = { brand: "Tesla" };
Object.seal(car2);
car2.brand = "Audi"; // ✅ allowed
car2.model = "X"; // ❌ not added
```

---

### 8. **`Object.hasOwnProperty(key)`**

👉 Checks if object has a property.

```js
console.log(person.hasOwnProperty("age")); // true
```

---

### 9. **Looping Through Objects**

* Using `for...in`:

```js
for (let key in person) {
  console.log(key, person[key]);
}
```

* Using `Object.entries`:

```js
Object.entries(person).forEach(([key, value]) => {
  console.log(key, value);
});
```

---

### 10. **`this` inside Objects**

👉 Refers to the object itself.

```js
const user = {
  name: "Zuber",
  greet() {
    return "Hello, " + this.name;
  }
};
console.log(user.greet()); // Hello, Zuber
```

---

# 📌 Summary of Important Object Functions

* `Object.keys()` → get all keys
* `Object.values()` → get all values
* `Object.entries()` → get \[key, value] pairs
* `Object.assign()` / spread `{...}` → merge objects
* `Object.freeze()` → lock object (read-only)
* `Object.seal()` → allow modify but no add/remove
* `Object.hasOwnProperty()` → check key existence
* `for...in` & `Object.entries()` → loop through objects

---

# Detailed Practice Questions – Objects in JavaScript with React

## Set 1 – Basics

1. Create an object `person` with properties `name`, `age`, and `city`. Write a React component that displays the details of the object inside `<p>` tags.
2. Create an object `student` with properties `rollNo`, `name`, and `marks`. Access one property using dot notation and another using bracket notation, then render both in JSX.
3. Create a `user` object with properties `id`, `username`, and `email`. Use `Object.keys(user)` to get all the keys and display them as a list in React using `map()`.
4. Create the same `user` object. This time, use `Object.values(user)` to get all values and render them as a list in React.
5. Create a `profile` object with properties `name`, `age`, and `profession`. Use `Object.entries(profile)` to get both keys and values. Render them in a table where the first column is the property name and the second column is the value.

---

## Set 2 – Intermediate

6. Create two objects: `user = { name: "Aman" }` and `address = { city: "Delhi", country: "India" }`. Merge them into a single object using the spread operator and display the merged object’s properties in a React component.
7. Create an object `car = { brand: "BMW", model: "X5" }`. Use `Object.freeze(car)` and then try to update the `brand` property. Display the result in a React component and explain why the value does not change.
8. Create an object `book = { title: "JS Basics", price: 200 }`. Use `Object.seal(book)`. Try updating the `price` and adding a new property `author`. Display the final object in React.
9. Create an object `settings = { theme: "dark", notifications: true }`. In a React component, check if the object has a property `theme` using `hasOwnProperty()`. Display either “Theme exists” or “Theme does not exist”.
10. Create an object `student = { id: 1, name: "Rohit", marks: 85 }`. Use a `for...in` loop to iterate through the object’s properties and display them in React using `<li>` elements.

---

## Set 3 – Advanced

11. Create an array of objects `products = [{id:1, name:"Laptop", price:50000}, {id:2, name:"Phone", price:20000}]`. Use `map()` in React to display each product in a styled card component.
12. Write a function `getTopScorer` that takes an object like `scores = { Aman: 80, Rohit: 95, Priya: 90 }` and returns the student with the highest score. Display the result in a React component.
13. Create an object `employee = { name: "Neha", greet() { return "Hello " + this.name; } }`. Call the `greet()` method and display the returned string inside a React component.
14. Create two objects `obj1 = { a: 1 }` and `obj2 = { b: 2 }`. Use `Object.assign()` to merge them into a new object. Display the original objects and the merged object in a React component.
15. Create a state object `profile = { name: "Zuber", age: 22, city: "Delhi" }` using `useState`. Add a button in React that updates only the `age` property (increase by 1) without overwriting the entire object.

---

## Set 4 – Mini Projects

16. Create a Todo List where each task is an object `{id, title, completed}`. Render tasks in a list with checkboxes. When a checkbox is clicked, toggle the `completed` property and re-render the updated task list.
17. Create a Student Report Card object:

```js
const student = {
  name: "Aman",
  grades: { math: 85, science: 90, english: 78 }
};
```

Render the student’s name and grades in a table format inside React.
18\. Create a React app with a state object `user = { name: "Sara", email: "sara@example.com", phone: "1234567890" }`. Add three buttons: “Update Name”, “Update Email”, and “Update Phone”. Each button should update only that specific property of the object inside the state.
19\. Create a `user` object and use `Object.entries(user)` to display its properties in a React table. Each row should contain the property name and its value.
20\. Create a Settings Panel with a state object:

```js
const settings = { darkMode: true, notifications: false };
```

Render two checkboxes (for dark mode and notifications). When toggled, update the respective property inside the state object and display the updated settings.


