#  Java Coding standard

## Classes and Interfaces:
Use CamelCase starting with an uppercase letter.
```
public class Car { ... }
public interface Animal { ... }
```

## Methods and Variables: 
Use camelCase starting with a lowercase letter.
```
int count; 
public void calculateTotal() { ... }
```

## Methods and Variables: 
Use camelCase starting with a lowercase letter.
```
int count; 
public void calculateTotal() { ... }
```

## Indentation: 
Use 4 spaces per indentation level (no tabs).
```
public void exampleMethod() {
    if (condition) {
        doSomething();
    }
}
```
## Comments: 
Single-line comments: Use // for comments that explain a single line of code.
```
// This is a single-line comment
int count = 0; // Increment the count
```
Multi-line comments: Use /* */ for comments that span multiple lines.
```
/*
 * This is a multi-line comment
 * that spans several lines.
 */
```
## Code Structure
* Method Length: Keep methods short and focused on one task. If a method exceeds 20-30 lines, consider refactoring.

* Class Size: Keep classes focused on one responsibility. Large classes should be broken into smaller ones.

* Method Parameters: Limit the number of parameters to 3-4. If more parameters are needed, consider using a helper object.

* Avoid Magic Numbers: Replace literal values with named constants for clarity.

## Error Handling
Exceptions: Use exceptions for handling errors, but don't overuse them for flow control.
```
try {
    // Code that might throw an exception
} catch (IOException e) {
    // Handle exception
}
```

***

#  JavaScript Coding standard
## Variables, Functions, and Methods:
Use camelCase for variables, functions, and method names. Start with a lowercase letter.
```
let totalAmount;
function calculateTotal() { ... }

}
```
## Classes and Constructors:
Use PascalCase for class names and constructors (starting with an uppercase letter).
```
class Person { ... }
const person = new Person();

```
## File Names:
Use kebab-case for file names, where each word is separated by a hyphen (lowercase).
```
user-profile.js
```
## Indentation:
Use 2 or 4 spaces for indentation (standardize across the project). Do not use tabs.
```
if (x === 5) {
    console.log("Equal to 5");
}
```
## Comments
Single-line comments: Use // for comments that explain a single line of code.
```
// Initialize the total amount
let totalAmount = 100;
```
Multi-line comments: Use /* */ for comments that span multiple lines.
```
/* 
 * This is a multi-line comment
 * that spans multiple lines.
 */
```
## Code Structure and Organization
* Limit Function Length: Functions should be short and do one thing. If a function exceeds 20-30 lines, consider breaking it into smaller, more manageable functions.

* Avoid Nested Loops: Avoid deeply nested loops. Refactor into smaller functions if needed.

* Group related functions together: Organize code logically within files (e.g., helper functions together, event listeners together).

* Use Modules: In larger codebases, modularize the code into separate files using import and export (ES6 modules) or require (CommonJS for Node.js).
```
// ES6 Module syntax
export function calculateTotal() { ... }
import { calculateTotal } from './utils.js';
```
## Variable Declarations
* Use const and let: Always use const for variables that don't change, and let for variables that will be reassigned. Avoid using var since it has function-scoped behavior.
* Destructuring: Use destructuring for cleaner code when extracting values from arrays or objects.
```
const pi = 3.14;
let count = 0;

const { name, age } = person;
const [first, second] = [1, 2];
```
## Error Handling
* Use try-catch: Handle errors using try-catch blocks in asynchronous code (e.g., async/await).
* rror Messages: Provide clear and meaningful error messages when throwing exceptions.
```
try {
    let result = await fetchData();
} catch (error) {
    console.error(error);
}

throw new Error("Invalid input: age must be a number");
```
## Template Literals:
Use template literals for string interpolation instead of string concatenation.
```
const greeting = `Hello, ${name}!`;
```
## Asynchronous Code
Use Promises and async/await: Use async and await for handling asynchronous operations instead of callbacks or .then()/.catch().
```
async function fetchData() {
    try {
        const response = await fetch('https://api.example.com');
        const data = await response.json();
        return data;
    } catch (error) {
        console.error(error);
    }
}
```




