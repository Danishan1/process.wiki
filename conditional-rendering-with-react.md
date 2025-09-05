# 📌 Conditional Rendering in React

### 🔹 What is Conditional Rendering?

* In plain JavaScript we use `if-else`, `switch`, or ternary (`? :`) to decide what code runs.
* In **React**, we use the same logic but inside **JSX** to decide **what to render** on the UI.

---

# 📌 Types of Conditional Rendering

### 1. **`if-else` Statement**

👉 The classic way.

```jsx
const App = () => {
  const isLoggedIn = true;

  if (isLoggedIn) {
    return <h1>Welcome User ✅</h1>;
  } else {
    return <h1>Please Login ❌</h1>;
  }
};
```

---

### 2. **Ternary Operator (`? :`)**

👉 Best for small inline conditions.

```jsx
const App = () => {
  const isDark = false;

  return (
    <div>
      {isDark ? <p>Dark Mode 🌙</p> : <p>Light Mode ☀️</p>}
    </div>
  );
};
```

---

### 3. **Logical AND (`&&`)**

👉 If you only want to show something when condition is true.

```jsx
const App = () => {
  const hasNotifications = true;

  return (
    <div>
      <h1>Dashboard</h1>
      {hasNotifications && <p>You have new notifications 🔔</p>}
    </div>
  );
};
```

---

### 4. **Switch Case Rendering**

👉 Useful when there are multiple conditions.

```jsx
const App = () => {
  const status = "loading"; // can be "loading", "success", "error"

  switch (status) {
    case "loading":
      return <p>Loading... ⏳</p>;
    case "success":
      return <p>Data Loaded ✅</p>;
    case "error":
      return <p>Something went wrong ❌</p>;
    default:
      return <p>Unknown Status</p>;
  }
};
```

---

### 5. **Conditional Variable Rendering**

👉 Store JSX in a variable and return it.

```jsx
const App = () => {
  const role = "admin"; 
  let content;

  if (role === "admin") {
    content = <h1>Welcome Admin 🛠</h1>;
  } else {
    content = <h1>Welcome User 👤</h1>;
  }

  return <div>{content}</div>;
};
```

---

# 📌 Summary

✅ **Types of Conditional Rendering in React**:

1. `if-else` statement
2. Ternary Operator `? :`
3. Logical AND (`&&`)
4. Switch-case
5. Storing JSX in a variable

---

# 📌 Conditional Rendering – Practice Questions (React)

### 1. **Login / Logout Button**

* Create a state `isLoggedIn`.
* If `true` → show `"Welcome back!"` and a **Logout button**.
* If `false` → show `"Please login"` and a **Login button**.

---

### 2. **Dark / Light Mode**

* Create a state `isDark`.
* If `true` → render `<div>Dark Mode 🌙</div>` with black background.
* Else → render `<div>Light Mode ☀️</div>` with white background.

---

### 3. **Notification Badge**

* Create a state `unreadCount = 5`.
* If count > 0 → show `"You have 5 new messages"`.
* Else → show `"No new messages"`.

---

### 4. **Loading, Success, Error**

* Create a state `status` with 3 values: `"loading"`, `"success"`, `"error"`.
* Render accordingly:

  * `loading` → show `"Loading..."`
  * `success` → show `"Data Loaded ✅"`
  * `error` → show `"Something went wrong ❌"`

---

### 5. **Role Based Rendering**

* Create a state `role`.
* If role = `"admin"` → show `"Welcome Admin 🛠"`
* If role = `"user"` → show `"Welcome User 👤"`
* Else → show `"Guest, please sign up"`

---

### 6. **Conditional Component Rendering**

* Create 2 components → `<Profile />` and `<Login />`.
* If user is logged in → show `<Profile />`.
* Else → show `<Login />`.

---

### 7. **Show / Hide Password**

* Create a password input.
* Add a button **"Show/Hide"** → toggles between `type="password"` and `type="text"`.

---

### 8. **Cart Items Display**

* Create a cart array.
* If cart is empty → show `"Cart is empty"`.
* Else → show list of items.

---

### 9. **Premium vs Free User**

* Create a state `isPremium`.
* If true → show `"Premium Content 🔥"`.
* If false → show `"Upgrade to Premium 💎"`.

---

### 10. **Mini Project – Weather App UI**

* Create a state `weather = "sunny" | "rainy" | "cloudy"`.
* Render different emojis and text for each case.

  * `"sunny"` → 🌞 "It's a bright sunny day!"
  * `"rainy"` → 🌧 "Take an umbrella!"
  * `"cloudy"` → ☁️ "Cloudy skies ahead."

---

# 📌 Conditional Rendering – Intermediate Set (React)

### 11. **Multiple Conditions with Ternary**

