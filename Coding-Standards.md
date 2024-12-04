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
#  JavaScript Coding standard
