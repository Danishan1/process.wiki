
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

## SECTION 1: Basics & JSX

### Q1. Component displaying name and age using props

```jsx
function UserInfo({ name, age }) {
  return (
    <div>
      <h1>{name}</h1>
      <p>Age: {age}</p>
    </div>
  );
}

// Usage
<UserInfo name="Danish" age={25} />
```

### Q2. Functional component that returns a list using `.map()`

```jsx
function ItemList() {
  const items = ['Pen', 'Notebook', 'Eraser', 'Pencil', 'Sharpener'];

  return (
    <ul>
      {items.map((item, index) => <li key={index}>{item}</li>)}
    </ul>
  );
}
```

## SECTION 2: useState & Event Handling

### Q3. Like button toggle

```jsx
import { useState } from 'react';

function LikeButton() {
  const [liked, setLiked] = useState(false);

  return (
    <button onClick={() => setLiked(prev => !prev)}>
      {liked ? 'Unlike' : 'Like'}
    </button>
  );
}
```

### Q4. Track mouse hover and show message

```jsx
import { useState } from 'react';

function HoverMessage() {
  const [hovered, setHovered] = useState(false);

  return (
    <div
      onMouseEnter={() => setHovered(true)}
      onMouseLeave={() => setHovered(false)}
    >
      <p>{hovered ? 'You are hovering!' : 'Hover over me'}</p>
    </div>
  );
}
```

### Q5. Text input and display on button click

```jsx
import { useState } from 'react';

function InputDisplay() {
  const [text, setText] = useState('');
  const [output, setOutput] = useState('');

  return (
    <div>
      <input value={text} onChange={e => setText(e.target.value)} />
      <button onClick={() => setOutput(text)}>Show</button>
      <p>{output}</p>
    </div>
  );
}
```

## SECTION 3: Conditional Rendering

### Q6. Show login status based on state

```jsx
import { useState } from 'react';

function LoginStatus() {
  const [loggedIn, setLoggedIn] = useState(false);

  return (
    <div>
      <button onClick={() => setLoggedIn(prev => !prev)}>
        {loggedIn ? 'Logout' : 'Login'}
      </button>
      <p>{loggedIn ? "You're logged in" : 'Please login'}</p>
    </div>
  );
}
```

### Q7. Toggle user list visibility

```jsx
import { useState } from 'react';

function ToggleUsers() {
  const [show, setShow] = useState(false);
  const users = ['Ali', 'Sara', 'John', 'Mary'];

  return (
    <div>
      <button onClick={() => setShow(prev => !prev)}>
        {show ? 'Hide Users' : 'Show Users'}
      </button>
      {show && (
        <ul>
          {users.map(user => <li key={user}>{user}</li>)}
        </ul>
      )}
    </div>
  );
}
```


## SECTION 4: useEffect & API Integration

### Q8. Log message on component mount

```jsx
import { useEffect } from 'react';

function MountLogger() {
  useEffect(() => {
    console.log('Component mounted');
  }, []);

  return <p>Check your console</p>;
}
```

### Q9. Fetch post from JSONPlaceholder

```jsx
import { useEffect, useState } from 'react';

function PostFetcher() {
  const [post, setPost] = useState(null);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts/1')
      .then(res => res.json())
      .then(data => setPost(data));
  }, []);

  return post ? (
    <div>
      <h2>{post.title}</h2>
      <p>{post.body}</p>
    </div>
  ) : <p>Loading...</p>;
}
```

### Q10. Timer that updates every second

```jsx
import { useState, useEffect } from 'react';

function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => setCount(c => c + 1), 1000);
    return () => clearInterval(interval); // cleanup
  }, []);

  return <p>Timer: {count}s</p>;
}
```

## SECTION 5: Forms & Controlled Components

### Q11. Basic form with validation and display

```jsx
import { useState } from 'react';

function UserForm() {
  const [form, setForm] = useState({ name: '', email: '', password: '' });
  const [submitted, setSubmitted] = useState(null);

  const handleSubmit = (e) => {
    e.preventDefault();
    setSubmitted(form);
  };

  return (
    <div>
      <form onSubmit={handleSubmit}>
        <input placeholder="Name" value={form.name} onChange={e => setForm({ ...form, name: e.target.value })} />
        <input placeholder="Email" value={form.email} onChange={e => setForm({ ...form, email: e.target.value })} />
        <input type="password" placeholder="Password" value={form.password} onChange={e => setForm({ ...form, password: e.target.value })} />
        <button type="submit">Submit</button>
      </form>
      {submitted && (
        <div>
          <h4>Submitted Data:</h4>
          <pre>{JSON.stringify(submitted, null, 2)}</pre>
        </div>
      )}
    </div>
  );
}
```


### Q12. Dropdown with selected value

