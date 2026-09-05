
### **TOP-3 JavaScript Interview Questions & Answers**

1. **In JavaScript, what is the Number object?**
    
    - The `Number` object is a wrapper around primitive numeric values. It provides properties and methods for working with numbers, such as `toFixed()`, `toPrecision()`, and `isNaN()`.
    - Example:
        
        ```js
        let num = new Number(42); // Creates a Number object
        console.log(num.toFixed(2)); // "42.00"
        ```
        
    - However, in practice, primitive numbers (e.g., `42`) are used more often than `Number` objects.
2. **Are strings mutable or immutable in JavaScript, and why?**
    
    - **Strings are immutable** in JavaScript, meaning their values cannot be changed after creation.
    - Any string operation, such as concatenation or slicing, creates a new string rather than modifying the existing one.
    - Example:
        
        ```js
        let str = "Hello";
        str[0] = "Y"; // No effect
        console.log(str); // "Hello"
        ```
        
    - This behavior ensures efficient memory management and prevents unintended side effects.
3. **How are strings compared in JavaScript?**
    
    - Strings are compared **lexicographically (alphabetically)** using Unicode values.
    - JavaScript uses the `>` and `<` operators for comparison, as well as the `localeCompare()` method for locale-sensitive sorting.
    - Example:
        
        ```js
        console.log("apple" > "banana"); // false (compares character by character)
        console.log("Zoo".localeCompare("apple")); // 1 (positive means "Zoo" comes after "apple")
        ```
        
    - Comparisons are **case-sensitive**, meaning `"a" < "Z"` returns `false` since lowercase letters have higher Unicode values than uppercase ones.

### **TOP-3 JavaScript Interview Questions & Answers**

1. **What are the keywords used to declare a variable in JavaScript?**
    
    - JavaScript provides **three** keywords to declare variables:
        - `var` (function-scoped, hoisted)
        - `let` (block-scoped, introduced in ES6)
        - `const` (block-scoped, cannot be reassigned)
    - Example:
        
        ```js
        var x = 10;   // Function-scoped
        let y = 20;   // Block-scoped
        const z = 30; // Block-scoped, constant
        ```
        
2. **What is the difference between `var` and `let` in JavaScript?**
    
    - `var` is function-scoped, while `let` is block-scoped.
    - `var` is hoisted (declared at the top of its scope but not initialized), while `let` is also hoisted but remains in a **Temporal Dead Zone (TDZ)** until initialized.
    - `var` allows redeclaration within the same scope, whereas `let` does not.
    - Example:
        
        ```js
        function example() {
            console.log(a); // undefined (hoisted)
            var a = 10;
        
            // console.log(b); // ReferenceError (TDZ)
            let b = 20;
        }
        ```
        
3. **In JavaScript, how many data types are there?**
    
    - JavaScript has **eight** data types, categorized into **primitive** and **non-primitive (objects)**:
        - **Primitive** (immutable):
            1. `Number`
            2. `String`
            3. `Boolean`
            4. `BigInt` (for large integers)
            5. `Symbol` (for unique identifiers)
            6. `Null` (intentional absence of a value)
            7. `Undefined` (variable declared but not assigned)
        - **Non-primitive**:  
            1. `Object` (includes Arrays, Functions, Dates, etc.)
    - Example:
        
        ```js
        let num = 42; // Number
        let str = "Hello"; // String
        let bool = true; // Boolean
        let bigInt = 9007199254740991n; // BigInt
        let sym = Symbol("id"); // Symbol
        let empty = null; // Null
        let undef; // Undefined
        let obj = { name: "Alice" }; // Object
        ```
        

### **TOP-3 JavaScript Interview Questions & Answers**

1. **What is the difference between equality (`==`) and strict equality (`===`) operators?**
    
    - `==` (loose equality) compares **values** and performs **type coercion** if the types differ.
    - `===` (strict equality) compares **both value and type** without coercion.
    - Example:
        
        ```js
        console.log(5 == "5");  // true  (type coercion: "5" → 5)
        console.log(5 === "5"); // false (different types: number vs. string)
        ```
        
2. **How does logical OR (`||`) function?**
    
    - The `||` operator returns the **first truthy value** or the **last falsy value** if none are truthy.
    - It’s often used for default values.
    - Example:
        
        ```js
        console.log(0 || "Hello"); // "Hello" (0 is falsy, "Hello" is truthy)
        console.log(null || undefined || "JavaScript"); // "JavaScript" (first truthy)
        console.log(false || 0 || NaN); // NaN (all are falsy, returns the last one)
        ```
        
3. **How does unary plus (`+`) work on single values?**
    
    - The unary `+` operator attempts to **convert** its operand into a **number**.
    - Works on strings, booleans, null, and `undefined` but not on objects.
    - Example:
        
        ```js
        console.log(+"42"); // 42 (string → number)
        console.log(+true); // 1 (boolean → number)
        console.log(+false); // 0
        console.log(+null); // 0
        console.log(+undefined); // NaN
        console.log(+{}); // NaN (object cannot be converted)
        ```
        

### **TOP-3 JavaScript Interview Questions & Answers**

1. **What is the difference between a `do-while` and a `while` loop?**
    
    - **`while` loop**: Checks the condition **before** executing the loop body.
    - **`do-while` loop**: Executes the loop body **at least once** before checking the condition.
    - Example:
        
        ```js
        let i = 0;
        while (i < 3) {
            console.log(i); // 0, 1, 2
            i++;
        }
        
        let j = 0;
        do {
            console.log(j); // 0 (executes at least once)
            j++;
        } while (j < 0);
        ```
        
2. **Can you stop a loop based on a specific condition?**
    
    - Yes, using the `break` statement to **exit** a loop when a condition is met.
    - Example:
        
        ```js
        for (let i = 1; i <= 5; i++) {
            if (i === 3) break; // Stops when i reaches 3
            console.log(i); // Output: 1, 2
        }
        ```
        
3. **What happens if there is no match in a `switch` statement?**
    
    - If no `case` matches, **nothing happens** unless there is a `default` case.
    - `default` executes if no other case is met.
    - Example:
        
        ```js
        let fruit = "banana";
        switch (fruit) {
            case "apple":
                console.log("Apple selected");
                break;
            case "orange":
                console.log("Orange selected");
                break;
            default:
                console.log("No match found"); // Executes when no case matches
        }
        ```
        

### **TOP-3 JavaScript Interview Questions & Answers**

1. **How do you create an object in JavaScript?**
    
    - Using **object literals**:
        
        ```js
        const person = { name: "Alice", age: 25 };
        ```
        
    - Using **`new Object()`**:
        
        ```js
        const person = new Object();
        person.name = "Alice";
        person.age = 25;
        ```
        
    - Using **a constructor function**:
        
        ```js
        function Person(name, age) {
            this.name = name;
            this.age = age;
        }
        const person = new Person("Alice", 25);
        ```
        
2. **How do you access a property of an object in JavaScript?**
    
    - **Dot notation**:
        
        ```js
        console.log(person.name); // "Alice"
        ```
        
    - **Bracket notation** (useful for dynamic keys):
        
        ```js
        console.log(person["age"]); // 25
        ```
        
3. **How do you check if an object has a property in JavaScript?**
    
    - Using **`in` operator**:
        
        ```js
        console.log("name" in person); // true
        ```
        
    - Using **`hasOwnProperty()` method**:
        
        ```js
        console.log(person.hasOwnProperty("age")); // true
        ```
        
    - Using **optional chaining** (`?.`) for safe access:
        
        ```js
        console.log(person?.address ?? "Property not found"); // "Property not found"
        ```
        

### **TOP-3 JavaScript Interview Questions & Answers**

