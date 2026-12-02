# ⏱️ React Stopwatch App

A simple and beginner-friendly **Stopwatch Application** built with React.js. This project allows users to start, stop, pause, and reset a stopwatch while displaying elapsed time in hours, minutes, and seconds.

It demonstrates important React concepts such as `useState`, `useEffect`, `useRef`, and JavaScript timer functions.

## 🚀 Features

- ▶️ **Start Stopwatch:** Start the stopwatch with a button click.
- ⏸️ **Stop Stopwatch:** Pause the stopwatch without losing elapsed time.
- 🔄 **Reset Stopwatch:** Reset the stopwatch back to `00:00:00`.
- ⏱️ **Real-Time Updates:** Automatically updates every second.
- 🕒 **Time Formatting:** Displays time in `HH:MM:SS` format.
- ⚡ **React Hooks:** Uses `useState`, `useEffect`, and `useRef`.
- 🧹 **Interval Cleanup:** Prevents unnecessary intervals using `clearInterval()`.
- 🔒 **Button Control:** Disables Start and Stop buttons when appropriate.

## 🛠️ Technologies Used

- **React.js** – Building the user interface.
- **JavaScript (ES6+)** – Application logic.
- **HTML5** – Application structure.
- **CSS3** – Styling.
- **React Hooks** – State and side-effect management.

## 📂 Project Structure

```text
react-stopwatch/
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
import React, { useState, useEffect, useRef } from "react";

export default function App() {

    const [time, setTime] = useState(0);
    const [running, setRunning] = useState(false);

    const intervalRef = useRef(null);

    // Start and Stop Stopwatch
    useEffect(() => {

        if (running) {
            intervalRef.current = setInterval(() => {
                setTime((prev) => prev + 1);
            }, 1000);
        }

        return () => clearInterval(intervalRef.current);

    }, [running]);

    // Start
    const start = () => {
        setRunning(true);
    };

    // Stop
    const stop = () => {
        setRunning(false);
    };

    // Reset
    const reset = () => {
        setRunning(false);
        setTime(0);
    };

    // Format time
    const formatTime = () => {

        const hours = Math.floor(time / 3600);
        const minutes = Math.floor((time % 3600) / 60);
        const seconds = time % 60;

        return `${String(hours).padStart(2, "0")}:${String(minutes).padStart(2, "0")}:${String(seconds).padStart(2, "0")}`;
    };

    return (
        <div style={{ textAlign: "center", marginTop: "50px" }}>

            <h1>React Stopwatch</h1>

            <h2>{formatTime()}</h2>

            <button onClick={start} disabled={running}>
                Start
            </button>

            <button onClick={stop} disabled={!running}>
                Stop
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

div {
    text-align: center;
}

h1 {
    color: #333;
    font-size: 32px;
}

h2 {
    font-size: 48px;
    color: #007bff;
    margin: 25px 0;
    font-family: monospace;
}

button {
    padding: 12px 25px;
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

button:disabled {
    background-color: #aaa;
    cursor: not-allowed;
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
cd react-stopwatch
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

Used to manage the stopwatch time and running status.

```jsx
const [time, setTime] = useState(0);
const [running, setRunning] = useState(false);
```

- `time` stores elapsed time in seconds.
- `running` determines whether the stopwatch is active.

### 2. useEffect Hook

Used to start and clean up the stopwatch interval.

```jsx
useEffect(() => {

    if (running) {
        intervalRef.current = setInterval(() => {
            setTime((prev) => prev + 1);
        }, 1000);
    }

    return () => clearInterval(intervalRef.current);

}, [running]);
```

- Runs whenever the `running` state changes.
- Starts the interval when the stopwatch is running.
- Clears the previous interval during cleanup.

### 3. useRef Hook

Used to store the interval ID without causing unnecessary re-renders.

```jsx
const intervalRef = useRef(null);
```

### 4. setInterval()

Executes a function repeatedly after a specified time interval.

```javascript
setInterval(() => {
    setTime((prev) => prev + 1);
}, 1000);
```

### 5. clearInterval()

Stops the running interval.

```javascript
clearInterval(intervalRef.current);
```

### 6. Time Formatting

Converts total seconds into hours, minutes, and seconds.

```javascript
const hours = Math.floor(time / 3600);
const minutes = Math.floor((time % 3600) / 60);
const seconds = time % 60;
```

Example:

```text
3665 seconds = 01:01:05
```

## 💡 How It Works

1. Initially, the stopwatch displays `00:00:00`.
2. When the user clicks **Start**, the stopwatch begins counting.
3. The `setInterval()` function increases the time every second.
4. When the user clicks **Stop**, the stopwatch pauses without losing the current time.
5. When the user clicks **Start** again, counting resumes.
6. When the user clicks **Reset**, the stopwatch stops and returns to zero.
7. The `useEffect` cleanup function clears the previous interval to prevent multiple timers from running simultaneously.

## 📚 Learning Outcomes

After completing this project, you will understand:

- How to use React's `useState` hook.
- How to manage side effects using `useEffect`.
- How to store values using `useRef`.
- How JavaScript `setInterval()` works.
- How to stop intervals using `clearInterval()`.
- How to implement Start, Stop, and Reset functionality.
- How to format time using JavaScript.
- How to prevent memory leaks with effect cleanup.

## 🔮 Future Improvements

- Add milliseconds display.
- Add a Lap Time feature.
- Add a Pause and Resume feature.
- Improve the UI with responsive CSS.
- Add dark/light mode.
- Add sound notifications.

## 👨‍💻 Author

**Harsh Patel**

GitHub: [Your GitHub Profile](https://github.com/)

---

⭐ If you found this project helpful, don't forget to give it a star!
