# JavaScript Object & Reduce() Practice

A beginner-friendly JavaScript practice repository covering **Array Methods, Object Iteration, String Manipulation, and the `reduce()` method**.

This repository contains four practical JavaScript problems commonly asked in coding interviews.

## 📚 Topics Covered

1. Frequency of Departments Using `reduce()`
2. Character Frequency in a String Using `reduce()`
3. Calculate Total Product Price from an Object
4. Calculate Total Product Price from an Array

---

## 1. Frequency of Departments Using reduce()

### Problem Statement

Given an array of employee objects, count how many employees belong to each department.

### Code

```javascript
const employees = [
    { name: "Harsh", department: "IT" },
    { name: "Rahul", department: "HR" },
    { name: "Amit", department: "IT" },
    { name: "Jay", department: "Sales" },
    { name: "Raj", department: "HR" },
    { name: "Vijay", department: "IT" }
];

const frequency = employees.reduce((acc, employee) => {

    const department = employees.department;

    acc[department] = (acc[department] || 0) + 1;

    return acc;

}, {});

console.log(frequency);
```

### Output

```javascript
{
    IT: 3,
    HR: 2,
    Sales: 1
}
```

### Explanation

- `reduce()` iterates through every employee.
- `acc` stores the department frequency.
- `employee.department` gets the current employee's department.
- `acc[department] || 0` checks whether the department already exists.
- `+ 1` increases the department count.
- `{}` initializes an empty object.

### Time & Space Complexity

- Time Complexity: O(n)
- Space Complexity: O(k), where k is the number of unique departments.

---

## 2. Character Frequency in a String Using reduce()

### Problem Statement

Given a string, count how many times each character appears.

### Code

```javascript
const obj = {
    name: "harsh"
};

const frequency = obj.name.split("").reduce((acc, char) => {

    acc[char] = (acc[char] || 0) + 1;

    return acc;

}, {});

console.log(frequency);
```

### Output

```javascript
{
    h: 2,
    a: 1,
    r: 1,
    s: 1
}
```

### Explanation

- `obj.name` accesses the string.
- `split("")` converts the string into an array of characters.
- `reduce()` iterates through every character.
- `acc[char] || 0` checks whether the character already exists.
- `+ 1` increases its frequency.
- `{}` initializes an empty object.

### Time & Space Complexity

- Time Complexity: O(n)
- Space Complexity: O(k), where k is the number of unique characters.

---

## 3. Calculate Total Product Price from an Object Using reduce()

### Problem Statement

Given an object containing products, calculate the total amount by multiplying each product's price by its quantity.

### Code

```javascript
const products = {
    laptop: {
        price: 50000,
        quantity: 2
    },
    mobile: {
        price: 20000,
        quantity: 3
    },
    keyboard: {
        price: 1000,
        quantity: 4
    }
};

const total = Object.values(products).reduce((sum, product) => {

    return sum + (product.price * product.quantity);

}, 0);

console.log("Total Amount:", total);
```

### Output

```text
Total Amount: 164000
```

### Explanation

- `Object.values(products)` converts the object values into an array.
- `reduce()` iterates through all products.
- `sum` stores the running total.
- `product.price` gets the product price.
- `product.quantity` gets the product quantity.
- `price * quantity` calculates the product amount.
- `0` is the initial value of the accumulator.

### Calculation

| Product | Price | Quantity | Total |
|---|---:|---:|---:|
| Laptop | 50000 | 2 | 100000 |
| Mobile | 20000 | 3 | 60000 |
| Keyboard | 1000 | 4 | 4000 |
| **Grand Total** | | | **164000** |

### Time & Space Complexity

- Time Complexity: O(n)
- Space Complexity: O(n), because `Object.values()` creates an array.

---

## 4. Calculate Total Product Price from an Array Using reduce()

### Problem Statement

Given an array of product objects, calculate the total price of all products by multiplying price and quantity.

### Code

```javascript
const products = [
    { name: "Laptop", price: 50000, quantity: 2 },
    { name: "Mobile", price: 20000, quantity: 3 },
    { name: "Keyboard", price: 1000, quantity: 4 }
];

const total = products.reduce((sum, product) => {

    return sum + (product.price * product.quantity);

}, 0);

console.log(total);
```

### Output

```text
164000
```

### Explanation

- `reduce()` iterates through every product.
- `sum` stores the total amount.
- `product` represents the current product.
- `product.price * product.quantity` calculates the product amount.
- `return sum + ...` adds the amount to the previous total.
- `0` initializes the accumulator.

### Time & Space Complexity

- Time Complexity: O(n)
- Space Complexity: O(1), excluding the input array.

---

## 🧠 Important JavaScript Concepts

| Method | Purpose |
|---|---|
| `reduce()` | Converts an array into a single result |
| `split("")` | Converts a string into an array of characters |
| `Object.values()` | Returns all object values |
| `Object.keys()` | Returns all object keys |
| `Object.entries()` | Returns key-value pairs |
| `forEach()` | Iterates through array elements |
| `for...in` | Iterates through object keys |

## ⭐ Most Important reduce() Logic

Remember this frequently used JavaScript pattern:

```javascript
acc[key] = (acc[key] || 0) + 1;
```

It is useful for:

- Counting character frequency.
- Counting department frequency.
- Counting product categories.
- Counting duplicate elements.
- Creating frequency objects.

## 📖 What I Learned

By completing these examples, I practiced:

- JavaScript Objects and Arrays.
- Object Iteration.
- Array Methods.
- `reduce()` method.
- String Manipulation.
- Frequency Counting.
- Calculating totals from objects and arrays.
- Time and Space Complexity.
- JavaScript Interview Problem Solving.

## 🚀 How to Run

1. Install Node.js.
2. Create a JavaScript file, for example `index.js`.
3. Copy any example into the file.
4. Open the terminal.
5. Run the following command:

```bash
node index.js
```

## 🎯 Purpose

This repository is part of my JavaScript learning and interview preparation journey.

My goal is to improve problem-solving skills, understand JavaScript array and object methods, and prepare for frontend developer interviews.

---

**Happy Coding! 💻**