1. **What is shallow copy and deep copy?**
    
    - **Shallow Copy**: Copies only the top-level properties, while nested objects still reference the same memory.
    - **Deep Copy**: Creates a completely independent copy, including nested objects.
    
    **Example of Shallow Copy**:
    
    ```js
    const obj1 = { a: 1, b: { c: 2 } };
    const obj2 = { ...obj1 }; // Shallow copy
    obj2.b.c = 99; // Modifies obj1.b.c as well
    console.log(obj1.b.c); // 99
    ```
    
    **Example of Deep Copy**:
    
    ```js
    const obj1 = { a: 1, b: { c: 2 } };
    const obj2 = JSON.parse(JSON.stringify(obj1)); // Deep copy
    obj2.b.c = 99; // Does not affect obj1
    console.log(obj1.b.c); // 2
    ```
    
2. **Explain the process of cloning an object in JavaScript.**
    
    - **Shallow Cloning Methods**:
        
        ```js
        const obj1 = { a: 1, b: 2 };
        const clone1 = { ...obj1 }; // Spread operator
        const clone2 = Object.assign({}, obj1); // Object.assign()
        ```
        
    - **Deep Cloning Methods**:
        
        ```js
        const obj1 = { a: 1, b: { c: 2 } };
        const deepClone = JSON.parse(JSON.stringify(obj1)); // Works for simple objects
        ```
        
        **Using Lodash for a robust deep copy**:
        
        ```js
        import _ from 'lodash';
        const deepClone = _.cloneDeep(obj1);
        ```
        
3. **How do you merge two objects into one?**
    
    - **Using Spread Operator (`...`)**:
        
        ```js
        const obj1 = { a: 1, b: 2 };
        const obj2 = { c: 3, d: 4 };
        const merged = { ...obj1, ...obj2 };
        ```
        
    - **Using `Object.assign()`**:
        
        ```js
        const merged = Object.assign({}, obj1, obj2);
        ```
        
    - **Handling Nested Objects (Deep Merge with Lodash)**:
        
        ```js
        import _ from 'lodash';
        const merged = _.merge({}, obj1, obj2);
        ```
        

### **TOP-3 JavaScript Interview Questions & Answers**

1. **What are the parameter and argument in JavaScript?**
    
    - **Parameter**: A placeholder in a function definition.
    - **Argument**: The actual value passed to the function when calling it.
    
    **Example:**
    
    ```js
    function greet(name) { // 'name' is a parameter
        console.log(`Hello, ${name}!`);
    }
    greet('Alice'); // 'Alice' is an argument
    ```
    
2. **What is a pure function in JavaScript?**
    
    - A function is **pure** if:
        - It **always returns the same output** for the same input.
        - It **has no side effects** (does not modify external variables or state).
    
    **Example of a Pure Function:**
    
    ```js
    function add(a, b) {
        return a + b; // No side effects
    }
    console.log(add(2, 3)); // Always returns 5
    ```
    
    **Example of an Impure Function:**
    
    ```js
    let total = 0;
    function addToTotal(value) {
        total += value; // Modifies external state (side effect)
    }
    ```
    
3. **What is the difference between function declarations and function expressions?**
    
    - **Function Declaration** (Hoisted):
        
        ```js
        function sayHello() {
            console.log("Hello!");
        }
        sayHello(); // Works even if called before declaration
        ```
        
    - **Function Expression** (Not Hoisted):
        
        ```js
        const sayHello = function() {
            console.log("Hello!");
        };
        sayHello(); // Must be called after definition
        ```
        

### **TOP-3 JavaScript Interview Questions & Answers**

1. **What is the scope of data in a function?**
    
    - **Scope** defines the accessibility of variables.
    - **Function Scope**: Variables declared inside a function are **only accessible within that function**.
    
    **Example:**
    
    ```js
    function example() {
        let message = "Hello"; // Scoped to this function
        console.log(message);
    }
    example();
    console.log(message); // ❌ Error: message is not defined
    ```
    
2. **What does a return statement with an empty value output?**
    
    - If a `return` statement **has no value**, it returns **`undefined`**.
    
    **Example:**
    
    ```js
    function test() {
        return;
    }
    console.log(test()); // Output: undefined
    ```
    
3. **What is a closure in JavaScript?**
    
    - A closure is a function that **remembers variables** from its **outer scope** even after the outer function has finished executing.
    
    **Example:**
    
    ```js
    function outerFunction(outerValue) {
        return function innerFunction(innerValue) {
            console.log(`Outer: ${outerValue}, Inner: ${innerValue}`);
        };
    }
    const closureExample = outerFunction("Hello");
    closureExample("World"); // Output: Outer: Hello, Inner: World
    ```
    
    **Why are closures useful?**
    
    - They help in **data encapsulation**.
    - Useful for **private variables** and **callback functions**.

### **TOP-3 JavaScript Interview Questions & Answers**

1. **What is a higher-order function in JavaScript?**
    
    - A **higher-order function** is a function that **takes another function as an argument or returns a function**.
    - It allows for more **flexible and reusable** code.
    
    **Example:**
    
    ```js
    function multiplyBy(factor) {
        return function (num) {
            return num * factor;
        };
    }
    
    const double = multiplyBy(2);
    console.log(double(5)); // Output: 10
    ```
    
    **Common Higher-Order Functions:** `map()`, `filter()`, `reduce()`, `forEach()`
    
2. **What is recursion in JavaScript?**
    
    - **Recursion** is when a function **calls itself** until it reaches a base condition.
    - Useful for solving **problems that can be broken down into smaller subproblems**, like **factorial, Fibonacci, tree traversal, etc.**
    
    **Example (Factorial Calculation):**
    
    ```js
    function factorial(n) {
        if (n === 0) return 1; // Base case
        return n * factorial(n - 1); // Recursive call
    }
    
    console.log(factorial(5)); // Output: 120
    ```
    
3. **What is memoization?**
    
    - **Memoization** is an optimization technique where function results are **cached** to avoid redundant calculations.
    - It improves performance by **storing previously computed results**.
    
    **Example:**
    
    ```js
    function memoize(fn) {
        let cache = {};
        return function (num) {
            if (num in cache) {
                console.log("Fetching from cache:", num);
                return cache[num];
            }
            console.log("Computing:", num);
            cache[num] = fn(num);
            return cache[num];
        };
    }
    
    const square = memoize(n => n * n);
    console.log(square(5)); // Computing: 5 → Output: 25
    console.log(square(5)); // Fetching from cache: 5 → Output: 25
    ```
    

### **TOP-3 JavaScript Interview Questions & Answers (Arrays)**

1. **How do you copy an array?**
    
    - You can copy an array using **spread operator (`...`)**, **`slice()`**, or **`Array.from()`**.
    
    **Examples:**
    
    ```js
    const arr = [1, 2, 3];
    
    const copy1 = [...arr];      // Spread operator
    const copy2 = arr.slice();   // slice()
    const copy3 = Array.from(arr); // Array.from()
    
    console.log(copy1); // [1, 2, 3]
    console.log(copy2); // [1, 2, 3]
    console.log(copy3); // [1, 2, 3]
    ```
    
2. **How do you check if an element exists in an array?**
    
    - Use **`includes()`**, **`indexOf()`**, or **`some()`**.
    
    **Examples:**
    
    ```js
    const arr = [10, 20, 30];
    
    console.log(arr.includes(20));  // true
    console.log(arr.indexOf(40) !== -1); // false
    console.log(arr.some(num => num > 25)); // true
    ```
    
3. **How can you remove elements from an array?**
    
    - Use **`splice()`** (for removal by index), **`filter()`** (for removal by condition), or **`pop()`/`shift()`** (for first/last elements).
    
    **Examples:**
    
    ```js
    let arr = [1, 2, 3, 4, 5];
    
    arr.splice(2, 1); // Removes 3rd element (index 2)
    console.log(arr); // [1, 2, 4, 5]
    
    arr = arr.filter(num => num !== 4); // Removes all occurrences of 4
    console.log(arr); // [1, 2, 5]
    
    arr.pop(); // Removes last element
    console.log(arr); // [1, 2]
    
    arr.shift(); // Removes first element
    console.log(arr); // [2]
    ```
    

