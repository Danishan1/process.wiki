## SECTION 1: React Basics

### Theoretical Questions

1. **What is React and why is it used?**
2. **What is the Virtual DOM and how does React use it?**
3. **Explain the difference between functional and class components.**
4. **What are props and state in React? How are they different?**
5. **What is JSX and why do we use it?**


### Practical Questions

**Q1: Create a simple functional component that accepts props and displays a message.**

**Q2: Create a component with a button that toggles the visibility of a message.**

## SECTION 2: State, Events & Conditional Rendering

### Theoretical Questions

6. **What is the useState hook and how do you use it?**
7. **How does event handling work in React?**
8. **How do you conditionally render components in React?**
9. **Explain the concept of controlled vs uncontrolled components.**

### Practical Questions

**Q3: Build a counter app with + and - buttons.**

**Q4: Create a form input that shows a live preview of what the user types.**

## SECTION 3: Component Composition and Hooks

### Theoretical Questions

10. **What are React Hooks? Name some commonly used ones.**
11. **How does useEffect work and what is it used for?**
12. **How does React handle component re-rendering?**
13. **What is lifting state up in React?**

### Practical Questions

**Q5: Create a component that fetches and displays data from an API using `useEffect`.**

**Q6: Create two sibling components that share state via a parent.**


---

# Coding Practice

## SECTION 1: Basics & JSX

**Q1.** Create a component that displays your name and age using props.

**Q2.** Create a functional component that returns a simple list of 5 items using `.map()`.



## SECTION 2: useState & Event Handling

**Q3.** Build a "Like" button that toggles between "Like" and "Unlike".

**Q4.** Build a component that tracks mouse hover and shows a message.

**Q5.** Create a text input and a button; when the button is clicked, display the input text below.


## SECTION 3: Conditional Rendering

**Q6.** Show a message like "You're logged in" or "Please login" based on a boolean state.

**Q7.** Create a component that shows a list of users if the user clicks a "Show Users" button, and hides them on second click.


## SECTION 4: useEffect & API Integration

**Q8.** Use `useEffect` to log a message when the component mounts.

**Q9.** Fetch a post from JSONPlaceholder (`/posts/1`) and show the title and body.

**Q10.** Set up a timer using `useEffect` that updates every second and display the count.


## SECTION 5: Forms & Controlled Components

**Q11.** Build a form with name, email, and password fields. Validate and display the input data on submit.

**Q12.** Create a dropdown (select) and show the selected value dynamically.


## SECTION 6: Component Composition & Lifting State

**Q13.** Create a `Parent` component that passes data to two child components. One child modifies the data, and the other displays it.

**Q14.** Build a custom checkbox group where selected values are shown below.


## SECTION 7: Lists and Keys

**Q15.** Render a list of tasks with delete buttons. Use a unique `key` for each item.

**Q16.** Add an input to let users add new items to the list.


## SECTION 8: Reusability and Custom Hooks

**Q17.** Create a custom hook called `useToggle` that returns a boolean and a toggler function.

**Q18.** Create a reusable `Modal` component with `open/close` state passed as props.


## SECTION 9: useRef & DOM Access

**Q19.** Create an input box and a button that focuses the input when clicked (using `useRef`).

**Q20.** Create a countdown timer using `useRef` to control intervals.

