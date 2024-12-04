## Documentation Tool for JAVA : JavaDoc
### Installation
JavaDoc is prebuilt with JAVA SDK

### Using JavaDoc:
Javadoc comments are special comments in Java, written using the ``` /** ... */ ``` syntax. These comments can be used to document classes, methods, fields, and parameters. Inside these comments, you can use specific tags to structure the documentation.
```
/**
 * This class represents a simple example of Javadoc usage.
 * It demonstrates how to generate API documentation.
 */
public class MyClass {

    /**
     * The name of the person.
     */
    private String name;

    /**
     * Constructor for MyClass.
     * 
     * @param name The name of the person
     */
    public MyClass(String name) {
        this.name = name;
    }

    /**
     * Returns the name of the person.
     *
     * @return The name of the person
     */
    public String getName() {
        return name;
    }
}
```
Here,
* ```@param```: Documents a method parameter.
* ```@return```: Documents what a method returns.
* ```@throws``` or ```@exception```: Documents exceptions thrown by the method.
* ```@see```: Links to other classes or methods in the documentation.
* ```@deprecated```: Marks a method or class as deprecated, signaling that it should no longer be used.

### Generate JavaDoc:
1. Open a terminal (Command Prompt or Terminal).

2. Navigate to the directory containing your Java files.

3. Run the javadoc command to generate the documentation. For example:
```
javadoc -d doc/ MyExample.java
```

It will generate a doc file in directory mentioned .

***


## Documentation Tool for JavaScript: JSDoc
### Installation
Install JSDoc using npm by typing the command:
```
npm install -g jsdoc

```

### Using JSDoc:
JSDoc comments are multi-line comments that begin with /** and end with */. These comments describe functions, classes, parameters, return values, and more. You can add JSDoc comments to your JavaScript code as follows:
```
/**
 * Adds two numbers together.
 * 
 * @param {number} a The first number to add.
 * @param {number} b The second number to add.
 * @returns {number} The sum of the two numbers.
 */
function add(a, b) {
    return a + b;
}

/**
 * Represents a person.
 * 
 * @class
 */
class Person {
    /**
     * Create a new person.
     * 
     * @param {string} name The name of the person.
     * @param {number} age The age of the person.
     */
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    /**
     * Get the person's name.
     * 
     * @returns {string} The name of the person.
     */
    getName() {
        return this.name;
    }
}
```
Here, 

* ```@param {type} name description``` — Describes a function parameter.
* ```@returns {type} description``` — Describes what a function returns.
* ```@throws {ErrorType} description ```— Describes an error thrown by the function.
* ```@class``` — Indicates that the item is a class.
* ```@constructor``` — Marks a function as a constructor.
* ```@example ```— Provides an example of how to use a function or method.

### Generate JSDoc:
1. Open a terminal (Command Prompt or Terminal).

2. Navigate to the directory containing your Java files.

3. Run the javadoc command to generate the documentation. For example:
```
jsdoc example-file.js -d ./docs
```

It will generate a doc file in directory mentioned ./docs .