### **TOP-3 JavaScript Interview Questions & Answers (Array Methods)**

1. **Which methods modify the original array in JavaScript?**  
    Some array methods that modify the original array (mutating methods) include:
    
    - **`push()`** – Adds one or more elements to the end of the array.
    - **`pop()`** – Removes the last element from the array.
    - **`shift()`** – Removes the first element from the array.
    - **`unshift()`** – Adds one or more elements to the beginning of the array.
    - **`splice()`** – Adds/removes elements from any position in the array.
    - **`sort()`** – Sorts the elements of the array in place.
    - **`reverse()`** – Reverses the elements of the array in place.
    
    **Example:**
    
    ```js
    let arr = [1, 2, 3];
    arr.push(4); // Modifies the array by adding 4 at the end
    console.log(arr); // [1, 2, 3, 4]
    ```
    
2. **How does the `map()` method work?**  
    The **`map()`** method creates a new array populated with the results of calling a provided function on every element in the calling array. **It does not modify the original array.**
    
    **Example:**
    
    ```js
    const numbers = [1, 2, 3];
    const squared = numbers.map(num => num * num);
    console.log(squared); // [1, 4, 9]
    console.log(numbers); // [1, 2, 3] (Original array is unchanged)
    ```
    
3. **How does the `reduce()` method work?**  
    The **`reduce()`** method applies a function (reducer) to each element of the array (from left to right) to reduce it to a single value. The reducer function takes 4 arguments: the accumulator (acc), the current value (curr), the current index, and the array itself.
    
    **Example:**
    
    ```js
    const numbers = [1, 2, 3, 4];
    const sum = numbers.reduce((acc, curr) => acc + curr, 0);
    console.log(sum); // 10
    ```
    
    - **`reduce()`** can also be used for operations like calculating the product of elements, finding the maximum value, etc.

### **TOP-3 JavaScript Interview Questions & Answers (Array Destructuring and Multi-dimensional Arrays)**

1. **How do you access elements of a multi-dimensional array?**  
    You can access elements of a multi-dimensional array using multiple indices. The first index accesses the outer array, and subsequent indices access inner arrays (like a matrix).
    
    **Example:**
    
    ```js
    const arr = [
      [1, 2, 3],
      [4, 5, 6],
      [7, 8, 9]
    ];
    
    console.log(arr[0][0]); // 1 (First element of the first sub-array)
    console.log(arr[1][2]); // 6 (Third element of the second sub-array)
    ```
    
2. **How do you destructure an array in JavaScript?**  
    Array destructuring allows you to extract values from an array into distinct variables in a concise way. You use square brackets to match the array structure and assign values to variables.
    
    **Example:**
    
    ```js
    const arr = [1, 2, 3, 4];
    const [a, b, c] = arr;
    console.log(a, b, c); // 1 2 3
    ```
    
    You can also skip values or provide default values:
    
    ```js
    const arr = [1, 2];
    const [a, , c = 3] = arr; // Skipping second value, setting default for c
    console.log(a, c); // 1 3
    ```
    
3. **How can we handle mismatched arrays when we need to destructure them in JavaScript?**  
    When destructuring arrays, if there are fewer elements than variables, JavaScript will assign `undefined` to the remaining variables. You can provide **default values** to handle cases where the array length does not match the number of variables.
    
    **Example with fewer elements:**
    
    ```js
    const arr = [1];
    const [a, b = 2] = arr;
    console.log(a, b); // 1 2 (b is assigned a default value)
    ```
    
    **Example with more elements than variables:**
    
    ```js
    const arr = [1, 2, 3, 4];
    const [a, b] = arr; // Only the first two values are destructured
    console.log(a, b); // 1 2
    ```
    
    You can also use **rest syntax** (`...`) to collect the remaining elements in an array:
    
    ```js
    const arr = [1, 2, 3, 4];
    const [a, b, ...rest] = arr;
    console.log(a, b, rest); // 1 2 [3, 4]
    ```
    

### **Top Object-Oriented Programming (OOP) Interview Questions & Answers**

1. **What are the main features of OOPs?**  
    Object-Oriented Programming (OOP) is based on four fundamental principles:
    
    - **Encapsulation**: Wrapping data (variables) and methods (functions) into a single unit (class) and restricting direct access.
    - **Abstraction**: Hiding implementation details and exposing only the necessary functionality.
    - **Inheritance**: Allowing one class (child) to derive properties and methods from another class (parent), promoting code reuse.
    - **Polymorphism**: Enabling multiple implementations of a method with the same name, either through method overloading (same function name, different parameters) or method overriding (subclass modifying a parent class method).
    
    **Example in JavaScript:**
    
    ```js
    class Animal {
        constructor(name) {
            this.name = name;
        }
        speak() {
            console.log(`${this.name} makes a sound.`);
        }
    }
    
    class Dog extends Animal {
        speak() {
            console.log(`${this.name} barks.`);
        }
    }
    
    let dog = new Dog("Buddy");
    dog.speak(); // Output: Buddy barks.
    ```
    
2. **What are the advantages and disadvantages of OOPs?**
    
    **✅ Advantages:**
    
    - **Code reusability** (Inheritance)
    - **Improved code organization and modularity** (Encapsulation)
    - **Better security and data hiding** (Encapsulation & Abstraction)
    - **Easier maintenance and scalability**
    - **Polymorphism enhances flexibility and extensibility**
    
    **❌ Disadvantages:**
    
    - **Increased complexity**: Requires more design and planning.
    - **Higher memory usage**: Objects and inheritance can increase memory consumption.
    - **Slower execution**: Compared to procedural programming in some cases.
    - **Not always necessary**: Small programs may not benefit much from OOP.

### **Top 3 OOP Interview Questions & Answers**

1. **What is Encapsulation?**  
    Encapsulation is an **object-oriented programming (OOP) principle** that binds data (variables) and methods (functions) together within a class and restricts direct access to some of the object's details. This helps in **data hiding** and **better control over object properties**.
    
    **Example in JavaScript:**
    
    ```js
    class Person {
        constructor(name, age) {
            let _age = age; // Private variable
            this.name = name;
    
            this.getAge = function () {
                return _age;
            };
    
            this.setAge = function (newAge) {
                if (newAge > 0) _age = newAge;
            };
        }
    }
    
    let person = new Person("Alice", 25);
    console.log(person.getAge()); // 25
    person.setAge(30);
    console.log(person.getAge()); // 30
    ```
    
    Here, `_age` is encapsulated and cannot be accessed directly.
    
2. **What is Polymorphism?**  
    Polymorphism allows **one function, method, or operator to have multiple forms**. It is achieved through **method overriding** (subclass modifies parent class method) and **method overloading** (same function name with different parameters, not native to JavaScript).
    
    **Example in JavaScript (Method Overriding):**
    
    ```js
    class Animal {
        speak() {
            console.log("Animal makes a sound");
        }
    }
    
    class Dog extends Animal {
        speak() {
            console.log("Dog barks");
        }
    }
    
    let pet = new Dog();
    pet.speak(); // Output: Dog barks
    ```
    
    The `Dog` class **overrides** the `speak()` method from `Animal`.
    
3. **How does the getter and setter method help in encapsulation?**  
    Getters and setters **control access** to an object's properties while keeping them private. They allow validation and modification before updating a value.
    
    **Example in JavaScript using `get` and `set`:**
    
    ```js
    class User {
        constructor(name, age) {
            this.name = name;
            let _age = age;
    
            this.getAge = () => _age;
            this.setAge = (newAge) => {
                if (newAge > 0) _age = newAge;
                else console.log("Invalid age!");
            };
        }
    }
    
    let user = new User("John", 28);
    console.log(user.getAge()); // 28
    user.setAge(-5); // Output: Invalid age!
    user.setAge(30);
    console.log(user.getAge()); // 30
    ```
    
    Getters retrieve values securely, and setters validate updates before modifying private data.
    

