
## SECTION 1: React Basics

### Theoretical Questions with Answers

**1. What is React and why is it used?**
React is a JavaScript library for building user interfaces. It's used for creating fast, interactive, and component-based UIs. It uses a virtual DOM to efficiently update and render components.

**2. What is the Virtual DOM and how does React use it?**
The Virtual DOM is a lightweight copy of the real DOM. React uses it to track changes in the UI and update only the changed elements, which improves performance.

**3. Explain the difference between functional and class components.**
Functional components are simple JavaScript functions that return JSX. Class components are ES6 classes that extend `React.Component` and include lifecycle methods. Since React 16.8, hooks have made functional components more powerful and popular.

**4. What are props and state in React? How are they different?**

* `Props`: Passed from parent to child component. Immutable inside the component.
* `State`: Local data managed within a component. Can be updated with `useState` or `this.setState()`.

**5. What is JSX and why do we use it?**
JSX (JavaScript XML) is a syntax extension that lets us write HTML-like code inside JavaScript. React uses JSX to define UI structures more clearly and concisely.



## Practical Coding Exercises with Solutions

### Q1. Greeting Component using Props

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}

// Usage:
<Greeting name="Danish" />
```

### Q2. Toggle Visibility

```jsx
import { useState } from 'react';

function ToggleMessage() {
  const [visible, setVisible] = useState(false);

  return (
    <div>
      <button onClick={() => setVisible(prev => !prev)}>
        {visible ? 'Hide' : 'Show'} Message
      </button>
      {visible && <p>This is a toggleable message!</p>}
    </div>
  );
}
```



### Q3. Counter App

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count - 1)}>-</button>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}
```


### Q4. Live Input Preview

```jsx
import { useState } from 'react';

function LiveInput() {
  const [text, setText] = useState('');

  return (
    <div>
      <input onChange={(e) => setText(e.target.value)} value={text} />
      <p>You typed: {text}</p>
    </div>
  );
}
```

### Q5. Fetch Users with useEffect

```jsx
import { useEffect, useState } from 'react';

function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then(res => res.json())
      .then(data => {
        setUsers(data);
        setLoading(false);
      });
  }, []);

  if (loading) return <p>Loading...</p>;

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```


### Q6. State Sharing Between Siblings

```jsx
import { useState } from 'react';

function Parent() {
  const [message, setMessage] = useState('');

  return (
    <div>
      <InputComponent setMessage={setMessage} />
      <DisplayComponent message={message} />
    </div>
  );
}

function InputComponent({ setMessage }) {
  return (
    <input onChange={(e) => setMessage(e.target.value)} placeholder="Type something..." />
  );
}

function DisplayComponent({ message }) {
  return <p>Message: {message}</p>;
}
```

## Q7. Show/Hide List on Button Click

```jsx
import { useState } from 'react';

function ToggleUserList() {
  const [visible, setVisible] = useState(false);
  const users = ['Ali', 'Sara', 'Danish', 'Zara'];

  return (
    <div>
      <button onClick={() => setVisible(prev => !prev)}>
        {visible ? 'Hide' : 'Show'} Users
      </button>
      {visible && (
        <ul>
          {users.map(user => (
            <li key={user}>{user}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

## Q8. useEffect Mount Log

```jsx
import { useEffect } from 'react';

function LoggerComponent() {
  useEffect(() => {
    console.log('Component mounted!');
  }, []);

  return <p>Check your console!</p>;
}
```

## Q9. Fetch Post from JSONPlaceholder

```jsx
import { useEffect, useState } from 'react';

function PostViewer() {
  const [post, setPost] = useState(null);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts/1')
      .then(res => res.json())
      .then(data => setPost(data));
  }, []);

  if (!post) return <p>Loading...</p>;

  return (
    <div>
      <h2>{post.title}</h2>
      <p>{post.body}</p>
    </div>
  );
}
```


## Q10. Timer with useEffect

```jsx
import { useEffect, useState } from 'react';

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => setSeconds(prev => prev + 1), 1000);
    return () => clearInterval(interval); // cleanup
  }, []);

  return <p>Timer: {seconds}s</p>;
}
```

## Q11. Basic Form with Validation

```jsx
import { useState } from 'react';

