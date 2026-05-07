# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**
A React component is a reusable piece of the **UI(user interface)** that has it's own *logic and appearance*.

It breaks our app down into manageable pieces that behaves independently. `Components` help break the app into smaller, organised parts so each section can be managed **independently**.

For example in my app: I used:

- `Greeting` displays the greeting text
- `LanguageButtons` handles language selection buttons
- `ThemeToggle` controls dark/light mode
- `History` displays previously selected languages

As you can see, I split my work up into **managable files**, instead of putting them all into one file.

By splitting files, it gives my app the availabilty for `React Components` to **seperate** responsibilities and **resuse** code more easily. 

The idea is we combine the smaller logic together, it also helps us stay organised.

To **compile** code, we are transferring developer written code into a different version that can be understood by computers or browsers and execute.

For example:

---

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**
A browser cannot run a `.jsx` file directly, because this type of file is ***not regular*** `javascript` and cannot be read.

**JSX** integrates **HTML-style syntax** that browsers do not understand on their own.

The step that we introduce is the **build step**, which ***converts JSX*** and other modern code into Javascript that the browser can read. 

We perform this with `Vite` to handle this process automatically.

In order to `"compile"` code, it means transforming code written by developers into something that can be read by computers and browsers. 

```jsx
<h3>Greeting App</h3>
```
into regular javascript behind the scenes.

---

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

`useState` returns an array with two values:

The current state value
A function used to update that state value

Example:
```jsx
const [count, setCount] = useState(0);
```
- `count` stores the current data (0).
- while `setCount` updates the data.

You use the state value to render information in the UI:

```jsx
<h1>{count}</h1>
```

You use the setter function to change the state:

```jsx
setCount(count + 1);
```

When the state updates, React automatically re-renders the component so the UI shows the new data.

---

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**
***`"Lifting state up"`*** means instead of keeping data inside one *child component*, it is moved or lited up to the nearest *parent component* that both children share. Now all components can share information.

In React data normally flows from (parent -> child) through props.

So if two sibling components need the same data, they can't directly share state with each other. That's where lifting state helps us.

For example, in my greeting app, the selected language state is stored in `App.jsx` instead of inside `LanguageButtons`. This is because:

- `LanguageButtons` needs to update the selected language
- `Greeting` needs to display the correct translated greeting
- `History` needs to track the selected languages

Since multiple components depend on the same data, the state is `“lifted up”` into the parent App component and passed down through props.

---

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(['apples', 'bananas']);

  const addItem = () => {
    items.push('cherries');
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => <li key={i}>{item}</li>)}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

**Your answer:**
This bug has to do with the code directly mutating the items state array using `.push()`.

In React state is treated as **immutable**. So a new array can be created instead of modifying the existing one.

In my project, I avoided directly mutating state when updating the history list. 

Instead of changing the existing array, I created a new array using the **spread operator**.

```jsx
setHistory((prevHistory) => {
    const newHistory = [
        historyItem,
        ...prevHistory.filter(item => item !== historyItem)
    ];

    return newHistory.slice(0, 5);
});
```

Creating a **new array** allowed `React` to detect the state had changed and re-rendered the UI correctly. 

If I directly mutated the original array using methods like `.push()`, React might not detect the update properly.

---
