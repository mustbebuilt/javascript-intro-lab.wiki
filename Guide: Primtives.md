JavaScript is a versatile language with a set of basic data types known as primitives. Understanding these primitives and how to declare variables is fundamental to writing effective JavaScript code. Here’s a run-through of JavaScript primitives and variable declarations:

### JavaScript Primitives

1. **Number**:
   - Represents both integer and floating-point numbers.
   - Example: 
     ```javascript
     let age = 30;
     let pi = 3.14;
     ```

2. **String**:
   - A sequence of characters used to represent text.
   - Can be enclosed in single quotes (`'`), double quotes (`"`), or backticks (`` ` ``).
   - Example:
     ```javascript
     let greeting = "Hello, world!";
     let name = 'John';
     let template = `My name is ${name}`;
     ```

3. **Boolean**:
   - Represents logical entities and can have two values: `true` or `false`.
   - Example:
     ```javascript
     let isStudent = true;
     let hasGraduated = false;
     ```

4. **Null**:
   - Represents the intentional absence of any object value.
   - Example:
     ```javascript
     let emptyValue = null;
     ```

5. **Undefined**:
   - A variable that has been declared but not assigned a value.
   - Example:
     ```javascript
     let notAssigned;
     console.log(notAssigned); // undefined
     ```

### Variable Declarations

In JavaScript, there are three ways to declare variables: `var`, `let`, and `const`.

1. **let**:
   - Block-scoped.
   - Can be re-assigned but not re-declared within the same scope.
   - Example:
     ```javascript
     let country = "UK";
     country = "GB"; // re-assignment
     ```

2. **const**:
   - Block-scoped.
   - Must be initialized at the time of declaration and cannot be re-assigned.
   - Example:
     ```javascript
     const continent = "North America";
     // continent = "South America"; // TypeError: Assignment to constant variable.
     ```

3. **var**:
   Older technique more commonly replaced by `let` and `const`.

   - Function-scoped or globally-scoped.
   - Can be re-assigned and re-declared within its scope.
   - Example:
     ```javascript
     var city = "New York";
     city = "Los Angeles"; // re-assignment
     var city = "San Francisco"; // re-declaration
     ```


### Scope

- **Global Scope**: Variables declared outside any function or block are in the global scope.
- **Function Scope**: Variables declared within a function using `var` are scoped to that function.
- **Block Scope**: Variables declared with `let` or `const` within a block `{}` are scoped to that block.