function FormExample() {
  const [form, setForm] = useState({ name: '', email: '', password: '' });

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(JSON.stringify(form, null, 2));
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        placeholder="Name"
        value={form.name}
        onChange={(e) => setForm({ ...form, name: e.target.value })}
      />
      <input
        placeholder="Email"
        value={form.email}
        onChange={(e) => setForm({ ...form, email: e.target.value })}
      />
      <input
        type="password"
        placeholder="Password"
        value={form.password}
        onChange={(e) => setForm({ ...form, password: e.target.value })}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Q12. Dropdown (Select)

```jsx
import { useState } from 'react';

function DropdownSelect() {
  const [fruit, setFruit] = useState('Apple');

  return (
    <div>
      <select value={fruit} onChange={(e) => setFruit(e.target.value)}>
        <option>Apple</option>
        <option>Banana</option>
        <option>Mango</option>
      </select>
      <p>Selected: {fruit}</p>
    </div>
  );
}
```

## Q13. Lifting State to Parent

```jsx
function Parent() {
  const [value, setValue] = useState('');

  return (
    <div>
      <InputComponent onInput={setValue} />
      <DisplayComponent data={value} />
    </div>
  );
}

function InputComponent({ onInput }) {
  return <input onChange={(e) => onInput(e.target.value)} />;
}

function DisplayComponent({ data }) {
  return <p>Value: {data}</p>;
}
```

## Q14. Custom Checkbox Group

```jsx
import { useState } from 'react';

function CheckboxGroup() {
  const options = ['HTML', 'CSS', 'JavaScript'];
  const [selected, setSelected] = useState([]);

  const toggle = (item) => {
    setSelected(prev =>
      prev.includes(item) ? prev.filter(i => i !== item) : [...prev, item]
    );
  };

  return (
    <div>
      {options.map(option => (
        <label key={option}>
          <input
            type="checkbox"
            checked={selected.includes(option)}
            onChange={() => toggle(option)}
          />
          {option}
        </label>
      ))}
      <p>Selected: {selected.join(', ')}</p>
    </div>
  );
}
```

## Q15. Task List with Delete

```jsx
function TaskList() {
  const [tasks, setTasks] = useState(['Learn React', 'Build Project', 'Deploy']);

  const removeTask = (task) => setTasks(prev => prev.filter(t => t !== task));

  return (
    <ul>
      {tasks.map(task => (
        <li key={task}>
          {task} <button onClick={() => removeTask(task)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

## Q16. Add New Task to List

```jsx
function TaskManager() {
  const [tasks, setTasks] = useState([]);
  const [newTask, setNewTask] = useState('');

  const addTask = () => {
    if (newTask.trim()) {
      setTasks([...tasks, newTask]);
      setNewTask('');
    }
  };

  return (
    <div>
      <input value={newTask} onChange={(e) => setNewTask(e.target.value)} />
      <button onClick={addTask}>Add Task</button>
      <ul>{tasks.map((t, i) => <li key={i}>{t}</li>)}</ul>
    </div>
  );
}
```

## Q17. Custom Hook: useToggle

```jsx
import { useState } from 'react';

function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = () => setValue(v => !v);
  return [value, toggle];
}

// Usage Example:
function ToggleButton() {
  const [isOn, toggle] = useToggle(false);

  return <button onClick={toggle}>{isOn ? 'ON' : 'OFF'}</button>;
}
```

## Q18. Reusable Modal Component

```jsx
function Modal({ open, onClose, children }) {
  if (!open) return null;
  return (
    <div style={{ background: 'rgba(0,0,0,0.5)', padding: 20 }}>
      <div style={{ background: '#fff', padding: 10 }}>
        <button onClick={onClose}>Close</button>
        {children}
      </div>
    </div>
  );
}

// Usage:
function App() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <button onClick={() => setOpen(true)}>Open Modal</button>
      <Modal open={open} onClose={() => setOpen(false)}>
        <p>Hello inside modal!</p>
      </Modal>
    </>
  );
}
```

## Q19. useRef Focus Input

```jsx
import { useRef } from 'react';

function FocusInput() {
  const inputRef = useRef();

  return (
    <div>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </div>
  );
}
```


## Q20. Countdown Timer with useRef

```jsx
import { useState, useRef } from 'react';

function CountdownTimer() {
  const [seconds, setSeconds] = useState(10);
  const intervalRef = useRef();

  const start = () => {
    if (intervalRef.current) return;
    intervalRef.current = setInterval(() => {
      setSeconds(prev => {
        if (prev <= 1) {
          clearInterval(intervalRef.current);
          intervalRef.current = null;
          return 0;
        }
        return prev - 1;
      });
    }, 1000);
  };

  const reset = () => {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
    setSeconds(10);
  };

  return (
    <div>
      <p>Countdown: {seconds}</p>
      <button onClick={start}>Start</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```
