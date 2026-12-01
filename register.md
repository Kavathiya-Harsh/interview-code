## 💻 Complete Source Code

Create a file named `server.js` and add the following code:

### `server.js`

```javascript
const express = require("express");
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");

const app = express();

// Middleware
app.use(express.json());

// MongoDB Connection
mongoose.connect("mongodb://127.0.0.1:27017/myDatabase")
    .then(() => console.log("MongoDB Connected"))
    .catch((err) => console.log("MongoDB Error:", err));

// User Schema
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
    password: {
        type: String,
        required: true
    }
});

// User Model
const User = mongoose.model("User", userSchema);

// User Registration API
app.post("/register", async (req, res) => {
    try {
        const { name, email, password } = req.body;

        // Validate Required Fields
        if (!name || !email || !password) {
            return res.status(400).json({
                message: "All fields are required"
            });
        }

        // Check Existing User
        const existingUser = await User.findOne({ email });

        if (existingUser) {
            return res.status(409).json({
                message: "User already exists"
            });
        }

        // Hash Password
        const hashedPassword = await bcrypt.hash(password, 10);

        // Create New User
        const newUser = new User({
            name,
            email,
            password: hashedPassword
        });

        // Save User in MongoDB
        await newUser.save();

        // Success Response
        res.status(201).json({
            message: "User Registered Successfully"
        });

    } catch (error) {
        res.status(500).json({
            message: "Server Error",
            error: error.message
        });
    }
});

// Start Server
app.listen(5000, () => {
    console.log("Server running on port 5000");
});
```

---

### ▶️ Run the Application

```bash
node server.js
```

### 🧪 Test Registration API

**POST:** `http://localhost:5000/register`

**Request Body:**

```json
{
    "name": "Harsh",
    "email": "harsh@gmail.com",
    "password": "123456"
}
```

**Expected Response:**

```json
{
    "message": "User Registered Successfully"
}
```

**Note:** Make sure MongoDB is running before starting the application.
