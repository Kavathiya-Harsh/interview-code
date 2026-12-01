# JavaScript: Department Frequency using reduce() and for Loop

## Problem Statement

Given an array of employee objects, count how many employees belong to each department.

### Input

```javascript
const employees = [
    { name: "Ansh", dept: "IT" },
    { name: "Rahul", dept: "HR" },
    { name: "Priya", dept: "IT" },
    { name: "Amit", dept: "Sales" },
    { name: "Raj", dept: "HR" },
    { name: "Neha", dept: "IT" }
];
```

### Expected Output

```javascript
{
    IT: 3,
    HR: 2,
    Sales: 1
}
```

---

## 1. Using reduce()

### Code

```javascript
const employees = [
    { name: "Ansh", dept: "IT" },
    { name: "Rahul", dept: "HR" },
    { name: "Priya", dept: "IT" },
    { name: "Amit", dept: "Sales" },
    { name: "Raj", dept: "HR" },
    { name: "Neha", dept: "IT" }
];

const freq = employees.reduce((acc, curr) => {

    acc[curr.dept] = (acc[curr.dept] || 0) + 1;

    return acc;

}, {});

console.log(freq);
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

- `reduce()` iterates through each employee.
- `acc` stores the department frequency.
- `curr` represents the current employee object.
- `curr.dept` gets the current employee's department.
- `acc[curr.dept] || 0` checks whether the department already exists.
- `+ 1` increases the department count.
- `{}` is the initial accumulator value.

---

## 2. Using for Loop

### Code

```javascript
const employees = [
    { name: "Ansh", dept: "IT" },
    { name: "Rahul", dept: "HR" },
    { name: "Priya", dept: "IT" },
    { name: "Amit", dept: "Sales" },
    { name: "Raj", dept: "HR" },
    { name: "Neha", dept: "IT" }
];

const freq = {};

for (let i = 0; i < employees.length; i++) {

    let dept = employees[i].dept;

    if (freq[dept]) {
        freq[dept]++;
    } else {
        freq[dept] = 1;
    }

}

console.log(freq);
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

- `freq = {}` creates an empty object.
- The `for` loop iterates through the employees array.
- `employees[i].dept` gets the department name.
- `if (freq[dept])` checks whether the department already exists.
- If it exists, increase its count using `++`.
- Otherwise, initialize its count to `1`.

---

## 3. Difference Between reduce() and for Loop

| Feature | reduce() | for Loop |
|---|---|---|
| Syntax | Short and concise | Simple and traditional |
| Iteration | Uses callback | Uses loop |
| Accumulator | Uses `acc` | Uses an object |
| Return | Returns accumulated result | No automatic return |
| Usage | Functional programming | General iteration |

---

## 4. Time and Space Complexity

For both approaches:

- **Time Complexity:** O(n) — Each employee is visited once.
- **Space Complexity:** O(k) — Stores the frequency of each unique department.

Here, `n` is the number of employees and `k` is the number of unique departments.

---

## 5. Interview Practice Questions

Try solving these problems using both `reduce()` and loops:

1. Count the frequency of each character in a string.
2. Count the frequency of each number in an array.
3. Count the frequency of each city from an array of objects.
4. Find the department with the highest number of employees.
5. Find duplicate elements in an array.
6. Group employees by department.

---

## Key Takeaway

Both `reduce()` and `for` loops can solve frequency-counting problems.

- Use `reduce()` when you want clean and concise code.
- Use `for` loops when you want straightforward iteration and more control.

**Interview Tip:** Practice both approaches because JavaScript interviews commonly test array methods, objects, loops, and frequency-counting logic.
