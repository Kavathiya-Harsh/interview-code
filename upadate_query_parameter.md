# Update User Using Query Parameters — Express.js & MongoDB

## 📌 Overview

This project demonstrates how to update a user's age in MongoDB using **Express.js, Mongoose, and HTTP PUT requests with query parameters**.

The API finds a user by their name, updates their age, and returns the updated user document.

## 🚀 Technologies Used

- **Node.js** — JavaScript runtime environment
- **Express.js** — Web framework for building REST APIs
- **MongoDB** — NoSQL database
- **Mongoose** — ODM library for MongoDB

## 📂 Project Structure

```text
update-user-api/
├── server.js
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

### 1. Initialize the project

```bash
mkdir update-user-api
cd update-user-api
npm init -y
```

### 2. Install dependencies

```bash
npm install express mongoose
```

### 3. Start MongoDB

Make sure MongoDB is installed and running locally.

The application connects to:

```text
mongodb://127.0.0.1:27017/myDatabase
```

### 4. Create `server.js`

Add the following code:

```javascript
const express = require("express");
const mongoose = require("mongoose");

const app = express();

app.use(express.json());

// MongoDB Connection
mongoose.connect("mongodb://127.0.0.1:27017/myDatabase")
    .then(() => console.log("MongoDB Connected"))
    .catch((err) => console.log(err));

// Schema
const userSchema = new mongoose.Schema({
    name: String,
    age: Number,
    email: String
});

// Model
const User = mongoose.model("User", userSchema);

// Update using Query Parameters
app.put("/update", async (req, res) => {
    try {
        const { name, age } = req.query;

        const user = await User.findOneAndUpdate(
            { name: name },
            { age: Number(age) },
            { new: true }
        );

        if (!user) {
            return res.status(404).send("User not found");
        }

        res.send({
            message: "User Updated Successfully",
            user: user
        });

    } catch (error) {
        res.status(500).send(error.message);
    }
});

// Server
app.listen(5000, () => {
    console.log("Server running on port 5000");
});
```

### 5. Run the server

```bash
node server.js
```

Expected terminal output when the database connection succeeds:

```text
MongoDB Connected
Server running on port 5000
```

## 🔗 API Documentation

### Update User

| Property | Value |
|---|---|
| Method | `PUT` |
| Endpoint | `/update` |
| Port | `5000` |
| Content Type | Query parameters |
| Database | `myDatabase` |

**Request URL:**

```http
PUT http://localhost:5000/update?name=Harsh&age=22
```

Replace `Harsh` with the name of an existing user.

### Query Parameters

| Parameter | Type | Description |
|---|---|---|
| `name` | String | Identifies the user to update |
| `age` | Number | New age assigned to the user |

### Example Successful Response

If a matching user exists, the API returns HTTP `200 OK`.

```json
{
  "message": "User Updated Successfully",
  "user": {
    "_id": "674abc123456789012345678",
    "name": "Harsh",
    "age": 22,
    "email": "harsh@example.com"
  }
}
```

The `_id` is an illustrative example. MongoDB generates the actual document ID.

### Error Responses

**404 Not Found**

```text
User not found
```

Returned when no user matches the supplied name.

**500 Internal Server Error**

The current implementation returns an error message if an exception occurs during the database operation.

## 🧠 How the Code Works

### 1. Import dependencies

```javascript
const express = require("express");
const mongoose = require("mongoose");
```

- `express` creates the web server and API routes.
- `mongoose` connects the application to MongoDB and manages documents.

### 2. Connect to MongoDB

```javascript
mongoose.connect("mongodb://127.0.0.1:27017/myDatabase");
```

Connects Mongoose to the local MongoDB database named `myDatabase`.

### 3. Define the schema

```javascript
const userSchema = new mongoose.Schema({
    name: String,
    age: Number,
    email: String
});
```

A schema defines the expected structure and data types of user documents.

### 4. Create the model

```javascript
const User = mongoose.model("User", userSchema);
```

The `User` model provides methods to find, create, update, and delete user documents.

### 5. Read query parameters

```javascript
const { name, age } = req.query;
```

For the URL:

```text
/update?name=Harsh&age=22
```

Express provides:

```javascript
name = "Harsh";
age = "22";
```

**Important:** Query parameter values arrive as strings, so `Number(age)` converts the age to a number.

### 6. Update the user

```javascript
const user = await User.findOneAndUpdate(
    { name: name },
    { age: Number(age) },
    { new: true }
);
```

This operation:

- Finds the first user whose name matches.
- Updates the user's age.
- Returns the updated document because `new: true` is specified.

### 7. Handle errors

```javascript
if (!user) {
    return res.status(404).send("User not found");
}
```

If no matching document exists, the API returns a 404 response instead of a success message.

## 🧪 Testing the API

You can test the endpoint using Postman or another API client.

1. Start MongoDB.
2. Start the Express server.
3. Ensure a user with the requested name exists in the database.
4. Select the `PUT` method.
5. Enter the request URL:

```text
http://localhost:5000/update?name=Harsh&age=25
```

6. Click **Send**.
7. Check the response to verify that the user's age was updated.

You can also create a user beforehand using MongoDB Compass or a separate user-creation endpoint.

## ⚠️ Important Notes

- The current implementation updates only the first document matching the name.
- If multiple users share a name, the wrong user could be updated. A unique identifier such as MongoDB `_id` is preferable.
- Validate the `age` parameter before saving. `Number(age)` alone does not guarantee valid input.
- `findOneAndUpdate()` returns the original document unless `new: true` is provided.
- A `PUT` request conventionally represents replacing a resource, while this endpoint updates only one field. A `PATCH` endpoint may better describe this partial update.
- For production applications, add schema validation, proper error handling, and environment variables for database configuration.

## 🎯 Key Learning Outcomes

After completing this project, you should understand:

- How to create an Express.js server.
- How to connect MongoDB using Mongoose.
- How to define schemas and models.
- How to read query parameters using `req.query`.
- How to update documents using `findOneAndUpdate()`.
- How to use HTTP status codes such as `200`, `404`, and `500`.
- How to test REST API endpoints with Postman.

## 💼 Interview Questions

**1. What is `req.query` in Express.js?**

It is an object containing query string parameters from the request URL.

**2. What does `findOneAndUpdate()` do?**

It finds one document matching a filter and updates it.

**3. Why do we use `new: true`?**

It makes Mongoose return the updated document rather than the original document.

**4. What is the difference between `req.query` and `req.body`?**

- `req.query` reads parameters from the URL.
- `req.body` reads data sent in the request body, typically JSON when `express.json()` is enabled.

**5. What happens if the user does not exist?**

The API returns a `404 Not Found` response.

**6. Why do we use `async/await`?**

It allows asynchronous database operations to be written in a readable, sequential style while supporting error handling with `try/catch`.

---

## 📜 License

This project is intended for learning and educational purposes. You may modify and extend it for your own practice.
