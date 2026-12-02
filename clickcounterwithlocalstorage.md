# 🔢 React Click Counter with LocalStorage

A simple and beginner-friendly **Click Counter Application** built with React.js. This project allows users to increase, decrease, and reset a counter while automatically saving the count in the browser's LocalStorage.

Even after refreshing the browser or reopening the application, the previous counter value is restored.

## 🚀 Features

- ➕ **Increase Counter:** Increment the count by 1.
- ➖ **Decrease Counter:** Decrement the count by 1.
- 🔄 **Reset Counter:** Reset the count to 0.
- 💾 **LocalStorage Integration:** Automatically saves the counter value.
- 🔃 **Persistent Data:** Maintains the counter value after page refresh.
- ⚡ **React Hooks:** Uses `useState` and `useEffect` for state management.

## 🛠️ Technologies Used

- **React.js** – Building the user interface.
- **JavaScript (ES6+)** – Application logic.
- **HTML5** – Application structure.
- **CSS3** – Basic styling.
- **LocalStorage API** – Persistent browser storage.

## 📂 Project Structure

```text
click-counter/
│
├── public/
│
├── src/
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
│
├── package.json
└── README.md
```

## 💻 Complete Source Code

### 1. App.jsx

```jsx
import React, { useState, useEffect } from "react";

export default function App() {

    // Get saved count from LocalStorage
    const [count, setCount] = useState(() => {
        return Number(localStorage.getItem("count")) || 0;
    });

    // Save count whenever it changes
    useEffect(() => {
        localStorage.setItem("count", count);
    }, [count]);

    // Increase counter
    const increase = () => {
        setCount(count + 1);
    };

    // Decrease counter
    const decrease = () => {
        setCount(count - 1);
    };

    // Reset counter
    const reset = () => {
        setCount(0);
    };

    return (
        <div style={{ textAlign: "center", marginTop: "50px" }}>

            <h1>Click Counter</h1>

            <h2>Count: {count}</h2>

            <button onClick={increase}>
                Increase
            </button>

            <button onClick={decrease}>
                Decrease
            </button>

            <button onClick={reset}>
                Reset
            </button>

        </div>
    );
}
```

### 2. App.css (Optional Styling)

```css
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
}

button {
    padding: 10px 20px;
    margin: 8px;
    border: none;
    border-radius: 5px;
    background-color: #007bff;
    color: white;
    cursor: pointer;
    font-size: 16px;
}

button:hover {
    background-color: #0056b3;
}
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd click-counter
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

### 5. Open in Browser

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

## 🧠 React Concepts Covered

### 1. useState Hook

Used to manage the counter value.

```jsx
const [count, setCount] = useState(0);
```

### 2. useEffect Hook

Used to save the updated counter value in LocalStorage whenever the count changes.

```jsx
useEffect(() => {
    localStorage.setItem("count", count);
}, [count]);
```

### 3. LocalStorage API

**Get Data:**

```javascript
localStorage.getItem("count");
```

**Save Data:**

```javascript
localStorage.setItem("count", count);
```

## 💡 How It Works

1. When the application starts, it checks LocalStorage for a previously saved counter value.
2. If a saved value exists, React displays that value.
3. If no value exists, the counter starts at 0.
4. When the user clicks Increase or Decrease, the counter updates.
5. The `useEffect` hook automatically saves the updated value to LocalStorage.
6. When the browser refreshes, the application retrieves the previously saved value.

## 📚 Learning Outcomes

After completing this project, you will understand:

- How to manage state using React's `useState` hook.
- How to perform side effects using `useEffect`.
- How to use browser LocalStorage.
- How to persist data between page refreshes.
- How to handle button click events in React.
- How to build a simple interactive React application.

## 🔮 Future Improvements

- Add a minimum counter value of 0.
- Add custom increment and decrement values.
- Improve UI with responsive CSS.
- Add a dark/light mode.
- Display the total number of clicks.

## 👨‍💻 Author

**Harsh Patel**

GitHub: [Your GitHub Profile](https://github.com/)

---

⭐ If you found this project helpful, don't forget to give it a star!