```jsx
import { useState } from 'react';

function Dropdown() {
  const [value, setValue] = useState('Apple');

  return (
    <div>
      <select value={value} onChange={e => setValue(e.target.value)}>
        <option>Apple</option>
        <option>Banana</option>
        <option>Mango</option>
      </select>
      <p>Selected: {value}</p>
    </div>
  );
}
```

## SECTION 6: Composition & Lifting State

### Q13. Parent-child data update

```jsx
import { useState } from 'react';

function Parent() {
  const [message, setMessage] = useState('');

  return (
    <div>
      <ChildInput setMessage={setMessage} />
      <ChildDisplay message={message} />
    </div>
  );
}

function ChildInput({ setMessage }) {
  return <input onChange={e => setMessage(e.target.value)} placeholder="Type here" />;
}

function ChildDisplay({ message }) {
  return <p>Message: {message}</p>;
}
```

### Q14. Custom checkbox group

```jsx
import { useState } from 'react';

function CheckboxGroup() {
  const options = ['React', 'Vue', 'Angular'];
  const [selected, setSelected] = useState([]);

  const toggle = (value) => {
    setSelected(prev =>
      prev.includes(value)
        ? prev.filter(item => item !== value)
        : [...prev, value]
    );
  };

  return (
    <div>
      {options.map(opt => (
        <label key={opt}>
          <input type="checkbox" checked={selected.includes(opt)} onChange={() => toggle(opt)} />
          {opt}
        </label>
      ))}
      <p>Selected: {selected.join(', ')}</p>
    </div>
  );
}
```

## SECTION 7: Lists and Keys

### Q15. Render a list of tasks with delete buttons (using unique key)

```jsx
import { useState } from 'react';

function TaskList() {
  const [tasks, setTasks] = useState([
    { id: 1, title: 'Buy groceries' },
    { id: 2, title: 'Do laundry' },
    { id: 3, title: 'Pay bills' }
  ]);

  const deleteTask = (id) => {
    setTasks(prev => prev.filter(task => task.id !== id));
  };

  return (
    <ul>
      {tasks.map(task => (
        <li key={task.id}>
          {task.title} <button onClick={() => deleteTask(task.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

### Q16. Add input to let users add new items to the list

```jsx
import { useState } from 'react';

function AddTaskList() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  const addTask = () => {
    if (input.trim()) {
      setTasks(prev => [...prev, { id: Date.now(), title: input }]);
      setInput('');
    }
  };

  return (
    <div>
      <input value={input} onChange={e => setInput(e.target.value)} placeholder="New Task" />
      <button onClick={addTask}>Add</button>
      <ul>
        {tasks.map(task => (
          <li key={task.id}>{task.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

## SECTION 8: Reusability and Custom Hooks

### Q17. Create a custom hook `useToggle`

```jsx
import { useState } from 'react';

function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = () => setValue(v => !v);
  return [value, toggle];
}

// Usage
function ToggleComponent() {
  const [isOpen, toggleOpen] = useToggle();

  return (
    <div>
      <button onClick={toggleOpen}>{isOpen ? 'Close' : 'Open'}</button>
      {isOpen && <p>The content is visible</p>}
    </div>
  );
}
```


### Q18. Reusable Modal component with open/close props

```jsx
function Modal({ isOpen, onClose, children }) {
  if (!isOpen) return null;

  return (
    <div style={{ border: '1px solid black', padding: '10px' }}>
      <button onClick={onClose}>Close</button>
      <div>{children}</div>
    </div>
  );
}

// Usage
function ModalDemo() {
  const [isOpen, setOpen] = useState(false);

  return (
    <>
      <button onClick={() => setOpen(true)}>Open Modal</button>
      <Modal isOpen={isOpen} onClose={() => setOpen(false)}>
        <h2>This is a Modal</h2>
      </Modal>
    </>
  );
}
```

## SECTION 9: useRef & DOM Access

### Q19. Input box + button that focuses the input using `useRef`

```jsx
import { useRef } from 'react';

function FocusInput() {
  const inputRef = useRef();

  const focusInput = () => {
    inputRef.current.focus();
  };

  return (
    <div>
      <input ref={inputRef} placeholder="Click the button to focus" />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}
```


### Q20. Countdown timer using `useRef` and `setInterval`

```jsx
import { useState, useRef, useEffect } from 'react';

function Countdown() {
  const [count, setCount] = useState(10);
  const intervalRef = useRef(null);

  const startCountdown = () => {
    if (intervalRef.current) return; // prevent multiple intervals
    intervalRef.current = setInterval(() => {
      setCount(prev => {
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
    setCount(10);
  };

  useEffect(() => {
    return () => clearInterval(intervalRef.current); // cleanup on unmount
  }, []);

  return (
    <div>
      <h2>Countdown: {count}</h2>
      <button onClick={startCountdown}>Start</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```