### **Top 3 JavaScript Inheritance Interview Questions & Answers**

1. **How does the `extends` keyword work when creating a subclass in JavaScript?**  
    The `extends` keyword allows a class to **inherit properties and methods** from another class, creating a **subclass** (child class) from a **superclass** (parent class). This enables **code reusability** and follows the OOP principle of **inheritance**.
    
    **Example:**
    
    ```js
    class Animal {
        constructor(name) {
            this.name = name;
        }
    
        speak() {
            console.log(`${this.name} makes a noise.`);
        }
    }
    
    class Dog extends Animal {
        speak() {
            console.log(`${this.name} barks.`);
        }
    }
    
    let dog = new Dog("Buddy");
    dog.speak(); // Output: Buddy barks.
    ```
    
    Here, `Dog` inherits from `Animal` but **overrides** the `speak()` method.
    
2. **What happens if you don’t call `super()` in a subclass constructor?**  
    If you define a constructor in a subclass **without calling `super()`**, JavaScript will throw a **ReferenceError**. This is because the subclass must call the parent constructor before accessing `this`.
    
    **Example (without `super()` – causes an error):**
    
    ```js
    class Animal {
        constructor(name) {
            this.name = name;
        }
    }
    
    class Dog extends Animal {
        constructor(name, breed) {
            // Missing super() here will cause an error
            this.breed = breed; // ❌ ReferenceError: Must call super constructor before using 'this'
        }
    }
    ```
    
    **Example (corrected with `super()`):**
    
    ```js
    class Dog extends Animal {
        constructor(name, breed) {
            super(name); // Calls the parent constructor
            this.breed = breed;
        }
    }
    
    let myDog = new Dog("Buddy", "Labrador");
    console.log(myDog.name, myDog.breed); // Output: Buddy Labrador
    ```
    
3. **What are the advantages and disadvantages of inheritance in JavaScript?**
    
    **✅ Advantages:**
    
    - **Code Reusability** – Avoids repetition by reusing properties and methods from a parent class.
    - **Improved Maintainability** – Easier to update shared behavior in one place (the parent class).
    - **Encapsulation & Hierarchical Organization** – Helps structure code in a logical way.
    
    **❌ Disadvantages:**
    
    - **Tight Coupling** – Changes in the parent class can unintentionally affect subclasses.
    - **Complex Debugging** – Multiple levels of inheritance can make it harder to track bugs.
    - **Less Flexibility** – Over-reliance on inheritance can lead to less adaptable code (favor composition over deep inheritance).

### **Top 3 JavaScript Interview Questions on `this` Keyword**

1. **What is the `this` keyword in JavaScript, and how does it work?**
    
    - `this` refers to the **context** in which a function is executed.
    - The value of `this` is **not static**; it depends on **where** and **how** a function is called.
    - `this` can refer to different values, such as the **global object** (`window` in browsers, `global` in Node.js), an **object**, or `undefined` in strict mode.
    
    **Example:**
    
    ```js
    console.log(this); // In global scope, `this` refers to `window` in browsers
    ```
    
2. **How does `this` behave in the global scope vs. inside a function?**
    
    - **Global Scope:**
        - In non-strict mode, `this` refers to the **global object** (`window` in browsers).
        - In strict mode (`'use strict'`), `this` is `undefined`.
    
    **Example:**
    
    ```js
    console.log(this === window); // true (in browsers)
    ```
    
    - **Inside a Function:**
        - In non-strict mode, `this` depends on how the function is called.
        - In strict mode, `this` is `undefined` if not explicitly set.
    
    **Example (non-strict mode):**
    
    ```js
    function showThis() {
        console.log(this);
    }
    showThis(); // `window` in browsers
    ```
    
    **Example (strict mode):**
    
    ```js
    "use strict";
    function showThis() {
        console.log(this);
    }
    showThis(); // `undefined`
    ```
    
3. **What are `call()`, `apply()`, and `bind()`, and how do they affect `this`?**  
    These methods allow **explicit control** over `this` when calling functions.
    
    - **`call()`** – Invokes a function with a specified `this` and **individual arguments**.
    - **`apply()`** – Similar to `call()`, but accepts an **array** of arguments.
    - **`bind()`** – Returns a new function with `this` **permanently bound**.
    
    **Example:**
    
    ```js
    const person = {
        name: "Alice",
        greet: function(age) {
            console.log(`Hello, my name is ${this.name} and I'm ${age} years old.`);
        }
    };
    
    const person2 = { name: "Bob" };
    
    person.greet.call(person2, 25); // Hello, my name is Bob and I'm 25 years old.
    person.greet.apply(person2, [30]); // Hello, my name is Bob and I'm 30 years old.
    
    const boundGreet = person.greet.bind(person2);
    boundGreet(40); // Hello, my name is Bob and I'm 40 years old.
    ```
    

These questions focus on working with the DOM in JavaScript:

1. **What is the DOM?**  
    The **Document Object Model (DOM)** is a programming interface for web documents. It represents an HTML page as a tree of objects, allowing JavaScript to dynamically modify the structure, styles, and content of the page.
    
2. **What is the difference between a node and an element in the DOM?**
    
    - **Node**: Any object in the DOM tree, including elements (`<div>`), text nodes, comments, and more.
    - **Element**: A specific type of node that represents an HTML tag (e.g., `div`, `p`, `span`).
3. **What is the difference between childNodes and children properties?**
    
    - **childNodes** returns **all** child nodes, including text nodes (such as spaces and line breaks).
    - **children** returns **only child elements**, ignoring text nodes and comments.

Example:

```js
const div = document.createElement("div");
div.innerHTML = "Hello <span>World</span>";

// childNodes contains a text node "Hello " and a <span> element
console.log(div.childNodes);

