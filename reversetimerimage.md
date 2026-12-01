# ⏳ React Reverse Timer with Image Display

A simple and interactive **Reverse Countdown Timer** built using React.js. The timer starts at 10 seconds and automatically decreases every second. When the countdown reaches zero, a completion message and an image are displayed on the screen.

## 🚀 Features

- ⏱️ Countdown starts from 10 seconds.
- 🔄 Automatically decreases every second.
- ⚛️ Uses React `useState` to manage timer state.
- 🔁 Uses React `useEffect` to handle timer functionality.
- 🧹 Uses `clearTimeout()` to clean up the timer.
- 🎉 Displays a completion message when the timer reaches zero.
- 🖼️ Automatically displays an image when the countdown finishes.
- 📱 Simple and responsive UI.

## 🛠️ Technologies Used

- React.js
- JavaScript (ES6+)
- HTML5
- CSS3
- React Hooks (`useState`, `useEffect`)

## 📂 Project Structure

```text
reverse-timer/
│
├── public/
│
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── package.json
└── README.md
```

## 📥 Installation & Setup

**Step 1: Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**Step 2: Navigate to the project folder**

```bash
cd reverse-timer
```

**Step 3: Install dependencies**

```bash
npm install
```

**Step 4: Start the development server**

```bash
npm run dev
```

**Step 5: Open in browser**

```text
http://localhost:5173
```

## 💻 Complete Source Code

### `App.jsx`

```jsx
import React, { useState, useEffect } from "react";

export default function App() {

    const [time, setTime] = useState(10);

    useEffect(() => {

        if (time === 0) return;

        const timer = setTimeout(() => {
            setTime((prev) => prev - 1);
        }, 1000);

        return () => clearTimeout(timer);

    }, [time]);

    return (
        <div style={{ textAlign: "center", marginTop: "100px" }}>

            <h1>Reverse Timer</h1>

            <h2>{time}</h2>

            {time === 0 && (
                <div>
                    <h2>Time's Up! 🎉</h2>

                    <img
                        src="https://picsum.photos/300/200"
                        alt="Timer finished"
                        width="300"
                    />
                </div>
            )}

        </div>
    );
}
```

## 🧠 React Concepts Explained

### 1. useState()

Used to manage the countdown timer value.

```jsx
const [time, setTime] = useState(10);
```

- `time`: Stores the current countdown value.
- `setTime`: Updates the countdown value.
- `10`: Initial timer value.

### 2. useEffect()

Used to execute the countdown logic whenever the timer value changes.

```jsx
useEffect(() => {
    // Timer logic
}, [time]);
```

The dependency array `[time]` ensures that the effect runs whenever `time` changes.

### 3. setTimeout()

Decreases the timer by one after every 1000 milliseconds (1 second).

```jsx
const timer = setTimeout(() => {
    setTime((prev) => prev - 1);
}, 1000);
```

### 4. clearTimeout()

Cleans up the previous timer before creating another one.

```jsx
return () => clearTimeout(timer);
```

This prevents unnecessary timers from running.

### 5. Conditional Rendering

Displays the completion message and image only when the timer reaches zero.

```jsx
{time === 0 && (
    <div>
        <h2>Time's Up! 🎉</h2>
        <img src="https://picsum.photos/300/200" alt="Timer finished" />
    </div>
)}
```

## 📚 What I Learned

Through this project, I practiced:

- React Functional Components.
- React Hooks (`useState` and `useEffect`).
- Countdown timer implementation.
- JavaScript `setTimeout()` and `clearTimeout()`.
- Conditional Rendering in React.
- Managing component state.
- Handling side effects in React.

## 🔮 Future Improvements

- Add Start and Stop buttons.
- Add Reset functionality.
- Allow users to set a custom countdown time.
- Display different images when the timer finishes.
- Add sound notification when the countdown reaches zero.

## 👨‍💻 Author

**Harsh Patel**

GitHub: [Add Your GitHub Profile](YOUR_GITHUB_PROFILE_URL)

---

⭐ If you find this project useful, consider giving it a star!
