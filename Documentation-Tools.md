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



