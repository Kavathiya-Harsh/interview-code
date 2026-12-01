# 🌗 React Dark and Light Mode

A simple React.js project that demonstrates how to implement **Dark Mode and Light Mode** using the React `useState` Hook.

Users can switch between dark and light themes by clicking a button. The UI updates dynamically based on the current theme.

## 📌 Project Overview

This project is designed for beginners and React interview preparation.

### ✨ Features

- Switch between Dark Mode and Light Mode.
- Dynamic background color changes.
- Dynamic text color changes.
- Button text updates automatically.
- Uses React `useState` Hook.
- Simple and responsive UI.

## 🛠️ Technologies Used

- React.js
- JavaScript (ES6)
- CSS3
- React Hooks (`useState`)

## 📂 Project Structure

```text
dark-light-mode/
│
├── src/
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
│
├── public/
├── package.json
└── README.md
```

## 1️⃣ App.jsx – React Code

```jsx
import React, { useState } from "react";
import "./App.css";

export default function App() {

    const [darkMode, setDarkMode] = useState(false);

    function toggleTheme() {
        setDarkMode(!darkMode);
    }

    return (
        <div className={darkMode ? "container dark" : "container light"}>

            <h1>
                {darkMode ? "Dark Mode" : "Light Mode"}
            </h1>

            <p>
                Welcome to React Dark and Light Mode!
            </p>

            <button onClick={toggleTheme}>
                {darkMode ? "Switch to Light Mode" : "Switch to Dark Mode"}
            </button>

        </div>
    );
}
```

## 2️⃣ App.css – Styling

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.container {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 20px;
    transition: 0.3s ease;
}

.light {
    background-color: white;
    color: black;
}

.dark {
    background-color: #121212;
    color: white;
}

button {
    padding: 12px 20px;
    border: none;
    border-radius: 6px;
    background-color: #007bff;
    color: white;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background-color: #0056b3;
}
```

## 3️⃣ How to Run the Project

**Step 1: Create a React project**

```bash
npm create vite@latest dark-light-mode -- --template react
```

**Step 2: Navigate to the project**

```bash
cd dark-light-mode
```

**Step 3: Install dependencies**

```bash
npm install
```

**Step 4: Start the development server**

```bash
npm run dev
```

**Step 5:** Open the local URL displayed in your terminal.

## 🧠 React Concepts Explained

### 1. useState Hook

The `useState` Hook is used to manage state in functional components.

```jsx
const [darkMode, setDarkMode] = useState(false);
```

- `darkMode`: Stores the current theme.
- `setDarkMode`: Updates the theme.
- `false`: Initial value, meaning Light Mode is enabled.

### 2. toggleTheme() Function

```jsx
function toggleTheme() {
    setDarkMode(!darkMode);
}
```

This function changes the current theme.

- If `darkMode` is `false`, it becomes `true`.
- If `darkMode` is `true`, it becomes `false`.

### 3. Conditional Rendering

```jsx
{darkMode ? "Dark Mode" : "Light Mode"}
```

The ternary operator displays different text depending on the state.

### 4. Dynamic CSS Classes

```jsx
<div className={darkMode ? "container dark" : "container light"}>
```

React dynamically changes the CSS class based on the `darkMode` state.

## 🎯 Expected Output

**Light Mode:**
- White background.
- Black text.
- Button displays "Switch to Dark Mode".

**Dark Mode:**
- Dark background.
- White text.
- Button displays "Switch to Light Mode".

## 💡 Interview Questions

**Q1. What is useState in React?**

`useState` is a React Hook used to manage state inside functional components.

**Q2. What is conditional rendering?**

Conditional rendering means displaying UI elements based on a condition.

**Q3. What is the ternary operator?**

The ternary operator is a short way to write conditional expressions.

Syntax:

```javascript
condition ? trueExpression : falseExpression;
```

**Q4. Why do we use onClick in React?**

`onClick` is an event handler that executes a function when a user clicks an element.

**Q5. What happens when setDarkMode() is called?**

React updates the state and re-renders the component with the updated theme.

## 🚀 Future Improvements

- Save the selected theme in LocalStorage.
- Detect the user's system theme.
- Add smooth theme transitions.
- Create a reusable Theme Context.
- Add a toggle switch instead of a button.

## 👨‍💻 Learning Outcome

After completing this project, you will understand:

- React `useState` Hook.
- State management.
- Event handling.
- Conditional rendering.
- Dynamic CSS classes.
- Creating interactive React applications.

---

⭐ **If you find this project helpful, don't forget to star the repository!**
