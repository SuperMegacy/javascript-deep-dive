# JavaScript Deep Dive

A systematic journey to understand the JavaScript language and the Web Platform from the ground up. This is not about framework-specific syntax; it's about mastering the foundational mechanics, patterns, and underlying principles that power the web.

**Why?:** To transition a systems/low-level programming mindset (C, C++, Python) into a comprehensive understanding of the JavaScript runtime, the DOM as a data structure, and browser APIs.

## Philosophy

> "Don't learn to use the tool. Learn how the tool works."
This repository is a record of experiments, projects, and notes focused on answering the question: **"How does it actually work?"**

## Learning Path & Resources

### Core JavaScript
1.  **Syntax & Basics** (Variables, Types, Functions, Control Flow)
2.  **Deep Concepts** (Execution Context, Scope, Closures, `this`, Prototypes & Inheritance)
3.  **Modern JS** (ES6+: Modules, `class` syntax, Destructuring, etc.)
4.  **Async JS** (The Event Loop, Callbacks, Promises, `async/await`)

### Browser Environment
1.  **The DOM** (The Document Object Model as a Tree Data Structure)
2.  **Events** (Event Propagation, Delegation)
3.  **Web APIs** (`fetch`, `Canvas`, `Storage`, etc.)

### Resources
*   Primary Text: [You Don't Know JS (Book Series)](https://github.com/getify/You-Dont-Know-JS)
*   Reference: [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
*   Visual Learning: [JavaScript Visualizer 9000](http://www.jsv9000.app/)
*   Browser Profiling: Chrome DevTools Performance & Sources tabs

## The Log

A daily journal of progress, concepts learned, and code written.

### Day 1: [Date]
*   **Today's Focus:** The JavaScript Engine, Execution Context, and Scope.
*   **What I Learned:**
    *   The difference between the JavaScript engine (e.g., V8) and the runtime environment (e.g., Browser).
    *   How an execution context is created in two phases: memory creation (hoisting) and code execution.
    *   The difference between `let`, `const`, and `var` in terms of scoping and the Temporal Dead Zone (TDZ).
*   **Code Snippet:**
    ```javascript
    // Experimenting with TDZ
    console.log(myLetVar); // ReferenceError: Cannot access 'myLetVar' before initialization
    let myLetVar = 10;
    ```
*   **Thoughts:** Understanding the two-phase execution makes "hoisting" feel less like magic and more like a predictable process of the compiler. It's similar to a pre-processor stage in C.
*   **Link to Work:** [Day 1 - Scope and Hoisting](./day-01-scope-hoisting/)

---

*(Continue this pattern for each day)*

## How to Use This Repo

1.  Each day, create a new folder: `day-<number>-<topic>` (e.g., `day-03-closures`).
2.  Add your code experiments, small projects, and notes in that folder.
3.  Update this `README.md` with a new entry in "The Log" for that day.
4.  Commit and push your changes.

> **Goal: Consistent, daily progress. Understanding > Quantity.**