# 🔄 React Previous & Next Array Navigation

A simple React.js project that demonstrates how to navigate through array elements using **Previous** and **Next** buttons with the React `useState()` hook.

This project is useful for beginners learning React state management and preparing for frontend developer interviews.

## 🚀 Features

- Display array elements one by one.
- Navigate to the next element.
- Navigate to the previous element.
- Disable Previous button on the first element.
- Disable Next button on the last element.
- Display current index and total elements.
- Simple and beginner-friendly code.

## 🛠️ Technologies Used

- React.js
- JavaScript (ES6)
- HTML5
- CSS3
- React Hooks (`useState`)

## 📂 Project Structure

```text
previous-next-react/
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

## 💻 Complete Source Code

### App.jsx

```jsx
import React, { useState } from "react";

export default function App() {

    const data = ["Apple", "Banana", "Mango", "Orange", "Grapes"];

    const [index, setIndex] = useState(0);

    const next = () => {
        if (index < data.length - 1) {
            setIndex(index + 1);
        }
    };

    const prev = () => {
        if (index > 0) {
            setIndex(index - 1);
        }
    };

    return (
        <div style={{ textAlign: "center", marginTop: "100px" }}>

            <h1>Array Previous & Next</h1>

            <h2>{data[index]}</h2>

            <button onClick={prev} disabled={index === 0}>
                Previous
            </button>

            <button onClick={next} disabled={index === data.length - 1}>
                Next
            </button>

            <h3>
                {index + 1} / {data.length}
            </h3>

        </div>
    );
}
```

## 📦 Installation & Setup

### 1. Clone Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to Project

```bash
cd previous-next-react
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start Development Server

```bash
npm run dev
```

### 5. Open in Browser

```text
http://localhost:5173
```

## ⚙️ How It Works

### 1. Create an Array

```javascript
const data = ["Apple", "Banana", "Mango", "Orange", "Grapes"];
```

Stores all elements that will be displayed.

### 2. Initialize State

```javascript
const [index, setIndex] = useState(0);
```

Stores the current array index.

### 3. Next Function

```javascript
const next = () => {
    if (index < data.length - 1) {
        setIndex(index + 1);
    }
};
```

Increases the index by one and displays the next element.

### 4. Previous Function

```javascript
const prev = () => {
    if (index > 0) {
        setIndex(index - 1);
    }
};
```

Decreases the index by one and displays the previous element.

### 5. Display Current Element

```jsx
<h2>{data[index]}</h2>
```

Displays the element at the current index.

## 📊 Output Example

| Action | Index | Display |
|---|---:|---|
| Initial | 0 | Apple |
| Next | 1 | Banana |
| Next | 2 | Mango |
| Next | 3 | Orange |
| Next | 4 | Grapes |
| Previous | 3 | Orange |

## 🧠 React Concepts Learned

- `useState()` Hook
- Array indexing
- Event handling
- Conditional rendering
- Button disabling
- State updates
- Array length property

## 🎯 Interview Questions

**Q1. What is useState in React?**

`useState` is a React Hook used to manage state inside functional components.

**Q2. What is the purpose of index?**

It stores the current position of the array element.

**Q3. Why do we use data.length - 1?**

Because array indexing starts from 0, the last index is always one less than the array length.

**Q4. Why do we use disabled?**

To prevent users from navigating outside the array boundaries.

**Q5. What happens when setIndex(index + 1) executes?**

React updates the index state and re-renders the component with the next array element.

## 🔮 Future Improvements

- Add