// children contains only the <span> element
console.log(div.children);
```

Here are the answers to your top three technical interview questions on working with the DOM in JavaScript:

1. **How do you select elements in the DOM?**  
    You can select elements using various methods:
    
    - `document.getElementById("id")` – Selects an element by its **ID**.
    - `document.getElementsByClassName("class")` – Selects elements by **class name** (returns an HTMLCollection).
    - `document.getElementsByTagName("tag")` – Selects elements by **tag name** (returns an HTMLCollection).
    - `document.querySelector("selector")` – Selects the **first matching element** using a CSS selector.
    - `document.querySelectorAll("selector")` – Selects **all matching elements** (returns a NodeList).
2. **What are the differences between `querySelector` and `querySelectorAll`?**
    
    - `querySelector("selector")` returns **only the first** element that matches the given CSS selector.
    - `querySelectorAll("selector")` returns **a NodeList** of **all matching elements**.
    
    Example:
    
    ```js
    const firstParagraph = document.querySelector("p"); // Selects the first <p> element
    const allParagraphs = document.querySelectorAll("p"); // Selects all <p> elements
    console.log(firstParagraph, allParagraphs);
    ```
    
3. **How do you change the style of an element using JavaScript?**  
    You can change an element’s style using the `.style` property:
    
    ```js
    const element = document.getElementById("myElement");
    element.style.color = "red";  // Changes text color to red
    element.style.fontSize = "20px"; // Sets font size to 20px
    ```
    
    Alternatively, you can modify CSS classes using `classList`:
    
    ```js
    element.classList.add("new-class"); // Adds a CSS class
    element.classList.remove("old-class"); // Removes a CSS class
    ```

Here are the answers to your top three technical interview questions on working with the DOM in JavaScript:

1. **How do you add a new element to the DOM?**  
    You can create and append a new element using `document.createElement()` and `appendChild()` or `append()`:
    
    ```js
    const newDiv = document.createElement("div"); // Create a new <div>
    newDiv.textContent = "Hello, world!"; // Add text content
    document.body.appendChild(newDiv); // Append the new element to the body
    ```
    
    Alternatively, you can use `insertAdjacentHTML()` to insert HTML at a specific position:
    
    ```js
    document.body.insertAdjacentHTML("beforeend", "<p>New paragraph</p>");
    ```
    
2. **What is the difference between `innerHTML` and `textContent`?**
    
    - `innerHTML` sets or gets the **HTML content** of an element, allowing HTML parsing and rendering:
        
        ```js
        element.innerHTML = "<strong>Bold Text</strong>";
        ```
        
        ⚠️ Be careful when using `innerHTML` with user input, as it can introduce **XSS vulnerabilities**.
        
    - `textContent` sets or gets **only the text content**, ignoring any HTML tags:
        
        ```js
        element.textContent = "<strong>Bold Text</strong>"; // Displays as plain text
        ```
        
3. **How can you remove an element from the DOM?**  
    You can remove an element using `.remove()` or by removing it from its parent:
    
    ```js
    const element = document.getElementById("myElement");
    element.remove(); // Removes the element directly
    ```
    
    Alternatively:
    
    ```js
    element.parentNode.removeChild(element); // Removes the element from its parent
    ```

Here are the answers to your top three technical interview questions on DOM events in JavaScript:

1. **Name at least 3 DOM events.**
    
    - `click` – Fires when an element is clicked.
    - `keydown` – Fires when a key is pressed on the keyboard.
    - `mouseover` – Fires when the mouse hovers over an element.
    
    Other common events include `submit`, `scroll`, `focus`, `change`, and `load`.
    
2. **Is it possible to utilize an event on a DOM element more than once?**  
    Yes, you can add multiple event listeners to the same element for the same event using `addEventListener()`.
    
    ```js
    const button = document.querySelector("button");
    
    button.addEventListener("click", () => console.log("First listener"));
    button.addEventListener("click", () => console.log("Second listener"));
    ```
    
    This will trigger both event listeners when the button is clicked.
    
3. **Can we remove an event listener?**  
    Yes, you can remove an event listener using `removeEventListener()`, but you must reference the exact same function:
    
    ```js
    function handleClick() {
      console.log("Button clicked");
    }
    
    const button = document.querySelector("button");
    
    button.addEventListener("click", handleClick); 
    button.removeEventListener("click", handleClick); // Removes the event listener
    ```
    
    Note: You cannot remove an event listener if it was added using an anonymous function.

Here are the answers to your top three technical interview questions on event handling in JavaScript:

1. **Explain the difference between event capturing and event bubbling.**
    
    - **Event Bubbling:** The event starts from the target element and propagates **upward** to its ancestors in the DOM.
    - **Event Capturing (Trickling):** The event starts from the **topmost ancestor** and propagates **downward** to the target element.
    
    By default, events use **bubbling**, but you can enable capturing by passing `true` as the third argument to `addEventListener()`:
    
    ```js
    element.addEventListener("click", handler, true); // Capturing phase
    ```
    
2. **How can event bubbling be stopped?**  
    You can stop event bubbling using `event.stopPropagation()`:
    
    ```js
    element.addEventListener("click", (event) => {
      event.stopPropagation(); // Prevents the event from bubbling up
    });
    ```
    
    If you want to stop all event propagation (including capturing), use `event.stopImmediatePropagation()`.
    
3. **What's the difference between `event.target` and `event.currentTarget`?**
    
    - `event.target` refers to the **actual element** that triggered the event.
    - `event.currentTarget` refers to the **element on which the event listener is currently executing**.
    
    Example:
    
    ```js
    document.querySelector("#parent").addEventListener("click", function (event) {
      console.log("Target:", event.target); // The element that was clicked
      console.log("CurrentTarget:", event.currentTarget); // Always #parent
    });
    ```
    
    If you click a child element inside `#parent`, `event.target` will be the child, but `event.currentTarget` will always be `#parent`.

Here are the answers to your top three technical interview questions on asynchronous JavaScript:

1. **What is asynchronous code?**  
    Asynchronous code allows JavaScript to execute **non-blocking operations**, meaning it doesn’t stop the execution of other tasks while waiting for an operation to complete. Examples include API calls, reading files, or timers. JavaScript achieves this using **callbacks, Promises, and async/await**.
    
    Example of asynchronous code using `setTimeout`:
    
    ```js
    console.log("Start");
    setTimeout(() => {
      console.log("Async task done!");
    }, 2000);
    console.log("End");
    ```
    
    Output:
    
    ```
    Start
    End
    Async task done!
    ```
    
2. **What are some common use cases for callbacks?**  
    Callbacks are functions passed as arguments to other functions, commonly used for:
    
    - **Handling asynchronous operations** (e.g., `setTimeout`, `fetch`)
    - **Event listeners** (e.g., `element.addEventListener("click", callback)`)
    - **Array methods** (e.g., `map`, `filter`, `forEach`)
    
    Example: Using a callback with `setTimeout`:
    
    ```js
    function greet(name, callback) {
      setTimeout(() => {
        console.log(`Hello, ${name}!`);
        callback();
      }, 1000);
    }
    
    greet("Alice", () => console.log("Callback executed"));
    ```
    
3. **What is callback hell, and how can we avoid it?**  
    **Callback hell** happens when multiple nested callbacks create complex, unreadable, and difficult-to-maintain code.
    
    Example of callback hell:
    
    ```js
    fetchData((data) => {
      processData(data, (processedData) => {
        saveData(processedData, (response) => {
          console.log("Data saved!");
        });
      });
    });
    ```
    
    **Ways to avoid callback hell:**
    
    - **Use Promises** to flatten nested callbacks:
        
        ```js
        fetchData()
          .then(processData)
          .then(saveData)
          .then(() => console.log("Data saved!"))
          .catch((error) => console.error(error));
        ```
        
    - **Use async/await** for cleaner, synchronous-like code:
        
        ```js
        async function handleData() {
          try {
            const data = await fetchData();
            const processedData = await processData(data);
            await saveData(processedData);
            console.log("Data saved!");
          } catch (error) {
            console.error(error);
          }
        }
        handleData();
        ```

Here are the answers to your top three technical interview questions on JavaScript Promises:

1. **What are the three states of a Promise?**  
    A JavaScript Promise can be in one of the following three states:
    
    - **Pending** – The initial state; the Promise is neither fulfilled nor rejected.
    - **Fulfilled** – The operation was successful, and the Promise resolves with a value.
    - **Rejected** – The operation failed, and the Promise is rejected with an error or reason.
    
    Example:
    
    ```js
    let promise = new Promise((resolve, reject) => {
      let success = true;
      if (success) resolve("Success!");
      else reject("Error!");
    });
    
    console.log(promise); // Promise { <pending> }
    ```
    
2. **Can you explain the function of the promise `finally()` method?**  
    The `finally()` method allows you to execute code **regardless** of whether the Promise is fulfilled or rejected. It is useful for **cleanup tasks**, such as hiding a loading spinner after a network request.
    
    Example:
    
    ```js
    fetch("https://api.example.com/data")
      .then((response) => response.json())
      .then((data) => console.log("Data:", data))
      .catch((error) => console.error("Error:", error))
      .finally(() => console.log("Request completed")); // Always runs
    ```
    
