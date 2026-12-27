# Expense Analyser – Assignment README

## 1. Warmup.js – Prediction and Output

I predicted that `Warmup.js` would print the values based on the order in which the variables and functions were executed. The first line printed the value of the variable `a`, demonstrating normal JavaScript execution and variable handling. In Part B, after uncommenting `console.log(b)`, JavaScript displayed a `ReferenceError` because `b` was not defined or accessible in that scope.

## 2. Asynchronous File Reading

`Loop finished` printed before `Async read finished` because `fs.readFile()` performs asynchronous, non-blocking file operations. While the main JavaScript thread continued executing the loop, Node.js handled the file-reading operation through its underlying I/O system and notified the callback when the reading was complete. Therefore, the callback executed after the loop finished.

## 3. Closure – Budget Tracker

The `tracker` function remembers the value of `spent` because of a JavaScript concept called a closure. Even after `createBudgetTracker()` returns, the inner function retains access to the `spent` variable from its outer function's lexical scope. Every time `tracker()` is called, it updates the same `spent` variable and calculates the remaining budget or the amount exceeding the limit.

---

**Technologies Used:** JavaScript, Node.js, File System (fs) Module, and Lodash.
