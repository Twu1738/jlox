# jlox

A tree-walk interpreter for the Lox language, written in Java.

Throughout this project I am going to be following the book: [Crafting Interpreters](https://craftinginterpreters.com/) by Robert Nystrom.

## Running

Compile from the project root:

```bash
javac -d out jlox/*.java
```

Start the REPL (type Lox code line by line, Ctrl+D to exit):

```bash
java -cp out jlox.Lox
```

Run a Lox file (test.txt is my test file, replace it with whatever your lox code is in):

```bash
java -cp out jlox.Lox test.txt
```

## Progress

- [✅] Chapter 4: Scanning
- [✅] Chapter 5: Representing Code
- [✅] Chapter 6: Parsing Expressions
- [✅] Chapter 7: Evaluating Expressions
- [ ] Chapter 8: Statements and State
- [ ] Chapter 9: Control Flow
- [ ] Chapter 10: Functions
- [ ] Chapter 11: Resolving and Binding
- [ ] Chapter 12: Classes
- [ ] Chapter 13: Inheritance

## Notes

### Visitor Pattern

A **visitor** is just a class for one operation, and each method in it is how we handle the operation for that one type. Each type has an `accept` that calls its own method on whatever visitor we feed into it.

This allows us to add new operations quickly without having to touch any of the type classes.

However, it becomes a pain when adding new types as we would have to implement a new method for that type in every existing visitor.

### How to connect Lox's dynamic typing and Java's static typing

We can represent Lox's values using java's `Object` class as every boxed type extends it and the object's type is checked at run time.

This means that we can use `instanceof` to figure out whether `+` should add the two values together or concatenate them for example.

| Lox type | Java representation |
| -------- | ------------------- |
| number   | `Double`            |
| string   | `String`            |
| boolean  | `Boolean`           |
| nil      | `null`              |

Working with a Lox value:

1. **Store** it as a Java `Object`
2. **Check** its real type at runtime using `instanceof`
3. **Cast** it to that type so Java lets us use it e.g. `(double)right`
4. **Guard** the cast: before casting, check the type and throw a Lox `RuntimeError` if it's wrong, e.g. `-"hi"` gives "Operand must be a number." with a line number instead of crashing Java with a `ClassCastException`

### Truthiness

- `false` and `nil` are falsy
- everything else is truthy, including `0` and `""`