3. **What is promise chaining in JavaScript?**  
    **Promise chaining** is a technique where multiple `.then()` handlers are used sequentially, passing the resolved value from one `.then()` to the next. It helps write cleaner and more readable asynchronous code.
    
    Example of promise chaining:
    
    ```js
    fetch("https://api.example.com/user")
      .then((response) => response.json())  // Parse JSON
      .then((user) => fetch(`https://api.example.com/orders/${user.id}`))
      .then((response) => response.json())  // Get orders
      .then((orders) => console.log("User Orders:", orders))
      .catch((error) => console.error("Error:", error)); // Handle errors
    ```
    
    Each `.then()` receives the resolved value of the previous Promise, making it easy to handle multiple asynchronous tasks in order.

Here are the answers to your top three technical interview questions on **Async/Await** in JavaScript:

1. **How does Async/Await differ from Promises?**
    
    - **Promises** use `.then()` and `.catch()` to handle asynchronous operations, leading to **promise chaining**.
    - **Async/Await** is built on Promises but provides a more **synchronous-style** way to write asynchronous code, making it easier to read and debug.
    
    Example with Promises:
    
    ```js
    fetch("https://api.example.com/data")
      .then((response) => response.json())
      .then((data) => console.log(data))
      .catch((error) => console.error(error));
    ```
    
    Example with Async/Await:
    
    ```js
    async function fetchData() {
      try {
        let response = await fetch("https://api.example.com/data");
        let data = await response.json();
        console.log(data);
      } catch (error) {
        console.error(error);
      }
    }
    fetchData();
    ```
    
    **Key difference:** Async/Await makes code more readable and eliminates the need for multiple `.then()` calls.
    
2. **What is the role of the `await` keyword in async functions?**  
    The `await` keyword **pauses execution** of an async function until the Promise resolves. This prevents callback nesting and makes asynchronous code easier to understand.
    
    Example:
    
    ```js
    async function getData() {
      let response = await fetch("https://api.example.com/user");
      let user = await response.json();
      console.log(user);
    }
    getData();
    ```
    
    **Without `await`**, the code would not wait for `fetch()` to complete before trying to access `user.json()`.
    
3. **How do you handle errors with Async/Await?**  
    The most common way to handle errors in async functions is using a **try-catch** block. This catches errors from both rejected Promises and synchronous code within the function.
    
    Example:
    
    ```js
    async function fetchData() {
      try {
        let response = await fetch("https://api.example.com/data");
        if (!response.ok) throw new Error("Network response was not ok");
        let data = await response.json();
        console.log(data);
      } catch (error) {
        console.error("Error fetching data:", error.message);
      }
    }
    fetchData();
    ```
    
    Alternatively, you can use `.catch()` on the returned Promise:
    
    ```js
    fetchData().catch((error) => console.error("Caught error:", error));
    ```
    
    **Best practice:** Always handle errors to prevent unexpected crashes or unhandled rejections.

Here are the answers to your top three technical interview questions about the **Event Loop in JavaScript**:

1. **What is the Event Loop in JavaScript?**  
    The **Event Loop** is a mechanism that allows JavaScript to handle asynchronous operations while maintaining its single-threaded nature. It continuously checks the **Call Stack** and the **Task Queue**, executing tasks in the right order.
    
    **How it works:**
    
    - The **Call Stack** executes synchronous code first.
    - Asynchronous tasks (e.g., `setTimeout`, Promises, fetch API) are sent to Web APIs (browser features).
    - Once completed, callbacks are placed in the **Task Queue** or **Microtask Queue**.
    - The Event Loop moves tasks from these queues to the Call Stack when it's empty.
    
    **Example:**
    
    ```js
    console.log("Start");
    
    setTimeout(() => console.log("Timeout"), 0);
    
    Promise.resolve().then(() => console.log("Promise resolved"));
    
    console.log("End");
    ```
    
    **Output:**
    
    ```
    Start  
    End  
    Promise resolved  
    Timeout  
    ```
    
    The Event Loop ensures the microtask (Promise) executes before the macrotask (setTimeout).
    
2. **What are microtasks and macrotasks in JavaScript?**
    
    - **Microtasks**: Smaller tasks executed **before any macrotasks**. Examples include **Promise callbacks (`.then`, `.catch`), queueMicrotask, and process.nextTick (Node.js)**.
    - **Macrotasks (Tasks Queue)**: Larger tasks handled **after microtasks**. Examples include **setTimeout, setInterval, setImmediate (Node.js), and I/O operations**.
    
    **Example:**
    
    ```js
    console.log("Start");
    
    setTimeout(() => console.log("setTimeout"), 0); // Macrotask
    Promise.resolve().then(() => console.log("Promise resolved")); // Microtask
    
    console.log("End");
    ```
    
    **Execution Order:**
    
    ```
    Start  
    End  
    Promise resolved  // Microtasks execute first
    setTimeout        // Macrotask runs after all microtasks are completed
    ```
    
3. **How does the Event Loop manage the execution of synchronous and asynchronous code together?**
    
    - It first **executes synchronous code** (on the Call Stack).
    - Then it processes **microtasks (e.g., Promises)** in the Microtask Queue.
    - Finally, it processes **macrotasks (e.g., setTimeout)** from the Task Queue.
    
    **Example:**
    
    ```js
    console.log("1");
    
    setTimeout(() => console.log("2"), 0);
    
    Promise.resolve().then(() => console.log("3"));
    
    console.log("4");
    ```
    
    **Output:**
    
    ```
    1  
    4  
    3  
    2  
    ```
    
    **Explanation:**  
    1 → 4 (Synchronous code runs first)  
    3 (Microtask from Promise)  
    2 (Macrotask from setTimeout)
    

The **Event Loop** ensures efficient execution by prioritizing microtasks before handling macrotasks.

### **TOP-3 questions on a technical interview**

1. **What are DRY, KISS, YAGNI principles?**
    
    - **DRY (Don’t Repeat Yourself)** – Avoid code duplication by using functions, modules, or abstractions.
    - **KISS (Keep It Simple, Stupid)** – Write simple and clear code, avoiding unnecessary complexity.
    - **YAGNI (You Aren’t Gonna Need It)** – Don’t add functionality until it’s actually required.
2. **Give examples of "code smells".**
    
    - **Long methods** – Functions that do too much and should be split.
    - **Large classes** – Classes with too many responsibilities.
    - **Duplicate code** – Identical logic repeated in multiple places.
    - **Too many parameters** – Functions with many arguments, making them hard to use.
    - **Magic numbers** – Hardcoded values without explanation.
3. **What is SOLID?**
    
    - **S** – Single Responsibility Principle (SRP) – A class should have only one reason to change.
    - **O** – Open/Closed Principle (OCP) – Classes should be open for extension but closed for modification.
    - **L** – Liskov Substitution Principle (LSP) – Subclasses should be replaceable without breaking the program.
    - **I** – Interface Segregation Principle (ISP) – Avoid forcing a class to implement methods it doesn’t use.
    - **D** – Dependency Inversion Principle (DIP) – Depend on abstractions, not concrete implementations.

### **TOP-3 questions on a technical interview**

1. **What are some common types of errors in JavaScript?**
    
    - **SyntaxError** – Occurs when there is a mistake in the code syntax.
    - **ReferenceError** – Happens when trying to access an undefined variable.
    - **TypeError** – Occurs when a value is not of the expected type.
    - **RangeError** – Thrown when a number is out of an allowable range.
    - **Logic errors** – Bugs that cause the program to behave incorrectly without throwing an error.
2. **What tools can you use for debugging JavaScript?**
    
    - **Browser Developer Tools** (Chrome DevTools, Firefox Developer Tools).
    - **console.log()** – For printing values to the console.
    - **Debugger keyword** – Stops execution at a breakpoint.
    - **Linting tools** (ESLint) – Helps catch potential issues.
    - **Debugging tools in IDEs** (like VS Code’s Debugger).
3. **How do you set breakpoints in JavaScript?**
    
    - Using **Chrome DevTools** → Sources tab → Click on a line number to set a breakpoint.
    - Using **debugger;** keyword in the code to pause execution when DevTools is open.
    - Setting **conditional breakpoints** in DevTools that stop execution only when a condition is met.

### **TOP-3 questions on a technical interview**

1. **What are some common performance bottlenecks in web applications?**
    
    - **Unoptimized images** – Large images slow down page loading.
    - **Render-blocking resources** – CSS and JS that delay rendering.
    - **Excessive DOM size** – Too many elements slow down rendering.
    - **Poorly optimized JavaScript** – Heavy scripts or inefficient loops.
    - **Inefficient database queries** – Slow responses from the backend.
2. **How would you optimize the load time of a web page?**
    
    - **Minify and compress assets** (CSS, JS, images).
    - **Use lazy loading** for images and videos.
    - **Implement caching** (browser and server-side).
    - **Use a CDN (Content Delivery Network)** to serve static assets.
    - **Reduce the number of HTTP requests** (combine CSS/JS files).
3. **Explain the concept of code splitting.**
    
    - **Code splitting** is the technique of dividing a large JavaScript bundle into smaller chunks, which are loaded only when needed.
    - This helps **reduce the initial load time** and improves performance.
    - Common ways to implement code splitting:
        - **Webpack’s dynamic import()**
        - **React’s React.lazy() and Suspense**
        - **Route-based code splitting** (e.g., using React Router).

### **TOP-3 questions on a technical interview**

1. **What is a Web Worker?**
    
    - A Web Worker is a JavaScript script that runs in the background, separate from the main execution thread.
    - It helps perform CPU-intensive tasks without blocking the UI.
    - Web Workers don’t have access to the DOM but can communicate with the main thread via messages.
2. **How do you create a Web Worker?**
    
    - You create a Web Worker by instantiating a new `Worker` object and providing a script URL:
        
        ```js
        const worker = new Worker("worker.js");
        worker.postMessage("Hello, worker!");
        worker.onmessage = (event) => {
          console.log("Message from worker:", event.data);
        };
        ```
        
    - Inside `worker.js`, you listen for messages and respond:
        
        ```js
        self.onmessage = (event) => {
          self.postMessage("Received: " + event.data);
        };
        ```
        
3. **What are some common use cases for Web Workers?**
    
    - **Processing large datasets** (e.g., parsing big JSON files).
    - **Running complex calculations** (e.g., image processing, cryptography).
    - **Background data fetching** without freezing the UI.
    - **Real-time updates** in applications (e.g., financial dashboards, analytics).

### **TOP-3 Technical Interview Questions on Service Workers**

### **1️⃣ How do Service Workers improve performance?**

Service Workers enhance performance by:  
✅ **Caching assets** → Быстрая загрузка при повторных посещениях (через Cache API).  
✅ **Offline functionality** → Позволяют работать без интернета.  
✅ **Intercepting requests** → Оптимизируют сетевые запросы (fetch, API).  
✅ **Background synchronization** → Обновляют данные в фоновом режиме.  
✅ **Push notifications** → Позволяют отправлять уведомления пользователям.

---

### **2️⃣ How to register a Service Worker?**

Регистрация Service Worker выполняется в основном JavaScript-файле (`main.js`):

```js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/service-worker.js')
    .then((registration) => {
      console.log('Service Worker registered:', registration);
    })
    .catch((error) => {
      console.log('Registration failed:', error);
    });
}
```

📌 **Файл `service-worker.js` (пример кэширования ресурсов):**

```js
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open('my-cache').then((cache) => {
      return cache.addAll([
        '/',
        '/index.html',
        '/styles.css',
        '/script.js'
      ]);
    })
  );
});
```

---

### **3️⃣ Explain the Service Worker lifecycle.**

Service Worker проходит 3 ключевых этапа:

1️⃣ **Installation (`install` event)**

- Кэширование необходимых файлов.
- Выполняется один раз при первой установке или обновлении.

2️⃣ **Activation (`activate` event)**

- Очистка старых кэшей.
- Готовность к перехвату запросов.

3️⃣ **Running (`fetch` & `message` events)**

- Перехват и обработка сетевых запросов (fetch).
- Работа с push-уведомлениями и фоновыми задачами.

4️⃣ **Termination**

- Service Worker "засыпает" при бездействии и "просыпается" при необходимости.

5️⃣ **Update**

- При изменении Service Worker скачивается заново и ожидает активации.

---

### **TOP-3 Technical Interview Questions on Web API**

### **1️⃣ What is Web API and why do we use it?**

A **Web API (Application Programming Interface)** is a set of rules that allows different software applications to communicate over the internet. It provides endpoints to interact with data and services using HTTP requests.

✅ **Why do we use Web APIs?**

- 🔄 **Enables communication** between different applications.
- 🌍 **Works across different platforms** (web, mobile, desktop).
- 📡 **Allows integration with third-party services** (e.g., payment gateways, social media).
- ⚡ **Supports different data formats** (JSON, XML).

---

### **2️⃣ What are the main return types supported in Web API?**

Web APIs can return different types of responses based on the request. The most common return types are:

✔ **JSON** → `{ "name": "Alice", "age": 30 }` (lightweight, widely used in REST APIs).  
✔ **XML** → `<user><name>Alice</name><age>30</age></user>` (structured, but heavier).  
✔ **Plain Text** → `"Hello, World!"` (simple messages).  
✔ **HTML** → `"<h1>Hello, Alice!</h1>"` (web page content).  
✔ **Binary Data** → Images, files, PDFs, etc.  
✔ **Custom HTTP Status Codes** → `200 OK`, `404 Not Found`, `500 Internal Server Error`.

---

### **3️⃣ What is the difference between REST API and RESTful API?**

📌 **REST API (Representational State Transfer API)** is a set of architectural principles for designing networked applications. A **RESTful API** is an API that strictly follows these principles.

|Feature|REST API|RESTful API|
|---|---|---|
|**Architecture**|General API|Fully follows REST principles|
|**Stateless**|Not necessarily|Must be stateless|
|**Cacheable**|Optional|Should support caching|
|**Resource-based**|Not strict|Uses proper resources (e.g., `/users`, `/products`)|
|**Standard Methods**|Uses HTTP methods|Follows HTTP methods properly (`GET`, `POST`, `PUT`, `DELETE`)|

✔ **Example of REST API Endpoint:**  
🔹 `https://api.example.com/getUser?id=1` (not fully RESTful, uses query parameters).

