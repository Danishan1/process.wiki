
### 📌 React Practice Questions (Beginner Level)

1. **Function Components**

   * Create a React functional component called `Greeting` that returns:

     ```
     Hello, React Learner! 🚀
     ```

2. **Export & Import**

   * Make two files:

     * `Message.js` → Export a function component `Message` that shows:

       ```
       Welcome to React Practice!
       ```
     * `App.js` → Import and use `Message` inside the main App component.

3. **Inline Styling**

   * Create a `Heading` component that renders:

     ```
     React Practice Zone
     ```

     * Text color should be **blue**.
     * Font size should be **30px**.

4. **External CSS**

   * Create a `Button` component that shows a button with text:

     ```
     Click Me
     ```

     * Style it with external CSS (background: green, color: white, padding: 10px, border-radius: 5px).
     * Import the CSS file into your component.

5. **Dynamic Injection**

   * Inside `App.js`, declare a variable:

     ```js
     let username = "Zuber";
     ```

     * Display it in JSX like:

       ```
       Hello, Zuber 👋
       ```

6. **Basic JS in JSX**

   * In `App.js`, write:

     ```js
     let a = 5, b = 10;
     ```

     * Display the result of `a + b` in JSX like:

       ```
       Sum of 5 and 10 is 15
       ```

## ✅ React Practice (Set 2)

7. **Mini Challenge 🎯**

   * Create a `ProfileCard` component with:

     * A heading with your **name** (using variable injection).
     * A short description (e.g., `"I am learning React!"`).
     * A styled button that says **"Follow"**.

8. **Props Basics**

   * Create a component `Welcome` that accepts a prop `name`.
   * Display:

     ```
     Welcome, <name>!
     ```

   Example: if `name="Zuber"`, it should render → `Welcome, Zuber!`

---

9. **Multiple Props**

   * Create a component `Book` that accepts two props: `title` and `author`.
   * Render them like:

     ```
     Book: The Alchemist | Author: Paulo Coelho
     ```

---

10. **Conditional Rendering**

* Create a component `LoginStatus` with a variable `isLoggedIn = true;`
* If `true` → show `"Welcome back!"`
* If `false` → show `"Please log in."`

---

11. **Rendering Lists**

* Create a component `FruitList`.
* Declare an array:

  ```js
  let fruits = ["Apple", "Banana", "Mango"];
  ```
* Render them as a list inside `<ul>`.

---

12. **Button Click Function**

* Create a button that says **"Click Me"**.
* On clicking, it should run a function that shows an **alert message**:

  ```
  Button was clicked!
  ```

---

13. **Counter Component** (basic useState intro)

* Create a `Counter` component.
* Show a number starting at 0.
* Add two buttons: **Increment** and **Decrement**.
* Clicking them updates the number.

---

14. **Dynamic Styling**

* Create a component that renders a `<p>` tag with text `"React Styling"`.
* If a variable `isBlue = true`, text color should be **blue**.
* If `false`, text color should be **red**.

---

15. **Mini Project Challenge 🎯**

* Build a `TodoItem` component that accepts a prop `task`.
* Display the task with a button **"Done"** beside it.
* Example:

  ```
  ✅ Buy Groceries   [Done]
  ```



## ✅ Solutions – React Practice (Set-1)

### 1. Function Component

```jsx
const Greeting = () => {
  return <h1>Hello, React Learner! 🚀</h1>;
};

export default Greeting;
```

---

### 2. Export & Import

**Message.js**

```jsx
const Message = () => {
  return <p>Welcome to React Practice!</p>;
};

export default Message;
```

**App.js**

```jsx
import Message from "./Message";

const App = () => {
  return (
    <div>
      <Message />
    </div>
  );
};

export default App;
```

---

### 3. Inline Styling

```jsx
const Heading = () => {
  const headingStyle = {
    color: "blue",
    fontSize: "30px"
  };

  return <h2 style={headingStyle}>React Practice Zone</h2>;
};

export default Heading;
```

---

### 4. External CSS

**Button.css**

```css
.my-btn {
  background: green;
  color: white;
  padding: 10px;
  border-radius: 5px;
  border: none;
  cursor: pointer;
}
```

