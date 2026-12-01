# 🚀 Node.js Update User API (Express + MongoDB)

A beginner-friendly Node.js project demonstrating how to update user information using **Express.js, MongoDB, and Mongoose**.

This project implements a REST API that updates user details using their MongoDB ID.

Perfect for Node.js backend development and interview preparation.

---

## 📌 Project Overview

The Update User API allows users to update their existing information in a MongoDB database.

### ✨ Features

- Connect Node.js with MongoDB.
- Create a User Schema using Mongoose.
- Create a User Model.
- Update users using MongoDB ID.
- Handle errors using `try...catch`.
- Validate updated data.
- Return updated user information.
- Handle cases where a user does not exist.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime environment |
| Express.js | Backend web framework |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| Postman | API testing |

---

## 📂 Project Structure

```text
node-update-user/
│
├── server.js
├── package.json
└── README.md
```

---

## 1️⃣ Complete Source Code (`server.js`)

```javascript
const express = require("express");
const mongoose = require("mongoose");

const app = express();

app.use(express.json());

// 1. MongoDB Connection
mongoose.connect("mongodb://127.0.0.1:27017/myDatabase")
    .then(() => console.log("MongoDB Connected"))
    .catch((err) => console.log(err));

// 2. User Schema
const userSchema = new mongoose.Schema({

    name: {
        type: String,
        required: true
    },

    email: {
        type: String,
        required: true,
        unique: true
    },

    age: {
        type: Number,
        required: true
    }

}, { timestamps: true });

// 3. User Model
const User = mongoose.model("User", userSchema);

// 4. Update User Controller
const updateUser = async (req, res) => {

    try {

        const { id } = req.params;

        const { name, email, age } = req.body;

        const updatedUser = await User.findByIdAndUpdate(
            id,
            {
                name,
                email,
                age
            },
            {
                new: true,
                runValidators: true
            }
        );

        if (!updatedUser) {
            return res.status(404).json({
                message: "User Not Found"
            });
        }

        res.status(200).json({
            message: "User Updated Successfully",
            user: updatedUser
        });

    } catch (error) {

        res.status(500).json({
            message: "Error Updating User",
            error: error.message
        });

    }

};

// 5. Update User Route
app.put("/update/:id", updateUser);

// 6. Start Server
app.listen(5000, () => {
    console.log("Server is running on port 5000");
});
```

---

## 2️⃣ Installation and Setup

### Step 1: Create Project Folder

```bash
mkdir node-update-user
cd node-update-user
```

### Step 2: Initialize Node.js

```bash
npm init -y
```

### Step 3: Install Dependencies

```bash
npm install express mongoose
```

### Step 4: Start MongoDB

Make sure your MongoDB server is running locally.

Database name:

```text
myDatabase
```

### Step 5: Run the Server

```bash
node server.js
```

Expected output:

```text
Server is running on port 5000
MongoDB Connected
```

---

## 3️⃣ API Testing Using Postman

### Update User API

| Property | Value |
|---|---|
| Method | PUT |
| Endpoint | `/update/:id` |
| Port | 5000 |
| Content-Type | application/json |

**API URL:**

```text
http://localhost:5000/update/USER_ID
```

Replace `USER_ID` with an actual MongoDB user ID.

### Request Body

Select:

`Body → raw → JSON`

```json
{
    "name": "Harsh",
    "email": "harsh@gmail.com",
    "age": 23
}
```

### Successful Response (200 OK)

```json
{
    "message": "User Updated Successfully",
    "user": {
        "_id": "USER_ID",
        "name": "Harsh",
        "email": "harsh@gmail.com",
        "age": 23
    }
}
```

### User Not Found (404)

```json
{
    "message": "User Not Found"
}
```

---

## 4️⃣ Important Code Explanation

### 1. MongoDB Connection

```javascript
mongoose.connect("mongodb://127.0.0.1:27017/myDatabase")
```

Connects the Node.js application to the MongoDB database.

### 2. User Schema

```javascript
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    age: Number
});
```

Defines the structure of user documents stored in MongoDB.

### 3. User Model

```javascript
const User = mongoose.model("User", userSchema);
```

Creates a Mongoose model used to perform database operations.

### 4. Get ID from URL

```javascript
const { id } = req.params;
```

Extracts the user ID from the API URL.

### 5. Get Data from Request Body

```javascript
const { name, email, age } = req.body;
```

Extracts updated user information sent by the client.

### 6. Update User

```javascript
const updatedUser = await User.findByIdAndUpdate(
    id,
    { name, email, age },
    { new: true, runValidators: true }
);
```

Updates the user document using its MongoDB ID.

**Options:**

- `new: true` – Returns the updated document.
- `runValidators: true` – Runs schema validation during the update.

---

## 5️⃣ Important Interview Concepts

| Concept | Purpose |
|---|---|
| `express()` | Creates an Express application |
| `express.json()` | Parses incoming JSON data |
| `mongoose.connect()` | Connects MongoDB |
| `mongoose.Schema()` | Creates database schema |
| `mongoose.model()` | Creates a Mongoose model |
| `findByIdAndUpdate()` | Updates a document using ID |
| `req.params` | Gets URL parameters |
| `req.body` | Gets request body data |
| `new: true` | Returns updated document |
| `runValidators: true` | Runs schema validation |
| `async/await` | Handles asynchronous operations |
| `try...catch` | Handles errors |

---

## 6️⃣ Node.js Interview Questions

**Q1. What is Mongoose?**

Mongoose is an ODM (Object Data Modeling) library for MongoDB and Node.js.

**Q2. What is a Schema?**

A Schema defines the structure, data types, and validation rules of documents in MongoDB.

**Q3. What is a Model?**

A Model provides an interface to interact with MongoDB collections.

**Q4. What is `findByIdAndUpdate()`?**

It finds a document using its MongoDB ID and updates the specified fields.

**Q5. What is `req.params`?**

It is used to access dynamic parameters from the URL.

Example:

```javascript
app.put("/update/:id", updateUser);
```

**Q6. What is `req.body`?**

It contains data sent by the client in the request body.

**Q7. Difference between PUT and PATCH?**

- PUT: Generally used to replace an entire resource.
- PATCH: Used to update specific fields of a resource.

**Q8. Why do we use `async/await`?**

To handle asynchronous operations in a cleaner and more readable way.

**Q9. Why do we use `try...catch`?**

To handle errors and prevent unhandled promise rejections in asynchronous controller logic.

---

## 7️⃣ API Execution Flow

Understand this flow for interviews:

```text
Client (Postman)
       |
       v
PUT Request
       |
       v
Express Route
       |
       v
Update Controller
       |
       v
Mongoose Model
       |
       v
MongoDB Database
       |
       v
Updated User Response
```

---

## 🎯 Learning Outcomes

After completing this project, you will understand:

- Creating a Node.js server.
- Connecting MongoDB with Mongoose.
- Creating Schema and Model.
- Writing an asynchronous controller.
- Updating documents using MongoDB ID.
- Handling API errors.
- Testing REST APIs using Postman.
- Understanding PUT requests.

---

## 🚀 Future Improvements

- Add user registration API.
- Add user login API.
- Add DELETE user API.
- Add GET all users API.
- Add JWT authentication.
- Add input validation.
- Use environment variables for database configuration.

---

## 👨‍💻 Author

**Harsh Patel**

Learning and practicing Node.js, Express.js, MongoDB, and Backend Development.

⭐ If you find this project helpful, don't forget to give this repository a star!
