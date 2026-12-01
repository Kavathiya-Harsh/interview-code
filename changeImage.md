# 🐶 Random Dog Image Generator (React.js)

A simple and beginner-friendly React.js project that fetches random dog images from a public API. Every time the user clicks the **Change Image** button, a new random dog image is displayed.

This project demonstrates the use of React Hooks, API integration, asynchronous JavaScript, and event handling.

## 🚀 Features

- Fetch random dog images using an API.
- Change images with a button click.
- Uses React `useState` Hook.
- Uses JavaScript `async/await`.
- Handles API errors using `try/catch`.
- Dynamically displays images using conditional rendering.
- Simple and beginner-friendly UI.

## 🛠️ Technologies Used

- React.js
- JavaScript (ES6+)
- HTML5
- CSS3
- Fetch API
- Dog CEO API

## 🌐 API Used

**Dog CEO API**

https://dog.ceo/api/breeds/image/random

This API returns a random dog image URL in JSON format.

Example API Response:

```json
{
    "message": "https://images.dog.ceo/breeds/hound-afghan/n02088094_1003.jpg",
    "status": "success"
}
```

## 📂 Project Structure

```text
random-dog-generator/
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

## 📦 Installation & Setup

### 1. Create a React Project

```bash
npm create vite@latest random-dog-generator -- --template react
```

### 2. Navigate to Project

```bash
cd random-dog-generator
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start Development Server

```bash
npm run dev
```

## 💻 Complete Code (App.jsx)

```jsx
import React, { useState } from "react";

export default function App() {
    const [image, setImage] = useState("");
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState("");

    async function getDogImage() {
        try {
            setLoading(true);
            setError("");

            const response = await fetch(
                "https://dog.ceo/api/breeds/image/random"
            );

            if (!response.ok) {
                throw new Error("Failed to fetch dog image");
            }

            const data = await response.json();

            if (data.status !== "success") {
                throw new Error("Unable to get dog image");
            }

            setImage(data.message);

        } catch (error) {
            setError(error.message);
            console.log("Error:", error);

        } finally {
            setLoading(false);
        }
    }

    return (
        <div>
            <h1>🐶 Random Dog Image Generator</h1>

            <button onClick={getDogImage} disabled={loading}>
                {loading ? "Loading..." : "Change Image"}
            </button>

            <br /><br />

            {error && <p>{error}</p>}

            {image && (
                <img
                    src={image}
                    alt="Random Dog"
                    width="300"
                />
            )}
        </div>
    );
}
```

## 🧠 React Concepts Covered

| Concept | Description |
|---|---|
| `useState()` | Manages image, loading, and error states. |
| `fetch()` | Makes an API request. |
| `async/await` | Handles asynchronous operations. |
| `try/catch` | Handles API errors. |
| `response.json()` | Converts API response into JSON. |
| `onClick` | Executes a function when the button is clicked. |
| Conditional Rendering | Displays the image only when available. |
| `finally` | Resets loading state after the request. |

## ⚙️ How It Works

1. Initially, the image state is empty.
2. The user clicks the **Change Image** button.
3. The `getDogImage()` function executes.
4. The Fetch API sends a request to the Dog CEO API.
5. The API returns a random dog image URL.
6. `setImage()` updates the React state.
7. React automatically updates the UI and displays the new image.

## 🎯 Learning Outcomes

After completing this project, you will understand:

- How to fetch data from an external API.
- How to use React Hooks.
- How to manage component state.
- How to handle asynchronous functions.
- How to handle API errors.
- How to render dynamic images in React.

## 👨‍💻 Author

**Harsh Patel**

Learning React.js | JavaScript | Node.js | Full Stack Development

---

⭐ If you find this project helpful, don't forget to give this repository a star!
