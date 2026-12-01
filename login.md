# 🔐 Node.js User Login API

A beginner-friendly **User Login REST API** built using Node.js, Express.js, MongoDB, Mongoose, and bcryptjs.

This project demonstrates how to implement user authentication by verifying email and password, checking registered users in MongoDB, and securely comparing hashed passwords.

It is designed for **Node.js learning, backend development practice, and interview preparation.**

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Features](#-features)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Environment Variables](#-environment-variables)
- [Run the Project](#-run-the-project)
- [API Documentation](#-api-documentation)
- [Request Body](#-request-body)
- [API Responses](#-api-responses)
- [Complete Source Code](#-complete-source-code)
- [Login Workflow](#-login-workflow)
- [Important Concepts](#-important-concepts)
- [How Password Verification Works](#-how-password-verification-works)
- [Testing with Postman](#-testing-with-postman)
- [Common Errors](#-common-errors)
- [Future Improvements](#-future-improvements)
- [Learning Outcomes](#-learning-outcomes)
- [Author](#-author)

---

## 🚀 Project Overview

The User Login API allows registered users to log in using their email and password.

The application:

1. Receives email and password from the client.
2. Validates the provided information.
3. Searches for the user in MongoDB.
4. Compares the entered password with the stored hashed password.
5. Returns a success or error response.

**Important:** Passwords are never stored or compared as plain text. The application uses bcryptjs for secure password hashing and verification.

---

## ✨ Features

- User Login REST API.
- MongoDB Database Integration.
- Mongoose Schema and Model.
- Email Validation.
- User Existence Verification.
- Password Verification using bcryptjs.
- Secure Password Comparison.
- JSON Request and Response.
- Async/Await Support.
- Try/Catch Error Handling.
- HTTP Status Code Handling.
- Environment Variable Configuration.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | JavaScript Runtime Environment |
| Express.js | Backend Web Framework |
| MongoDB | NoSQL Database |
| Mongoose | MongoDB Object Modeling |
| bcryptjs | Password Hashing and Verification |
| dotenv | Environment Variable Management |
| Postman | API Testing |

---

## 📂 Project Structure

```text
Node-Login-API/
│
├── node_modules/
│
├── server.js
│
├── .env
│
├── .gitignore
│
├── package.json
│
├── package-lock.json
│
└── README.md
```

---

## ⚙️ Installation and Setup

### Step 1: Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to Project

```bash
cd Node-Login-API
```

### Step 3: Initialize Node.js

```bash
npm init -y
```

### Step 4: Install Dependencies

```bash
npm install express mongoose bcryptjs dotenv
```

### Step 5: Install Nodemon

```bash
npm install --save-dev nodemon
```

---

## 🔑 Environment Variables

Create a `.env` file in the root directory.

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/myDatabase
```

**Important:** Never upload your actual `.env` file to GitHub.

Create a `.gitignore` file:

```gitignore
node_modules/
.env
```

You can provide a safe `.env.example` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

---

## ▶️ Run the Project

Start the server:

```bash
node server.js
```

Or use Nodemon:

```bash
npx nodemon server.js
```

Expected output:

```text
MongoDB Connected Successfully
Server running on port 5000
```

---

## 🔗 API Documentation

### User Login API

| Property | Description |
|---|---|
| API Name | User Login |
| HTTP Method | POST |
| Endpoint | `/login` |
| Base URL | `http://localhost:5000` |
| Full URL | `http://localhost:5000/login` |
| Content-Type | `application/json` |

---

## 📥 Request Body

Send the following JSON data through Postman.

```json
{
    "email": "harsh@gmail.com",
    "password": "123456"
}
```

### Request Parameters

| Field | Type | Required | Description |
|---|---|---|---|
| email | String | Yes | Registered user email |
| password | String | Yes | User's original password |

---

## 📤 API Responses

### 1. Successful Login

**Status Code:** `200 OK`

```json
{
    "success": true,
    "message": "Login Successfully",
    "user": {
        "id": "674abc123456789",
        "name": "Harsh",
        "email": "harsh@gmail.com"
    }
}
```

### 2. Missing Fields

**Status Code:** `400 Bad Request`

```json
{
    "success": false,
    "message": "Email and password are required"
}
```

### 3. Invalid Email Format

**Status Code:** `400 Bad Request`

```json
{
    "success": false,
    "message": "Invalid email format"
}
```

### 4. Invalid Credentials

**Status Code:** `401 Unauthorized`

```json
{
    "success": false,
    "message": "Invalid email or password"
}
```

### 5. Internal Server Error

**Status Code:** `500 Internal Server Error`

```json
{
    "success": false,
    "message": "Internal Server Error"
}
```

---

## 💻 Complete Source Code

### File: `server.js`

```javascript
const express = require("express");
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");
require("dotenv").config();

const app = express();

// Middleware
app.use(express.json());

// MongoDB Connection
mongoose.connect(process.env.MONGO_URI)
    .then(() => console.log("MongoDB Connected Successfully"))
    .catch((error) => console.log("MongoDB Error:", error.message));

// User Schema
const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
        trim: true
    },
    email: {
        type: String,
        required: true,
        unique: true,
        lowercase: true,
        trim: true
    },
    password: {
        type: String,
        required: true
    }
}, {
    timestamps: true
});

// User Model
const User = mongoose.model("User", userSchema);

// User Login API
app.post("/login", async (req, res) => {
    try {
        const { email, password } = req.body;

        // Check Required Fields
        if (!email || !password) {
            return res.status(400).json({
                success: false,
                message: "Email and password are required"
            });
        }

        // Email Validation
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

        if (!emailRegex.test(email)) {
            return res.status(400).json({
                success: false,
                message: "Invalid email format"
            });
        }

        // Find User
        const user = await User.findOne({
            email: email.trim().toLowerCase()
        });

        if (!user) {
            return res.status(401).json({
                success: false,
                message: "Invalid email or password"
            });
        }

        // Compare Password
        const isPasswordMatch = await bcrypt.compare(
            password,
            user.password
        );

        if (!isPasswordMatch) {
            return res.status(401).json({
                success: false,
                message: "Invalid email or password"
            });
        }

        // Login Success
        return res.status(200).json({
            success: true,
            message: "Login Successfully",
            user: {
                id: user._id,
                name: user.name,
                email: user.email
            }
        });

    } catch (error) {
        console.error("Login Error:", error.message);

        return res.status(500).json({
            success: false,
            message: "Internal Server Error"
        });
    }
});

// Start Server
const PORT = process.env.PORT || 5000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

---

## 🔄 Login Workflow

```text
             CLIENT
                |
                ▼
          POST /login
                |
                ▼
       Receive Email & Password
                |
                ▼
         Validate Required Fields
                |
                ▼
          Validate Email Format
                |
                ▼
          Find User in MongoDB
                |
                ▼
           User Exists?
             /      \
           No        Yes
           |          |
           ▼          ▼
         Error    Compare Password
                       |
                       ▼
                bcrypt.compare()
                       |
                       ▼
               Password Match?
                  /       \
                No         Yes
                |           |
                ▼           ▼
              Error     Login Success
                            |
                            ▼
                     Return User Data
```

---

## 📚 Important Concepts

### 1. What is Express.js?

Express.js is a Node.js framework used to build web servers and REST APIs.

```javascript
const express = require("express");

const app = express();
```

### 2. What is Middleware?

Middleware processes incoming requests before they reach the route handler.

```javascript
app.use(express.json());
```

It allows Express to read JSON data from the request body.

### 3. What is Mongoose?

Mongoose is an Object Data Modeling (ODM) library used to interact with MongoDB.

```javascript
const User = mongoose.model("User", userSchema);
```

### 4. What is findOne()?

`findOne()` searches for a single document that matches the given condition.

```javascript
const user = await User.findOne({ email });
```

### 5. What is bcrypt.compare()?

It compares a plain-text password with a previously hashed password.

```javascript
const isPasswordMatch = await bcrypt.compare(
    password,
    user.password
);
```

### 6. What is Async/Await?

Async/Await helps manage asynchronous operations in JavaScript.

```javascript
const user = await User.findOne({ email });
```

### 7. What is Try/Catch?

Try/Catch handles errors and prevents unexpected failures from going unhandled.

```javascript
try {
    // API Logic
} catch (error) {
    console.log(error);
}
```

---

## 🔐 How Password Verification Works

During registration, the password is hashed:

```javascript
const hashedPassword = await bcrypt.hash(password, 10);
```

The hashed password is saved in MongoDB.

During login, the entered password is verified:

```javascript
const isPasswordMatch = await bcrypt.compare(
    password,
    user.password
);
```

**Important Difference:**

| Registration | Login |
|---|---|
| `bcrypt.hash()` | `bcrypt.compare()` |
| Creates password hash | Verifies password |
| Saves hashed password | Checks stored hash |
| Used during signup | Used during login |

---

## 🧪 Testing with Postman

Follow these steps:

1. Open Postman.
2. Select the `POST` method.
3. Enter `http://localhost:5000/login`.
4. Select Body.
5. Select Raw.
6. Choose JSON.
7. Enter your registered email and password.
8. Click Send.

**Expected Result:** A successful login response containing the user's information.

**Note:** First register a user using the registration API. The login API only works with users already stored in MongoDB with bcrypt-hashed passwords.

---

## ⚠️ Common Errors

| Error | Possible Solution |
|---|---|
| MongoDB connection failed | Start MongoDB service |
| Cannot find module | Install dependencies |
| User not found | Register the user first |
| Invalid email or password | Check login credentials |
| req.body undefined | Add `express.json()` |
| bcrypt.compare() returns false | Ensure registration used bcrypt hashing |
| Port already in use | Change the PORT value |

---

## 🚀 Future Improvements

The following features can make this project a more complete authentication system:

- [ ] User Registration API
- [ ] JWT Authentication
- [ ] Access Token Generation
- [ ] Refresh Token
- [ ] Protected Routes
- [ ] User Logout API
- [ ] Forgot Password API
- [ ] Reset Password API
- [ ] Email Verification
- [ ] Role-Based Authentication
- [ ] Rate Limiting
- [ ] Input Validation using Joi or Zod
- [ ] Automated API Testing

---

## 🎯 Learning Outcomes

After completing this project, you will understand:

- How to create a Node.js server.
- How to build REST APIs using Express.js.
- How to connect MongoDB with Node.js.
- How to create Mongoose schemas and models.
- How to handle POST requests.
- How to retrieve data using `req.body`.
- How to find users using `findOne()`.
- How to verify passwords using bcryptjs.
- How to handle errors using try/catch.
- How to use HTTP status codes.
- How to test APIs using Postman.

---

## 👨‍💻 Author

**Harsh Patel**

- GitHub: [Your GitHub Profile](YOUR_GITHUB_PROFILE_URL)
- Project: Node.js User Login API

---

## ⭐ Support

If you find this project helpful for learning Node.js and backend development, please consider giving it a ⭐ on GitHub.

Your support motivates me to build more projects and improve my development skills.

---

**Happy Coding! 🚀**
