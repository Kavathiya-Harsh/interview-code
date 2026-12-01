# Full Stack Developer Interview Preparation

A structured collection of interview questions, coding exercises, and
practical tasks gathered from interview experiences. Topics include
**JavaScript, React, Node.js, Express, MongoDB/Mongoose, authentication,
and DSA**.

Use this repository to revise concepts, practise implementation, and
prepare for technical interviews. The questions are organized by topic;
some are prompts only, so add your own solutions as you practise.

> **Code formatting:** Code examples use fenced Markdown blocks with language identifiers for GitHub syntax highlighting. GitHub automatically applies a readable monospace font; the font itself is controlled by GitHub's interface, not by the README.

## Table of Contents

-   [Overview](#overview)
-   [JavaScript](#javascript)
-   [React](#react)
-   [Node.js, Express, and MongoDB](#nodejs-express-and-mongodb)
-   [Data Structures and Algorithms](#data-structures-and-algorithms)
-   [HTML, CSS, and DOM](#html-css-and-dom)
-   [Practical Interview Tasks](#practical-interview-tasks)
-   [Example Solutions](#example-solutions)
-   [Preparation Checklist](#preparation-checklist)
-   [Notes](#notes)

## Overview

  -----------------------------------------------------------------------
  Area                                Main topics
  ----------------------------------- -----------------------------------
  JavaScript                          Promises, closures, currying,
                                      debounce, throttle, array methods,
                                      polyfills, output prediction

  React                               Hooks, API fetching, POST requests,
                                      filtering, pagination, forms, cart
                                      functionality

  Backend                             Express routes, CRUD, schemas,
                                      controllers, JWT, bcrypt,
                                      middleware, file uploads

  DSA                                 Strings, frequency counting,
                                      arrays, next greater/smaller
                                      element, patterns, searching

  HTML / DOM                          Events, button interactions, text
                                      and colour changes
  -----------------------------------------------------------------------

## JavaScript

### Core concepts

-   Predict the output of JavaScript snippets.
-   Explain and implement different types of functions.
-   Explain closures and lexical scope.
-   Implement currying.
-   Explain Promises, including `resolve`, `reject`, and Promise
    chaining.
-   Create a Promise that resolves after a delay using `setTimeout`,
    then handle it with `async/await`.
-   Understand `async` functions and `await`, including microtask
    execution order.
-   Explain `Promise.all()`, `Promise.allSettled()`, `Promise.race()`,
    and `Promise.any()`.
-   Explain `slice()` vs `splice()`.
-   Explain type coercion and strict equality.
-   Print an array without using a conventional loop.
-   Implement a `once()` function.
-   Implement debounce and throttle.
-   Explain polyfills and implement custom versions of `map()` and
    `filter()`.
-   Find the index of an element using different approaches, including
    `filter()` where appropriate.
-   Find all elements greater than a target value using multiple
    approaches.
-   Sort an array of product objects by price.
-   Use `map()`, `filter()`, and `reduce()` with arrays of objects.
-   Group people by role and return role-wise names.
-   Calculate averages using an array of keys and an object containing
    values.

### Output-prediction practice

Predict the output and explain why:

```javascript
console.log([] === []);
console.log(0 === false);
console.log(1 + "2" + 3);
console.log(1 + 2 + "3");
console.log(1 - "2" + 3);
console.log(1 - "2" - 3);
console.log(3 - "2");
console.log(3 * "2");
```

Also predict the order of logs when synchronous code, Promises, and
`await` are mixed.

### Array-method and polyfill practice

-   Write a custom `myMap()` implementation.
-   Write a custom `myFilter()` implementation.
-   Use `reduce()` to sort or aggregate product data.
-   Group an array of objects by a property such as `role`.
-   Find an element's index and distinguish between `find()`,
    `findIndex()`, and `filter()`.

## React

### Core React tasks

-   Fetch data from an API and display the results.
-   Fetch data only when a button is clicked.
-   Create category options dynamically from API data and filter items
    by the selected category.
-   Implement a POST request from a React form.
-   Create a form with three inputs; submit the values to an API and
    display the submitted data on screen.
-   Build a search filter for fetched data.
-   Implement an add-to-cart interaction.
-   Create a list with **Next** and **Previous** buttons, handling
    first-item and last-item edge cases.
-   Build a Todo List with add, delete, and search functionality.
-   Use a timer in React.
-   Connect a React frontend to a backend POST, GET, UPDATE, and DELETE
    API.
-   Understand routing and route-based navigation.

### API and form practice

-   Use `useState()` to manage form inputs and fetched data.
-   Use `useEffect()` for fetching data when a component mounts.
-   Handle loading, empty, and error states.
-   Check `response.ok` before parsing a successful response.
-   Use stable keys when rendering lists.
-   Update state immutably when adding or removing items.

## Node.js, Express, and MongoDB

### Schema and model

-   Create a Mongoose schema and model.
-   Add field types, required validation, trimming, uniqueness, and
    minimum values.
-   Create a soft-delete field such as `isDeleted`.
-   Query only records that have not been soft-deleted.
-   Understand the difference between a schema and a model.

### Routes and controllers

Implement CRUD endpoints: - **POST** --- create a record. - **GET** ---
retrieve one or more records. - **PUT/PATCH** --- update a record. -
**DELETE** --- delete a record or mark it as deleted. - Connect the
backend to MongoDB and add/find records. - Separate route definitions,
controllers, and models. - Validate request data and return suitable
HTTP status codes. - Handle errors consistently.

### Authentication and security

-   Build registration and login functionality.
-   Hash passwords using `bcrypt`.
-   Verify passwords during login.
-   Generate and verify JWTs.
-   Create JWT verification middleware.
-   Explain middleware and its role in request processing.
-   Protect routes so only authenticated requests can access them.
-   Understand where tokens are sent in an HTTP request.
-   Learn what Multer is used for when handling file uploads.

> **Security reminder:** Never store plain-text passwords or commit
> database credentials, JWT secrets, or API keys. Use environment
> variables and validate incoming data.

## Data Structures and Algorithms

### Strings

-   Count the frequency of each character in a string.
-   Convert a repeated-character string such as `aaabbcc` into a
    character-count representation such as `a3b2c2`.
-   Check whether one string is a substring of another.
-   Find a substring and reason about edge cases.
-   Solve string-frequency problems with objects or `Map`.
-   Handle repeated characters, single-character strings, and empty
    strings.

### Arrays

-   Move all zeroes to the end of an array.
-   Flatten a nested array.
-   Find the next greater element.
-   Find the next smaller element.
-   Find the next lower value according to the problem's exact
    definition.
-   Sort an array of objects by a selected property.
-   Find the first and last position of a target in a sorted array.
-   Calculate averages using array data and object lookups.

### Pattern printing

-   Print a diamond pattern.
-   Print a hollow square.
-   Print a Christmas tree pattern --- focus first on the approach and
    logic.

### Referenced problem

-   [Find First and Last Position of Element in Sorted Array ---
    LeetCode](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/description/)

## HTML, CSS, and DOM

-   Create a `div`, a button, and an `h1`.
-   On button click, change the element's colour and heading text.
-   Practise event listeners and DOM selection.
-   Understand how event handlers update the page.

## Practical Interview Tasks

Use these as mini-project exercises:

1.  **React Todo List:** Add a person's name and ID, remove entries, and
    search the list.
2.  **React API Explorer:** Fetch data, create category filters, and
    display filtered results.
3.  **React Form + POST:** Collect form input, send it to an API, and
    show the returned record.
4.  **Backend CRUD API:** Create a Mongoose model and implement create,
    read, update, and delete routes.
5.  **JWT Authentication:** Implement registration, password hashing,
    login, token creation, and protected routes.
6.  **Role Grouping:** Convert a list of `{ name, role }` objects into
    an object whose keys are roles and values are arrays of names.
7.  **Character Frequency:** Count characters in a string and return a
    key-value object.
8.  **Array Navigation:** Display array values with Next and Previous
    buttons, including boundary cases.
9.  **Pattern Challenge:** Print a diamond, hollow square, and Christmas
    tree.
10. **Array Algorithms:** Solve move-zeroes, flatten-array, and
    next-greater/next-smaller problems.

## Example Solutions

### 1. Promise with `setTimeout` and `async/await`

```javascript
function createPromise() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const success = true;

      if (success) {
        resolve({ message: "Promise resolved!" });
      } else {
        reject(new Error("Promise rejected!"));
      }
    }, 2000);
  });
}

async function handlePromise() {
  try {
    const data = await createPromise();
    console.log(data);
  } catch (error) {
    console.error(error.message);
  }
}

handlePromise();
```

**Key points** - A Promise represents a result that may become available
later. - `setTimeout()` schedules the callback after the specified
delay. - `resolve()` fulfils the Promise; `reject()` rejects it. -
`await` pauses the surrounding async function until the Promise
settles. - `try...catch` handles a rejection.

### 2. Fetch products and filter by category in React

```jsx
import { useEffect, useState } from "react";

export default function App() {
  const [products, setProducts] = useState([]);
  const [selectedCategory, setSelectedCategory] = useState("all");
  const [error, setError] = useState("");

  useEffect(() => {
    async function fetchProducts() {
      try {
        const response = await fetch("https://dummyjson.com/products");

        if (!response.ok) {
          throw new Error("Failed to fetch products");
        }

        const data = await response.json();
        setProducts(data.products);
      } catch (err) {
        setError(err.message);
      }
    }

    fetchProducts();
  }, []);

  const categories = [
    ...new Set(products.map((product) => product.category)),
  ];

  const filteredProducts =
    selectedCategory === "all"
      ? products
      : products.filter(
          (product) => product.category === selectedCategory
        );

  return (
    <main>
      <h1>Products</h1>

      <label htmlFor="category">Filter by category: </label>
      <select
        id="category"
        value={selectedCategory}
        onChange={(event) => setSelectedCategory(event.target.value)}
      >
        <option value="all">All categories</option>
        {categories.map((category) => (
          <option key={category} value={category}>
            {category}
          </option>
        ))}
      </select>

      {error && <p role="alert">{error}</p>}

      <section>
        {filteredProducts.map((product) => (
          <article key={product.id}>
            <h2>{product.title}</h2>
            <p>Category: {product.category}</p>
            <p>Price: ${product.price}</p>
          </article>
        ))}
      </section>
    </main>
  );
}
```

**Key points** - `useEffect()` fetches products when the component
mounts. - `Set` removes duplicate category names. - The `<select>`
updates the selected category. - `filter()` derives the visible products
from the selected category.

### 3. Mongoose Student schema and POST route

This example uses ES modules and assumes MongoDB is available.

```javascript
import express from "express";
import mongoose from "mongoose";

const app = express();
app.use(express.json());

await mongoose.connect(process.env.MONGODB_URI);

const studentSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true,
  },
  email: {
    type: String,
    required: true,
    unique: true,
    trim: true,
  },
  age: {
    type: Number,
    required: true,
    min: 1,
  },
});

const Student = mongoose.model("Student", studentSchema);

app.post("/students", async (req, res) => {
  try {
    const { name, email, age } = req.body;
    const student = await Student.create({ name, email, age });

    return res.status(201).json({
      message: "Student created successfully",
      student,
    });
  } catch (error) {
    return res.status(400).json({
      message: "Could not create student",
      error: error.message,
    });
  }
});

app.listen(3000, () => {
  console.log("Server running on http://localhost:3000");
});
```

**Example request**

```http
POST /students
Content-Type: application/json
```

```json
{
  "name": "Example Student",
  "email": "student@example.com",
  "age": 21
}
```

**Setup notes** 1. Install dependencies: `npm install express mongoose`
2. Add `"type": "module"` to `package.json`. 3. Set `MONGODB_URI` in
your environment. 4. Start the server and send a POST request to
`/students`.

> For a production API, add stronger request validation, avoid returning
> raw internal error details, and handle duplicate-email errors with an
> appropriate status code.

### 4. React POST request example

This demonstrates sending a title to a sample API and displaying the
returned response. The DummyJSON endpoint is for practice and does not
persist the created product permanently.

```jsx
import { useState } from "react";

export default function App() {
  const [title, setTitle] = useState("");
  const [items, setItems] = useState([]);
  const [error, setError] = useState("");

  async function handleSubmit(event) {
    event.preventDefault();
    setError("");

    if (!title.trim()) {
      setError("Please enter a title.");
      return;
    }

    try {
      const response = await fetch("https://dummyjson.com/products/add", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ title: title.trim() }),
      });

      if (!response.ok) {
        throw new Error("Failed to create product");
      }

      const createdItem = await response.json();
      setItems((currentItems) => [...currentItems, createdItem]);
      setTitle("");
    } catch (err) {
      setError(err.message);
    }
  }

  return (
    <main>
      <h1>Add a product</h1>

      <form onSubmit={handleSubmit}>
        <input
          value={title}
          onChange={(event) => setTitle(event.target.value)}
          placeholder="Enter a title"
          aria-label="Product title"
        />
        <button type="submit">Add</button>
      </form>

      {error && <p role="alert">{error}</p>}

      {items.map((item) => (
        <article key={item.id}>
          <p>ID: {item.id}</p>
          <p>{item.title}</p>
        </article>
      ))}
    </main>
  );
}
```

## Preparation Checklist

-   [ ] Explain each concept in your own words.
-   [ ] Write solutions without copying.
-   [ ] Test empty inputs, invalid values, and boundary cases.
-   [ ] Practise both implementation and time/space complexity for DSA.
-   [ ] Handle API loading, success, and error states.
-   [ ] Validate backend input and return suitable status codes.
-   [ ] Understand JWT verification and password hashing.
-   [ ] Keep secrets in environment variables.
-   [ ] Revisit incorrect answers and document the key lesson.

## Notes

-   This is an interview-practice question bank compiled from shared
    interview experiences; it is not an official question set or a
    guarantee of what any interviewer will ask.
-   Some original entries are brief prompts rather than complete
    questions. Clarify assumptions before coding.
-   API behaviour and third-party services can change; check the
    relevant documentation when practising.
-   Add your own solutions, test cases, and explanations as you
    progress.

------------------------------------------------------------------------

**Keep practising, focus on understanding the logic, and write clean,
testable code.**