**Button.js**

```jsx
import "./Button.css";

const Button = () => {
  return <button className="my-btn">Click Me</button>;
};

export default Button;
```

---

### 5. Dynamic Injection

```jsx
const App = () => {
  let username = "Zuber";

  return (
    <div>
      <h1>Hello, {username} 👋</h1>
    </div>
  );
};

export default App;
```

---

### 6. Basic JS in JSX

```jsx
const App = () => {
  let a = 5, b = 10;

  return (
    <div>
      <p>Sum of {a} and {b} is {a + b}</p>
    </div>
  );
};

export default App;
```

---

### 7. Mini Challenge (Profile Card)

**ProfileCard.js**

```jsx
import "./ProfileCard.css";

const ProfileCard = () => {
  let name = "Zuber";

  return (
    <div className="card">
      <h2>{name}</h2>
      <p>I am learning React!</p>
      <button>Follow</button>
    </div>
  );
};

export default ProfileCard;
```

**ProfileCard.css**

```css
.card {
  width: 250px;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 10px;
  text-align: center;
  background: #f9f9f9;
}

.card button {
  background: blue;
  color: white;
  border: none;
  padding: 8px 12px;
  margin-top: 10px;
  border-radius: 5px;
  cursor: pointer;
}
```

Nice 🚀 now let’s solve **Set 2** with **arrow function components** (modern React style).

---

## ✅ Solutions – React Practice (Set 2)

---

### 8. **Props Basics**

**Welcome.js**

```jsx
const Welcome = ({ name }) => {
  return <h2>Welcome, {name}!</h2>;
};

export default Welcome;
```

**App.js**

```jsx
import Welcome from "./Welcome";

const App = () => {
  return (
    <div>
      <Welcome name="Zuber" />
    </div>
  );
};

export default App;
```

---

### 9. **Multiple Props**

**Book.js**

```jsx
const Book = ({ title, author }) => {
  return (
    <p>
      Book: {title} | Author: {author}
    </p>
  );
};

export default Book;
```

**App.js**

```jsx
import Book from "./Book";

const App = () => {
  return (
    <div>
      <Book title="The Alchemist" author="Paulo Coelho" />
    </div>
  );
};

export default App;
```

---

### 10. **Conditional Rendering**

```jsx
const LoginStatus = () => {
  let isLoggedIn = true;

  return (
    <div>
      {isLoggedIn ? <h2>Welcome back!</h2> : <h2>Please log in.</h2>}
    </div>
  );
};

export default LoginStatus;
```

---

### 11. **Rendering Lists**

```jsx
const FruitList = () => {
  let fruits = ["Apple", "Banana", "Mango"];

  return (
    <ul>
      {fruits.map((fruit, index) => (
        <li key={index}>{fruit}</li>
      ))}
    </ul>
  );
};

export default FruitList;
```

---

### 12. **Button Click Function**

```jsx
const ClickButton = () => {
  const handleClick = () => {
    alert("Button was clicked!");
  };

  return <button onClick={handleClick}>Click Me</button>;
};

export default ClickButton;
```

---

### 13. **Counter Component (useState)**

👉 This one uses React **state** (`useState`)

```jsx
import { useState } from "react";

const Counter = () => {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
    </div>
  );
};

export default Counter;
```

---

### 14. **Dynamic Styling**

```jsx
const DynamicStyle = () => {
  let isBlue = true;

  const style = {
    color: isBlue ? "blue" : "red",
    fontSize: "20px"
  };

  return <p style={style}>React Styling</p>;
};

export default DynamicStyle;
```

---

### 15. **Mini Project Challenge – TodoItem**

**TodoItem.js**

```jsx
const TodoItem = ({ task }) => {
  return (
    <div style={{ margin: "10px 0" }}>
      ✅ {task} <button>Done</button>
    </div>
  );
};

export default TodoItem;
```

**App.js**

```jsx
import TodoItem from "./TodoItem";

const App = () => {
  return (
    <div>
      <h2>My Todo List</h2>
      <TodoItem task="Buy Groceries" />
      <TodoItem task="Learn React" />
      <TodoItem task="Go to Gym" />
    </div>
  );
};

export default App;
```
