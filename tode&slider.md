# React `useState` Practice

This repository contains two beginner-friendly React projects that demonstrate how to manage state using the `useState` Hook.

## 📚 Projects Included

1. **Todo List App** — Add and delete tasks dynamically.
2. **Range Slider App** — Update and display a value using an interactive range slider.

---

## 1. Todo List App

### 📝 Overview

The Todo List app allows users to add tasks, display them in a list, and delete individual tasks. It uses React's `useState` Hook to manage the input field and the list of tasks.

### ✨ Features

- Add new tasks to the list.
- Prevent empty or whitespace-only tasks.
- Delete individual tasks.
- Clear the input field after adding a task.
- Dynamically update the UI when the state changes.

### 💻 Code

```jsx
import { useState } from "react";

function App() {
    const [task, setTask] = useState("");
    const [todos, setTodos] = useState([]);

    function addTodo() {
        if (task.trim() === "") return;

        setTodos([...todos, task]);
        setTask("");
    }

    function deleteTodo(index) {
        setTodos(todos.filter((_, i) => i !== index));
    }

    return (
        <div>
            <h1>Todo List</h1>

            <input
                type="text"
                placeholder="Enter task"
                value={task}
                onChange={(e) => setTask(e.target.value)}
            />

            <button onClick={addTodo}>Add</button>

            <ul>
                {todos.map((todo, index) => (
                    <li key={index}>
                        {todo}
                        <button onClick={() => deleteTodo(index)}>
                            Delete
                        </button>
                    </li>
                ))}
            </ul>
        </div>
    );
}

export default App;
```

### 🧠 Concepts Learned

- Using `useState` to manage state.
- Handling input with `onChange`.
- Handling button clicks with `onClick`.
- Rendering lists with `map()`.
- Removing items using `filter()`.
- Using the spread operator (`...`) to create a new array.
- Rendering list items with React's `key` prop.

---

## 2. Range Slider App

### 🎚️ Overview

The Range Slider app lets users adjust a numerical value between 0 and 100 using an HTML range input. The displayed value updates whenever the slider moves.

### ✨ Features

- Interactive range slider.
- Minimum value: `0`.
- Maximum value: `100`.
- Default value: `50`.
- Real-time UI updates using React state.

### 💻 Code

```jsx
import { useState } from "react";

export default function App() {
    const [value, setValue] = useState(50);

    return (
        <div>
            <h2>Value: {value}</h2>

            <input
                type="range"
                min="0"
                max="100"
                value={value}
                onChange={(e) => setValue(Number(e.target.value))}
            />
        </div>
    );
}
```

### 🧠 Concepts Learned

- Initializing state with `useState(50)`.
- Using a controlled input with the `value` prop.
- Handling slider changes with `onChange`.
- Converting input values from strings to numbers using `Number()`.
- Updating the UI whenever state changes.

---

## ⚙️ How to Run the Projects

### Prerequisites

- Node.js and npm installed.
- Basic knowledge of JavaScript and React.

### Step 1: Create a React project

```bash
npm create vite@latest react-usestate-practice -- --template react
```

### Step 2: Navigate to the project directory

```bash
cd react-usestate-practice
```

### Step 3: Install dependencies

```bash
npm install
```

### Step 4: Add the code

Replace the contents of `src/App.jsx` with the code for either project.

**Note:** Both examples export a component named `App`. Run them separately by replacing the code in `src/App.jsx` with the example you want to test.

### Step 5: Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal to see the application.

---

## 📖 Key Takeaway

React's `useState` Hook makes it possible to manage component state and update the UI dynamically without manually manipulating the DOM.

These projects provide practical experience with state management, event handling, controlled inputs, array operations, and dynamic rendering in React.

---

**Technologies Used:** React.js, JavaScript (ES6+), JSX, HTML

**Level:** Beginner

**Purpose:** React Hooks and state management practice.
