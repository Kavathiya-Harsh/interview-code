# JavaScript: Sum of Prices by Category

## 📌 Problem Statement

Given an array of products containing `name`, `category`, and `price`, calculate the total price of products belonging to each category.

### Example Input

```javascript
const products = [
    { name: "Laptop", category: "Electronics", price: 50000 },
    { name: "Mobile", category: "Electronics", price: 20000 },
    { name: "Shirt", category: "Clothing", price: 1500 },
    { name: "Jeans", category: "Clothing", price: 2000 },
    { name: "Shoes", category: "Footwear", price: 3000 },
    { name: "Watch", category: "Electronics", price: 5000 }
];
```

## 💻 Solution Using reduce()

```javascript
const products = [
    { name: "Laptop", category: "Electronics", price: 50000 },
    { name: "Mobile", category: "Electronics", price: 20000 },
    { name: "Shirt", category: "Clothing", price: 1500 },
    { name: "Jeans", category: "Clothing", price: 2000 },
    { name: "Shoes", category: "Footwear", price: 3000 },
    { name: "Watch", category: "Electronics", price: 5000 }
];

const result = products.reduce((acc, curr) => {

    if (acc[curr.category]) {
        acc[curr.category] += curr.price;
    } else {
        acc[curr.category] = curr.price;
    }

    return acc;

}, {});

console.log(result);
```

## 📤 Output

```javascript
{
    Electronics: 75000,
    Clothing: 3500,
    Footwear: 3000
}
```

## 🧠 How Does reduce() Work?

The `reduce()` method iterates through the array and accumulates values into a single result.

| Code | Explanation |
|---|---|
| `reduce()` | Iterates over the products array |
| `acc` | Accumulator that stores category-wise totals |
| `curr` | Current product object |
| `curr.category` | Gets the current product's category |
| `curr.price` | Gets the current product's price |
| `{}` | Initial empty object |
| `return acc` | Returns the updated accumulator |

## 🔍 Logic Explanation

1. Start with an empty object `{}`.
2. Iterate through each product using `reduce()`.
3. Check whether the category already exists in the accumulator.
4. If the category exists, add the current product's price.
5. Otherwise, create a new category and assign its price.
6. Return the accumulator.

## ⏱️ Time and Space Complexity

- **Time Complexity:** O(n) – Each product is visited once.
- **Space Complexity:** O(k) – Stores totals for `k` unique categories.

## 🎯 Interview Concepts Covered

- JavaScript Array Methods
- `reduce()` Method
- Objects and Properties
- Conditional Statements
- Array Iteration
- Accumulator Concept
- Grouping Data by Category

## 🚀 Practice Questions

1. Calculate the total salary of employees department-wise.
2. Count the number of products in each category.
3. Find the highest-priced product in each category.
4. Calculate the average price of products by category.
5. Group employees by department using `reduce()`.

---

**Topic:** JavaScript Interview Preparation  
**Concept:** Array `reduce()` Method  
**Difficulty:** Easy – Intermediate
