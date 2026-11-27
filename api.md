# React Fetch API — User Data & Filtering

A beginner-friendly React JS project demonstrating how to fetch user data from an API, display it dynamically, and search users using JavaScript array methods.

## 📌 Project Overview

This project demonstrates three concepts:

1. **Fetch API in React** — Retrieve user data from an external REST API.
2. **Fetch API with `filter()`** — Search users by name using the JavaScript `filter()` method.
3. **Fetch API with `forEach()`** — Filter users manually using `forEach()` and store matching results in an array.

The project uses [JSONPlaceholder](https://jsonplaceholder.typicode.com/users), a free fake REST API for testing and learning.

## ✨ Features

- Fetch user data from an external API.
- Display user names, email addresses, and phone numbers.
- Search users by name.
- Use `async/await` for asynchronous operations.
- Handle HTTP errors with `response.ok`.
- Handle errors using `try...catch`.
- Practice JavaScript array methods: `map()`, `filter()`, and `forEach()`.
- Render dynamic lists using React state.

## 🛠️ Technologies Used

- React.js
- JavaScript (ES6+)
- HTML and JSX
- Fetch API
- CSS (optional)

## 📁 Project Structure

```text
react-fetch-api/
├── public/
├── src/
│   ├── components/
│   │   ├── UserFetch.jsx
│   │   ├── UserFilter.jsx
│   │   └── UserForEach.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── README.md
```

*Note: This is a suggested structure. Adjust the filenames to match your actual project.*

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

Replace `<YOUR_REPOSITORY_URL>` with your actual GitHub repository URL.

### 2. Navigate to the Project Directory

```bash
cd react-fetch-api
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

If you created the project using Create React App instead of Vite, use:

```bash
npm start
```

### 5. Open the Application

Open the local URL shown in your terminal, commonly `http://localhost:5173` for Vite.

## 📚 Example 1: Fetch API in React

This component fetches users when the button is clicked and displays their details.

```jsx
import React, { useState } from "react";

export default function UserFetch() {
  const [users, setUsers] = useState([]);
  const [error, setError] = useState("");

  const getData = async () => {
    try {
      setError("");

      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
      );

      if (!response.ok) {
        throw new Error("Failed to fetch data");
      }

      const data = await response.json();
      setUsers(data);
    } catch (error) {
      setError(error.message);
      console.error("Error:", error.message);
    }
  };

  return (
    <div>
      <h1>Fetch API in React JS</h1>

      <button onClick={getData}>Get Data</button>

      {error && <p role="alert">{error}</p>}

      {users.map((user) => (
        <div key={user.id} className="user-card">
          <h3>{user.name}</h3>
          <p>Email: {user.email}</p>
          <p>Phone: {user.phone}</p>
        </div>
      ))}
    </div>
  );
}
```

### How It Works

- `useState([])` initializes an empty array to store users.
- `fetch()` sends a request to the API.
- `await response.json()` converts the response body into JavaScript data.
- `setUsers(data)` updates the React state.
- `map()` renders each user in the UI.
- `key={user.id}` gives each rendered item a stable key.
- `try...catch` handles request and parsing errors.

## 🔎 Example 2: Fetch API with `filter()`

This example adds a search input that filters users by name.

```jsx
import React, { useState } from "react";

export default function UserFilter() {
  const [users, setUsers] = useState([]);
  const [search, setSearch] = useState("");
  const [error, setError] = useState("");

  const getData = async () => {
    try {
      setError("");

      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
      );

      if (!response.ok) {
        throw new Error("Failed to fetch data");
      }

      const data = await response.json();
      setUsers(data);
    } catch (error) {
      setError(error.message);
      console.error("Error:", error.message);
    }
  };

  const filteredUsers = users.filter((user) =>
    user.name.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div>
      <h1>Fetch API with Filter</h1>

      <button onClick={getData}>Get Data</button>

      <input
        type="text"
        placeholder="Search user..."
        value={search}
        onChange={(event) => setSearch(event.target.value)}
      />

      {error && <p role="alert">{error}</p>}

      {filteredUsers.map((user) => (
        <div key={user.id} className="user-card">
          <h3>{user.name}</h3>
          <p>Email: {user.email}</p>
          <p>Phone: {user.phone}</p>
        </div>
      ))}

      {users.length > 0 && filteredUsers.length === 0 && (
        <p>No users found.</p>
      )}
    </div>
  );
}
```

### How `filter()` Works

```javascript
const filteredUsers = users.filter((user) =>
  user.name.toLowerCase().includes(search.toLowerCase())
);
```

- `filter()` creates a new array containing elements that satisfy a condition.
- `toLowerCase()` makes the search case-insensitive.
- `includes()` checks whether a name contains the search text.
- React updates the displayed results whenever `search` changes.

**Example:** Searching for `lea` matches a user named `Leanne Graham`.

## 🔁 Example 3: Fetch API with `forEach()`

This example performs the same search using `forEach()` instead of `filter()`.

```jsx
import React, { useState } from "react";

export default function UserForEach() {
  const [users, setUsers] = useState([]);
  const [search, setSearch] = useState("");
  const [error, setError] = useState("");

  const getData = async () => {
    try {
      setError("");

      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
      );

      if (!response.ok) {
        throw new Error("Failed to fetch data");
      }

      const data = await response.json();
      setUsers(data);
    } catch (error) {
      setError(error.message);
      console.error("Error:", error.message);
    }
  };

  const filteredUsers = [];

  users.forEach((user) => {
    if (
      user.name.toLowerCase().includes(search.toLowerCase())
    ) {
      filteredUsers.push(user);
    }
  });

  return (
    <div>
      <h1>Fetch API Using forEach</h1>

      <button onClick={getData}>Get Data</button>

      <input
        type="text"
        placeholder="Search user..."
        value={search}
        onChange={(event) => setSearch(event.target.value)}
      />

      {error && <p role="alert">{error}</p>}

      {filteredUsers.map((user) => (
        <div key={user.id} className="user-card">
          <h3>{user.name}</h3>
          <p>Email: {user.email}</p>
          <p>Phone: {user.phone}</p>
        </div>
      ))}

      {users.length > 0 && filteredUsers.length === 0 && (
        <p>No users found.</p>
      )}
    </div>
  );
}
```

### How `forEach()` Works

1. Create an empty array called `filteredUsers`.
2. Iterate through each user using `forEach()`.
3. Check whether the user's name matches the search text.
4. Add matching users to the array using `push()`.
5. Render the resulting array using `map()`.

**Important:** `forEach()` does not return a filtered array. It executes a callback for each element, so we manually create and populate a new array.

## ⚖️ Difference Between `map()`, `filter()`, and `forEach()`

| Method | Purpose | Return value | Common use |
|---|---|---|---|
| `map()` | Transform each element | New array | Rendering or transforming data |
| `filter()` | Select matching elements | New array | Searching and filtering |
| `forEach()` | Execute logic for each element | `undefined` | Iteration and side effects |

### Which Method Should You Use?

- Use `map()` to render a list of users in React.
- Use `filter()` when you need to find matching users.
- Use `forEach()` when you want to perform custom logic for each user.

For this search feature, `filter()` is generally the clearest and most concise approach.

## 🧠 Key Concepts Learned

- React functional components
- The `useState` Hook
- Asynchronous JavaScript
- `async` and `await`
- Fetch API and HTTP responses
- JSON parsing
- Error handling
- Controlled input fields
- Dynamic rendering with `map()`
- Searching with `filter()`
- Iteration with `forEach()`

## 🔮 Future Improvements

- Add loading indicators while fetching data.
- Add a retry button for failed requests.
- Search by email and phone number.
- Add sorting by user name.
- Display users in responsive cards.
- Move API logic into a reusable custom Hook.
- Add automated tests for fetching and filtering.
- Add pagination for larger datasets.

## 🔗 Useful Resources

- [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [MDN: Array.prototype.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [MDN: Array.prototype.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [MDN: Array.prototype.forEach()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [React: useState](https://react.dev/reference/react/useState)
- [JSONPlaceholder API](https://jsonplaceholder.typicode.com/)

## 👨‍💻 Author

**Your Name**

- GitHub: [Your GitHub Profile](https://github.com/)

Update the author name, GitHub profile URL, and repository URL before publishing.

## 📄 License

This project is available for educational and learning purposes. Add a license file if you intend to distribute the project under a specific open-source license.