✔ **Example of RESTful API Endpoint:**  
🔹 `https://api.example.com/users/1` (more structured, follows REST principles).

---

### **TOP-3 Technical Interview Questions on Web Storage & Cookies**

### **1️⃣ What is an HTTP cookie?**

An **HTTP cookie** is a small piece of data stored by a web browser that helps websites remember information about users. It is sent between the browser and the server with each request.

✅ **Common uses of cookies:**

- 🔑 **Session management** → Keeps users logged in.
- 🎯 **Personalization** → Stores user preferences.
- 📊 **Tracking & Analytics** → Tracks user behavior across websites.

✔ **Example of setting a cookie in JavaScript:**

```js
document.cookie = "username=JohnDoe; expires=Fri, 31 Dec 2025 12:00:00 UTC; path=/";
```

---

### **2️⃣ What are the 2 different types of web storage? What is the distinction between them?**

Web browsers support **Local Storage** and **Session Storage**, both part of the **Web Storage API**.

|Feature|**Local Storage**|**Session Storage**|
|---|---|---|
|**Scope**|Available across all pages|Only available in the current tab/session|
|**Lifetime**|Persists even after closing the browser|Cleared when the tab or browser is closed|
|**Storage Limit**|5MB|5MB|
|**Access**|Accessible by JavaScript|Accessible by JavaScript|

✔ **Example Usage:**

- **Local Storage:**
    
    ```js
    localStorage.setItem("username", "Alice");
    console.log(localStorage.getItem("username")); // "Alice"
    ```
    
- **Session Storage:**
    
    ```js
    sessionStorage.setItem("sessionID", "abc123");
    console.log(sessionStorage.getItem("sessionID")); // "abc123"
    ```
    

---

### **3️⃣ How would you clear all data stored in localStorage?**

To remove all items stored in **localStorage**, use:

```js
localStorage.clear();
```

✔ **Alternative Methods:**

- Remove a specific item:
    
    ```js
    localStorage.removeItem("username");
    ```
    
- Check if data exists:
    
    ```js
    if (localStorage.getItem("username")) {
        console.log("User exists in storage.");
    }
    ```
    

---

🚀 **Conclusion:**