* Create a state `score`.
* Render:

  * If score ≥ 80 → `"Excellent 🎉"`
  * If score ≥ 50 but < 80 → `"Good 🙂"`
  * Else → `"Needs Improvement ❌"`.

---

### 12. **Toggle Show/Hide Details**

* Create a user profile card with only the name visible.
* Add a button `"Show Details"`.
* On click → show age, email, and address.
* Clicking again → hide details.

---

### 13. **Online / Offline Status**

* Create a state `isOnline`.
* If `true` → green dot + `"Online"`.
* Else → red dot + `"Offline"`.

---

### 14. **Dynamic Theme Switcher**

* Create a dropdown with values: `"Light"`, `"Dark"`, `"Blue"`.
* Based on selection → change background color and text.

---

### 15. **Form Validation Message**

* Create a form with an email input.
* If email is empty → show `"Email is required ❌"`.
* If email contains `@` → show `"Valid Email ✅"`.
* Else → `"Invalid Email ⚠️"`.

---

### 16. **Stock Availability**

* Create a product object `{ name: "Laptop", inStock: true }`.
* If inStock → show `"Available ✅"`.
* Else → `"Out of Stock ❌"`.

---

### 17. **Day/Night Greeting**

* Create a variable with the current time (`new Date().getHours()`).
* If time < 12 → `"Good Morning 🌅"`
* If time < 18 → `"Good Afternoon ☀️"`
* Else → `"Good Evening 🌙"`.

---

### 18. **Show Component Based on Role**

* Create three roles: `"admin"`, `"editor"`, `"viewer"`.
* Render:

  * Admin → `"Admin Dashboard"`
  * Editor → `"Editor Panel"`
  * Viewer → `"Welcome to Viewer Mode"`

---

### 19. **List Rendering with Empty Check**

* Create an array of notifications.
* If array is empty → show `"No new notifications"`.
* Else → show list of notifications.

---

### 20. **Mini Project – Quiz App UI**

* Show a **question + options**.
* After selecting an answer → conditionally render:

  * `"Correct ✅"`
  * `"Wrong ❌"`


---

# 📌 Conditional Rendering – Advanced Set (React)

### 21. **Authentication Flow**

* Create states: `isLoading`, `isLoggedIn`.
* Render:

  * If `isLoading` → `"Checking credentials..."`
  * Else if `isLoggedIn` → `"Welcome back, User!"`
  * Else → `"Please login"`.

---

### 22. **Protected Route Simulation**

* Create a state `role = "guest" | "user" | "admin"`.
* If `admin` → show `"Admin Panel"`.
* If `user` → show `"User Dashboard"`.
* If `guest` → redirect (or show `"Access Denied ❌"`).

---

### 23. **Chained Conditions (E-commerce Discounts)**

* Create a state `cartValue`.
* Render:

  * If cartValue = 0 → `"Cart is empty 🛒"`
  * If cartValue < 500 → `"Add ₹500+ for free shipping"`
  * If cartValue ≥ 500 → `"You have free shipping 🎉"`.

---

### 24. **Dynamic API Data Rendering**

* Create a state `status = "loading" | "success" | "error"`.
* Render:

  * Loading → `"Fetching data..."`
  * Success → show fetched list (mock array)
  * Error → `"Failed to load data ❌"`

---

### 25. **Role + Permission Rendering**

* Create a user object:

  ```js
  { role: "editor", canDelete: false }
  ```
* Render:

  * If role = `"admin"` → `"Full Access"`
  * If role = `"editor"` and `canDelete = true` → `"Edit + Delete"`
  * If role = `"editor"` and `canDelete = false` → `"Edit only"`
  * Else → `"Read-only access"`

---

### 26. **Notification Priority**

* Given an array of notifications with type: `"error" | "warning" | "info"`.
* Conditionally render different styles/colors:

  * Error → Red box
  * Warning → Yellow box
  * Info → Blue box

---

### 27. **Feature Flag Rendering**

* Create a state `isNewFeatureEnabled`.
* If true → show `"New Feature Beta 🔥"`
* Else → show `"Old Version ⚡"`.

---

### 28. **Multiple Component Rendering**

* You have a blog app.
* If `isLoading` → show `<Loader />`.
* If posts.length === 0 → show `<EmptyState />`.
* Else → show `<PostList />`.

---

### 29. **Advanced Toggle Component**

* Create a "Show/Hide All Users" toggle.
* If active → show user list.
* If not → show `"List hidden, click to expand"`.

---

### 30. **Mini Project – Conditional Dashboard**

* Create a dashboard with multiple states:

  * `loading` → `"Loading Dashboard..."`
  * `error` → `"Failed to load data ❌"`
  * `loggedIn` but `noData` → `"No records found"`
  * `loggedIn` with data → show dashboard items.
* Mix **if-else, ternary, and switch** for clean handling.


