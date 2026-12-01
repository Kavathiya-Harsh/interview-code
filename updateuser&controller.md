# 🚀 Node.js – Update Controller and User Schema

A beginner-friendly REST API project demonstrating how to create a **User Schema, Mongoose Model, and Update Controller** using Node.js, Express.js, and MongoDB.

This project implements CRUD operations and demonstrates how to update user information using **HTTP PUT requests with query parameters**.

---

## 📌 Overview

This project demonstrates:

- Creating a MongoDB connection using Mongoose.
- Defining a User Schema with validation.
- Creating a Mongoose User Model.
- Implementing an Update Controller.
- Handling query parameters using `req.query`.
- Updating users using `findOneAndUpdate()`.
- Implementing CRUD API endpoints.
- Handling errors using `try/catch`.
- Managing HTTP status codes.

---

## 🛠️ Technologies Used

| Technology | Description |
|---|---|
| Node.js | JavaScript runtime environment |
| Express.js | Web framework for building REST APIs |
| MongoDB | NoSQL database |
| Mongoose | ODM library for MongoDB |
| Postman | API testing tool |

---

## 📂 Project Structure

This project uses a single-file implementation.

```text
update-user-api/
│
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

```bash
cd update-user-api
```

### 2. Initialize the Project

```bash
npm init -y
```

### 3. Install Dependencies

```bash
npm install express mongoose
```

### 4. Start MongoDB

Make sure MongoDB is installed and running locally.

MongoDB connection:

```text
mongodb://127.0.0.1:27017/myDatabase
```

### 5. Run the Server

```bash
node server.js
```

Expected terminal output:

```text
Server running on port 5000
MongoDB Connected
```

---

## 🧠 Understanding the Main Concepts

### 1. User Schema

A schema defines the structure and validation rules of documents stored in MongoDB.

```javascript
const userSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    age: {
        type: Number,
        required: true,
        min: 0
    },
    email: {
        type: String,
        required: true,
        unique: true
    }
});
```

### 2. User Model

The model provides methods to interact with the MongoDB collection.

```javascript
const User = mongoose.model("User", userSchema);
```

### 3. Update Controller

The controller contains the business logic for updating a user.

```javascript
const updateUser = async (req, res) => {
    try {
        const { name, age } = req.query;

        if (!name || age === undefined || age.trim() === "" || !Number.isFinite(Number(age))) {
            return res.status(400).json({
                message: "Valid name and age are required"
            });
        }

        const user = await User.findOneAndUpdate(
            { name: name },
            { age: Number(age) },
            {
                new: true,
                runValidators: true
            }
        );

        if (!user) {
            return res.status(404).json({
                message: "User Not Found"
            });
        }

        res.status(200).json({
            message: "User Updated Successfully",
            user
        });

    } catch (error) {
        res.status(500).json({
            message: error.message
        });
    }
};
```

### 4. Update Route

The route connects the API endpoint with the controller.

```javascript
app.put("/update", updateUser);
```

---

## 🔗 API Documentation

Base URL:

```text
http://localhost:5000
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/users` | Create a new user |
| GET | `/users` | Get all users |
| PUT | `/update?name=Harsh&age=25` | Update user age |
| DELETE | `/users/:id` | Delete user by ID |

---

## 🧪 API Testing with Postman

### 1. Create User

**Method:** `POST`

**Endpoint:**

```http
http://localhost:5000/users
```

**Request Body:**

Select `Body → raw → JSON`.

```json
{
    "name": "Harsh",
    "age": 22,
    "email": "harsh@gmail.com"
}
```

**Expected Response:**

```json
{
    "message": "User Created Successfully",
    "user": {
        "_id": "MongoDB_GENERATED_ID",
        "name": "Harsh",
        "age": 22,
        "email": "harsh@gmail.com"
    }
}
```

### 2. Get All Users

**Method:** `GET`

**Endpoint:**

```http
http://localhost:5000/users
```

Returns all users stored in MongoDB.

### 3. Update User Using Query Parameters

**Method:** `PUT`

**Endpoint:**

```http
http://localhost:5000/update?name=Harsh&age=25
```

**Query Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `name` | String | Identifies the user |
| `age` | Number | New age of the user |

**Expected Response:**

```json
{
    "message": "User Updated Successfully",
    "user": {
        "_id": "MongoDB_GENERATED_ID",
        "name": "Harsh",
        "age": 25,
        "email": "harsh@gmail.com"
    }
}
```

### 4. Delete User

**Method:** `DELETE`

**Endpoint:**

```http
http://localhost:5000/users/USER_ID
```

Deletes a user using their MongoDB document ID.

---

## ⚠️ Error Handling

The API handles common errors using HTTP status codes.

| Status Code | Description |
|---|---|
| 200 | Request successful |
| 201 | User created successfully |
| 400 | Invalid input or request |
| 404 | User not found or route not found |
| 500 | Internal server error |

### Example: User Not Found

```json
{
    "message": "User Not Found"
}
```

### Example: Invalid Input

```json
{
    "message": "Valid name and age are required"
}
```

---

## 📚 Important Node.js Interview Concepts

| Concept | Explanation |
|---|---|
| `req.params` | Access route parameters |
| `req.query` | Access URL query parameters |
| `req.body` | Access request body |
| `res.send()` | Send a response |
| `res.json()` | Send a JSON response |
| `res.status()` | Set HTTP status code |
| `mongoose.Schema()` | Define document structure |
| `mongoose.model()` | Create a Mongoose model |
| `findOneAndUpdate()` | Find and update one document |
| `async/await` | Handle asynchronous operations |
| `try/catch` | Handle runtime and database errors |

---

## 💼 Interview Questions and Answers

**1. What is a Controller in Node.js?**

A controller handles the business logic of an API. It receives requests, processes data, interacts with the database, and sends responses.

**2. What is a Schema in Mongoose?**

A schema defines the structure, data types, and validation rules of MongoDB documents.

**3. What is a Model in Mongoose?**

A model provides an interface for performing database operations such as creating, reading, updating, and deleting documents.

**4. What is `req.query`?**

It is used to access query parameters passed through the URL.

Example:

```text
/update?name=Harsh&age=25
```

```javascript
const { name, age } = req.query;
```

**5. What is `findOneAndUpdate()`?**

It finds one document matching the specified condition and updates it.

**6. Why do we use `new: true`?**

It returns the updated document instead of the original document.

**7. What is `runValidators: true`?**

It enables Mongoose schema validation during update operations.

**8. What is the difference between PUT and PATCH?**

- PUT is conventionally used to replace an entire resource.
- PATCH is used to update specific fields of a resource.

---

## ⚠️ Important Notes

- Make sure MongoDB is running before starting the server.
- The update endpoint currently identifies users by name.
- If multiple users have the same name, only the first matching user is updated.
- Using MongoDB `_id` is generally preferable for uniquely identifying users.
- `unique: true` creates a unique index; duplicate email errors should also be handled.
- This is a single-file learning project. Production applications should separate models, controllers, and routes.

---

## 🎯 Key Learning Outcomes

After completing this project, you will understand:

- How to create an Express.js server.
- How to connect MongoDB using Mongoose.
- How to create User Schemas and Models.
- How to implement controllers in Node.js.
- How to create REST API routes.
- How to update MongoDB documents using query parameters.
- How to handle API errors and HTTP status codes.
- How to test APIs using Postman.

---

## 📜 License

This project is created for educational purposes and Node.js interview preparation.

Feel free to explore, modify, and improve the code.

---

**⭐ If you find this project useful, consider giving it a star!**