- **Cookies** store small pieces of user data that are sent with every request.
- **Local Storage** retains data even after closing the browser, while **Session Storage** clears when the session ends.
- You can easily manage and clear **localStorage** using JavaScript methods.

### **TOP-3 Technical Interview Questions on HTTP & FormData**

### **1️⃣ What are HTTP request methods?**

HTTP request methods define the type of action a client wants to perform on a server. The most commonly used methods are:

|**Method**|**Description**|
|---|---|
|**GET**|Retrieves data from the server (read-only)|
|**POST**|Sends data to the server to create a resource|
|**PUT**|Updates an existing resource (replaces it)|
|**PATCH**|Partially updates an existing resource|
|**DELETE**|Removes a resource from the server|
|**HEAD**|Similar to GET but only returns headers|
|**OPTIONS**|Checks which HTTP methods are supported by the server|

✔ **Example of a GET request using `fetch` in JavaScript:**

```js
fetch("https://example.com/api/users")
  .then(response => response.json())
  .then(data => console.log(data));
```

---

### **2️⃣ What is HTTPS?**

**HTTPS (HyperText Transfer Protocol Secure)** is the secure version of HTTP, which encrypts data using **SSL/TLS** to protect it from interception.

✅ **Why use HTTPS?**

- 🔒 **Encryption** → Protects sensitive data (passwords, credit cards).
- 🛡 **Data Integrity** → Prevents data from being modified during transfer.
- ✅ **Authentication** → Confirms that the website is genuine.
- 🔍 **SEO Benefits** → Google ranks HTTPS sites higher.

✔ **Example:**  
A website with HTTPS:

```
https://secure-website.com
```

A website without HTTPS:

```
http://insecure-website.com
```

---

### **3️⃣ What types of data does FormData handle?**

The **FormData API** allows sending form data, including files, to a server via **AJAX** or `fetch()`.

✅ **FormData supports:**

- **Text fields** (`input`, `textarea`, `select`)
- **Files** (`input type="file"`)
- **Blobs & binary data**
- **Key-value pairs** (like a `Map`)

✔ **Example of using FormData to send a file with `fetch()`:**

```js
const formData = new FormData();
formData.append("username", "JohnDoe");
formData.append("profilePicture", fileInput.files[0]); 

fetch("https://example.com/upload", {
  method: "POST",
  body: formData
});
```

---

🚀 **Summary:**

- **HTTP request methods** define actions like fetching, updating, and deleting data.
- **HTTPS** ensures secure and encrypted communication.
- **FormData** handles form fields, files, and binary data for easy data submission.

### **TOP-3 Technical Interview Questions on Fetch API**

### **1️⃣ How does Fetch handle JSON responses?**

The **Fetch API** retrieves resources from the network and returns a **Promise** that resolves to a `Response` object. To handle JSON responses, you need to call the `.json()` method, which also returns a **Promise**.

✔ **Example of handling a JSON response:**

```js
fetch("https://api.example.com/data")
  .then(response => response.json())  // Convert response to JSON
  .then(data => console.log(data))    // Use the parsed JSON
  .catch(error => console.error("Error:", error));
```

- `response.json()` parses the response body as JSON.
- Since `.json()` is asynchronous, it returns a **Promise** that resolves with the parsed data.

---

### **2️⃣ How does Fetch API handle error statuses?**

Unlike `XMLHttpRequest`, **Fetch does not reject** on HTTP error statuses (like 404 or 500). It only rejects when there is a **network error**.  
To handle HTTP errors, you need to **manually check `response.ok`**.

✔ **Example of handling HTTP errors:**

```js
fetch("https://api.example.com/data")
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP Error! Status: ${response.status}`);
    }
    return response.json();
  })
  .then(data => console.log(data))
  .catch(error => console.error("Fetch Error:", error));
```

- **`response.ok`** → `true` for successful responses (status 200-299).
- **`response.status`** → Returns the actual status code (e.g., 404 for "Not Found").

---

### **3️⃣ How do you handle a Fetch API response?**

Handling a Fetch API response requires:  
✅ Checking if the response is **successful** (`response.ok`)  
✅ Parsing the response **(JSON, text, blob, etc.)**  
✅ Handling **errors** (network failures, HTTP errors)

✔ **Example:**

```js
async function fetchData(url) {
  try {
    const response = await fetch(url);

    if (!response.ok) {
      throw new Error(`Error ${response.status}: ${response.statusText}`);
    }

    const data = await response.json();
    console.log("Data received:", data);
    return data;
  } catch (error) {
    console.error("Fetch failed:", error);
  }
}

fetchData("https://api.example.com/users");
```

- `await fetch(url)` waits for the request.
- `if (!response.ok)` checks for HTTP errors.
- `await response.json()` parses the JSON.
- `catch(error)` handles **both HTTP and network errors**.

---

🚀 **Summary:**

- **Fetch handles JSON responses** using `response.json()`.
- **Fetch does not reject on HTTP errors**, so check `response.ok`.
- **To handle a response properly**, check for errors, parse the data, and catch exceptions.

### **TOP-3 Technical Interview Questions on Regular Expressions in JavaScript**

### **1️⃣ How does the `match` method work with Regular Expressions?**

The **`match()`** method is used to retrieve results that match a given regular expression. It returns an **array** of matches or `null` if no match is found.

✔ **Example:**

```js
const text = "Hello, JavaScript! Hello, world!";
const regex = /Hello/g; // Matches "Hello" globally

console.log(text.match(regex)); // Output: ["Hello", "Hello"]
```

- If the regex has the `g` flag, `match()` returns **all matches**.
- If there is **no `g` flag**, `match()` returns **the first match with additional details**.

✔ **Example without `g` flag:**

```js
const str = "Today is 2024-03-05";
const result = str.match(/\d{4}-\d{2}-\d{2}/);
console.log(result);
/*
Output:
[
  "2024-03-05",
  index: 9,
  input: "Today is 2024-03-05",
  groups: undefined
]
*/
```

- It returns an array with the **full match** at index `0`, plus additional metadata.

---

### **2️⃣ What is a flag in Regular Expressions?**

Flags are optional modifiers in a **Regular Expression** that change its behavior.

|**Flag**|**Description**|
|---|---|
|`g`|**Global** – Find **all** matches instead of stopping at the first one.|
|`i`|**Case-insensitive** – Ignore uppercase/lowercase differences.|
|`m`|**Multiline** – Allow `^` and `$` to work across multiple lines.|
|`s`|**Dotall** – `.` matches newline characters as well.|
|`u`|**Unicode** – Enables full Unicode support.|
|`y`|**Sticky** – Matches only from the last `lastIndex` position.|

✔ **Example of using flags:**

```js
const text = "Hello hello hEllo";
const regex = /hello/gi; // Case-insensitive & global search

console.log(text.match(regex)); // Output: ["Hello", "hello", "hEllo"]
```

- `g` → Finds **all occurrences**.
- `i` → **Ignores case** differences.

---

### **3️⃣ What is a quantifier in JavaScript Regex?**

Quantifiers define how many times a character, group, or character class should appear in a match.

|**Quantifier**|**Description**|
|---|---|
|`*`|**0 or more** times (greedy)|
|`+`|**1 or more** times (greedy)|
|`?`|**0 or 1** times (optional)|
|`{n}`|**Exactly `n`** times|
|`{n,}`|**At least `n`** times|
|`{n,m}`|**Between `n` and `m`** times|

✔ **Examples:**

```js
const str = "aaaab";
console.log(str.match(/a+/g));  // Output: ["aaaa"] (matches 1 or more 'a')

console.log(str.match(/a{2,3}/g)); // Output: ["aaa"] (matches between 2 and 3 'a')
```

---

🚀 **Summary:**

- **`match()`** returns matches as an array or `null`.
- **Flags** modify regex behavior (`g`, `i`, `m`, etc.).
- **Quantifiers** control match repetition (`*`, `+`, `{n,m}`).